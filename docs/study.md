[← ポートフォリオに戻る](../README.md)

# まいにち日本語・まいにち韓国語

**Android / Java**　ベータ版

韓国語で日本語を学ぶ人と、日本語で韓国語を学ぶ人に向けて、二つのアプリを作っています。問題の表示と復習間隔の計算は共通で、学習記録と設定はアプリごとに分けています。

## 「ﾒｶﾞﾈ」で「眼鏡」を引く

<p align="center">
  <img src="../images/study-lookup.png" width="76%" alt="折りたたみ端末の辞書。左に半角のﾒｶﾞﾈで検索した結果、右に眼鏡の読み方と用例" />
</p>

「めがね」と読めても、漢字でどう書くか思い出せないことがあります。上の画面では、左の検索欄に半角で「ﾒｶﾞﾈ」と入力し、右に「眼鏡」の読み方と例文を表示しています。

入力した文字と辞書の読み仮名には同じ変換をかけます。Java の `Normalizer` で半角と全角をそろえた後、別の処理でひらがなとカタカナの表記を統一します。変換するのは照合用の文字列だけです。検索結果には、覚えたい漢字が元の表記のまま残ります。

半角の「ﾒｶﾞﾈ」で「眼鏡」が見つかるケースはテストにも入れました。

## 折りたたみ端末で辞書を開くとき

端末を広げても、ヒンジがアプリのウィンドウの真ん中に来るとは限りません。左右の幅を別々に測り、狭い側でも文章が読めるかを基準にしています。システムの文字サイズが大きく、一覧と詳細を並べると窮屈な場合は1列に戻します。

## 10問正解。復習する単語はあと1語

<p align="center">
  <img src="../images/study-home.png" width="29%" alt="日本語学習アプリのホーム。今日の学習と復習を別々に開始" />
  <img src="../images/study-review.png" width="29%" alt="10問に正解したあと、残りの1問を続けて解ける復習結果" />
  <img src="../images/study-korean.png" width="29%" alt="韓国語学習アプリで「쉬다」の意味を日本語の四択から選ぶお試し問題" />
</p>

左のホームから復習を始めると、10問を解き終えたところで中央の結果画面が出ます。この例では10問すべてに正解しましたが、今日の復習はまだ1語残っています。残りの数を結果のすぐ下に出して、そこから続けて解けるようにしました。

右は「まいにち韓国語」のお試し問題です。「쉬다」の意味を日本語の四つの選択肢から選びます。

*画面は Android で動作を確認したときのものです。復習の件数や成績にはテストデータを使っています。*

### 画面内の語彙データについて

- 日本語の語彙は [JMdict（J. W. Breen・EDRDG）](https://www.edrdg.org/edrdg/licence.html)、[韓国語版](https://ko.wiktionary.org/)・[日本語版](https://ja.wiktionary.org/)の Wiktionary 執筆者のデータ（[Wiktextract / Kaikki.org](https://kaikki.org/) 経由）などを選定・編集しています。級の目安には [OpenJLPT](https://github.com/evanclan/OpenJLPT) と [Jonathan Waller](https://www.tanos.co.uk/jlpt/) の資料を参照しています。編集した語彙データは [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) で提供します。
- 韓国語の語彙は韓国国立国語院の[韓国語教育課程研究](https://www.korean.go.kr/front/reportData/reportDataView.do?mn_id=207&report_seq=932)（[公共ヌリ第1類型](https://www.kogl.or.kr/info/license.do?lCode=1)）と[韓国語基礎辞典・韓日学習辞典](https://krdict.korean.go.kr/)を参照し、選定・編集しています。辞書に基づく編集部分は [CC BY-SA 2.0 KR](https://creativecommons.org/licenses/by-sa/2.0/kr/) です。

---

[DriveMate](drivemate.md)　·　[Duri](duri.md)　·　[Yeoun](yeoun.md)　·　[動画処理](video.md)　·　**語学アプリ**　·　[メール](mail.md)
