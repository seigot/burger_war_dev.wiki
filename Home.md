Welcome to the seigot/burger_war_dev wiki!

自由に編集して下さい

# 主要なリンク

- 自作Docker環境の構築手順: [README](https://github.com/seigot/burger_war_dev/blob/main/docker/mydocker/ubuntu/README.md) <br>
- 自作autotestの結果: [https://github.com/seigot/burger_war_autotest](https://github.com/seigot/burger_war_autotest)
- 自作Slack: [招待URL(1ヵ月有効、リンク切れてたら連絡ください)](https://join.slack.com/t/2020airace/shared_invite/zt-lo0k59kk-ImSAsIOokzaEoyV5n~Yypw)
- 前回大会のseigot/burger_warリポジトリ: [こちら](https://github.com/seigot/burger_war)
- 今回大会のseigot/burger_war_devの方: [こちら、メインプログラムが入っている](https://github.com/seigot/burger_war_dev)
- 今回大会のseigot/burger_war_kitの方: [こちら、autotest等のプログラムが入っている](https://github.com/seigot/burger_war_kit)

# 環境構築

[公式の環境構築手順](https://github.com/p-robotics-hub/burger_war_kit/blob/main/README.md)に加えて、おそらく以下を使っていく

```
# package
sudo apt-get install ros-melodic-dwa-local-planner
sudo apt-get install ros-melodic-global-planner
sudo apt install -y libarmadillo-dev libarmadillo8  # necessary to install obstacle_detector

# obstacle detector
cd $HOME/catkin_ws/src
git clone https://github.com/tysik/obstacle_detector.git
cd $HOME/catkin_ws
catkin build
source ~/catkin_ws/devel/setup.bash
```

# 直近やること
- 環境構築　　　　　　Docker/Host環境でとりあえず動かす。★やってるところ
- 前回コードの移植　 頑張る..
- 弱点対策　　　　　　autotest結果みて弱点を見付けるところから
- チーム名決め　　　 ネタ探し中
<br>
(自由に更新下さい!)

# Finally

enjoy!