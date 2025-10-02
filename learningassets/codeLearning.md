# GMX Code Learning Notes

## getSwapFees Function Analysis

**Source:** `gmx-synthetics/contracts/pricing/SwapPricingUtils.sol:281`

**Full Path:** `/home/szehaohar/defi-gmx-v2/gmx-synthetics/contracts/pricing/SwapPricingUtils.sol`

### Overview
The `getSwapFees` function is responsible for calculating the protocol and UI fees for swap operations in the GMX protocol.

### Key Takeaways

#### 1. Modular Fee Structure
GMX employs different fee percentages (`feeFactor`) based on the specific action type:
- Swap
- Deposit
- Withdrawal
- Shift
- Atomic

#### 2. Dynamic Configuration
- Fee factors are **not hardcoded** in the contract
- Stored in a separate `DataStore` contract
- Allows updates via governance or administrative actions
- Provides flexibility for fee adjustments without contract upgrades

#### 3. Fee Separation Architecture
The system maintains clear separation between:
- **Protocol Fee** (`feeAmount`): Core protocol revenue
- **UI Fee** (`uiFeeAmount`): Optional fee for interface providers

#### 4. Code Organization & Reusability
- Uses utility libraries (`Precision`, `MarketUtils`, `Keys`)
- Promotes code reuse and clarity
- Consistent patterns for percentage calculations and data retrieval

#### 5. Fee Calculation vs UI Display
- **Contract Level**: `getSwapFees` calculates protocol and UI fee components deducted from principal
- **UI Level**: Displays combined fees including:
  - Protocol fees (`feeAmount` + `uiFeeAmount`)
  - Network gas fees
  - Potential price impact

### Technical Implementation Notes
- Fee calculations are performed using precision math to avoid rounding errors
- Market-specific parameters are retrieved through `MarketUtils`
- Configuration keys are standardized through the `Keys` library

---

## getBorrowingFees Function Analysis

### Mathematical Concept

![Borrowing Fee Concept](../notes/position/borrowing_fee.png)

![Borrowing Fee Explanation](borrowingFeeExplanation.png)

### Overview
The `getBorrowingFees` function calculates accumulated borrowing fees for a position based on the difference between current and position-specific cumulative borrowing factors.

### Conceptually 

Borrowing Fee = Position Size (USD) * (Current Cumulative Borrowing Factor - Position's Last Recorded Borrowing Factor)


### Code Implementation

```solidity
// @dev get the borrowing fees for a position, assumes that cumulativeBorrowingFactor
// has already been updated to the latest value
// @param dataStore DataStore
// @param position Position.Props
// @return the borrowing fees for a position
function getBorrowingFees(DataStore dataStore, Position.Props memory position) internal view returns (uint256) {
    uint256 cumulativeBorrowingFactor = getCumulativeBorrowingFactor(dataStore, position.market(), position.isLong());
    if (position.borrowingFactor() > cumulativeBorrowingFactor) {
        revert Errors.UnexpectedBorrowingFactor(position.borrowingFactor(), cumulativeBorrowingFactor);
    }
    uint256 diffFactor = cumulativeBorrowingFactor - position.borrowingFactor();
    return Precision.applyFactor(position.sizeInUsd(), diffFactor);
}
```

### Key Concepts

#### 1. Cumulative Borrowing Factor
- **Purpose**: Tracks the total borrowing cost accumulated over time
- **Formula**: `∑ R_i` where `R_i` is the borrowing factor per second for time interval i
- **Updates**: Continuously updated as borrowing rates change

#### 2. Position Borrowing Factor
- **Snapshot**: Records the cumulative borrowing factor at position creation time
- **Usage**: Used as baseline to calculate fees accrued since position opening

#### 3. Fee Calculation Logic
```
diffFactor = currentCumulativeFactor - positionBorrowingFactor
borrowingFee = positionSize × diffFactor
```

#### 4. Mathematical Relationship
- **Time-based accumulation**: Fees accrue continuously based on position duration
- **Size-proportional**: Larger positions pay proportionally more fees
- **Rate-variable**: Borrowing rates can change over time, affecting cumulative factors

### Technical Implementation Notes
- **Precision handling**: Uses `Precision.applyFactor()` for accurate calculations
- **Error checking**: Validates that position factor doesn't exceed current cumulative factor
- **Market-specific**: Different markets can have different borrowing rates
- **Direction-aware**: Long/short positions may have different borrowing costs

