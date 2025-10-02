# GMX V2 Learning Journey (Ongoing)

## Overview
This document summarizes what I've gained through studying GMX V2, a decentralized perpetual exchange protocol on Arbitrum.

## Core Concepts Mastered

### 1. Market Structure & Trading
- **Perpetual Swaps**: Learned how GMX enables leveraged trading without expiry dates
- **Long/Short Positions**: Understanding of directional bets on asset prices with leverage
- **Market vs Limit Orders**: Implemented both market swaps and limit swaps with proper pricing mechanisms
- **Order Types**:Learned different order types including MarketSwap, LimitSwap, MarketIncrease, MarketDecrease for different use case

### 2. Fee Mechanisms
- **Borrowing Fees**: Deep understanding of kinked rate model protecting liquidity providers
  - Linear rate below optimal utilization (u ≤ u₀): `b(u) = b₀ · u`
  - Exponential penalty above optimal: `b(u) = b₀ · u + (b₁ - b₀) · (u - u₀)/(1 - u₀)`
- **Swap Fees**: Learned fee calculation on amount in for market swaps
- **Price Impact**: Understanding virtual inventory and price impact formulas
- **Funding Fees**: Mechanism to balance long/short ratios

### 3. Contract Architecture
- **ExchangeRouter**: Main entry point for user interactions
- **OrderHandler**: Processes order creation and execution
- **OrderVault**: Securely holds tokens during order lifecycle
- **DataStore**: Central storage for market data and positions
- **Reader**: Query interface for position and market information

## Practical Implementations

### Market Swap Contract (`MarketSwap.sol`)
Successfully implemented:
- WETH to DAI swap using multi-hop path
- Proper execution fee handling (0.1 ETH)
- Token approval and transfer mechanisms
- Swap path configuration: ETH/USDC market → USDC/DAI market

### Long Position Contract (`Long.sol`)
Comprehensive implementation including:
- **Position Opening**: Created leveraged long positions with WETH collateral
- **Price Calculations**: Proper scaling between different decimal systems (1e8 Chainlink → 1e30 GMX internal)
- **Acceptable Price Logic**: 1% slippage protection for market orders
- **PnL Calculation**: Real-time profit/loss computation using market prices
- **Position Closure**: Complete position exit with collateral withdrawal

### Limit Swap Contract (`LimitSwap.sol`)
Key features implemented:
- USDC to WETH limit orders with price conditions
- Minimum output amount calculation based on maximum acceptable price
- Order execution only when market conditions are favorable

still got some to exercise 

Long and short 

| Position Type | Action | Execution Price Requirement         | Purpose / Why                                                             |
| ------------- | ------ | ----------------------------------- | ------------------------------------------------------------------------- |
| **Long**      | Open   | `executionPrice <= acceptablePrice` | You want to **buy low**; don’t pay more than your max price.              |
| **Long**      | Close  | `executionPrice >= acceptablePrice` | You want to **sell high**; don’t sell below your min price.               |
| **Short**     | Open   | `executionPrice >= acceptablePrice` | You want to **sell high**; don’t sell below your min price.               |
| **Short**     | Close  | `executionPrice <= acceptablePrice` | You want to **buy low** to cover the short; don’t pay more than your max. |

### Price Scaling Understanding
Mastered complex decimal conversions:
- Chainlink prices: 8 decimals (1e8)
- Token amounts: varies (WETH=18, USDC=6, DAI=18)
- GMX internal: 30 decimals (1e30)
- Acceptable prices: 12 decimals (1e12)

### Position Lifecycle
Understood complete flow:
1. **Order Creation**: User → ExchangeRouter → OrderHandler → OrderUtils
2. **Order Storage**: OrderStoreUtils.set with unique order key
3. **Order Execution**: Keeper execution with oracle prices
4. **Position Updates**: Borrowing/funding state updates
5. **Fee Processing**: Multiple fee types calculated and applied
