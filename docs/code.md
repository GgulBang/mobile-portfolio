[← ポートフォリオに戻る](../README.md)

# モバイルアプリのコード例

[DriveMate の履歴更新と再送テスト](#drivemate)　·　[Duri のウィジェットと Apple Watch 連携](#duri)　·　[Yeoun の画像の先読み](#yeoun)

3つのアプリから、実装とテストを抜粋しました。読みやすいように字下げをそろえ、コメントとテスト手順の一部を省いています。

## DriveMate

### 運転記録を削除したら、採点結果も消す

iOS 版では、通常の同期で変更のあった運転だけを SQLite から読み直します。ここで気をつけたのが、記録を削除したときの処理です。削除した記録は検索結果に含まれないので、取得した分を上書きするだけでは古い点数が残ります。

`HistoryUpdate.swift` では、更新対象のキーを `keys` にまとめています。まず対応する採点結果を `reports` から取り除き、読み直した分だけを戻します。`keys` が `nil` のときは全件を入れ替えます。

```swift
public func applying(to current: [Trip], reports: inout [String: DriveReport]) -> [Trip] {
    guard let keys else {
        reports = scores
        return data
    }
    for key in keys { reports.removeValue(forKey: key) }
    reports.merge(scores) { _, updated in updated }
    var replacements = Dictionary(uniqueKeysWithValues: data.map { ($0.key, $0) })
    var trips = current.compactMap { trip -> Trip? in
        guard keys.contains(trip.key) else { return trip }
        return replacements.removeValue(forKey: trip.key)
    }
    trips.append(contentsOf: data.filter { replacements[$0.key] != nil })
    trips.sort { $0.startedAt > $1.startedAt }
    return trips
}
```

履歴の一覧では、更新対象のうち、読み直しても見つからなかった記録が `compactMap` で外れます。既存の記録を置き換えるたびに `replacements` から取り出しているので、最後に残るのは新しい運転記録だけです。

XCTest では、運転記録 A と B を用意し、A に車線逸脱の記録を追加してから A を削除しました。追加後と削除後の一覧をそれぞれ全件取得の結果と照合し、削除後は B の採点結果だけが残ることも確認しました。

### 同じ運転記録が2回届いたら

車載機器に保存完了の応答（ACK）が届かないと、同じ記録が再送されます。2回目も機器には保存済みと伝え、アプリ側では履歴の更新を省きます。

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

初回だけ `changed` が `true` になり、機器に返す ACK は2回とも同じになることを確認しています。

[受信から採点までの流れと、運転記録96件を使った Android 版との比較](drivemate.md)

## Duri

SwiftUI と WidgetKit を使った iPhone 用ウィジェットと、WatchConnectivity を使った Apple Watch 連携の試作です。

### 日付が変わる前に、翌日以降の表示も用意しておく

`DuriWidget.swift` では、設定したタイムゾーンに合わせて、今日から14日先までの表示を用意します。次の更新の目安は `getTimeline` で決めています。

```swift
func getTimeline(in context: Context, completion: @escaping (Timeline<DuriEntry>) -> Void) {
    let now = Date()
    guard let list = Projection.load()?.entries(from: now), !list.isEmpty else {
        completion(Timeline(entries: [.empty(now)], policy: .never))
        return
    }
    let renewal = list.dropFirst(7).first?.date ?? now.addingTimeInterval(86400)
    completion(Timeline(entries: list, policy: .after(renewal)))
}
```

`dropFirst(7).first` で8件目の日時を取り出し、次の更新の目安にしています。WidgetKit の更新が遅れても、用意しておいた残りの日の表示を使えるようにするためです。表示データが1〜7件の場合は、24時間後を目安にします。

### 時計との接続が切れている間に、共有をオフにしたら

例えば、時計とつながっていない間に誕生日の共有をオフにしたとします。次につながったときに古い予定を送らないよう、iPhone 側では送信用のデータを最新の1件だけに絞り、共有をオフにした時点でその設定に置き換えます。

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

`true` は、iPhone 側で最新の内容が設定されていることを表します。すでに同じ内容なら `updateApplicationContext` の呼び出しを省きます。

[時計に送る情報の選び方と Wear OS での確認内容](duri.md)

## Yeoun

### フィルムの一覧を1枚分だけスクロールしたら

横一列のフィルム一覧では、画面に見える分に加えて、左右に2枚ずつ先読みします。同じ画像を繰り返し要求せずに済むよう、読み込み範囲に入ったカードと外れたカードにだけ通知します。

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

[キャッシュの上限と、メモリ使用量・遅延フレーム率の測定結果](yeoun.md)
