- Short
  - [tx - Open short 0.01 ETH part 1](https://arbiscan.io/tx/0x15f4bb54997d8efbf0816313e64120fe5bf89ab31fe78f4a647f47b61b629eea)

```shell
{
  "addresses": {
    "receiver": "0xd24cba75f7af6081bff9e6122f4054f32140f49e",
    "cancellationReceiver": "0x0000000000000000000000000000000000000000",
    "callbackContract": "0x0000000000000000000000000000000000000000",
    "uiFeeReceiver": "0xff00000000000000000000000000000000000001",
    "market": "0x70d95587d40a2caf56bd97485ab3eec10bee6336", // (GM: ETH/USD [WETH-USDC])
    "initialCollateralToken": "0x82af49447d8a07e3bd95bd0d56f35241523fbab1", // WETH token address
    "swapPath": [ 
      "0x0ccb4faa6f1f1b30911619f1184082ab4e25813c" // USDC/WETH pair, means that the receiver wants to receive USDC at the end
    ]
  },
  "numbers": {
    "sizeDeltaUsd": "34192530496159612075846441500000", // divide 1e30 => 34.19253049615961 (USD)
    "initialCollateralDeltaAmount": "0",
    "triggerPrice": "0",
    "acceptablePrice": "3419299764127575", // the price of ETH in 1e12 => 3419.299764127575 (USD)
    "executionFee": "11746051451534400",
    "callbackGasLimit": "0",
    "minOutputAmount": "0",
    "validFromTime": "0"
  },
  "orderType": 2, // MarketIncrease
  "decreasePositionSwapType": 0,
  "isLong": false, // `short` position 
  "shouldUnwrapNativeToken": true,
  "autoCancel": false,
  "referralCode": "0x0000000000000000000000000000000000000000000000000000000000000000"
}
```

From the numbers: 
- What is the leverage size?? 
-  positionSize = leverage * the usd value of the collateral  
-  positionSize => "sizeDeltaUsd": "34192530496159612075846441500000", // divide 1e30 => 34.19253049615961 (USD)
-  the usd value of the collateral => 3419.299764127575 (USD) * 0.01 ETH = 34.1929....
-  leverage = the usd value of the collateral / positionSize => 34.19 / 34.19 = `1x`
- answer is 1x. (approx becuz fee are inccured, and the price is acceptable price which is close to the ETH price that time)

  - [tx - Open short 0.01 ETH part 2](https://arbiscan.io/tx/0x7039c81c3f14f54fbfb45c337fb13e4513b8e795a2d9237b66b2b191e717121e)
- for this tx, is swapping back the WETH to USDC and send back to the receiver

  - [tx - Close short 0.01 ETH part 1](https://arbiscan.io/tx/0x3825aab5d7bbfac2b68f75c77c1ff55e684496844a8dd605dc43a1348efceb22)
  - [tx - Close short 0.01 ETH part 2](https://arbiscan.io/tx/0x8ade23d7ad7ee6fb589a0d04724ee8c64f20e92e32688739e0c049b510c690f0)
  
