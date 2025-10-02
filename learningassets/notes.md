# GMX v2 Market Structure Notes

## Market Components

Every GMX v2 market consists of three key components:
- **Index Token** - The asset being traded/tracked
- **Long Token** - Token used to pay out long position profits
- **Short Token** - Token used to pay out short position profits

### Example Market Configuration
```
Index Token = DOGE
Long Token = WETH
Short Token = USDC
```

**What this means:**
- Traders bet on the price of DOGE
- Long position profits are paid in WETH
- Short position profits are paid in USDC

## Market Types

### 1. Fully-Backed Markets
- **Definition:** Index token is the same as (or similar to) the long token
- **Short token:** Always a stablecoin (e.g., USDC)

**Examples:**
```
Market 1:
Index = ETH, Long = WETH, Short = USDC

Market 2:
Index = DOGE, Long = WETH, Short = USDC
```

### 2. Synthetic Markets
- **Definition:** Index token differs from the long token
- **Purpose:** Allows exposure to assets not directly held in the pool

## Profit and Loss Calculations

### Variables Definition
- $l$ = Leverage = 5x
- $c_0$ = Initial collateral = $1,000
- $i_0$ = Index price at entry = $2,000
- $i$ = Current index price = $3,000
- $s_0$ = Position size in USD = $5,000
- $t_0$ = Position size in tokens = $\frac{s_0}{i_0} = \frac{5000}{2000} = 2.5$

### Long Position P&L

$$P_{long} = (t_0 \times i) - s_0$$

$$P_{long} = (2.5 \times 3000) - 5000 = 7500 - 5000 = \$2,500$$

### Short Position P&L

$$P_{short} = s_0 - (t_0 \times i)$$

$$P_{short} = 5000 - (2.5 \times 3000) = 5000 - 7500 = -\$2,500$$

### General P&L Formulas

**Long Position:**
$$P_{long} = t_0 \times (i - i_0) = t_0 \times \Delta i$$

**Short Position:**
$$P_{short} = t_0 \times (i_0 - i) = -t_0 \times \Delta i$$

**Key Insight:** $P_{long} + P_{short} = 0$ (zero-sum game)

## Liquidation

A position gets liquidated when the remaining collateral value falls below the minimum threshold:

$$\text{Collateral} - \text{Position Loss} - \text{Fees} < \text{Min}$$

Where:
- $\text{Collateral}$ = Current USD value of collateral
- $\text{Position Loss}$ =
  - **Long:** Loss if $i < i_0$ (current price < entry price)
  - **Short:** Loss if $i > i_0$ (current price > entry price)
- $\text{Fees}$ = Accumulated fees paid to GMX
- $\text{Min}$ = Minimum USD value of any position (set by GMX)

## Open Interest

**Definitions:**
- **Long Open Interest** = Sum of all open long position sizes in a market
- **Short Open Interest** = Sum of all open short position sizes in a market

### Mathematical Formulation

For $N$ open positions where $1 \leq i \leq N$:

$$S_i = L_i \times C_i$$
$$T_i = \frac{S_i}{I_i}$$

Where:
- $S_i$ = Position size in USD for position $i$
- $L_i$ = Leverage for position $i$
- $C_i$ = USD value of collateral at entry for position $i$
- $T_i$ = Position size in tokens for position $i$
- $I_i$ = Index price at entry for position $i$

### Total Open Interest

**In USD:**
$$S = \sum_{i=1}^{N} S_i$$

**In Tokens:**
$$T = \sum_{i=1}^{N} T_i$$

## Funding Fees

The side with larger open interest pays fees to the smaller side to maintain balance.

### Four Types of Open Interest

GMX v2 tracks four distinct categories of open interest based on position direction and collateral type:

1. **Long OI with Long Token Collateral** - $OI_{L,L}$
2. **Long OI with Short Token Collateral** - $OI_{L,S}$
3. **Short OI with Long Token Collateral** - $OI_{S,L}$
4. **Short OI with Short Token Collateral** - $OI_{S,S}$

### Example: ETH/WETH/USDC Market

For an ETH market with WETH as long token and USDC as short token:

- **Long ETH with WETH collateral** → $OI_{L,L}$
- **Long ETH with USDC collateral** → $OI_{L,S}$
- **Short ETH with WETH collateral** → $OI_{S,L}$
- **Short ETH with USDC collateral** → $OI_{S,S}$

