# Market swap

## Create order

```shell
ExchangeRouter.multicall
├ ExchangeRouter.sendWnt
├ ExchangeRouter.sendTokens
└ ExchangeRouter.createOrder
   └ OrderHandler.createOrder
      └ OrderUtils.createOrder
         ├ OrderVault.recordTransferIn
         ├ OrderVault.recordTransferIn
         └ OrderStoreUtils.set
```

## Execute order

```shell
OrderHandler.executeOrder
├ OracleModule.withOraclePrices
│  └ Oracle.setPrices
├ OrderStoreUtils.get
├ _executeOrder
│  └ ExecuteOrderUtils.executeOrder
│     ├ OrderStoreUtils.remove
│     ├ MarketUtils.getMarketPrices
│     ├ MarketUtils.distributePositionImpactPool
│     ├ PositionUtils.updateFundingAndBorrowingState
│     ├ processOrder
│     │  └ SwapOrderUtils.processOrder
│     │     └ SwapUtils.swap
│     │        ├ OrderVault.transferOut
│     │        └ for loop for each market in swap path
│     │           └ _swap
│     │              ├ Oracle.getPrimaryPrice
│     │              ├ Oracle.getPrimaryPrice
│     │              ├ SwapPricingUtils.getPriceImpactUsd
│     │              ├ SwapPricingUtils.getSwapFees
│     │              ├ MarketToken.transferOut
│     │              ├ MarketUtils.applyDeltaToPoolAmount
│     │              │  └ applyDeltaToVirtualInventoryForSwaps
│     │              └ MarketUtils.applyDeltaToPoolAmount
│     │                 └ applyDeltaToVirtualInventoryForSwaps
│     └ GasUtils.payExecutionFee
└ OracleModule.withOraclePrices
   └ Oracle.clearAllPrices
```

### Analyzing the input param for .createOrder 

```shell
{"addresses":
   {"receiver":"0xd24cba75f7af6081bff9e6122f4054f32140f49e", `sender`
   "cancellationReceiver":"0x0000000000000000000000000000000000000000",
   "callbackContract":"0x0000000000000000000000000000000000000000",
   "uiFeeReceiver":"0xff00000000000000000000000000000000000001",
   "market":"0x0000000000000000000000000000000000000000",
   "initialCollateralToken":"0xda10009cbd5d07dd0cecc66161fc93d7c9000da1", `DAI`
   "swapPath":["0xe2fedb9e6139a182b98e7c2688ccfa3e9a53c665","0x70d95587d40a2caf56bd97485ab3eec10bee6336"]},
   "numbers":{
      "sizeDeltaUsd":"0",
      "initialCollateralDeltaAmount":"0",
      "triggerPrice":"0",
      "acceptablePrice":"0",
      "executionFee":"85516613000000", // matches the amount sent via .sendWnt, any unused fee will be refunded when the order executes
      "callbackGasLimit":"0",
      "minOutputAmount":"3153297811894354", // minimum amount of the `WETH` the user accepts, protecting against excessive slippage
      "validFromTime":"0"
   },
   "orderType":0, `MarketSwap`
   "decreasePositionSwapType":0,
   "isLong":false,
   "shouldUnwrapNativeToken":true, `WETH -> ETH` (unwrapped before sending to the receiver)
   "autoCancel":false,
   "referralCode":"0x0000000000000000000000000000000000000000000000000000000000000000"
}
```

output: unique Order Key (an Order ID) `bytes32` value

![a `bytes32` value => unique Order Key (an Order ID)](swapFeeOutput.png)


### swapPath (check the token holdings)

- https://arbiscan.io/address/0xe2fedb9e6139a182b98e7c2688ccfa3e9a53c665 `DAI/USDC market contract`
- https://arbiscan.io/address/0x70d95587d40a2caf56bd97485ab3eec10bee6336 `WETH/USDC market contract`

### orderType Enum in Order.sol

```shell
    enum OrderType {
        MarketSwap, // 0
        LimitSwap, // 1 
        MarketIncrease, // 2
        LimitIncrease,
        MarketDecrease,
        LimitDecrease,
        StopLossDecrease, 
        Liquidation,
        StopIncrease
    }
```

### Internal Calles Triggered by createOrder

![alt text](internalCalls.jpg)

- ExchangeRouter passes the order creation req to the OrderHandler
![ExchangeRouter passes the order creation req to the OrderHandler](ERToOH.png)

- OrderHandler passes to OrderUtils Library
![OrderHandler passes to OrderUtils Library](OHToOU.png)

- OrderHandler -> OrderStoreUtils.set (for storing the newly created order details, the data is stored against the uniqueOrderKey generated earlier, make it available for execution by the GMX keepers)
![OrderHandler -> OrderStoreUtils.set](OHToOSU.png)

