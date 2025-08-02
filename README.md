# Smart
This is the heart of our bot. It will be deployed to the Zama FHEVM network. Contract Features: Uses Zama's fhevm.sol library. Integrates with Uniswap V3 to execute swaps. Implements the ReentrancyGuard security pattern. Implements the IAutomationCompatible interface for Chainlink Automation. 
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

import "fhevm/lib/FHE.sol";
import "@openzeppelin/contracts/token/ERC20/IERC20.sol";
import "@openzeppelin/contracts/security/ReentrancyGuard.sol";

// Interface for the Uniswap V3 Swap Router
interface ISwapRouter {
    struct ExactInputSingleParams {
        address tokenIn;
        address tokenOut;
        uint24 fee;
        address recipient;
        uint256 deadline;
        uint256 amountIn;
        uint256 amountOutMinimum;
        uint160 sqrtPriceLimitX96;
    }
    function exactInputSingle(ExactInputSingleParams calldata params) external payable returns (uint256 amountOut);
}

// Interface for Chainlink Automation
interface IAutomationCompatible {
    function checkUpkeep(bytes calldata checkData) external view returns (bool upkeepNeeded, bytes memory performData);
    function performUpkeep(bytes calldata performData) external;
}

/**
 * @title Privacy-Preserving DCA Bot
 * @author Zama Bounty Participant
 * @notice This contract allows users to create DCA strategies that are executed in batches 
 * to preserve privacy. Amounts and balances are encrypted using FHE.
 */
