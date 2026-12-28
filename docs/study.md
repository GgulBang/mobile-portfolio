[← ポートフォリオに戻る](../README.md)

# まいにち日本語・まいにち韓国語

**Android / Java**　韓国語で日本語を学ぶアプリと、日本語で韓国語を学ぶアプリを開発しています。どちらもベータ版です。

## 「眼鏡」の漢字が思い出せないとき

読み方を覚えていれば、半角の「ﾒｶﾞﾈ」でも単語にたどり着けるようにしました。

<p align="center">
  <img src="../images/study-lookup.png" width="76%" alt="折りたたみ端末の辞書。左に半角のﾒｶﾞﾈで検索した結果、右に眼鏡の読み方と用例" />
</p>

*韓国語で日本語を学ぶ人向けの辞書です。左の一覧で「眼鏡」を選ぶと、右に読み方や用例が出ます。*

入力した文字と辞書の読み仮名に同じ変換をかけてから検索します。Java の Normalizer で半角と全角をそろえた後、別の処理でひらがなとカタカナの表記を統一します。この変換を使うのは照合のときだけです。検索結果には元の漢字を残し、覚えたい表記を確認できるようにしました。

テストでは、半角の「ﾒｶﾞﾈ」で「眼鏡」が見つかることを確かめました。

## 画面を開いても、必ず2列にするとは限らない

折りたたみ端末では、中央のヒンジとウィンドウの中心がずれることがあります。左右の使える幅を個別に求め、狭い側に合わせて一覧と詳細を配置しています。システムの文字サイズが大きく、2列にすると文章を読みづらくなるときは1列に戻します。

## 10問を解いたあとに、あと1問残っていたら

<p align="center">
  <img src="../images/study-home.png" width="29%" alt="日本語学習アプリのホーム。今日の学習と復習を別々に開始" />
  <img src="../images/study-review.png" width="29%" alt="10問に正解したあと、残りの1問を続けて解ける復習結果" />
  <img src="../images/study-korean.png" width="29%" alt="韓国語学習アプリで「쉬다」の意味を日本語の四択から選ぶお試し問題" />
</p>

左のホームから復習を始めます。中央は10問を解き終えた直後です。正解率は100%ですが、まだ復習する単語が1語残っています。そこで、結果画面に残りの数と続けるボタンを置き、ホームに戻らずに次の問題へ進めるようにしました。

右は、学ぶ言語を入れ替えた「まいにち韓国語」です。問題の表示や復習間隔の計算は両アプリで共通にし、学習記録と設定はアプリごとに分けています。

*掲載したのは Android の動作確認用の画面です。復習の件数や成績にはテストデータを使っています。*

### 画面内の語彙データについて

- 日本語の語彙は [JMdict（J. W. Breen・EDRDG）](https://www.edrdg.org/edrdg/licence.html)、[韓国語版](https://ko.wiktionary.org/)・[日本語版](https://ja.wiktionary.org/)の Wiktionary 執筆者のデータ（[Wiktextract / Kaikki.org](https://kaikki.org/) 経由）などを選定・編集しています。級の目安には [OpenJLPT](https://github.com/evanclan/OpenJLPT) と [Jonathan Waller](https://www.tanos.co.uk/jlpt/) の資料を参照しています。編集した語彙データは [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) で提供します。
- 韓国語の語彙は韓国国立国語院の[韓国語教育課程研究](https://www.korean.go.kr/front/reportData/reportDataView.do?mn_id=207&report_seq=932)（[公共ヌリ第1類型](https://www.kogl.or.kr/info/license.do?lCode=1)）と[韓国語基礎辞典・韓日学習辞典](https://krdict.korean.go.kr/)を参照し、選定・編集しています。辞書に基づく編集部分は [CC BY-SA 2.0 KR](https://creativecommons.org/licenses/by-sa/2.0/kr/) です。

---

[DriveMate](drivemate.md)　·　[Duri](duri.md)　·　[Yeoun](yeoun.md)　·　[動画処理](video.md)　·　**語学アプリ**　·　[メール](mail.md)
