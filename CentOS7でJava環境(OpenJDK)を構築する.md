# OpneJDK環境構築
## パッケージインストール

`sudo yum install java-1.8.0-openjdk java-1.8.0-openjdk-devel`

## 環境変数設定

`export JAVA_HOME=/usr/lib/jvm/java-1.8.0-openjdk`<br>
`export PATH=$PATH:$JAVA_HOME/bin`

## 動作確認
`java -version`<br>
`openjdk version "1.8.0_121"`<br>
`OpenJDK Runtime Environment (build 1.8.0_121-b13)`<br>
`OpenJDK 64-Bit Server VM (build 25.121-b13, mixed mode)`<br>

`javac -version`<br>
`javac 1.8.0_121`