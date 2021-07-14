forEachはJava8から追加された機能  
ほとんどの現場がJavaa8のはずなので、使っているようなコードを見たことがあるはず  
また、ラムダ式と一緒に使えるそうなので、ラムダ式についても忘れずに  
[ラムダ式について](https://github.com/peko-mitsu/test_brunch/wiki/java%EF%BC%9A%E3%83%A9%E3%83%A0%E3%83%80%E5%BC%8F-%E3%82%A2%E3%83%AD%E3%83%BC%E6%BC%94%E7%AE%97%E5%AD%90)  

# 例①：forEachを使用したラムダ式の構文
```
コレクション名.forEach(引数 -> 繰り返し行う処理)
```

コレクションには配列などが宣言できる。  
引数にはfor文で新しく定義する変数を記載する。(この時、データ型の記載は不要。)  
アロー演算子を記入後、繰り返し処理を記載する。  
この繰り返し処理には、forEachで宣言した引数を呼び出すことが可能であり、繰り返し処理はコレクションなどの要素数分繰り返される。  

# 例②：メソッド参照でラムダ式を省略
例①の処理はメソッド参照で省略出来るらしい。(記載時点でメソッド参照はまだ調べていない)  
例えば、リスト内の要素を表示する繰り返し表示する下記処理があるとする。
```  
list.forEach(item -> System.out.println(item));
```

上記処理をメソッド参照でラムダ式を省略した書き方が出来るとの事。  
省略した場合は以下の通り。  
```  
list.forEach(System.out::println);
```
メソッド参照を勉強したら書き直すかも  

# forEachの注意点
・forRachメソッド内でcontinue、breakは記載でない。(コンパイルエラー起きるで)  
　returnがcontinue相当になる。  

# 参考サイト
JavaのforEachメソッドについて紹介｜forEachメソッドの使用方法を理解しよう  
https://www.fenet.jp/java/column/java_beginner/5969/  

【Java入門】拡張for文とJava8のforEachの使い方総まとめ  
https://www.sejuku.net/blog/22232