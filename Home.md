#  「コンテナによるマイクロサービスのデプロイ／管理入門 」ハンズオン用資料

ハンズオンのスライドはこちらです。
詳細については、こちらを参照してください。
Docs.com: [docs.com/asashiho](https://docs.com/asashiho/5345)

このハンズオンでは、次の流れでDockerの実行環境を構築していきます。

<img width="400" src="https://qiita-image-store.s3.amazonaws.com/0/106267/ce707934-fb35-f5af-7ed9-494e4b0aa8a9.png">


*****
構築する環境の構成は次の通りです。

<img width="500" src="https://qiita-image-store.s3.amazonaws.com/0/106267/f696c551-0b7d-8446-5ca1-85bc937b2340.png">

<img width="500" src="https://qiita-image-store.s3.amazonaws.com/0/106267/158c1ca5-a69a-8e64-69ee-21c8dc31eafb.png">



#  1. Dockerイメージ作成

サンプルのダウンロード(2)

```bash
git clone https://github.com/asashiho/ood-handson.git
```


サンプルの構成(1)

```bash
$ ls ood-handson/
```

Dockerfile

```bash
$ vi ood-handson/v1.0/Dockerfile
```

Dockerイメージの作成

```bash
$ cd ood-handson/v1.0
$ docker build -t docker-sample:v1.0 .
```


Dockerイメージの確認

```bash
$ docker images
```


やってみよう

```bash
$ cd ~/ood-handson/v1.1
$ docker build -t docker-sample:v1.1 .
```

# 2.Dockerイメージ公開

プロジェクトIDの設定

```bash
$ export GCP_PROJECT_ID=<ご自身のプロジェクトID>　
$ echo $GCP_PROJECT_ID
```

Dockerイメージにtag設定

```bash
$ docker tag docker-sample:v1.0 gcr.io/$GCP_PROJECT_ID/docker-sample:v1.0
$ docker tag docker-sample:v1.1 gcr.io/$GCP_PROJECT_ID/docker-sample:v1.1
```

Dockerイメージの公開

```bash
$ gcloud docker -- push gcr.io/$GCP_PROJECT_ID/docker-sample:v1.0
$ gcloud docker -- push gcr.io/$GCP_PROJECT_ID/docker-sample:v1.1
```

Dockerイメージ公開の確認

```bash
$ gcloud docker -- search gcr.io/$GCP_PROJECT_ID
```

# 3. Docker実行環境の構築～仮想マシン1台構成の場合～

Docker実行環境構築

```bash
$ docker-machine create --driver google \
  --google-project $GCP_PROJECT_ID \
  --google-zone asia-northeast1-a \
  --google-machine-type n1-standard-1 \
  --google-machine-image https://www.googleapis.com/compute/v1/projects/ubuntu-os-cloud/global/images/ubuntu-1404-trusty-v20161109 \
  webserver
```
仮想マシンへのログイン

```bash
$ cat /etc/redhat-release
```


Google Cloud利用のための設定

```bash
$ export GCP_PROJECT_ID=<ご自身のプロジェクトID>
$ sudo gcloud components update
$ gcloud config set project $GCP_PROJECT_ID
```

Dockerイメージのダウンロード

```bash
$ sudo gcloud docker -- pull gcr.io/$GCP_PROJECT_ID/docker-sample:v1.0
$ sudo gcloud docker -- pull gcr.io/$GCP_PROJECT_ID/docker-sample:v1.1
```

Dockerイメージの確認

```bash
$ sudo docker images
```

# 4. コンテナの起動～仮想マシン1台構成の場合～

Dockerコンテナの起動

```bash
$ sudo docker run -it -p 80:80 --rm --name webserver gcr.io/$GCP_PROJECT_ID/docker-sample:v1.0
```

Dockerコンテナの動作確認

```bash
$ sudo docker run -it -p 80:80 --rm --name webserver gcr.io/$GCP_PROJECT_ID/docker-sample:v1.1
```

仮想マシンの削除

```bash
$ docker-machine stop webserver
$ docker-machine rm webserver
```

# 5. Docker実行環境の構築～クラスタ構成の場合～

クラスタ操作のための環境設定

```bash
$ cd ~/ood-handson/
$ gcloud container clusters get-credentials web-cluster --zone=asia-northeast1-a
$ kubectl get nodes
```

デプロイ設定ファイルの作成

```bash
$ vi deployment.yaml
```

コンテナの起動

```bash
$ kubectl create -f deployment.yaml 
$ kubectl get pods
```

サービス設定ファイルの作成

```bash
$ cat service.yaml
```

サービスの起動

```bash
$ kubectl create -f service.yaml 
$ kubectl get services
```


# 6. コンテナのアップデート～クラスタ構成の場合～

デプロイ設定ファイルの修正

```bash
$ kubectl edit deployment/web-container
```

アップデートの確認

```bash
$ kubectl describe deployment/web-container
```

クラスタの削除

```bash
$ kubectl delete service web-service 
$ kubectl delete deployment web-container
```

おつかれさまでした