contract DcaManager is ReentrancyGuard, IAutomationCompatible {

    // Struct to store a user's DCA strategy
    struct DCAStrategy {
        bool isActive;
        euint32 encryptedBudget;        // Total encrypted budget in USDC
        euint32 encryptedPurchaseAmount;// Encrypted amount for a single purchase
        uint64 frequencySeconds;        // Purchase frequency in seconds
        uint64 lastPurchaseTimestamp;   // Timestamp of the last purchase
    }

    // --- State Variables ---

    address public immutable owner;
    ISwapRouter public immutable swapRouter;
    IERC20 public immutable usdcToken;
    IERC20 public immutable wethToken; // We use WETH as it's an ERC20 token

    // Constants for batch processing
    uint256 public constant BATCH_SIZE_THRESHOLD = 10; // Target number of users for a batch
    uint256 public constant BATCH_TIME_THRESHOLD = 1 hours; // Fallback time-based trigger
    uint24 public constant UNISWAP_POOL_FEE = 3000; // 0.3% fee tier for USDC/WETH

    // Data storage
    mapping(address => DCAStrategy) public strategies;
    mapping(address => euint32) public encryptedEthBalances; // Encrypted balances of purchased WETH
    
    address[] public pendingUsers; // Users waiting for execution
    mapping(address => uint256) private userIndexInPending; // For O(1) removal

    uint256 public lastBatchTimestamp;

    // --- Events ---
    event StrategyCreated(address indexed user, uint256 totalBudget);
    event BatchExecuted(uint256 totalUsdcSwapped, uint256 totalWethReceived, uint256 userCount);
    event Withdrawn(address indexed user, uint256 amountWeth);

    // --- Constructor ---

    constructor(address _usdcAddress, address _wethAddress, address _swapRouterAddress) {
        owner = msg.sender;
        usdcToken = IERC20(_usdcAddress);
        wethToken = IERC20(_wethAddress);
        swapRouter = ISwapRouter(_swapRouterAddress);
        lastBatchTimestamp = block.timestamp;
    }

    // --- User Functions ---

    /**
     * @notice Creates and registers a DCA strategy. The user must first 'approve' this
     * contract to spend their `_totalBudget` of USDC.
     * @param _totalBudget The plaintext total budget in USDC (for transferFrom).
     * @param _encryptedBudget The FHE-encrypted budget.
     * @param _encryptedPurchaseAmount The FHE-encrypted amount for a single purchase.
     * @param _frequencySeconds The purchase frequency in seconds.
     */
    function submitDCAIntent(
        uint256 _totalBudget,
        euint32 _encryptedBudget,
        euint32 _encryptedPurchaseAmount,
        uint64 _frequencySeconds
    ) external {
        require(!strategies[msg.sender].isActive, "Strategy already exists");
        require(_totalBudget > 0, "Budget cannot be zero");

        // Transfer the user's entire budget to this contract to secure future batch swaps
        usdcToken.transferFrom(msg.sender, address(this), _totalBudget);

        strategies[msg.sender] = DCAStrategy({
            isActive: true,
            encryptedBudget: _encryptedBudget,
            encryptedPurchaseAmount: _encryptedPurchaseAmount,
            frequencySeconds: _frequencySeconds,
            lastPurchaseTimestamp: uint64(block.timestamp) // Start the timer from the moment of creation
        });

        // Add the user to the pending list
        pendingUsers.push(msg.sender);
        userIndexInPending[msg.sender] = pendingUsers.length - 1;

        emit StrategyCreated(msg.sender, _totalBudget);
    }

    /**
     * @notice Withdraws accumulated WETH to the user's wallet.
     */
    function withdrawEth() external nonReentrant {
        euint32 userBalance = encryptedEthBalances[msg.sender];
        
        // Decrypt the balance to know how much to send
        uint256 amountToWithdraw = FHE.decrypt(userBalance);
        
        require(amountToWithdraw > 0, "No funds to withdraw");
        
        // Reset the encrypted balance to zero
        encryptedEthBalances[msg.sender] = FHE.asEuint32(0);

        // Send the tokens
        wethToken.transfer(msg.sender, amountToWithdraw);

        emit Withdrawn(msg.sender, amountToWithdraw);
    }

    // --- Automation (Keeper) Functions ---

    /**
     * @notice Checks if a batch transaction needs to be executed.
     * This is called by the Chainlink Automation network.
     */
    function checkUpkeep(bytes calldata /* checkData */) external view override returns (bool upkeepNeeded, bytes memory /* performData */) {
        bool timeTrigger = (block.timestamp >= lastBatchTimestamp + BATCH_TIME_THRESHOLD);
        bool sizeTrigger = (pendingUsers.length >= BATCH_SIZE_THRESHOLD);
        
        upkeepNeeded = (pendingUsers.length > 0) && (timeTrigger || sizeTrigger);
        // performData is not needed as the logic is self-contained
    }

    /**
     * @notice Executes the batch transaction.
     * This is called by the Chainlink Automation network if checkUpkeep returns true.
     */
    function performUpkeep(bytes calldata /* performData */) external override nonReentrant {
        // Re-check conditions in case the state changed between checkUpkeep and performUpkeep
        bool timeTrigger = (block.timestamp >= lastBatchTimestamp + BATCH_TIME_THRESHOLD);
        bool sizeTrigger = (pendingUsers.length >= BATCH_SIZE_THRESHOLD);
        
        if (!((pendingUsers.length > 0) && (timeTrigger || sizeTrigger))) {
            return; // Do nothing
        }
        
        _executeBatch();
    }

    // --- Internal Logic ---

    function _executeBatch() internal {
        euint32 totalBatchAmount = FHE.asEuint32(0);
        
        address[] memory participants = new address[](pendingUsers.length);
        uint256[] memory contributions = new uint256[](pendingUsers.length);
        uint256 participantCount = 0;

        // 1. FHE Aggregation
        for (uint i = 0; i < pendingUsers.length; i++) {
            address user = pendingUsers[i];
            DCAStrategy storage strategy = strategies[user];

            bool isReadyForPurchase = (block.timestamp >= strategy.lastPurchaseTimestamp + strategy.frequencySeconds);
            // FHE check: budget >= purchaseAmount
            ebool hasEnoughBudget = FHE.le(strategy.encryptedPurchaseAmount, strategy.encryptedBudget);
            
            // If conditions are met, add the user to the batch
            if (isReadyForPurchase && FHE.decrypt(hasEnoughBudget)) {
                
                // Add to the total batch amount (FHE.add)
                totalBatchAmount = FHE.add(totalBatchAmount, strategy.encryptedPurchaseAmount);
                
                // Decrease the user's budget (FHE.sub)
                strategy.encryptedBudget = FHE.sub(strategy.encryptedBudget, strategy.encryptedPurchaseAmount);
                
                // Update the last purchase timestamp
                strategy.lastPurchaseTimestamp = uint64(block.timestamp);

                // Store the participant and their (decrypted) contribution for later distribution
                participants[participantCount] = user;
                contributions[participantCount] = FHE.decrypt(strategy.encryptedPurchaseAmount);
                participantCount++;
            }
        }
        
        if (participantCount == 0) return; // Batch is empty, exit

        // 2. Decryption and Swap
        uint256 totalUsdcToSwap = FHE.decrypt(totalBatchAmount);
        if (totalUsdcToSwap == 0) return;

        usdcToken.approve(address(swapRouter), totalUsdcToSwap);

        ISwapRouter.ExactInputSingleParams memory params = ISwapRouter.ExactInputSingleParams({
            tokenIn: address(usdcToken),
            tokenOut: address(wethToken),
            fee: UNISWAP_POOL_FEE,
            recipient: address(this),
            deadline: block.timestamp,
            amountIn: totalUsdcToSwap,
            amountOutMinimum: 0,
            sqrtPriceLimitX96: 0
        });

        uint256 totalWethReceived = swapRouter.exactInputSingle(params);

        // 3. Confidential Distribution
        for (uint i = 0; i < participantCount; i++) {
            address user = participants[i];
            uint256 userContribution = contributions[i];
            
            // Proportional distribution
            uint256 userWethShare = (userContribution * totalWethReceived) / totalUsdcToSwap;
            
            // Encrypt the share and add it to the user's balance
            euint32 encryptedShare = FHE.asEuint32(uint32(userWethShare));
            encryptedEthBalances[user] = FHE.add(encryptedEthBalances[user], encryptedShare);
        }

        // 4. Clean up users whose budget is exhausted
        _cleanupExhaustedUsers();
        
        lastBatchTimestamp = block.timestamp;
        emit BatchExecuted(totalUsdcToSwap, totalWethReceived, participantCount);
    }

    function _cleanupExhaustedUsers() internal {
        for (uint i = 0; i < pendingUsers.length; ) {
            address user = pendingUsers[i];
            DCAStrategy storage strategy = strategies[user];
            // FHE check: budget < purchaseAmount
            ebool isExhausted = FHE.lt(strategy.encryptedBudget, strategy.encryptedPurchaseAmount);

            if (FHE.decrypt(isExhausted)) {
                // Remove user from the pending list (O(1) operation)
                address lastUser = pendingUsers[pendingUsers.length - 1];
                pendingUsers[i] = lastUser;
                userIndexInPending[lastUser] = i;
                pendingUsers.pop();
                delete userIndexInPending[user];
                strategy.isActive = false;
            } else {
                i++;
            }
        }
    }
    
    // --- View Functions ---

    function getMyEncryptedEthBalance() external view returns (euint32) {
        return encryptedEthBalances[msg.sender];
    }
}
import { useState } from 'react';
import { ethers } from 'ethers';
import { initFhevm, createInstance } from 'fhevmjs';

