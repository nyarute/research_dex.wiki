## 概要

Kyber's decentralized liquidity network enables a new class of use cases by powering seamless transactions between individuals, ecosystems and dapps.

Our liquidity network allows both open contribution of liquidity from token holders and easy integration from other DApps and projects to leverage the contributed liquidity pool.

### Smart Contracts

KyberのSmart Contractsには


- KyberNetwork
  - KyberReserveのマネージャー

- KyberReserve
  - 各種トークンのliquidity poolの管理と、変換レートを管理するためのもの

- KyberNetworkProxy
  - dappsなどからKyberのsmart contractsを呼び出すための中継役
  - trade, getExpectedRateあたりの関数を呼び出す

- VolumeImbalanceRecorder
  - 謎

- ExpectedRate
  - 予想される変換レート
  - dappで予想価格を表示する時などに利用される

- ConversionRates
  - 変換レート

- SanityRates
  - Sanityとは正気の意味
  - 変換レートのボラリティの調整？

- WhiteList
  - ユーザーが利用できる資金量？などを取得するために利用される?
  - 名前がなんでwhitelist?

- FeeBurner
  - トランザクションの手数料をリザーブマネージャーやウォレットなどに分配するときに利用する


- https://developer.kyber.network/docs/ArchitectureOverview
  - ここのアーキテクチャを理解しておけばKyberの大体の処理内容は把握できるかと

- https://developer.kyber.network/docs/APIs

### faq 

### link

- [Kyberの利用方法](./Kyberの利用方法)