### Funding Fee Direction

$$\text{Total Long OI} = OI_{L,L} + OI_{L,S}$$
$$\text{Total Short OI} = OI_{S,L} + OI_{S,S}$$

**Fee Flow:**
- If $\text{Total Long OI} > \text{Total Short OI}$ → Longs pay Shorts
- If $\text{Total Short OI} > \text{Total Long OI}$ → Shorts pay Longs

## GMX v2 Contract Architecture

![GMX v2 Contract Architecture](gmxContractArch.jpg)

### Contract Interaction Flow

```mermaid
graph TB
    User[👤 User] --> ER[ExchangeRouter]
    User --> GR[GlvRouter]

    ER --> DH[DepositHandler]
    ER --> WH[WithdrawalHandler]
    ER --> OH[OrderHandler]
    ER --> SH[ShiftHandler]
    ER --> LH[LiquidationHandler]

    GR --> GH[GlvHandler]

    DH --> DU[DepositUtils]
    WH --> WU[WithdrawalUtils]
    OH --> OU[OrderUtils]
    SH --> SU[ShiftUtils]
    LH --> LU[LiquidationUtils]

    DU --> DS[DataStore]
    WU --> DS
    OU --> DS
    SU --> DS
    LU --> DS

    DS --> R[Reader]
    R --> MU[MarketUtils]
    R --> PU[PositionUtils]
    R --> SPU[SwapPricingUtils]

    K[🤖 Keeper] --> ER
    K --> O[🔮 Oracle]
    O --> DS

    DS --> MT[MarketToken]
    DS --> GT[GlvToken]

    style User fill:#FFE4B5
    style K fill:#98FB98
    style O fill:#DDA0DD
    style DS fill:#F0E68C
    style MT fill:#87CEEB
    style GT fill:#F4A460
```

### Core Components

#### 1. User Entry Points
- **ExchangeRouter** - Main entry for trading operations (swap, deposit, create orders)
- **GlvRouter** - Entry point for GLV (GMX Liquidity Vault) operations

#### 2. Handler Layer
The handler layer processes different types of operations:
- **DepositHandler** - Processes liquidity deposits
- **WithdrawalHandler** - Handles liquidity withdrawals
- **ShiftHandler** - Manages token shifts between pools
- **OrderHandler** - Executes trading orders
- **LiquidationHandler** - Handles position liquidations
- **GlvHandler** - Manages GLV-specific operations

#### 3. Utility Libraries
- **LiquidationUtils** - Liquidation calculations
- **DepositUtils** - Deposit processing logic
- **ExecuteDepositUtils** - Deposit execution
- **WithdrawalUtils** - Withdrawal processing
- **ExecuteWithdrawalUtils** - Withdrawal execution
- **ShiftUtils** - Token shift operations
- **OrderUtils** - Order processing logic
- **ExecuteOrderUtils** - Order execution
- **GlvDepositUtils** - GLV deposit handling
- **GlvWithdrawalUtils** - GLV withdrawal handling

#### 4. Reader Contracts
- **Reader** - Main data reading interface
- **MarketUtils** - Market data calculations
- **PositionUtils** - Position data processing
- **SwapPricingUtils** - Swap price calculations
- **PositionPricingUtils** - Position pricing logic

#### 5. Storage Layer
- **DataStore** - Central storage for all protocol data
- **OrderVault, DepositVault, WithdrawalVault, GlvVault** - Temporary storage for pending operations

#### 6. Token System
- **GlvToken** - GLV tokens representing vault shares
- **MarketToken** - LP tokens for individual markets (e.g., ETH/USD, BTC/USD)

#### 7. External Components
- **Keeper** - Off-chain service that executes orders and updates prices
- **Oracle** - Provides price feeds for assets
- **GasUtils** - Gas fee calculations and refunds

### Data Flow

1. **User Operations** → Routers collect user transactions
2. **Handler Processing** → Appropriate handlers process operations using utility libraries
3. **Oracle Integration** → Keepers fetch prices and execute pending operations
4. **Storage Updates** → DataStore maintains protocol state
5. **Token Operations** → MarketTokens and GlvTokens are minted/burned as needed


