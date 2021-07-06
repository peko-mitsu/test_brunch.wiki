クラスの中身である変数やメソッドを、他のクラスに受け継がせる(=継承する)ことができる。<br>
同じ項目・性質をもった複数のクラスを作成するときなどで使用される。<br>
元となるクラスを親クラス(スーパークラス/基底クラスとも言う)<br>
受け継ぎ先のクラスを子クラス(サブクラス/派生クラスとも言う)<br>

# 書き方
`public class A extends B{`<br>
`処理`<br>
`}`<br>

Aに子クラス、Bに親クラスが入り、子クラスの後に **extends** をつける。<br>

# 注意事項
* 子クラスでは親クラスのフィールド(変数、メソッド)を使えるようになる。<br>
* 子クラスで親クラスのメソッドの上書き(オーバーライド)が出来る<br>
* 親クラスに final を使ったフィールドは上書き禁止<br>
* 二つのクラスを同時に継承することはできない(例：class A extends B, C はダメ)<br>
* 継承の継承はできる<br>
* 子クラスのインスタンスを親のオブジェクトのインスタンスとして扱うことができる<br>
* コンストラクタは継承されず、暗示的に実行される<br>

# 応用編

## 抽象クラス：abstract
子クラスを作成し、メソッドや変数をオーバーライドして使う場合に漏れがないようにするための手段。<br>
abstractを使用することで、継承先のクラスでオーバーライドが行われていない場合、エラーとなる。<br>

**条件：**<br>
・abstractメソッドは中身に何も記載しない(空っぽにする)<br>
・abstractメソッドを持つクラスは、abastractクラスにしないとダメ<br>

**使用例：**<br>
`abstract public class Animal {`<br>
  `  //中身のないabstractメソッドを作っておく`<br>
  `  public abstract void eat{`<br>
  `  }`<br>
`}`<br>

`public class Dog extends Animal{`<br>
  `  pubic void eat(){`<br>
    `    //オーバーライドしないとエラーになります`<br>
    `    System.out.println("ドッグフードを食べます");`<br>
  `  }`<br>
`}`<br>

# 参考サイト
・【超初心者向け】Javaの継承について徹底解説<br>
https://blog.codecamp.jp/java-inheritance <br>

・今すぐ分かる！Javaで書くクラスの継承【初心者向け】<br>
https://techacademy.jp/magazine/9246
