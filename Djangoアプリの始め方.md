参考：([djangogirlsチュートリアル](https://tutorial.djangogirls.org/ja/))

## セットアップ
* Pythonのインストール(バージョン確認)

　　`$ python3 --version`

* 仮想環境の構築

　　`python3 -m venv myvenv`(作業ディレクトリにて)

* 仮想環境の実行

　　`$ source myvenv/bin/activate`

* pip(Pythonのパッケージ管理ツール)がインストールされているか確認

　　`(myvenv) ~$ python -m pip install --upgrade pip`

* Djangoを(requirementsファイルによって)インストールする

　　1.作業ディレクトリにrequirements.txtを作成。

　　2.下記コードを追加

　　　`Django~=2.2.4` 

　　3.`pip install -r requirements.txt`

## プロジェクトとアプリケーションの作成

* プロジェクトの作成

　　`(myvenv) ~/<作業ディレクトリ>$ django-admin startproject <プロジェクト名> .`

* アプリケーションの作成

　　`(myvenv) ~/djangogirls$ python manage.py startapp <アプリケーション名>`


