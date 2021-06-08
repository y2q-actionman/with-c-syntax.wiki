https://en.cppreference.com/w/c/language/translation_phases とどれを対応させるか？

現在 (2021-5-26) は下記のようになっていないが、こうなるように修正したい。

現状のCPPはこちらにある: https://github.com/y2q-actionman/with-c-syntax/wiki/2019-4-19-memo

# `physical-source-input-stream`

[このcommit](https://github.com/y2q-actionman/with-c-syntax/commit/a185ab716e2a4edc52a2a4c49113ce7ce737df32) で導入した。
以下の二つを `read-char` で透過的に行う。
なぜ gray stream にしたかは以下に書く。

## Phase 1 : Trigraph の除去

`???=` のような文字列が問題で、これは最初の ? を残して `?#` に変換されないといけない。
2文字の先読みが必要と思うが、 `unread-char` を２回呼ぶのも、 `peek-char` 後に `unread-char` するのも unspecified になってしまう。
このバッファリングを行うために gray stream を使いたくなった。

## Phase 2 : Backslash による行連結

`\` をリーダマクロで発見して次の文字を見て、というのでは全然だめ。
`\\\n` の前のトークンと結合しなければならず、 リーダマクロで文字を引っ掛けても「直前に読んだトークン」に触れる手段はない。

当初、ソースにあらかじめ phase1, phase2 だけを適用し、 phase 3 は Lisp リーダを使おうと考えたが、 backquote で Lisp 文法に戻せるようにしてたのが問題に。
Lisp 文法の中ではこれらの変換を抑制したい、 どちらかの文法のコメント中は `}#` や backquote を抑制したい、と考えてしまう。（実際 test はそれを前提にしていた。）
すると、各時点での文法を追跡してコメントの文法を把握しなければならない。つまり結局 phase1,2,3 を同時に処理しないといけなかった。

Lisp リーダをできる限り使い回すためには、 gray stream で phase1, phase2 を `read-char` に押し込めることが必要だった。

# リーダーマクロ `#{ }#`

## Phase 3 : Preprocessor token への分割

現状は reader macro で行っている。
数値は pp-number で留めないといけない気もするが、どうしようかな。

# `preprocessor` 関数

## Phase 4 : Preprocessor 処理

一応プリプロセスはある。しかし directive に全く対応していない。

## Phase 5 : 文字セットの変換

やる必要があるのかな？

## Phase 6 : string literal の結合

プリプロセスの一部として行っている。
しかし、マクロの展開結果も結合しないといけないので、今の実装は間違っている・・

[このcommit](https://github.com/y2q-actionman/with-c-syntax/commit/c7a9c5d704706f5156c64387e50be70b33f20827#diff-4d2b8939b9b92246f18ccf8b9a75bc29ac3bd940645f97b1271f2d288ed77c7aR297-R300) で多分修正ずみ。

## 追加処理

- C keyword の intern. lexer がやれという話でもあるが、下記 typedef hack のためには仕方ないか。
- (Libc の intern) 削除済。 これは `#include` で代替されるべき
- typedef 専用 hack. これは lexer の前でないといけないのでここでしかできない。

### 2021-6-8 現在不足している keyword と punctuator.

```
-   #:|auto| #:|register| #:|static| #:|extern| #:|typedef|
-   #:|void| #:|char| #:|short| #:|int| #:|long|
+   #:|auto| #:|register| #:|static| #:|extern| #:|typedef| ; TODO: inline, restrict
+   #:|void| #:|char| #:|short| #:|int| #:|long| ; TODO: _Bool, _Imaginary, _Complex
 
+;; ;; Preprocessing punctuators
+;; #:|#| #:|##| #:|<:| #:|:>| #:<% #:%> #:|%:| #:|%:%:|
```

# cl-yacc での展開

## Phase 7 : compilation

がんばる。
pp-number の展開はここで行った方がよさそう。 lexer に持ち込むか。


# やらない

## Phase 8 : Linking

`macroexpand` して展開することこそが Link である、と定義しよう。




