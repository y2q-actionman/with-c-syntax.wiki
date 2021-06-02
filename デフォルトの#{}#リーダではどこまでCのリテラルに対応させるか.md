C99 での４つの constant について考えた結果、 hexadecimal な二種をサポートしようと思った。

以下は個別考察

# Integer constants

## decimal constant

Common Lisp の文法で不足するのは 'L', 'U' の接尾辞だけ。
それらも Common Lisp だと価値が薄いので要らなそう。

## octal constant

この記法は Common Lisp の文法と衝突する。 `(= 123 00123)` なので。
よって、永劫、採用しない。

## hexadecimal constant

16進浮動小数点数をサポートするついでにサポートしよう。

# Floating constants

## decimal floating constants

10進整数と同じく、接尾辞以外は Common Lisp の文法で足りる。要らなそう。

## hexadecimal floating constant

これは有用。サポートしたい。 （`with-c-syntax` の唯一の有用な点になるかも・・）

# enumeration constants

これを汲み取る余地がない。

# Character constants

C のエスケープを使える点は有用かもしれない。
しかし、困ったことに `quote` と被っているのが問題。

- 文字リテラルは `#\` がある。
- 必要なら `#.(code-char ...)` がある
- 何よりも、 `quote` を奪うことで `'` の前に backquote が必要になるのが面倒

これらを考えると、 `'` は `quote` のままがいい気がする。