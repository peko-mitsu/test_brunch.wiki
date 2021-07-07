# ラムダ式？何ぞや？
java8から追加された機能らしい<br>
関数型インターフェースを実装したクラスのインスタンスを、ごく短いコーディング量でとても簡単に作れてしまう文法のこと。<br>
**コード上にある「->」はアロー演算子という。**<br>
これを使っているところは**ラムダ式**を使用しているという事になる。<br>

# 基本文法
**`( 実装するメソッドの引数 ) -> { 処理 }`**<br>


# どう使うの
ソースの実装が簡潔になるらしい。<br>
一例として、intの引数を1つ渡す関数型インターフェースがあるとする。<br>

`@FunctionalInterface`<br>
`　public interface IntFunc {`<br>
`　public abstract int func(int x);`<br>
`}`<br>


上記のIntFuncを使う場合、従来の書き方であれば下記のようなコードになる。<br>
`IntFunc intFunc1 = new IntFunc(){`<br>
`　@Override`<br>
`　public int func(int x){`<br>
`　　return x+x;`<br>
`　}`<br>
`}`<br>


上記コードをラムダ式に置き換えると下記のようになる。<br>
**`IntFunc intFunc2 = (int x) -› {return x+x;};`**<br>

# 省略した書き方など
ラムダ式は型などの記載を省略可能。<br>
「どう使うの」で提示したラムダ式を用いて省略部分について下記に記載する。<br>
**・例文**<br>
**`IntFunc intFunc2 = (int x) -› {return x+x;};`**<br>

**・ 実装するメソッドの引数の型を省略可能**<br>
**`IntFunc intFunc3 = (x) -› {return x+x;};`**<br>

**・実装するメソッドの引数が1つの場合のみ、()の省略が可能**<br>
**・処理の中身が単文の場合は{}とreturnを省略可能**<br>
**`IntFunc intFunc2 = x -› x+x;`**<br>

# 参考サイト
【初心者向け】今更聞けない？Java8のラムダ式について知ろう！<br>
https://www.casleyconsulting.co.jp/blog/engineer/114/

【Java入門】ラムダ式入門<br>
https://www.zunouissiki.com/entry/2018/05/03/194833/