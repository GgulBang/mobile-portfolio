[← ポートフォリオに戻る](../README.md)

# モバイルアプリのコード例

[DriveMate の再送テスト](#drivemate)　·　[Duri のウォッチ連携](#duri)　·　[Yeoun の先読み処理](#yeoun)

3つのアプリから、実装とテストの一部を抜粋しました。空白を整え、コメントと一部のテスト手順を省いています。

## DriveMate

**同じ運転記録が2回届いたら**　Swift / XCTest

車載機器に保存完了の応答（ACK）が届かないと、同じ記録が再送されます。2回目も機器には保存済みだと伝える必要がありますが、アプリ側で同じ運転を採点し直す必要はありません。

`StorageReliabilityTests.swift` では、メモリ上にテスト用のデータベースを作り、同じメッセージを続けて2回渡しました。

```swift
let db = try AppDatabase(path: ":memory:")
let payload = try opening("T")
let first = try WireProtocol.accept(db, payload: payload, origin: "live")
let second = try WireProtocol.accept(db, payload: payload, origin: "live")
XCTAssertTrue(first.changed)
XCTAssertFalse(second.changed)
XCTAssertEqual(second.ack, first.ack)
```

最後の2行で、2回目は履歴の変更を示す `changed` が `false` になり、機器に返す ACK は初回と同じになることを確認しています。

[受信から採点までの流れと、運転記録96件を使った Android 版との比較](drivemate.md)

## Duri

**時計との接続が切れている間に共有をオフにしたら**　Swift / WatchConnectivity

接続が戻ったとき、古い予定をそのまま送ると、共有をやめたはずの誕生日が Apple Watch に表示されてしまいます。そこで、iPhone 側に残すのは最新のデータ1件だけにしました。共有をオフにすると、予定の代わりに「共有オフ」の設定を保存します。

`WatchPublisher.swift` の `flush` は、セッションの状態を確かめてから、保存してある最新のデータを読み直します。

```swift
@discardableResult
private func flush(_ session: WCSession) -> Bool {
  guard session.activationState == .activated,
        session.isPaired, session.isWatchAppInstalled,
        let data = suite?.data(forKey: key)
  else { return false }
  if session.applicationContext["wrist"] as? Data == data { return true }
  do {
    try session.updateApplicationContext(["wrist": data])
    return true
  } catch { return false }
}
```

すでに同じ内容が設定されていれば、更新を省いて `true` を返します。この戻り値だけでは、時計がデータを受け取ったかどうかまでは分かりません。

*Apple Watch との連携は試作段階です。Swift の構文とプロジェクトの設定を確認しました。Xcode でのビルドと実機での通信確認はこれからです。*

[時計に送る情報の選び方と Wear OS での確認内容](duri.md)

## Yeoun

**フィルムの一覧を1枚分だけスクロールしたら**　Java / Android

横一列のフィルム一覧では、画面に見えている見本に加えて左右に2枚ずつ先読みします。スクロールのたびに同じ画像を要求せずに済むよう、読み込み範囲に入ったカードと外れたカードにだけ通知します。

`MainActivity.java` の `setFilmWindow` では、前の範囲を `[firstWarm, endWarm)`、新しい範囲を `[first, end)` として扱います。

```java
private void setFilmWindow(int first, int end) {
    if (firstWarm == first && endWarm == end) return;
    for (int i = firstWarm; i < endWarm; i++) {
        if (i < first || i >= end) filmTiles.get(visibleFilms[i]).nearViewport(false);
    }
    for (int i = first; i < end; i++) {
        if (i < firstWarm || i >= endWarm) filmTiles.get(visibleFilms[i]).nearViewport(true);
    }
    firstWarm = first;
    endWarm = end;
}
```

例えば、読み込み範囲が1〜7枚目から2〜8枚目に変わると、1枚目を読み込み待ちのリストから外します。8枚目の画像はキャッシュを調べ、見つからなければ作成を依頼します。2〜7枚目には通知しません。

キャッシュの上限も見直したところ、メモリ使用量は減りましたが、低メモリ端末を想定したテストでは描画の遅れが増えました。

[メモリ使用量とスクロール中の描画の遅れを比較した結果](yeoun.md)
