# 启动前接线
![image](https://github.com/user-attachments/assets/a4d89cb2-7407-4ecf-b273-736464783c58)
## 供电
降压器（图中红色框）转换无人车供电电压，其中一端一分为二分别给路由器和盒子供电，另一端连接感知塔（图中红色画线）

## 有线连接
确保三个设备有线连接路由器，在同一组网，图中白色网线连接内部车机，蓝色为感知塔，黄色为盒子。
![image](https://github.com/user-attachments/assets/2c07785d-0f15-4dc5-a522-2773c0976609)

# 启动
接好线后，按车上的启动按钮即可一键启动三个设备，一段时间后路由器有多行蓝灯亮起，如没有请移到网络信号良好开阔地或重启。

# 充电
无人车红灯闪烁说明电量不足，无法遥控。

GX16插头：手指上下放在电源线凹陷处，大三角在下垂直地面插入（如图），只能以一种方向插入，将电源线接入无人车中。
![_cgi-bin_mmwebwx-bin_webwxgetmsgimg__ MsgID=4421314920777746349 skey=@crypt_6503b649_d27cdde26e4313da57bee6a9ec4ecd31 mmweb_appid=wx_webfilehelper](https://github.com/user-attachments/assets/531883d2-56bb-473e-8492-f29124dea2c0)

充电槽口：小车左前轮后方
![_cgi-bin_mmwebwx-bin_webwxgetmsgimg__ MsgID=2025491774189584253 skey=@crypt_6503b649_d27cdde26e4313da57bee6a9ec4ecd31 mmweb_appid=wx_webfilehelper](https://github.com/user-attachments/assets/fde6f6a9-6555-4724-b9ce-776e19a9a7b6)

充电时小车前灯全灭，如下图。
![8744b0c8317987112303b67fb4dcddc](https://github.com/user-attachments/assets/d782042f-2e36-4d64-9f8c-1e546eda2f20)


# 设备及运行说明
## 车机（内部）
车机运行底盘和运动控制程序，作为下位机为算力盒子提供传感器数据。

```
# 启动不需要进行额外操作（开机自动启动目录下agv_start.sh和test_agv.sh），如果没启动自行运行.
./start_nav.sh
./agv_start.sh
```

启动后会出现两个终端，自动运行.sh程序，如下（勿关闭！请保持后台运行，底盘和导航功能需要一直保持开启）
![image](https://github.com/user-attachments/assets/dd6ab21b-bebb-4776-809c-7b4328b5d29c)


## 共生无界Jetson算力盒子
盒子运行大模型和视觉识别算法，作为上位机为处理数据提供算力。

### 正视图
![59e3e7c2afc5a22809bb0f3772348c1](https://github.com/user-attachments/assets/40e31248-a72a-43a7-97ec-45fb19e83082)

### 侧视图
![9bc3bef6a58c8990320759d08e429b4](https://github.com/user-attachments/assets/9523d55f-178a-417f-811e-f83c0ac390a1)

### 俯视图
![d335c9827f703373f99549472f615b3](https://github.com/user-attachments/assets/b899d897-72e8-4caa-8a5e-eca2ad98cce9)

### 鱼眼Camera去畸变+YOLO视觉识别
```
# 打开终端查看话题
ros2 topic list

# 激活局部环境
cd ros2_ws
source install/setup.bash

# Run the Node

# YOLO视觉识别
ros2 run image_processor image_process
# YOLO DeepSort输出检测框和轨迹
ros run target_tracker tracking

# 查看及测试Topic状态
ros2 topic info $TOPIC_NAME
ros2 topic echo $TOPIC_NAME
```

### 坐标转换:相机坐标到世界坐标
```
# 激活局部环境
cd ros2_ws/
source install/setup.bash

# Run the Node

#坐标转换
ros2 run test_node test_node
```

## MetaCam感知塔
感知塔作为无人车的眼睛，收集点云和图像数据，提供扫描建图功能。

### 正视图
![感知塔正面](https://github.com/user-attachments/assets/8bdd192e-22ef-4edb-8f27-bb7f58598bdf)

### 侧视图
![感知塔侧面](https://github.com/user-attachments/assets/aaf5901a-f7a6-4699-b9c9-e3c21c46a4f3)

### 俯视图
![image](https://github.com/user-attachments/assets/33a45f94-640c-4c22-a315-c95f5ad8eb05)

```
# 查看ros2环境初始化是否成功
ros2 topic list
```

![image](https://github.com/user-attachments/assets/3af6e180-3273-41e0-a75d-652819ce4e77)

如果感知塔的话题没被列出，可能是感知塔上电顺序不对，需要按按钮重启/拔掉连接感知塔的黑色电源线（一般不会发生，上电顺序影响ROS2话题通信）


### 感知塔使用ROS1建图
```
# 开启一个终端
ssh skyland@192.168.3.102
# source ros1 env（非常重要）
source /opt/ros/melodic/setup.bash

# 启动扫描service，启动后感知塔亮绿灯
rosservice call /service_api/start_mapping
# 开启成功有如下字样
skyland@TITA-TW09274100:~$ rosservice call /service_api/start_mapping
success: True
message: "request call all services successfully!"

# 开启扫描后，关闭建图和摄像头获取图像时，call下列service，此时感知塔亮蓝灯
rosservice call /service_api/stop_mapping

# 进入pcd_file运行接收点云数据命令
cd pcd_file
rosrun pcl_ros pointcloud_to_pcd input:=/map_record_pub

# 出现如下字样，说明正在监听话题发布点云
skyland@TITA-TW09274100:~/pcd_file$ rosrun pcl_ros pointcloud_to_pcd input:=/map_record_pub
[ INFO] [1646841052.727726496]: Saving as ASCII PCD
[ INFO] [1646841052.764244416]: Listening for incoming data on topic /map_record_pub


# 开启另一个终端
ssh skyland@192.168.3.102
# 重新source成ros1环境（非常重要）
source /opt/ros/melodic/setup.bash
cd map_create
# 如果需要修改代码自行编译（catkin_make）
source devel/setup.bash

# 开始录制点云
roslaunch map_create map_create.launch

# 通过scp命令将pcd文件传给盒子
scp -r ./XXX.pcd gs@192.168.3.244:/home/gs/test_code

# 在盒子的终端运行可视化脚本，运行前更改文件路径
python visualize.py

# 画出栅格图
......
```

### 示例
![image](https://github.com/user-attachments/assets/4b785453-a0ba-46fe-a6bc-fcad41610d8c)
![image](https://github.com/user-attachments/assets/a6ff7630-ecc6-485f-9feb-b729813fd0ef)
![image](https://github.com/user-attachments/assets/1df16292-2532-4ea4-8293-2e57b874d621)

## 通过llm发布ros命令
运行设备：盒子
Python环境：系统环境（不是conda）

### 运行robot_run.py
```
cd projects/py_proj/dayun_cont

# 运行robot_run.py前，保证车机上已经提前启动agv_start.sh和start_nav.sh
python3 robot_run.py
```
成功运行界面
![image](https://github.com/user-attachments/assets/3fe6a7ab-2fa2-4466-9d05-7c5460b2e3c3)


### 运行llm_node.py
```
# 同一个目录中，cd projects/py_proj/dayun_cont

# 添加环境变量（必须，避免运行时报错）
export SOCKS_SERVER=127.0.0.1:7890
export all_proxy=socks5://$SOCKS_SERVER

python llm_node.py
```
运行成功界面如下，此时小车往y方向走1m（向左前方转了一米）
![image](https://github.com/user-attachments/assets/7eb99abc-9d26-4ba6-b71d-4e74efd3c092)
