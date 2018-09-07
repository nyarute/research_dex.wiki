## 概要

Dexを開発するにあたって必要となる開発プランを検討するe

## 作業の流れ

- Dex関連の技術調査
- Dex開発にあたって必要となるライブラリやプロジェクトの各種調査と実験　
- Ethereumでのテスト環境を利用した開発
- 本番環境での開発とリリース　 

## 開発プロジェクト案

- Dex開発(atomic-swap方式)
  - Kyberのようなatomic-swapを利用したDexの開発
  - 本格的なDexと比較すると敷居は低いが、Smart Contractの内容の理解や、Dapp, Widgetの開発を行う必要がある
  - Kyberを利用する場合、KyberのSmart Contractと運用スクリプトを利用して独自で運営するか、それともKyberに任せるか二択となる
  - Kyberと交渉してトークンを追加してもらうとよさそう

- Wallet　App 開発
  - 例えばImTokenのようなKyberや0xを組み込んだWalletを開発すると便利そう
  - Instant Exchange(IEX)機能を導入したWallet
  - 実際にアプリがあるとないとでは、ユーザーの食いつき度合いが違いそう
  - https://token.im/
  - https://support.token.im/hc/en-us/articles/360002092513-How-to-use-Instant-Exchange-IEX-

- Web Wallet開発
  - MewやMyCryptoを改造したものを作成してはどうか

- Dex開発
  - BitShareなどの本格的なDexの開発
  - 最終的にはここまで持っていきたいが、技術調査や人手がかなり必要そうなので軽めのプロジェクトをこなしてから実装してはどうか

