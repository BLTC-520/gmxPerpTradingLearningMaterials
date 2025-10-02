```mermaid
sequenceDiagram
    participant User
    participant Long Contract
    participant WETH Token
    participant Exchange Router
    participant Order Vault
    participant Oracle
    participant Reader
    participant DataStore

    Note over User,DataStore: Create Long Position
    User->>Long Contract: createLongOrder(leverage, wethAmount)
    Long Contract->>WETH Token: transferFrom(user, contract, wethAmount)
    WETH Token-->>Long Contract: transfer complete

    Long Contract->>Exchange Router: sendWnt(ORDER_VAULT, executionFee)
    Exchange Router->>Order Vault: transfer ETH (0.1 ETH)

    Long Contract->>WETH Token: approve(ROUTER, wethAmount)
    Long Contract->>Exchange Router: sendTokens(WETH, ORDER_VAULT, wethAmount)
    Exchange Router->>Order Vault: transfer WETH

    Long Contract->>Oracle: getPrice(CHAINLINK_ETH_USD)
    Oracle-->>Long Contract: ethPrice (1e8)

    Long Contract->>Exchange Router: createOrder(MarketIncrease params)
    Exchange Router-->>Long Contract: orderKey
    Long Contract-->>User: orderKey

    Note over User,DataStore: Check Position Status
    User->>Long Contract: getPositionKey()
    Long Contract-->>User: positionKey

    User->>Long Contract: getPosition(key)
    Long Contract->>Reader: getPositionKey(dataStore, key)
    Reader->>DataStore: fetch position data
    DataStore-->>Reader: position data
    Reader-->>Long Contract: Position.Props
    Long Contract-->>User: Position details

    Note over User,DataStore: Check PnL
    User->>Long Contract: getPositionPnlUsd(key, ethPrice)
    Long Contract->>Long Contract: getPosition(key)
    Long Contract->>Reader: getPositionKey(dataStore, key)
    Reader->>DataStore: fetch position
    DataStore-->>Reader: position data
    Reader-->>Long Contract: Position.Props

    Long Contract->>Reader: getPositionPnlUsd(params)
    Reader->>DataStore: calculate PnL
    DataStore-->>Reader: PnL data
    Reader-->>Long Contract: positionPnlUsd
    Long Contract-->>User: PnL amount

    Note over User,DataStore: Close Position
    User->>Long Contract: createCloseOrder()
    Long Contract->>Long Contract: getPositionKey()
    Long Contract->>Reader: getPositionKey(dataStore, key)
    Reader->>DataStore: fetch position
    DataStore-->>Reader: position data
    Reader-->>Long Contract: Position.Props

    Long Contract->>Exchange Router: sendWnt(ORDER_VAULT, executionFee)
    Exchange Router->>Order Vault: transfer ETH (0.1 ETH)

    Long Contract->>Oracle: getPrice(CHAINLINK_ETH_USD)
    Oracle-->>Long Contract: ethPrice (1e8)

    Long Contract->>Exchange Router: createOrder(MarketDecrease params)
    Exchange Router-->>Long Contract: orderKey
    Long Contract-->>User: orderKey

    Note over Exchange Router,Long Contract: Execution Fee Refund
    Exchange Router->>Long Contract: receive() - refund excess fee
```