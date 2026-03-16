# safer-buffer
[README.ja.md](README.ja.md)にある日本語版READMEをご覧ください。

Node.js 0.8から最新版まで動作する、つまずきのないモダンなBuffer APIのpolyfillです。

## どのように使うか？

```js
import { Buffer } from "https://code4fukui.github.io/safer-buffer/safer.js";
```

まず、すべての `Buffer()` と `new Buffer()` の呼び出しを `Buffer.alloc()` と `Buffer.from()` API に移植してください。

次に、古いバージョンの Node.js (`<4.5.0` と 5.x `<5.10.0`) との互換性を確保するために、新しい Buffer API を呼び出すすべてのファイルで `const Buffer = require('safer-buffer').Buffer` を使用してください。_あなたのNode.jsバージョン範囲サポートが必要な場合は、`var`を使用してください。_

また、[Bufferのポーティング](https://github.com/ChALkeR/safer-buffer/blob/master/Porting-Buffer.md)ガイドも参照してください。

## 必要性は?

望むらくは、そうではないでしょう。古いNode.jsバージョンのサポートを中止するのは今日では問題ありません。これが推奨されるアプローチです。ただし、`Buffer.alloc()`と`Buffer.from()`にポーティングする必要があります。

ポーティングの詳細については、[ポーティングガイド](https://github.com/ChALkeR/safer-buffer/blob/master/Porting-Buffer.md)を参照してください。

## ライセンス
このプロジェクトは [MIT License](LICENSE) のもとで公開されています。
