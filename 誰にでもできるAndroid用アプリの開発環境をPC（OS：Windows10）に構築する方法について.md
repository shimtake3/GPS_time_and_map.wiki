スマホのAppの開発環境構築法について　作成日：2019年6月29日　土曜日

初心者でもできた！Androidアプリの開発環境構築方法（Windows編）
https://techacademy.jp/magazine/1146#sec4
このサイトに詳しく開発環境構築方法が説明されている。
ただ、エミュレータについては、別なサイトから情報を得た。

「ド素人の僕が初心者から3ヶ月でアプリ開発スキルを身に付けた方法」

https://matchinghack.jp/develop-app-for-beginners#3-2

Download : Android Studio IDE　（開発ツール）
大体、ダウンロードに20分間かかった。

https://developer.android.com/studio/

Download : Java SE Development Kit 12.0.1　（開発言語）
大体、ダウンロードに5分間かかった。

https://www.oracle.com/technetwork/java/javase/downloads/jdk12-downloads-5295953.html

環境変数JAVA_HOMEを設定する必要があるため、Javaのインストール先を保存する必要がある。
今回の場合、

C:\Program Files\Java\jdk-12.0.1

である。

Propriedades do Sistema -> Avançado -> Variáveis de Ambiente
私のPCはポルトガル語版のなのであしからず。
でも、大体、想像がつくと思う。

ここの環境変数（上段の囲み）にJAVA_HOMEを新規追加するのである。
追加のパスは、上記の通り、

C:\Program Files\Java\jdk-12.0.1

である。

JDK 12 Documentation
ここに、Javaの使い方について書かれている。
独学しないといけない。私は、C言語は知っている。
当時、プログラマーのバイブルとも言われた「プログラム書法」も読み込んでいた。

https://docs.oracle.com/en/java/javase/12/

続いて、先ほどダウンロードしておいた、Andoroid　Studioをインストールする。
私のPCにはかなり重く、うーんと唸ってしまった。
正直な話、私は、PCでのプログラム開発をしたことがないからだ。
ミニコンと言われる中規模のコンピュータ上でしか、開発したことがない。
当時、OSはUnixであり、まだ、かなり開発の初期段階でSistem　Vのものを利用していた。
駆け出しのプログラマーとして、ミニコンから入った私は、結構、稀な存在であったのは言うまでもない。

エミュレータのインストール
Genymotion　Desktop
https://www.genymotion.com/

このサイトは有料版が全面にでているが、Fun zoneに行くと無料版をダウンロードすることができる。
ただし、Sign inをする必要があるので、面倒くさい。
Sign登録をして30分間が経つが、いまだに確認のメールが届かない状態である。

Sign in情報に必要な項目は、いつもと変わらないが…
Username
Email address 
Password
である。

https://www.genymotion.com/download/
Download Genymotion 3.0.2　をダウンロードできた。

なお、これをダウンロードしただけでは、このエミュレータは動作しない。

以下のサイトからVirtualBox 6.0.8をダウンロードし、インストールする必要がある。
https://www.virtualbox.org/wiki/Downloads

Windows hosts
を選び、ダウンロードした。

ただ、Android Studioにも、エミュレータはある。ダウンロードをして、設定をする必要がある。
エミュレータ自身は、AVD（Android Virtual Device）を作成することによって、問題解決される。
Android Studioのツールバーの　「AVD manager」をクリック。
「Create Virtual Device」をクリック。
「Next」をクリック。
「Download」をクリック。
「Accept」をクリック。
「Next」をクリック。
「Finish」をクリック。

エミュレータに新しいモデルが追加されたら、AVDの作成は完成で、「Android Virtual Device」を閉じる。

アプリケーションの実行は、
ツールバーから「Debug」をクリック。

AVDの「モデル　Nexus 5X API24（仮称）」をクリック。

エミュレータの起動に数分かかる。

Hellow World!を表示させるプログラム。（　かなり、あやしい…　あとで、Javaを独学してから、訂正する　）

package com.exemple.helloworld;

import ...

public class MainActivity extends AppCompotActivity [

	50.wrride
	protected void onCreate(Bundle savedInstanceState);
	setContentVIew<R.I avout.aotivitv_main);
]

プログラムが正しく実行されたら、OK!

ここで、独学すること。

Android入門！
https://developer.android.com/guide/?utm_source=android-studio

Javaのことについては、どこにあるか、検索する必要がある。

GitHubをインストールすること。
これは、私に言っているのであって、みなさんに言っているわけではない。
GitHubを簡単に説明すると、

作りかけのプログラムを公表すると
それを見た誰かが勝手に完成に近づけてくれる場（フォーラム）

である。ぜひ、利用されるといい。
いつの間にか、あなたの構想が実現できているかもしれない。
以下にそのURLを記す。

https://github.com/

username 
e-mail
password

これらの情報が必要となるので、あらかじめ用意しておくとよい。

これで、Android用アプリを開発するための環境はそろったといっていい。
何を隠そう、私自身、かなり、プログラム開発から離れていたため、
年を経るにしたがって、体を使う仕事ももきつくなってきたので、
こういった「昔とった杵柄（きねづか）」で、楽しもうかと思いたったのである。

ここに書く内容は、

安価、または、フリーでできるアプリ開発。

儲かる(・・?

そんなことは考えない。

私が若かりし頃、開発したツールは共有しよう！
という考えで働いていた。

簡単なツールはプログラマーの共有財産として
プログラム開発に携わる人たちの生産性向上に役立てたものである。

フリーソフト、フリーツールが、いつの間にか、生産性を向上させ、
商業ベースにもなっていく。

大きなプロジェクトは、何百人という人たち携わる。
そんな大規模プロジェクトも
小さな携帯電話に搭載させるアプリ開発も
根本は同じである。

ここに、私がプログラム開発を自分自身再開発しようと思い立ち、
私のプログラマーとしての経験も交えながら、
現在のプログラム開発を誰でもできるようにWikiを作っていこうと思う。

別なところにも書いたが、

私のアプリ開発は

・操作が単純明快であること。 ・動作が軽いこと。 ・ダウンロードするファイル容量が小さいこと。

である。

このことを念頭において、今後、技術資料として残しておきたい。