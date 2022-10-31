Libc の実装状況を書く。 とりあえず ISO C90 限定。

# summary

- [X] float.h, iso646.h, limits.h, stdarg.h, stddef.h
- [X] assert.h
- [X] ctype.h ; C locale のみ
- [X] errno.h
- [ ] locale.h
- [ ] math.h ; 一応作成
- [ ] setjmp.h
- [ ] signal.h
- [ ] stdio.h
- [ ] stdlib.h
- [X] string.h ; C locale のみ。 strerror, strxfrm, strcoll 以外実装した。
- [ ] time.h

# 🗹 float.h, iso646.h, limits.h, stdarg.h, stddef.h

freestanding 環境に必要。これは優先的に用意した。
ffi で掴んだ値と比べるテストを入れてもいいかも

# 🗹 assert.h

実装した。マクロ展開時に、変数 `NDEBUG` を見て：

- 変数 `NDEBUG`が bound かつ真ならば、中身を捨てて `(values)` に展開。
- さもなくば、 `CL:ASSERT` の式に展開。

マクロ展開時に見るという都合上、 `compiler-let` が必要になってしまった・・

# 🗹 ctype.h

C Locale についてだけ、実装済み。

# 🗹 errno.h

[osicat](https://github.com/osicat/osicat) の condition 名たる symbol を持つという実装にしてみた。

# ☐ locale.h

未実装。 cl-l10n (https://common-lisp.net/project/cl-l10n/docs/cl-l10n.html) を使うことになりそう。
CLDR http://cldr.unicode.org/ とか使うんですかね・・

ところで、 locale 周りで検索すると色々出てくるのだが、名前から中身が連想しにくくて困る。

- cl-l10n :: C の locale の Lisp 実装
- cl-i18n :: gettext もどき、らしいが 404 で見つからない。gettext の port は https://github.com/rotatef/gettext がある。
- cl-locale :: gettext みたいなもの・・らしいが、全く違うインターフェースになっており、意図がよくわからない。

# ☐ math.h

C90 関数は実装した。
C99 関数は、浮動小数の細かい点を操る関数がないので、いくつか実装できない。
また、テストが不完全。 arithmetic-error を拾えばいいはずなのだが、SBCL で作っていて、何かの拍子で全部 quite NaN になってエラーが上がらなくなったりした。やはり <fenv.h> 相当が必要だ。

# ☐ setjmp.h

未実装。これは大変。 cl-cont を使うか、 throw / catch で頑張るか。
こんな感じか
```
x
y
setjmp ()
z
longjmp ()
a

;; ->

(block nil
  (tagbody
   x
   y
   (setf jmp-buf 'some-gensym)
   :setjmp-restart
     (let ((vals
             (multiple-value-list
              (catch 'jmp-tag-gensym
                (progn
                  z
                  (throw 'jmp-tag-gensym 'some-gensym) ; longjmp
                  a
                  )))))
       (if (eq (first vals) 'some-gensym)
           (go :setjmp-restart)
           (return (apply #'values vals))))))
```

# ☐ signal.h

未実装。これも難しい。
今考えているのは、 with-c-syntax を囲う handler-bind を出してしまうことだが、 toplevel form としてのコンパイルができなくなるので微妙。
`*debugger-hook*` に引っ掛けるのが良いかも。

trivial-signal なんてのもあるが、（名前に反して）SBCL / CCL 専用に見えるし、まあOSと結びつける必要もなかろうと思う。

# ☐ stdio.h

未実装。

- そもそも stream のモデルが全然違い、実装できない関数がある。 setbuf, setvbuf など。 (interactive-stream-p で見ることしかできない）
- fwide は external-format 指定せよ、になりそう。
- freopen は実装できない。 *standard-output* などを let するのが lisp 的だが。

他、 printf, scanf, tmpfile, tmpnam とか・・

scanf はこれら

- http://webcache.googleusercontent.com/search?q=cache:b8hPU2OZy-IJ:jcsu.jesus.cam.ac.uk/~csr21/format-setf.lisp+&cd=1&hl=ja&ct=clnk&gl=jp
- https://lispnews.wordpress.com/2015/09/18/introducing-scanf-in-common-lisp/
- https://stackoverflow.com/questions/3401156/what-is-the-use-of-the-n-format-specifier-in-c

printf

- https://github.com/splittist/printfcl

# ☐ stdlib.h

- exit は https://www.cliki.net/Portable%20Exit
- atexit は https://github.com/ailisp/exit-hooks
- malloc は make-array
- system と exit は trivial-shell
- 数値読み込みは parse-number か parse-float
- random 系はAPIが違う。RAND_MAXを変数にしてしまおうか。
- tmpfile は +osicat の with-temporary-file を使う+ -> `user-homedir-pathname` 直下に `(open (gensym) :if-exists :error)` で作って `O_EXCL` 担保すれば大丈夫なんじゃないかな・・。

まあ環境依存ツールの塊になるのは目に見えている

# 🗹 string.h

## 2019-04-13

半分くらい実装した。

文字を切り詰めるとき、複製するのではなく、 displaced array を使う実装になっている。
どっちがいいかは難しい。（スイッチを足す？？）
pseudo-pointer は使っていない。 libc 単品でも使えたら嬉しいかもしれないので。

## 2019-04-22

strerror, strxfrm, strcoll 以外実装した。

# ☐ time.h

未実装。
https://en.wikipedia.org/wiki/C_date_and_time_functions

- unix time と universal time の epoch の差をどうするか。 C規格では定められていないので適当でいいかも。
- strftime は Allegro にはあるがどうなのか
- asctime群は　local-time にそのものズバリがある。 https://github.com/dlowe-net/local-time/blob/371f711cdead11b753a54f8601f6d88b4fb42aba/src/local-time.lisp#L153
- clock は get-internal-run-time


# その他メモ

libc intern は、

- `*package*` の symbol で
- bound されてないもの

に限定する必要がありそう。

定数は `+...+` で書いて、 `+` なしで intern する手もある。

fenv はたぶん　rounding mode 以外は実装できる。
https://lispcookbook.github.io/cl-cookbook/numbers.html#floating-point-errors