# 目录
1. [启动前接线](https://github.com/roso-lab/dayun-project/wiki/airsbot.md/_edit#%E5%90%AF%E5%8A%A8%E5%89%8D%E6%8E%A5%E7%BA%BF)
    - [供电](https://github.com/roso-lab/dayun-project/wiki/airsbot.md/_edit#%E4%BE%9B%E7%94%B5)
    - [有线连接](https://github.com/roso-lab/dayun-project/wiki/airsbot.md/_edit#%E6%9C%89%E7%BA%BF%E8%BF%9E%E6%8E%A5)
2. [启动](https://github.com/roso-lab/dayun-project/wiki/airsbot.md/_edit#%E5%90%AF%E5%8A%A8)
3. [充电](https://github.com/roso-lab/dayun-project/wiki/airsbot.md/_edit#%E5%85%85%E7%94%B5)
4. [设备及运行说明](https://github.com/roso-lab/dayun-project/wiki/airsbot.md/_edit#%E8%AE%BE%E5%A4%87%E5%8F%8A%E8%BF%90%E8%A1%8C%E8%AF%B4%E6%98%8E)
    - [车机（内部）](https://github.com/roso-lab/dayun-project/wiki/airsbot.md/_edit#%E8%BD%A6%E6%9C%BA%E5%86%85%E9%83%A8)
    - [共生无界Jetson算力盒子](https://github.com/roso-lab/dayun-project/wiki/airsbot.md/_edit#%E5%85%B1%E7%94%9F%E6%97%A0%E7%95%8CJetson%E7%AE%97%E5%8A%9B%E7%9B%92%E5%AD%90)
    - [MetaCam感知塔](https://github.com/roso-lab/dayun-project/wiki/airsbot.md/_edit#MetaCam%E6%84%9F%E7%9F%A5%E5%A1%94)
5. [通过 LLM 发布 ROS 命令](https://github.com/roso-lab/dayun-project/wiki/airsbot.md/_edit#%E9%80%9A%E8%BF%87-LLM-%E5%8F%91%E5%B8%83-ROS-%E5%91%BD%E4%BB%A4)


***

# 启动前接线
![image](https://github.com/user-attachments/assets/a4d89cb2-7407-4ecf-b273-736464783c58)
## 供电
- **降压器**（图中红色框）将无人车的供电电压转换到合适的电压等级。
    - 一端分为两个输出，分别供电给**路由器**和**算力盒子**。
    - 另一端连接到**感知塔**（图中红色线标记的连接）。
## 有线连接
- 确保**三个设备**均通过有线连接到路由器，确保处于同一局域网内。
![image](https://github.com/user-attachments/assets/2c07785d-0f15-4dc5-a522-2773c0976609)
    - **白色网线**连接内部车机。
    - **蓝色网线**连接感知塔。
    - **黄色网线**连接算力盒子。


***


# 启动
接好线后，按车上的启动按钮即可一键启动三个设备，一段时间后路由器有多行蓝灯亮起，如没有请移到网络信号良好开阔地或重启。

# 充电

**电量提示**：无人车红灯闪烁表示电量不足，无法进行遥控操作。静态调试时请确保电源线连接，以防电量不足导致断电。

**充电槽位置**：在小车左前轮后方。
![_cgi-bin_mmwebwx-bin_webwxgetmsgimg__ MsgID=2025491774189584253 skey=@crypt_6503b649_d27cdde26e4313da57bee6a9ec4ecd31 mmweb_appid=wx_webfilehelper](https://github.com/user-attachments/assets/fde6f6a9-6555-4724-b9ce-776e19a9a7b6)

**GX16插头**：手指放在电源线的上下凹陷处，使大三角朝下垂直地面插入，确保正确方向连接。
![_cgi-bin_mmwebwx-bin_webwxgetmsgimg__ MsgID=4421314920777746349 skey=@crypt_6503b649_d27cdde26e4313da57bee6a9ec4ecd31 mmweb_appid=wx_webfilehelper](https://github.com/user-attachments/assets/531883d2-56bb-473e-8492-f29124dea2c0)

**充电状态指示**：小车前灯全灭表示正在充电。
![8744b0c8317987112303b67fb4dcddc](https://github.com/user-attachments/assets/d782042f-2e36-4d64-9f8c-1e546eda2f20)

# 设备及运行说明
## 车机（内部）
- 负责**底盘控制**和**运动控制**，作为下位机为算力盒子提供传感器数据。

- **启动步骤：**
```
# 启动不需要进行额外操作，默认自动启动脚本 agv_start.sh 和 test_agv.sh，如果没启动自行运行
./start_nav.sh
./agv_start.sh
```
- 启动后会自动打开两个终端，运行以上脚本，请勿关闭，保持后台运行以支持底盘和导航功能（如下图）。
![image](https://github.com/user-attachments/assets/dd6ab21b-bebb-4776-809c-7b4328b5d29c)


***


## 共生无界Jetson算力盒子
- 算力盒子运行大模型和视觉识别算法，作为上位机为传感数据提供算力支持。

### 正视图
![59e3e7c2afc5a22809bb0f3772348c1](https://github.com/user-attachments/assets/40e31248-a72a-43a7-97ec-45fb19e83082)

### 侧视图
![9bc3bef6a58c8990320759d08e429b4](https://github.com/user-attachments/assets/9523d55f-178a-417f-811e-f83c0ac390a1)

### 俯视图
![d335c9827f703373f99549472f615b3](https://github.com/user-attachments/assets/b899d897-72e8-4caa-8a5e-eca2ad98cce9)

- **启动步骤：**
1. **鱼眼Camera去畸变 + YOLO视觉检测**
```
# 打开终端查看话题列表
ros2 topic list

# 激活环境
cd ros2_ws
source install/setup.bash

# 运行YOLO视觉识别节点
ros2 run image_processor image_process
# 运行目标跟踪
ros2 run target_tracker tracking
```

2. **坐标转换（相机坐标到世界坐标）**
```
# 激活环境
cd ros2_ws
source install/setup.bash

# 运行坐标转换节点
ros2 run test_node test_node
```


***


## MetaCam感知塔
- 感知塔收集点云和图像等数据，支持扫描建图功能。

### 正视图
![感知塔正面](https://github.com/user-attachments/assets/8bdd192e-22ef-4edb-8f27-bb7f58598bdf)

### 侧视图
![感知塔侧面](https://github.com/user-attachments/assets/aaf5901a-f7a6-4699-b9c9-e3c21c46a4f3)

### 俯视图
![image](https://github.com/user-attachments/assets/33a45f94-640c-4c22-a315-c95f5ad8eb05)

- **启动步骤：**
1. **查看ros2环境初始化是否成功**
```
ros2 topic list
```
![image](https://github.com/user-attachments/assets/3af6e180-3273-41e0-a75d-652819ce4e77)
- 如果感知塔的 ROS2 话题未被列出，可能是感知塔上电顺序不对，请尝试重启或重新连接感知塔电源线。

2. **使用ROS1建图**
```
# 连接到感知塔
ssh skyland@192.168.3.102

# source ROS1 环境（非常重要）
source /opt/ros/melodic/setup.bash

# 启动扫描服务（感知塔绿灯亮起）
rosservice call /service_api/start_mapping

# 开启成功有如下字样
skyland@TITA-TW09274100:~$ rosservice call /service_api/start_mapping
success: True
message: "request call all services successfully!"
```
- **停止建图：调用以下命令停止扫描和图像数据获取，感知塔**蓝灯**亮起**
```
rosservice call /service_api/stop_mapping
```

3. **录制点云数据**
```
# 开启另一个终端
ssh skyland@192.168.3.102
# 重新source成ros1环境（非常重要）
source /opt/ros/melodic/setup.bash
cd map_create
# 如果需要修改代码自行编译（catkin_make）
source devel/setup.bash

# 开始录制点云建图
roslaunch map_create map_create.launch
```
4. **接收点云命令**
```
# 切换至感知塔 /home/skyland/pcd_file 并运行接收点云命令
cd pcd_file
rosrun pcl_ros pointcloud_to_pcd input:=/map_record_pub

# 出现如下字样，说明正在监听话题发布点云
skyland@TITA-TW09274100:~/pcd_file$ rosrun pcl_ros pointcloud_to_pcd input:=/map_record_pub
[ INFO] [1646841052.727726496]: Saving as ASCII PCD
[ INFO] [1646841052.764244416]: Listening for incoming data on topic /map_record_pub
```

4. **数据传输与可视化**
- 使用 `scp` 命令将生成的 PCD 文件传输到算力盒子：
```
scp -r ./XXX.pcd gs@192.168.3.244:/home/gs/test_code
```

- 在算力盒子上运行 `visualize.py` 可视化脚本（需更改文件路径）。
```
python visualize.py
```

- 画出栅格图
......


### 示例
![image](https://github.com/user-attachments/assets/4b785453-a0ba-46fe-a6bc-fcad41610d8c)
![image](https://github.com/user-attachments/assets/a6ff7630-ecc6-485f-9feb-b729813fd0ef)
![image](https://github.com/user-attachments/assets/1df16292-2532-4ea4-8293-2e57b874d621)

## 通过llm发布ros命令
### 运行robot_run.py
- **运行环境**：在盒子中，系统Python环境（非conda环境）
- **步骤：**
```
cd projects/py_proj/dayun_cont

# 确保车机上已启动 agv_start.sh 和 start_nav.sh
python3 robot_run.py
```

运行成功界面如下

![image](https://github.com/user-attachments/assets/3fe6a7ab-2fa2-4466-9d05-7c5460b2e3c3)


### 运行llm_node.py
```
# 脚本与robot_run.py在同一个目录
cd projects/py_proj/dayun_cont

1. 添加环境变量（必须，避免运行时报错）
export SOCKS_SERVER=127.0.0.1:7890
export all_proxy=socks5://$SOCKS_SERVER

2. 启动
python llm_node.py
```
运行成功界面如下，此时小车往y方向走1m（向左前方转了一米）
![image](https://github.com/user-attachments/assets/7eb99abc-9d26-4ba6-b71d-4e74efd3c092)
