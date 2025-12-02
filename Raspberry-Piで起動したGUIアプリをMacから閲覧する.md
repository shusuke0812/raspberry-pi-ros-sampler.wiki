# MacbookからSSHでRaspberry Piに接続し、GUIアプリを閲覧する方法

## 背景
ROS2のturtlesim_nodeをRaspberry Pi(Ubuntu)にインストールし、`ros2 run turtlesim turtlesim_node`を実行するとFig.1のようなGUIアプリが立ち上がる. しかし、MacbookからSSHでRaspberry Piに接続して`ros2 run`を実行した場合はエラーとなりnodeが起動しない.

```bash
# エラーメッセージ
qt.qpa.xcb: could not connect to display
```

**参考**
- [turtlesim install](https://docs.ros.org/en/jazzy/Tutorials/Beginner-CLI-Tools/Introducing-Turtlesim/Introducing-Turtlesim.html#install-turtlesim)
- [CallService チュートリアル](https://docs.ros.org/en/jazzy/Tutorials/Beginner-CLI-Tools/Understanding-ROS2-Services/Understanding-ROS2-Services.html)

<img width="460" src="https://github.com/user-attachments/assets/4d276676-ab9c-446e-94fe-65583b6b4524" />

Fig.1


## 解決策
1. VNCでRaspberry Piに接続する（未調査）
2. X Window Systemを使用する

今回はNo.2を使う

## X Window System
Ubuntuで動くGUIアプリの画面をMacbookのXサーバーに転送して描画する方法（X11 Forwarding）.

### Macbookの設定

Macbookにxquartzをインストールする

```bash
$ brew install --cask xquartz
```

Macbookを再起動し、`echo $DISPLAY`を実行して環境変数が設定されていればOK.

### Raspberry Piの設定

sshd_configの値を修正

```bash
$ vim /etc/ssh/sshd_config

X11Forwarding yes # yesにする
```

### SSH接続してros2 runを実行する

```bash
# -X をつけて実行
$ ssh -X username@ubuntu-ip
$ ros2 run turtlesim turtlesim_node
```

Fig.2のようなウインドウが表示されればOK.

<img width="460" src="https://github.com/user-attachments/assets/b9682e59-ac33-4af4-a000-3107d113bbfe" />

Fig.2
