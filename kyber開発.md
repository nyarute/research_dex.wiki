## Smart Contracts

### 概要

Solidityのバージョンは　0.4.18

truffle@4.0.1

- https://github.com/KyberNetwork/smart-contracts
- https://developer.kyber.network/docs/ReservesGuide

### 実験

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

#### feeHandler

feeの各種処理(sendメイン)を行うスクリプト

```
node feeHandler.js --privateKeyFile "key" --configPath '../deployment_kovan.json'
```

#### deployToken

adminの値を変更しておく必要がある

```
node deployToken.js --gasPriceGwei=50000 --rpcUrl=http://127.0.0.1:8545
```

```
node deployToken.js --gas-price-gwei 30 --rpc-url https://ropsten.infura.io --print-private-key true

0x4539bc50214ef6d2c1489bd6eb00dd38305e32116555cad6e9026c0324352f15
from 0xAabE6C94Af8d4119Ba0e13D4B2B2f0eE7a311E08
nonce 0
solc.version
0.4.18+commit.9cf6e910.Emscripten.clang
chainId 3
starting compilation
undefined
finished compilation
waiting for balance to account 0xAabE6C94Af8d4119Ba0e13D4B2B2f0eE7a311E08
received 600000000000000000 wei
deploying test token
token KNC address 0xc10F0487301129297B8908a6e8B8249d9e30CA36
token EOS address 0xCf15239fDb9ff4935e39dF4e73729f9eEc868F17
token OMG address 0x716DFF03eD22ebcdE3820d83b04AF6066ceE07C2
token SALT address 0xbB188F1750BdC57Db86dfe522ad2697123fA000B
token SNT address 0xA2d6416Ab3cFACAF5014D7C3B77b696bd1A2F288
```

#### deployTokenv2

admin用の設定は変更しておくこと

```
node deployerv2.js --gas-price-gwei 30  --config-path="./v2_ropsten.json"  --rpc-url https://ropsten.infura.io --print-private-key true
```

#### deploy test scripts

```
truffle test scripts/deployment.js
```

#### deploy

```js
node deployer.js --gas-price-gwei 30  --config-path="./deployment_script_input_kovan.json"  --rpc-url https://ropsten.infura.io --print-private-key true
privateKey 0xbbde51d444185dd7a2cb6648d3ace322729e9d7edfa2ceefcabd240090d2964e
from 0x0b0bb7dE2263a2aEf3439f103FF5C6f7Bc376Ef7
nonce 0
chainId 3
starting compilation
finished compilation
waiting for balance to account 0x0b0bb7dE2263a2aEf3439f103FF5C6f7Bc376Ef7
```
#### FAQ

```
deployer v2 was for upgrading exisiting deployment of our v1 contracts. so it deploys a the subset of contracts that changed from v1 to v2.

deployer.js deploys the whole group of contracts.
```

### Test

実行方法

例: 

```
truffle test

truffle test test/expectedRate.js
```

## Dappsとの連携方法

## link 

- [Kyberのスマコン運用方法](./Kyberのスマコン運用方法)
- [Kyberのスマコンのデプロイ内容](./Kyberのスマコンのデプロイ内容)
