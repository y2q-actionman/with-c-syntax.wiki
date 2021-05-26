https://en.cppreference.com/w/c/language/translation_phases とどれを対応させるか？

現在 (2021-5-26) は下記のようになっていないが、こうなるように修正したい。

現状のCPPはこちらにある: https://github.com/y2q-actionman/with-c-syntax/wiki/2019-4-19-memo

# リーダーマクロ `#{ }#`

## Phase 1 : Trigraph の除去

現状はなし。やるならここ。

## Phase 2 : Backslash による行連結

現状はなし。やるならここ。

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

## 追加処理

- C keyword の intern
- +Libc の intern+ これは `#include` で代替されるべき
- typedef 専用 hack

# cl-yacc での展開

## Phase 7 : compilation

がんばる。
pp-number の展開はここで行った方がよさそう。 lexer に持ち込むか。


# やらない

## Phase 8 : Linking

`macroexpand` して展開することこそが Link である、と定義しよう。




