

# 最初に

この記事は以前2022年10月17日に投稿した記事です。
訳あってこの記事に投稿しました。画面が変わっていることがあるのでご了承ください。

# この記事の対象者

AWSの認定試験を受ける方向けの記事です。
特にSAA(AWS Certified Solutions Architect - Associate)を受ける方向けの記事です。

https://aws.amazon.com/jp/certification/certified-solutions-architect-associate/

# AWSの仕組み

インフラやアプリ開発に必要な機能がオンデマンドのパーツに
サービスとして提供されています。

ex)
オンプレミスがEC2サーバー
ストレージがS3

サーバーの構築には時間や手間、コストがかかる
オンプレミスと比べたら数分で無料で立ち上げることができます。

# サーバーを起動

まずはコンソールのホーム画面にいきます。
リージョンは東京にしてください。下の画像からサービスの横から`EC2`と検索してください。

!https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/1748789/c5dd936c-8620-e4de-8931-894a24b58dd0.png

EC2に入ったらインスタンスを選択してください。そしてインスタンスを起動してください。
そしてインスタンス名を決めます。

!https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/1748789/0b3d3507-f914-a6ac-fcfc-e7b95191a329.png

学習だけならAmazonLinuxの無料部分だけでいいと思います。

!https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/1748789/7d090a2e-c64d-b7dc-d406-81cf2e37154b.png

インスタンスタイプは以下のような無料タイプで、キーペアも決めていく必要があります。
キーペアは新しく作成していく必要があります。

!https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/1748789/4d5ad7c8-a224-cb78-2f32-0cf242c43bdb.png

これでキーペアを決めていきます。

!https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/1748789/a11518a3-cf50-13c2-8651-ba87d8bdb16d.png

キーペアはダウンロードされますのでそれを使います。ネットワークの設定をしていきます。

!https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/1748789/ee450119-c81c-6024-9cf6-27d5507327da.png

!https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/1748789/c4f49cea-f343-aef9-3c56-5c762b88429e.png

ストレージの設定はデフォルトのまま使います。そしてインスタンスを起動します。
リロードしたりしていけばサーバーは立ち上がります。

!https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/1748789/251cf16d-6d26-2d8f-4197-31a0103704ca.png

# サーバーに接続

***Windowの場合はTeratermを導入***します。ここでは***Macのターミナル前提***で入っていきます。
今回作ったインスタンスをクリックして`接続`を選択します。
そしてSSHクライアントにchmodのコマンドとsshのコマンドをコピーしてターミナルで実行します。

```
% cd Downloads
Downloads % chmod 400 Instance-ec2-key-pair.pem
Downloads % ssh -i "Instance-ec2-key-pair.pem" ec2-user@ec2-18-179-174-95.ap-northeast-1.compute.amazonaws.com
The authenticity of host 'ec2-18-179-174-95.ap-northeast-1.compute.amazonaws.com (18.179.174.95)' can't be established.
ECDSA key fingerprint is SHA256:2PpT64A7s3iKxaPVGGWaj1uIJPzAXKnVXRZeEt/toxg.
Are you sure you want to continue connecting (yes/no/[fingerprint])? yes
Warning: Permanently added 'ec2-18-179-174-95.ap-northeast-1.compute.amazonaws.com,18.179.174.95' (ECDSA) to the list of known hosts.

       __|  __|_  )
       _|  (     /   Amazon Linux 2 AMI
      ___|\\___|___|

<https://aws.amazon.com/amazon-linux-2/>
4 package(s) needed for security, out of 11 available
Run "sudo yum update" to apply all updates.
[ec2-user@ip-10-0-3-115 ~]$  #ここみたいな状態になればOK

```

!https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/1748789/16ea4130-0e2f-4136-91d7-62b015cc7e51.png

# EC2削除方法

EC2の削除は***インスタンスを終了***を選択します。
インスタンスが動き続けていると無駄に料金が発生するので使わないけどまた使う機会があるのなら
***インスタンスを停止***を押します。再度使う場合は***インスタンスを再起動***します。

!https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/1748789/f7246478-da8c-b9f7-d51a-aeb056ba38ab.png

終了してからも表示は残りますが、1日経てば無くなります。

# 資料

https://www.udemy.com/course/aws-associate/?aEightID=s00000016735001&AID=190908007224&a8=NpLWbpoFk6J9i92IcTJhFjYM16-IJLYjhTDZo6e3dZSFk6Lpn6JNchXfQ6-zXzYDwZPh3ELtwpLWys00000016735001