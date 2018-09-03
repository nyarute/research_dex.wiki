## Smart Contracts

### 概要

Solidityのバージョンは　0.4.18

truffle@4.0.1

- https://github.com/KyberNetwork/smart-contracts
- https://developer.kyber.network/docs/ReservesGuide

## 実験

```
truffle compile
truffle migrate
truffle console
```

### Contract

build/contractsでコンパイルされた内容を見る

- TestToken

### scripts

- debugScripts/checkRatesAndBalances.js
  - node checkRatesAndBalances.js k kovan.json
  - 引数指定理解できてなし

feeHandler

feeの各種処理(sendメイン)を行うスクリプト

```
node feeHandler.js --privateKeyFile "key" --configPath '../deployment_kovan.json'
```

deployToken

```
node deployToken.js --gasPriceGwei=50000 --rpcUrl=http://127.0.0.1:8545
```

### Test

実行方法

例: 

```
truffle test

truffle test test/expectedRate.js
```

## Dappsとの連携方法

###