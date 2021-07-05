![error](https://user-images.githubusercontent.com/86923991/124504244-07f91f80-de02-11eb-8416-4871c8f658c0.PNG)

このエラーが出た場合は、ビルドを行ったファイルの階層を確認する。<br>
おそらく下記画像のようにjavaファイルがsrcフォルダ直下ではない箇所に置かれているはず。<br>

![helloWorld_checktest](https://user-images.githubusercontent.com/86923991/124504305-27904800-de02-11eb-8eb8-1472489e0a37.PNG)

**javaファイルはsrcフォルダ下に無い場合、ソースファイルがjavaソースとして認識されない。** <br>
HelloWorldのような簡単なコードであればファイルをsrcフォルダ内にドラッグさせるだけでOK。<br>
ファイルパス記載のコードなどのファイルの場合はsrcフォルダのどこに置くかを要確認。<br>

