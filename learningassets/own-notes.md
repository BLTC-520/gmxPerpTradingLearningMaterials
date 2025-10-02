# GMX v2 DeFi Course Notes

## How GMX v2 Protocol Works

![GMX v2 Protocol Flow](how_gmx_works.jpg)

### Protocol Overview
GMX v2 operates with three main participants:

1. **Trader** (left) - Creates orders to:
   - Swap tokens
   - Open long/short positions
   - Pays execution fees

2. **Liquidity Provider** (right) - Creates orders to:
   - Deposit tokens into pools
   - Withdraw tokens from pools
   - Manages long & short token positions
   - Pays execution fees

3. **GMX Protocol** (center) - Coordinates between participants
4. **Keeper** (bottom) - Executes orders and sets oracle prices

### Order Flow
- Both traders and liquidity providers submit orders to GMX with execution fees
- Keeper executes orders and updates oracle prices
- Traders can claim funding fees from their positions
- Execution fee refunds are provided when applicable

### Key Components
- **Execution Fees**: Paid upfront to cover gas costs for order execution
- **Funding Fees**: Ongoing payments between long/short positions to maintain price stability
- **Oracle Prices**: Set by keepers to ensure accurate market pricing
- **Order Execution**: Handled by keeper network for reliable processing

## Testing Commands

### Standard Testing
`forge test` - forks from the latest block, accurate but slow as it requires fetching fresh state every time

### Optimized Testing
Use optimized testing via taking a specific block number:

1. `cast block-number --rpc-url $FORK_URL` to get the latest block number
2. Then update `FORK_BLOCK_NUM` in `.env` to that number
3. Run test against the specific block number

#### Testing an Exercise
File: `test/MarketSwap.test.sol`
```bash
forge test --fork-url $FORK_URL --fork-block-number $FORK_BLOCK_NUM --match-path test/MarketSwap.test.sol
```

#### Testing a Solution
```bash
FOUNDRY_PROFILE=solution forge test --fork-url $FORK_URL --fork-block-number $FORK_BLOCK_NUM --match-path <path_to_solution_test_file>
```

**Note:** Each `.md` file provides the exact forge test command needed.

## Understanding the Repository Structure

Navigating the course repository effectively is key to finding the materials you need.

### Directory Structure

- **`foundry/`** - This is the core directory for all development work
- **`foundry/src/`** - Contains the Solidity smart contracts
- **`foundry/src/exercises/`** - Holds the starter code files for each exercise (e.g., `GlvLiquidity.sol`). These files typically contain function signatures and comments (`// Task X`) guiding you through the implementation
- **`foundry/src/solutions/`** - Contains the complete solution code for each exercise. Refer to these if you get stuck or want to compare your approach
- **`foundry/test/`** - Contains the Foundry test files (`*.t.sol`) used to verify your exercise implementations and the solutions
- **`foundry/exercises/`** - Contains Markdown (`.md`) instruction files for each exercise (e.g., `glv_liquidity.md`). These files provide background information, task descriptions, and the specific forge test command to run
- **`.env.sample`** - A template file showing the required environment variables
- **`.env`** - Your personal environment configuration file (created by copying `.env.sample`). Keep your RPC URLs and other sensitive information here; this file is ignored by Git
- **`notes/`** - This directory contains supplementary course notes, including explanatory Markdown files and diagrams (`.png`, `.excalidraw`) referenced in lectures
- **`README.md`** - The main entry point for the repository. It includes an overview, links to setup guides (like Foundry), important example GMX v2 transaction links, links to the course notes and discussion forum, and links to the external GMX contract repositories

## Your Workflow for Completing Exercises

Follow these steps to tackle each exercise in the course:

1. **Read Instructions:** Navigate to the `foundry/exercises/` directory and open the Markdown (`.md`) file corresponding to the current exercise (e.g., `glv_liquidity.md`). Read the explanation and task requirements carefully.

2. **Open Starter Code:** Open the corresponding Solidity starter file from the `foundry/src/exercises/` directory (e.g., `GlvLiquidity.sol`).

3. **Implement Code:** Write your Solidity code within the starter file, filling in the function bodies according to the tasks outlined in the comments and the Markdown instructions.

4. **Test Code:** Locate the specific forge test command provided at the bottom of the exercise's Markdown instruction file. Copy this command and run it in your terminal (ensure you are inside the `foundry/` directory). Make sure your `FORK_URL` and `FORK_BLOCK_NUM` environment variables are set for optimized testing.

5. **Debug and Iterate:** If the tests fail, review your code and the test output to identify errors. Debug your implementation. If you're stuck, you can consult the corresponding solution file in `foundry/src/solutions/` for guidance. Repeat steps 3-5 until all tests pass.

## Funding Fees in Perpetual Swaps

Funding fees are the balancing mechanism that keeps perpetual swap prices anchored to spot prices.

### How It Works
- Perps have no expiry, so they need a way to stay close to spot market prices
- At regular intervals (e.g., every 1-8 hours), traders pay or receive funding payments
- Payments flow between longs and shorts (peer-to-peer), not to the exchange

### Funding Rate Logic
- **Perp Price > Spot Price** → Positive funding rate → Longs pay shorts → Discourages longs, price drops
- **Perp Price < Spot Price** → Negative funding rate → Shorts pay longs → Discourages shorts, price rises

### Example
- Spot BTC = $30,000, Perp BTC = $30,300
- Funding rate = +0.01% per 8 hours
- 1 BTC long position pays: $30,300 × 0.0001 = $3.03 to shorts
- Short positions receive this payment

**Key Point:** Funding fees ensure perp price ≈ spot price over time through economic incentives.

## Debugging and Analyzing GMX v2 Transactions

Completing the exercises often requires understanding how real users interact with the GMX v2 protocol on-chain. Analyzing actual transactions is invaluable for figuring out the correct function calls, parameters, and interaction patterns.

### Essential Tools

- **Block Explorer (Arbiscan):** Used to view transaction details on the Arbitrum network
- **Transaction Debugger (Tenderly):** A powerful tool ([tenderly.co](https://tenderly.co)) for dissecting transaction execution step-by-step

### Debugging Workflow

1. **Find Example Transactions:** The main `README.md` file contains a transactions link. This leads to a curated list of example GMX v2 transactions (e.g., market swaps, deposits) hosted on Arbiscan.

2. **Navigate to Arbiscan:** Click on one of the example transaction links.

3. **Copy Transaction Hash:** On the Arbiscan page for the transaction, copy the unique Transaction Hash.

4. **Use Tenderly:** Go to [tenderly.co](https://tenderly.co) and paste the copied transaction hash into the search bar.

5. **Analyze Trace:** Tenderly will simulate the transaction and display a detailed execution trace. Examine the sequence of internal function calls, the contracts involved (e.g., Router, DataStore, EventManager), and the data passed between them.

6. **Use the Debugger:** Click the "Debug Transaction" button in Tenderly. This interactive debugger allows you to step through the execution of the transaction's underlying Solidity code. You can inspect the state variables of contracts at each step and see the exact calldata (input parameters) passed to each function.

