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

# 数値の syntax は競合しないのか

## C の Preprocessing Number と Common Lisp の数値

- CLでは先頭の +- も数値の一部。 C では単項演算子扱い。
- CLでは `/` で ratio が使える。 C では演算子。
- CL では exponent marker が e だけでなく s,f,d,l がある。 これらは C の float の構文ではないが Preprocessing Number では扱える。

一つ目だけは困る。
最近(2021/6/3)、　Cの16進数浮動小数を入れた。 `0` を macro char にしている。しかし '+' と '-' は何もしていない。
今現在は、 `0x1.f0p1` は数値になるが、 `+0x1.f0p1` と `-0x1.f0p1` は symbol になる。
'+' と '-' をマクロにして `read` すればいいということになるのだけど、 '+' はシンボルの先頭になる用例も多いから面倒そう。

## Common Lisp の Potential Number と C の数値

競合あり。

- 8進数リテラルと10進数リテラルとの区別がつかない。 `0123` は C では8進数リテラルで10進数で　いうところの`83` だが、 CL では10進数リテラルで `123` になる。
- `*read-base*` が大きくなると、 `0x10` の x も普通の整数として読める。この場合、 C の 16進数リテラルと CL の数値との区別がつかない。

仕方ないので `#{ }#` では Level 1 は Common Lisp ルール、 Level 2 は C ルールということにした。

以下は大丈夫：

- C では 接尾辞 "LU" がある。 Common Lisp で `read` すると potential number な symbol になる。
- C では 16進数浮動小数がある。 Common Lisp で `read` すると potential number な symbol になる。