# LoopBoard｜同じ停留所を回る便で、まだ乗って降りられる？

[配布ZIPをダウンロード](./LoopBoard-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


循環便の旧版・新版とも、Archで乗れる回は1回、Bayで降りられる回も1回です。ところが旧版では23:55に乗って24:05に降りられたのに、新版で乗れるのは24:10。**降りられる回はすでに過ぎています。** 同じ新版でもCourtからBayへは乗れますが、乗るには運転手との調整が必要になりました。

LoopBoardは2個のGTFS Schedule ZIPから、指定した旧便・新便の特定の停留所間について、乗車できる回と、その後で降車できる回を照合します。

Arch→Bay の確認票（配布ZIP内: `examples/arch/review.ja.html`） · Court→Bay の確認票（配布ZIP内: `examples/court/review.ja.html`） · A4見本（配布ZIP内: `examples/arch.ja.pdf`） · English（配布ZIP内: `README.en.md`） · 方式と比較（配布ZIP内: `docs/model.md`） · 検証（配布ZIP内: `docs/verification.md`） · [MIT](LICENSE)

## 試す

ZIPを展開してこのREADMEのあるフォルダーで実行します。Python 3.12以降を推奨します。外部ライブラリ・通信は不要です。

```sh
python3 loopboard.py examples/before.zip examples/after.zip L1 L2 A B my-review
```

引数は旧ZIP、新ZIP、旧便ID、新便ID、乗車停留所ID、降車停留所ID、**まだ存在しない出力フォルダー**の順。Windowsでは python3 を py -3 に変更できます。乗車停留所を C に変え、新しい出力先を指定すると、運転手との調整が必要になった例を確認できます。

- `review.ja.html`：各回の便内の順序、運行日時刻、乗降条件を旧版・新版で表示
- `review.json`：成立するすべての乗降回の組と、必要になる手配の最小選択肢
- `evidence.sqlite`：対象停留所の各回（calls）、成立した組（pairs）、照合条件（query）を収めた再利用可能な台帳

これは**指定した1便ずつのパターン比較**です。他の便、乗換、実際の運行日、空席、予約・連絡の成否やリアルタイム情報は評価しません。その日の旅程案内には使わないでください。1日をまたぐ時刻はGTFSの運行日表記のまま表示します。架空の展示施設循環便だけで検証しています。
