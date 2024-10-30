# 可扩展安全的多智能体运动规划算法

## 算法简介
本算法旨在解决在存在丰富障碍物、高维非线性、非完整动力学、作用限制和干扰的情况下，多智能体安全运动规划问题。

## 输入
- **工作空间 (W)**：智能体移动的区域，可以是二维或三维空间。
- **障碍物 (O)**：工作空间中不可穿越的障碍物集合。
- **智能体集合 (A)**：包含多个智能体，每个智能体都有自己的状态空间、输入空间、干扰空间、动态函数和几何形状。
- **初始位置集合 (X_init)**：每个智能体的起始位置。
- **目标位置集合 (X_goal)**：每个智能体期望到达的位置。

输入的通讯 (TCP或者UDP) 
```python
server_socket = socket.socket(socket.AF_INET, socket.SOCK_STREAM)   #暂定TCP
server_socket.bind(('127.0.0.1', 64001))   #本机测试
server_socket.listen(1)
```python

数据格式 平面位置坐标，需要平面上的XY坐标值，不需要Z值（距离平面的高度值）。
```python
agent1_position = [35,  55]  # 示例坐标
agent2_position = [50, 55]
agent3_position = [6,  6.5]
agent4_position = [10, 2]  # 示例坐标
agent5_position = [30,  4]
agent6_position = [50,  6]
agent7_position = [15, 20]  # 示例坐标
agent8_position = [34, 6]
agent9_position = [56, 5]
agent10_position = [10, 20]  # 示例坐标

positions_data = f"{agent1_position}:{agent2_position}:{agent3_position}:{agent4_position}:{agent5_position}:{agent6_position}:{agent7_position}:{agent8_position}:{agent9_position}:{agent10_position}"
# 发送数据
client_socket.sendall(positions_data.encode('utf-8'))


## 输出
- **控制输入 (u1, ..., uN)**：为每个智能体生成的控制输入序列，确保所有智能体能够安全地从初始位置移动到目标位置，同时避免与其他智能体和障碍物发生碰撞。

输出的通讯与数据格式  输出与输入相识，通信只需要换一个端口号就可以了。

## 输入的通讯 (TCP或者UDP)

```python
server_socket = socket.socket(socket.AF_INET, socket.SOCK_STREAM)   #暂定TCP
server_socket.bind(('127.0.0.1', 64001))   #本机测试
server_socket.listen(1)

数据格式 平面位置坐标，需要平面上的XY坐标值，不需要Z值（距离平面的高度值）。

## 算法核心
算法通过寻找每个智能体的分段线性路径，并利用优先级搜索协调智能体间的运动，以满足避碰和避障的要求。

## 结论
S2M2算法能够快速有效地为具有高维非线性动力学和有界干扰的智能体模型生成安全计划，同时在预处理时间上大大减少。