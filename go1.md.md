# 启动宇树Go1机器狗

## 启动前
1. **使用官方APP或遥控器遥控**

- 在手机或平板上下载Unitree Go1 遥控APP（https://www.unitree.com/cn/app/go1）

2. **检查工作**
- 确保机器狗的电池电量充足且已装配。

- 确保机器狗四肢八个点位着地（非常重要），等待约一分钟启动时自动站立，注意保持距离。
![2](https://github.com/user-attachments/assets/38d536ab-f859-4f8c-9919-7cea685ada98)

3. **网络结构**
- 外部（狗机、感知塔、路由器）
    - go1本体狗机（以下称狗机）通过USB扩展坞的网口接路由器。
    - 感知塔的网口接到狗机自带的网口。
    ![image](https://github.com/user-attachments/assets/e91f1af2-23a5-47ba-8c97-4d5fa4ff1a08)

- 内部（狗机、摄像头、树莓派等）
![image](https://github.com/user-attachments/assets/51e21b20-b2ec-4e28-a4a7-2ea1b363e1ba)



***


## 启动步骤
1. **Go1启动**
- 打开电源开关，先短按再长按（开关机相同）
- 通过专用的遥控器或手机/平板连接Wifi: Unitree_GoXXXXX，密码8个0。
- 启动APP，界面中点击机器视觉，调至行走（调试用：**阻尼**模式）模式。
- 右上角呼出虚拟摇杆，左遥杆控制平移，右摇杆控制方向。

2. **连接狗机**
- 在设备连接Unitree WiFi后进行ssh连接。

```
ssh unitree@192.168.123.15
password: 123
```

3. **连接感知塔**
```
ssh skyland@192.168.123.99
password: (一个空格)
```

## walk_goals.py平移运动脚本运行
- 运行脚本后，感知塔指示灯由蓝色变绿色，说明扫描功能启动（/record_fsm_node/start服务成功调用），此时设备和感知塔的ROS通信建立。
```
ssh unitree@192.168.123.15
password: 123
cd ~/unitree_legged_sdk-go1/example_py
python3 walk_goals.py
```