## Understanding GMX Collateral Choices: WETH vs. USDC Payoff Analysis

This section explores how choosing between WETH and USDC as collateral fundamentally alters the risk/reward profile of leveraged positions on GMX.

### Core Concepts

**Payoff Diagram Structure:**
- **X-axis:** ETH price ($x$)
- **Y-axis:** Profit & Loss (PnL) in USD
- **Slope:** Indicates price sensitivity (delta)

### Simulation Parameters

$$\begin{align}
I_0 &= 100 \text{ USD (ETH entry price)} \\
P_0 &= 50 \text{ USD (WETH acquisition price)} \\
e_0 &= 1 \text{ ETH (collateral amount)} \\
c_0 &= 30 \text{ USDC (collateral amount)} \\
E &= 1 \text{ ETH (position size)}
\end{align}$$

### Individual Payoff Components

#### 1. Long Position Payoff
$$P_{long}(x) = E \cdot (x - I_0) = 1 \cdot (x - 100)$$

```
PnL
 |
 |    /
 |   /  (slope = +1)
 |  /
 |_/_________ ETH Price
 |           100
```

#### 2. Short Position Payoff
$$P_{short}(x) = E \cdot (I_0 - x) = 1 \cdot (100 - x)$$

```
PnL
 |
 |\
 | \  (slope = -1)
 |  \
 |___\_______ ETH Price
 |    \      100
 |     \
```

#### 3. USDC Collateral Payoff
$$P_{cash}(x) = c_0 = 30$$

```
PnL
 |
30|_____________ (flat line, slope = 0)
 |
 |_____________ ETH Price
```

#### 4. WETH Collateral Payoff
$$P_{eth}(x) = e_0 \cdot (x - P_0) = 1 \cdot (x - 50)$$

```
PnL
 |
 |      /
 |     /  (slope = +1)
 |    /
 |___/_______ ETH Price
 |   50
```

### Combined GMX Strategies

#### Strategy 1: Long ETH with USDC Collateral
$$P_{long+USDC}(x) = P_{long}(x) + P_{cash}(x) = (x - 100) + 30$$

**Breakeven:** $x - 100 + 30 = 0 \Rightarrow x = 70$

```
PnL
 |
 |    /
 |   /  (slope = +1, shifted up 30)
 |  /
30|_/_________ ETH Price
 |           70   100
```

#### Strategy 2: Long ETH with WETH Collateral
$$P_{long+ETH}(x) = P_{long}(x) + P_{eth}(x) = (x - 100) + (x - 50) = 2x - 150$$

**Breakeven:** $2x - 150 = 0 \Rightarrow x = 75$

```
PnL
 |
 |     /
 |    /  (slope = +2, amplified exposure)
 |   /
 |  /
 |_/_________ ETH Price
 |           75  100
```

#### Strategy 3: Short ETH with USDC Collateral
$$P_{short+USDC}(x) = P_{short}(x) + P_{cash}(x) = (100 - x) + 30 = 130 - x$$

**Breakeven:** $130 - x = 0 \Rightarrow x = 130$

```
PnL
 |
 |\
 | \  (slope = -1, shifted up 30)
30| \
 |  \
 |___\_______ ETH Price
 |    \      100  130
 |     \
```

#### Strategy 4: Short ETH with WETH Collateral (Delta Neutral)
$$P_{short+ETH}(x) = P_{short}(x) + P_{eth}(x) = (100 - x) + (x - 50) = 50$$

**Result:** Constant PnL = 50 (perfectly hedged)

```
PnL
 |
50|_____________ (flat line, slope = 0)
 |              Delta Neutral!
 |_____________ ETH Price
```

### Slope Comparison Summary

| Strategy     | Equation   | Slope | Delta | Breakeven |
| ------------ | ---------- | ----- | ----- | --------- |
| Long + USDC  | $x - 70$   | +1    | +1    | 70        |
| Long + WETH  | $2x - 150$ | +2    | +2    | 75        |
| Short + USDC | $130 - x$  | -1    | -1    | 130       |
| Short + WETH | $50$       | 0     | 0     | N/A       |


### Key Insights

#### Collateral Choice Impact
- **USDC Collateral:** Pure directional exposure with vertical shift
- **WETH Collateral (Long):** Amplified exposure (2x slope)
- **WETH Collateral (Short):** Delta-neutral hedging opportunity

