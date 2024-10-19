# 设备
## 车机（内部）
车机运行底盘和运动控制程序，作为下位机为算力盒子提供传感器数据。

## 共生无界Jetson算力盒子
盒子运行大模型和视觉识别算法，作为上位机为处理数据提供算力。

`# 打开终端查看话题`
`ros2 topic list`
`cd ros2_ws`
`source install/setup.bash`
`# Run the Node`
`ros2 run image_processor image_process`
`# 查看及测试Topic状态`
`ros2 topic info $TOPIC_NAME`
`ros2 topic echo $TOPIC_NAME`


正视图
![59e3e7c2afc5a22809bb0f3772348c1](https://github.com/user-attachments/assets/40e31248-a72a-43a7-97ec-45fb19e83082)

侧视图
![9bc3bef6a58c8990320759d08e429b4](https://github.com/user-attachments/assets/9523d55f-178a-417f-811e-f83c0ac390a1)

俯视图
![d335c9827f703373f99549472f615b3](https://github.com/user-attachments/assets/b899d897-72e8-4caa-8a5e-eca2ad98cce9)

## MetaCam感知塔
感知塔作为无人车的眼睛，收集点云和图像数据，提供扫描建图功能。

正视图
![感知塔正面](https://github.com/user-attachments/assets/8bdd192e-22ef-4edb-8f27-bb7f58598bdf)

侧视图
![感知塔侧面](https://github.com/user-attachments/assets/aaf5901a-f7a6-4699-b9c9-e3c21c46a4f3)

俯视图
![image](https://github.com/user-attachments/assets/33a45f94-640c-4c22-a315-c95f5ad8eb05)
