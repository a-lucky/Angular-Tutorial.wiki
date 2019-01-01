## jQuery Sticky table
https://github.com/armaaar/JQuery-Sticky-Table/tree/3a72c47a21921383b8c0e730ad7434109656078c
- [Demo](https://www.jqueryscript.net/demo/jQuery-Plugin-For-Sticky-Table-Cells-stickyTable-js/)
- 最新verは`position:sticky`対応ブラウザなら利用するようになっている。
    - `position:sticky`の場合、複数行固定がうまくいかない
    - `position:sticky`に変わる前の[コミット](https://github.com/armaaar/JQuery-Sticky-Table/tree/3a72c47a21921383b8c0e730ad7434109656078c)を利用する
- Chromeの場合、repaintが発生せず固定行・列の表示がバグる
    - `$(this).find("table th.sticky-cell").hide().show(0);`をしてrepaintを強制的に発生させる

## Fixed Midashi
http://hp.vector.co.jp/authors/VA056612/fixed_midashi/manual/index.html
- [Demo](http://hp.vector.co.jp/authors/VA056612/fixed_midashi/manual/demo_page.html)
- 現時点最強のtable header footer固定ライブラリ
    - IE11対応
    - スクロール時に固定見出しがぶれない
- ダウンロードはvectorから
- ライセンスが謎
```
 免責事項:
	本プログラムはフリーソフトウェアです。 
	本プログラムの修正版を配布する行為は禁止します。 
	本プログラムの修正版を組み込んだソフトウェアを配布することは問題ありません。
	本プログラムの使用による、いかなる損害に対しても、作者は責任を負いません。 
```