### All Strategies Combined Diagram

```
PnL
 |
 |     /  Long+WETH (slope=+2)
 |    /
 |   /
50|__/_________ Short+WETH (slope=0, delta neutral)
 | /    /
 |/    /  Long+USDC (slope=+1)
 |____/_______ ETH Price
 |\   50 70 75 100 130
 | \
 |  \  Short+USDC (slope=-1)
 |   \
```

### Strategy 1: Long ETH with USDC Collateral

```mermaid
graph LR
    subgraph "Payoff: P = x - 70"
        A["ETH Price: 50"] --> B["PnL: -20"]
        C["ETH Price: 70"] --> D["PnL: 0 (Breakeven)"]
        E["ETH Price: 100"] --> F["PnL: 30"]
        G["ETH Price: 150"] --> H["PnL: 80"]
    end

    subgraph "Characteristics"
        I["Slope: +1"]
        J["Delta: +1"]
        K["Risk: Medium"]
        L["Use: Pure Bullish"]
    end

    style B fill:#FF6B6B
    style D fill:#FFE66D
    style F fill:#4ECDC4
    style H fill:#45B7D1
```

### Strategy 2: Long ETH with WETH Collateral

```mermaid
graph LR
    subgraph "Payoff: P = 2x - 150"
        A["ETH Price: 50"] --> B["PnL: -50"]
        C["ETH Price: 75"] --> D["PnL: 0 (Breakeven)"]
        E["ETH Price: 100"] --> F["PnL: 50"]
        G["ETH Price: 125"] --> H["PnL: 100"]
    end

    subgraph "Characteristics"
        I["Slope: +2"]
        J["Delta: +2"]
        K["Risk: High"]
        L["Use: Amplified Bullish"]
    end

    style B fill:#FF4757
    style D fill:#FFE66D
    style F fill:#2ED573
    style H fill:#1E90FF
```

### Strategy 3: Short ETH with USDC Collateral

```mermaid
graph LR
    subgraph "Payoff: P = 130 - x"
        A["ETH Price: 80"] --> B["PnL: 50"]
        C["ETH Price: 100"] --> D["PnL: 30"]
        E["ETH Price: 130"] --> F["PnL: 0 (Breakeven)"]
        G["ETH Price: 180"] --> H["PnL: -50"]
    end

    subgraph "Characteristics"
        I["Slope: -1"]
        J["Delta: -1"]
        K["Risk: Medium"]
        L["Use: Pure Bearish"]
    end

    style B fill:#2ED573
    style D fill:#4ECDC4
    style F fill:#FFE66D
    style H fill:#FF6B6B
```

### Strategy 4: Short ETH with WETH Collateral

```mermaid
graph LR
    subgraph "Payoff: P = 50 (Constant)"
        A["ETH Price: 50"] --> B["PnL: 50"]
        C["ETH Price: 75"] --> D["PnL: 50"]
        E["ETH Price: 100"] --> F["PnL: 50"]
        G["ETH Price: 150"] --> H["PnL: 50"]
    end

    subgraph "Characteristics"
        I["Slope: 0"]
        J["Delta: 0"]
        K["Risk: Low"]
        L["Use: Delta Neutral Hedge"]
    end

    style B fill:#A8E6CF
    style D fill:#A8E6CF
    style F fill:#A8E6CF
    style H fill:#A8E6CF
```

### Risk-Return Profiles

$$\begin{array}{|c|c|c|c|}
\hline
\text{Strategy} & \text{Risk Level} & \text{Delta} & \text{Use Case} \\
\hline
\text{Long + USDC} & \text{Medium} & +1 & \text{Bullish bet} \\
\text{Long + WETH} & \text{High} & +2 & \text{Amplified bullish} \\
\text{Short + USDC} & \text{Medium} & -1 & \text{Bearish bet} \\
\text{Short + WETH} & \text{Low} & 0 & \text{Hedging} \\
\hline
\end{array}$$

### Important Notes
⚠️ **This analysis assumes zero fees.** Real GMX trading involves:
- Opening/closing fees
- Funding rates
- Borrowing costs
- Gas fees

These costs shift all payoff diagrams downward and must be factored into real trading decisions.