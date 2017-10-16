# これは何か
NECST の開発/動作試験などを行うために、NECST Server をセットアップする手順をまとめる。

# 概要
インストールするものは以下の通り
- Ubuntu 16.04 LTS
- anaconda3-4.4.0 (python 3.6.1)
- ROS (kinetic)

# 手順
## 1. インストールメディアの取得
- [Ubuntu 公式ページ](https://www.ubuntu.com/) へアクセスし、ISO ファイルを取得します
  - version : 16.04 LTS
  - type : Server

## 2. OS のインストール
- DVD ドライブを接続し、メディアを入れて起動する
  - EFI Shell が起動した場合 :  exit[enter]
- 何を起動するか選択する画面
  - "Install Ubuntu Server" を選択
- Select a Language : 
  - "English - English" を選択
- Select your location : 
  - "United States" を選択
- Configure the keyboard
  - Detect keyboard layout?  --  "no" を選択
  - "Japanese - Japanese" を選択
- Configure the network :
  - Hostname -- "necst1" を入力 (適切に変えてください)
- Set up users and passwords :
  - Full name -- necst
  - Username -- necst
  - password -- (パスワードを入れてください)
- Encript your home directory?  -- "no"
- Configure the clock :
  - Time zone -- (default を設定 : あとで UTC を選択するので何でも良い)
- Partition disks :
  - method -- "Guided - use entire disk and set up LVM"
- UEFI でインストールしますか？ -- yes
- write the changes to disks?  -- yes
- install が開始されるのでしばらく待ちます
- Configure the package manager :
  - HTTP proxy  --  (空欄)
- Configureing tasksel :
  - "No automatic updates"  を選択
- Software selection : 
  - "Manual package selection" を選択
- install が完了し、reboot されます

## 3. 環境のセットアップ
- ログインします (necst / パスワード)
- apt-get のリポジトリを近所に変更
  - 日本のリポジトリにします
  - `sudo sed -i.bak -e "s%http://[^ ]\+%http://ftp.jaist.ac.jp/pub/Linux/ubuntu/%g" /etc/apt/sources.list`
- パッケージの更新
  - `sudo apt-get update`
  - `sudo apt-get upgrade -y`
- emacs のインストール
  - 好みのエディタをインストールしておきます
  - `sudo apt-get emacs -y`
- ネットワーク設定
  - 設定確認 :  `ip a`
  - 設定を変更 :  `sudo emacs /etc/nerwork/interfaces`
  - 再起動して反映させます :  `sudo reboot`
- ssh をインストール
  - リモートでログインするために ssh を最初に起動します
  - `sudo apt-get install openssh-server`
- 時計の設定
  - timezone を UTC へ変更 :  `sudo timedatectl set-timezone UTC`
  - timezone の確認 :  `timedatectl`
  - NTP を設定
    - インストール :  `sudo apt-get install ntp -y`
    - 設定ファイルを編集 :  `sudo emacs /etc/ntp.conf`
      - pool から始まる行をコメントアウト
      - 適切な NTP サーバーを設定 (例: server ntp.nict.jp)
    - 設定の反映 :  `sudo systemctl restart ntp`
    - 確認 :  `ntpq -p`
- GUI の設定
  - GUI 環境のインストール
    - `sudo apt-get install ubuntu-desktop -y`
    - `sudo apt-get install gnome-session-flashback -y`
  - VNC のインストール
    - インストール :  `sudo apt-get install vnc4server -y`
    - 一度起動して、設定ファイルを生成させる : 
      - `vncserver :10`
      - `vncserver -kill :10`
    - 設定ファイルを編集 :  `emacs ~/.vnc/xstartup`
      - 設定例 : [xstartup file for Ubuntu 16.04](https://gist.github.com/ars096/5c6fae3bd1547a83d8e9c3b27db10c08)
- Python 関連パッケージのインストール
  - sudo apt-get install -y make build-essential openssl　\\\
  libssl-dev zlib1g-dev libbz2-dev wget curl llvm libreadline-dev　\\\
  libsqlite3-dev libncurses5-dev libncursesw5-dev libpng-dev
- ROS 関連パッケージのインストール
  - リポジトリの追加
    - `sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu $(lsb_release -sc) main" > /etc/apt/sources.list.d/ros-latest.list'`
    - `sudo apt-key adv --keyserver hkp://ha.pool.sks-keyservers.net:80 --recv-key 421C365BD9FF1F717815A3895523BAEEB01FA116`
  - ROS のインストール
    - `sudo apt-get update`
    - `sudo apt-get install ros-kinetic-desktop-full`
    - `sudo rosdep init`


- ユーザーの作成
  - amigos ユーザーを作ります
  - 以降、作業は、amigos ユーザーで実施
  - `sudo adduser amigos`
    - パスワードを入力して設定

## 4. python のインストール
(amigos で実施)
- pyenv のインストール
  - `git clone git://github.com/yyuu/pyenv.git ~/.pyenv`
  - `git clone https://github.com/yyuu/pyenv-pip-rehash.git ~/.pyenv/plugins/pyenv-pip-rehash`
  - `echo 'export PYENV_ROOT="$HOME/.pyenv"' >> ~/.bashrc`
  - `echo 'export PATH="$PYENV_ROOT/bin:$PATH"' >> ~/.bashrc`
  - `echo 'eval "$(pyenv init -)"' >> ~/.bashrc`
  - `source ~/.bashrc`
- anaconda のインストール
  - `pyenv install anaconda3-4.4.0`
  - `pyenv global anaconda3-4.4.0`
  - `python -V`
    - Python 3.6.1 :: Anaconda 4.4.0 (64-bit)
- 関連モジュールのインストール
  - `pip install aplpy`
  - `pip install reproject`
  - `pip install astroquery`
  - `pip install wcsaxes`


## 5. ROS の設定
(amigos で実行)
- ROS を登録
  - `echo "source /opt/ros/kinetic/setup.bash" >> ~/.bashrc`
  - `source ~/.bashrc`
- 起動
  - `rosdep update`
  - `roscore`
    - 起動確認後、Ctrl+C で終了
- 必要となる python モジュールのインストール
  - `pip install rospkg`
  - `pip install catkin_pkg`
  - `pip install empy`

## 6. NECST のインストール
(amigos で実行)
- 最新版のインストール
  - `git clone https://github.com/nanten2/necst-ros.git ~/ros/src/necst`
- セットアップ
  - `cd ~/ros/src`
  - `catkin_init_workspace`
  - `cd ~/ros`
  - `catkin_make`
- 動作確認
  - 端末1 :  `roscore`
  - 端末2 :  `python ~/necst/test/****.py`


## その他
- .netrc
  - machine github.com
  - login USERNAME
  - password PASSWORD


# v2
## 3. 環境のセットアップ
ログインします (necst / パスワード)

### 3.0 setup スクリプトを取得します
- `mkdir ~/git`
- `git clone https://github.com/nanten2/necst.git ~/git/necst`

以降は、setup スクリプトを順番に実行して行きます
- `cd ~/git/necst/setup_scripts`

### 3.1 リポジトリの設定、アップデートの適用
`bash 01_add_jp-rep_and_upgrade.sh`
- update/upgrade されたことを確認します
  - `sudo apt-get update`  (出てくる URL が ftp.jaist.ac.jp となっていることを確認します)
  - `sudo apt-get upgrade`  (更新済みなので、すぐに終わるはずです)

### 3.2 SSH サーバーとテキストエディタのインストール
`bash 02_install_ssh_and_editor.sh`
- SSH サーバーが起動したことを確認します :: `ssh localhost`
- 以降、SSH ログイン可能です

### 3.3 時計の設定
`bash 03_set_timezone_utc_and_install_ntp.sh`
- UTC に設定されているか確認 :: `timedatectl`
- NTP サーバーへの接続状況を確認 :: `ntpq -p`

### 3.4 python 関連パッケージのインストール
`bash 04_install_python.py`

### 3.5 ROS のインストール
`bash 05_install_ros.py`

### 3.6 GUI のインストール
`bash 05_install_gui.py`
- VNC のログインパスワードを設定するように言われるので、パスワードを入力

### 3.7 その他の設定

### 3.7.1 IP アドレスの設定
- 設定の確認 :: `ip a`
  - [実行結果の例](https://gist.github.com/ars096/eacf1b925c9e4d3aeb6d29243adfdd2b#file-gistfile1-txt)
 (インターフェース名 : enp0s31f6)
- IP アドレスなどを設定
  - /etc/network/interfaces を編集します :: `sudo emacs /etc/network/interfaces`
  - 参考: [~/git/necst/config/etc-network-interfaces.nagoya](https://github.com/nanten2/necst/blob/master/config/etc-network-interfaces.nagoya) 
  - 注意: インターフェース名は、`ip a` で調べたものと一致させます
- 計算機を再起動し、設定を反映
  - `sudo reboot`

### 3.7.2 ユーザーの追加
amigos ユーザーを作ります
- `sudo adduser amigos`
  - パスワードを入力して設定


## 4. NECST のインストール
amigos でログインします

### 4.0 setup スクリプトを取得します
- `mkdir ~/git`
- `git clone https://github.com/nanten2/necst.git ~/git/necst`

以降は、setup スクリプトを順番に実行して行きます
- `cd ~/git/necst/setup_scripts`


### 4.1 amigos アカウントの設定
`bash 11_setup_account.py`
- VNC のログインパスワードを設定するように言われるので、パスワードを入力


### 4.2 python / anaconda をインストール
`bash 12_install_anaconda.py`


### 4.3 NECST をセットアップ
`bash 13_setup_necst.py`


## 5. 開発者のためのセットアップ

### 5.1 git の設定
git にユーザー情報を登録します
- `git config --global user.email "xxx@a.phys.nagoya-u.ac.jp"`
- `git config --global user.name "Name"

ユーザー名とパスワードを登録しておくと便利です
- Github にログインし、Setting ページから、Developer settings / Personal access tokens へ進み、Generate new token を押してtokenを発行する
- ~/.netrc というファイルを作って、次のように編集
  - `machine github.com`
  - `login {githubのusername}`
  - `password {生成した token}`



