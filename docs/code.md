[← ポートフォリオに戻る](../README.md)

# モバイルアプリのコード例

[DriveMate の履歴更新と再送テスト](#drivemate)　·　[Duri のウィジェットと Apple Watch 連携](#duri)　·　[Yeoun の画像の先読み](#yeoun)

3つのアプリの実装とテストから抜粋しました。インデントを整え、コメントとテスト手順の一部を省いています。

## DriveMate

### 運転履歴の部分更新と削除

iOS 版では、通常の同期で変更があった運転記録だけを SQLite から読み直します。削除した記録はクエリの結果に含まれないので、取得できた分だけを上書きすると、削除前の点数が残ってしまいます。

`HistoryUpdate.swift` では、更新対象のキーを `keys` にまとめ、該当する採点結果を先に `reports` から消しておきます。あとは読み直した分を戻すだけです。`keys` が `nil` のときは全件を入れ替えます。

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

一覧の更新には `compactMap` を使いました。更新対象の記録は `replacements` から取り出して置き換え、削除済みなら `nil` を返して一覧から外します。最後に `replacements` に残った分が、新しく追加する運転記録です。

XCTest では運転記録 A と B を用意し、A に車線逸脱の記録を追加してから、運転記録 A 自体を削除しました。追加後も削除後も一覧は全件取得の結果と一致し、削除後は B の採点結果だけが残ることを確認しました。

### 同じ運転記録を2回受け取るテスト

車載機器は、保存完了の応答（ACK）を受け取れないと同じ記録を再送します。アプリ側では、2回目も初回と同じ ACK を返し、履歴の更新は省きます。

`StorageReliabilityTests.swift` のテストでは、メモリ上にデータベースを作り、同じメッセージを続けて2回渡しています。

```swift
let db = try AppDatabase(path: ":memory:")
let payload = try opening("T")
let first = try WireProtocol.accept(db, payload: payload, origin: "live")
let second = try WireProtocol.accept(db, payload: payload, origin: "live")
XCTAssertTrue(first.changed)
XCTAssertFalse(second.changed)
XCTAssertEqual(second.ack, first.ack)
```

`changed` は初回だけ `true` になり、ACK は2回とも同じ値になることを確認しました。

[受信から採点までの流れと、運転記録96件を使った Android 版との比較](drivemate.md)

## Duri

iPhone 用のウィジェットを SwiftUI と WidgetKit で、Apple Watch との連携を WatchConnectivity で試作しました。

### ウィジェットのタイムラインを更新するタイミング

`DuriWidget.swift` の `getTimeline` では、設定したタイムゾーンに合わせて、今日から14日先までの表示をまとめて用意します。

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

次の更新は、`dropFirst(7).first` で取り出した8件目の日時を目安にしています。WidgetKit の更新が遅れても、その先の分がタイムラインに残っていれば翌日の表示に切り替えられます。表示データが1〜7件のときは、24時間後を目安にします。

### 時計との接続が切れている間に共有をオフにした場合

iPhone 側で保存しておくのは、Apple Watch に送る最新のデータ1件だけです。例えば、時計とつながっていない間に誕生日の共有をオフにすると、保存済みの予定を「共有オフ」の設定で上書きします。再接続したときに以前の予定を送ってしまうのを防ぐためです。

`WatchPublisher.swift` の `flush` では、セッションの状態を確認した後で、送信用のデータを読み直します。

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

`flush` の戻り値は、iPhone 側の `applicationContext` に最新の内容を設定できたかどうかを表します。すでに同じ内容が入っていれば、`updateApplicationContext` を呼ばずに `true` を返します。

[時計に送る情報の選び方と Wear OS での確認内容](duri.md)

## Yeoun

### フィルムを1枚分スクロールしたときの先読み

フィルムを横一列に並べたときは、画面に見える分に加えて左右に2枚ずつ見本を先読みします。スクロールのたびに同じ画像を要求しないよう、読み込み範囲に入ったカードと、範囲から外れたカードにだけ通知します。

`MainActivity.java` の `setFilmWindow` で、更新前の範囲 `[firstWarm, endWarm)` と更新後の範囲 `[first, end)` を比べます。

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

例えば、読み込み範囲が1〜7枚目から2〜8枚目にずれると、1枚目を読み込み待ちのリストから外します。8枚目はキャッシュになければ画像の作成を依頼します。どちらの範囲にも入っている2〜7枚目には通知しません。

[キャッシュの上限と、メモリ使用量・遅延フレーム率の測定結果](yeoun.md)
