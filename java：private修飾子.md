いつもpublicと指定している部分には他にも種類がある。<br>
そのうちの一つがprivate修飾子となる<br>
public、privateを含めて4種類あるみたいだが、このページではprivateのみ記載。

# 使用方法

変数、メソッドに対して指定が可能。<br>
クラス、コンストラクタは不可能との事(コンストラクタは出来るような記載もあり？)<br>

`package packA;`<br>

`private class Sample {    //クラスで指定不可(エラーになる)`<br>
`　　private Sample{}      //コンストラクタで指定不可（エラー）`<br>
`　　private int mum;      //変数で指定可能`<br>
`　　private void dispSample(){}    //メソッドで指定可能`<br>
`}`<br>


また、同一のクラス内からのみアクセス可能なので、他のクラスからは一切アクセスできない。<br>
`package packB;`<br>
`import packA;`<br>

`public class Test {`<br>
　　`Sample sample = new Sample();      //アクセス不可`<br>
　　`sample.mum = 0;      //変数にアクセス不可`<br>
　　`sample.dispSample();   //メソッドにアクセス不可`<br>
`}`<br>

# 参考サイト
【Java入門】publicやprivateなどアクセス修飾子の違いとは？<br>
https://masa-enjoy.com/java-access-modifier