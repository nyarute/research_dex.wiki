## Smart Contracts

### 概要

Solidityのバージョンは　0.4.18

- https://github.com/KyberNetwork/smart-contracts
- https://developer.kyber.network/docs/ReservesGuide

### 実験

```
truffle compile
truffle migrate
truffle console
```

#### Contract

build/contractsでコンパイルされた内容を見る

- TestToken

#### scripts

- debugScripts/checkRatesAndBalances.js
  - node checkRatesAndBalances.js k kovan.json
  - 引数指定理解できてなし

feeHandler

```
node feeHandler.js --privateKeyFile --configPath
```

## Dappsとの連携方法

###