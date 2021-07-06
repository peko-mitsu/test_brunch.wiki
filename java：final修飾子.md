finalを指定することで、一度値を設定したら変更されない変数などを作成できる。<br>
言ってしまえば「定数」<br>
**そのため、通常の変数と区別をつけるために、変数名は基本大文字で記載する事が多い。**<br>
他にはクラス、メソッドでも使用可能。<br>

# 使用例

**・変数**<br>
`public static final double DNUM = 3.1415926535`<br>

**・クラス**<br>
`final public class ParentClass {`<br>

**・メソッド**<br>
`final public void ParentMethod(){`<br>

変数であれば型の前に指定する。<br>
クラス、メソッドの場合は先頭に追加。<br>

# 注意事項
* クラスにfinalを指定した場合は、そのクラスを継承することはできない
* メソッドにfinalを指定した場合は、そのメソッドをオーバーライドすることはできない
* 変数にfinalを指定した場合は、その変数の値を変更することはできない

# 参考サイト
【Java入門】static final修飾子でクラス定数を使う方法まとめ<br>
https://www.sejuku.net/blog/20977