// ABI of your DcaManager contract
const contractAbi = [ /* ... paste ABI here ... */ ];
// Address of your deployed contract
const contractAddress = "0x..."; 
// Address of the USDC token on your network
const usdcAddress = "0x...";

const DcaForm = () => {
    const [budget, setBudget] = useState('');
    const [purchaseAmount, setPurchaseAmount] = useState('');
    const [frequency, setFrequency] = useState('86400'); // 86400 seconds = 24 hours
    const [status, setStatus] = useState('');

    let provider;
    let signer;
    let contract;
    let fhevmInstance;

    const initialize = async () => {
        await initFhevm(); // Initialize the FHE library
        provider = new ethers.BrowserProvider(window.ethereum);
        signer = await provider.getSigner();
        
        const network = await provider.getNetwork();
        const chainId = parseInt(network.chainId.toString());
        
        // Get the public key from the Zama FHEVM node
        const publicKey = await provider.call({
            to: "0x0000000000000000000000000000000000000044",
        });

        // Create the fhevmjs instance
        fhevmInstance = await createInstance({ chainId, publicKey });

        contract = new ethers.Contract(contractAddress, contractAbi, signer);
    };

    const handleSubmit = async (e) => {
        e.preventDefault();
        setStatus('Initializing...');
        await initialize();

        const budgetPlain = parseInt(budget);
        const purchaseAmountPlain = parseInt(purchaseAmount);

        if (isNaN(budgetPlain) || isNaN(purchaseAmountPlain) || purchaseAmountPlain > budgetPlain) {
            setStatus('Invalid input');
            return;
        }

        setStatus('Encrypting data...');
        // Encrypt the data on the client. We use encrypt32 as the contract uses euint32
        const encryptedBudget = fhevmInstance.encrypt32(budgetPlain * 10**6); // Scale to 6 decimals for USDC
        const encryptedPurchaseAmount = fhevmInstance.encrypt32(purchaseAmountPlain * 10**6);

        try {
            // Step 1: Approve the contract to spend USDC
            setStatus('Approving USDC spend...');
            const usdcContract = new ethers.Contract(usdcAddress, ["function approve(address spender, uint256 amount) external returns (bool)"], signer);
            const approvalTx = await usdcContract.approve(contractAddress, ethers.parseUnits(budget, 6));
            await approvalTx.wait();

            // Step 2: Call the contract function
            setStatus('Submitting DCA strategy...');
            const tx = await contract.submitDCAIntent(
                ethers.parseUnits(budget, 6), // Pass the total budget as a plaintext number
                encryptedBudget,
                encryptedPurchaseAmount,
                parseInt(frequency)
            );

            await tx.wait();
            setStatus('Success! Your private DCA strategy is active.');
        } catch (error) {
            console.error(error);
            setStatus(`Error: ${error.message}`);
        }
    };
    
    return (
        <form onSubmit={handleSubmit}>
            <h2>Create Private DCA Strategy (USDC → WETH)</h2>
            <label>Total Budget (USDC):</label>
            <input type="number" value={budget} onChange={e => setBudget(e.target.value)} required />

            <label>Purchase Amount per Interval (USDC):</label>
            <input type="number" value={purchaseAmount} onChange={e => setPurchaseAmount(e.target.value)} required />

            <label>Frequency:</label>
            <select value={frequency} onChange={e => setFrequency(e.target.value)}>
                <option value="3600">Every Hour</option>
                <option value="86400">Every Day</option>
                <option value="604800">Every Week</option>
            </select>
            
            <button type="submit">Start DCA</button>
            <p>Status: {status}</p>
        </form>
    );
};

export default DcaForm;
