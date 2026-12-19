## Hi, I'm Lijie Jiao 👋

南京大学软件工程本科生，关注 AI Agent、大模型推理和计算机系统。我喜欢把想法放到真实环境里验证，从编码智能体的工具审批，到移动机器人在实验室里追踪一颗网球。

### 项目精选

**[NJUSE Coding Agent](https://github.com/jlj25/AI4SE) · Python / FastAPI / WebSocket**

模型提出文件操作或 Shell 命令后，程序如何判断能否执行？我把路径检查、风险分级和人工审批放在工具调用前，用预设模型响应复现越界访问、执行失败和审批拒绝。  
[离线演示](https://github.com/jlj25/AI4SE#先看一次离线演示) · [演示脚本](https://github.com/jlj25/AI4SE/blob/main/demo/run_demo.py)

**[ROS 2 小球跟随机器人](https://github.com/jlj25/ROS2WheelTec) · Jetson Orin NX / YOLO11n / RGB-D**

实验室里的黄绿色物体会干扰网球的颜色识别。我在原有 HSV 检测器之外加入 YOLO11n，结合深度图估计球的位置，并在实车上验证了低速跟随。  
[中文说明](https://github.com/jlj25/ROS2WheelTec/blob/main/README_CN.md) · [实车测试记录](https://github.com/jlj25/ROS2WheelTec/blob/main/docs/UPDATE_NOTES_v0.3.0_zh-CN.md)

**[跃动空间](https://github.com/jlj25/Sports-Activity-Room/tree/master) · 微信小程序 / Node.js**

运动场馆预约小程序，支持场馆搜索、筛选、收藏和预约。[查看小程序页面](https://github.com/jlj25/Sports-Activity-Room/tree/master/miniprogram/pages) · [查看后端接口](https://github.com/jlj25/Sports-Activity-Room/blob/master/backend/app.js)

### 近期关注

- **大模型推理** · 在 SGLang 上对比不同并发下的输出吞吐量，研究 MoE 算子优化如何影响端到端性能。
- **系统调度** · 在 eTran 项目中研究网络负载如何影响 CPU 分配，以及共享核心对吞吐量和尾延迟的影响。
