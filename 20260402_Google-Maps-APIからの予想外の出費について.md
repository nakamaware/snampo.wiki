|項目|内容|
|---|---|
|日付|2026/04/02|
|対応者|@kawayama, @KineYue|
|ステータス|対応中|

## 概要

- 2026年3月の Google Maps API の支払い料金を ¥0 と見積もっていたが、実際には ¥8,625 になっていた

## 影響

- 開発メンバーのポケットマネーが少し消失 😢💸

## 原因

- 3/17 に Places API Nearby Search Enterprise が無料枠を超えていた
  - 元々無料枠がギリギリだったところに、[feat: 距離に応じたミッション地点数の動的生成](https://github.com/nakamaware/snampo/pull/202) にて中間地点が多く増えたことによって、Nearby Search の呼び出し回数が大幅に増えた
  - その後に [feat: ランドマーク種類の拡張 (#136)](https://github.com/nakamaware/snampo/pull/206) の検証のために何度も呼び出したり、テストプレイ会での何度もプレイしたりしたことによって、Nearby Search も多く呼び出されてしまった
- 費用が発生したにもかかわらず、アラートに気づかず利用し続けてしまった
  - 多くのメールの中に埋もれていた・・・😭🙏
  - 3/19に「50% of budget reached」と「150% of budget reached」のメールを受信するも気づかず
- なぜか「Places API Nearby Search Pro」ではなく「Places API Nearby Search Enterprise」が利用されていて、非常に高額だった
  - Enterpriseが利用された原因
    - エンドポイントは同じだが、要求するフィールドによってProかEnterpriseか切り替わる ([参考](https://developers.google.com/maps/documentation/places/web-service/nearby-search?hl=ja-JP#:~:text=%E6%AC%A1%E3%81%AE%E3%83%95%E3%82%A3%E3%83%BC%E3%83%AB%E3%83%89%E3%82%92%201%20%E3%81%A4%E4%BB%A5%E4%B8%8A%E6%8C%87%E5%AE%9A%E3%81%97%E3%81%BE%E3%81%99%E3%80%82))
    - 上記に仕様を認識せずに、将来的に必要であろうフィールドをあまり考えずに要求していたことで Enterprise版が使用されていた・・
  - API利用料金の計算
    - Pro: 5,000リクエストまで無料、それ以降は1,000リクエストごとに$32
    - Enterprise: 1,000リクエストまで無料、それ以降は1,000リクエストごとに$35
    - (参考: [Google Maps Platform コアサービスの料金リスト  |  Google for Developers](https://developers.google.com/maps/billing-and-pricing/pricing?hl=ja#places-pricing))
    - Enterprise だと (2,500リクエスト - 1,000無料枠) / 1000リクエストごと * $35 = $52.5 = ¥8,377 で計算が合う
    - もしProプランが指定されていれば、まだ無料枠だったので費用が発生していなかった・・・
- 無料クレジットの有効期限が切れていた
  - 2025年12月に利用し始めたため、有効期限は2026年3月だった
  - 有効期限を3ヶ月ではなく6ヶ月だと誤認していて、多少計算を誤っても無料クレジットでなんとかなると思っていた

## 解決策

- Nearby Search で Pro が利用されるように、Enterpriseのフィールドを消す
- 誰かしらアラートに気付けるように、アラート通知がメンバー全員に届くようにする
- MTGでGCPの費用を定期確認する

## アクションアイテム

- [x] Nearby Search Enterprise のフィールドを消して、Pro版が利用されるようにする
  - [x] PR作成 → https://github.com/nakamaware/snampo/pull/224
  - [x] マージ
  - [x] それ以降Proが使われるか確認
- [ ] アラートの通知先にメンバー全員を追加する
  - [x] 追加
  - [ ] 通知されるか検証
  - [ ] Discordで通知する
- [x] MTGの議事録にGCPの費用確認のフェーズを設ける
- [ ] (念のため) 既存APIの利用料金を試算しなおす
- [ ] (可能であれば) アルゴリズム改善や代替手段の置き換えによって、Nearby Search の呼び出し回数を減らす or 使わないようにする

## 学んだ教訓

### うまくいったこと

- 3月の請求にすぐに気づいたことで、4月以降も使い続けることにはならなかった

### うまくいかなかったこと

- あまり考えずにAPIのリクエストを書いたり、中間地点を大幅に増やしてしまった
- アラート通知に気づかなかった

### 運が良かったところ

- リリースしておらず、さらなる被害は出なかった・・・