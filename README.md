# Gomoku AI：基于 AlphaZero 的五子棋人机对弈系统

![Python](https://img.shields.io/badge/Python-3.8%2B-blue)
![PyTorch](https://img.shields.io/badge/PyTorch-CPU_Only-orange)
![Flask](https://img.shields.io/badge/Flask-Web_Framework-lightgrey)

本项目旨在构建一个可自我进化的五子棋（Gomoku）人工智能系统，采用 AlphaZero 风格的对抗式强化学习 框架，并通过 人机对弈网站收集真实棋谱，实现模型的持续优化。

🌟 项目特色
✅ 从零开始训练：不依赖人类棋谱，仅使用基础规则进行自我对弈
🧠 AlphaZero 架构：结合蒙特卡洛树搜索（MCTS）与深度卷积神经网络
🌐 Web 人机对弈平台：基于 Flask 构建，支持在线对战与数据收集
🔁 闭环强化学习：利用用户对弈数据迭代提升 AI 水平
📊 可评估性：以贪心算法为基准对手，量化模型进步

📦 技术栈

组件 技术
------ ------
深度学习框架 PyTorch (CPU 版)
Web 框架 Flask + Flask-Babel
游戏逻辑 自研五子棋引擎（15×15，无禁手）
包管理 uv（超快 Python 包安装器）
部署平台 PythonAnywhere（兼容 CPU 环境）

🚀 开发路线图

1. 基础环境搭建
实现标准五子棋规则
构建 AlphaZero 模型骨架

2. 初始模型训练
通过自我对弈生成训练数据
训练首个可用策略-价值网络

3. 基准对手开发
实现基于棋型评估的贪心算法
用于模型性能评估

4. Web 平台部署
使用 Flask 搭建人机对弈界面
支持棋谱自动记录与匿名存储

5. 数据驱动优化
利用真实人机对弈数据微调模型
迭代提升胜率与决策质量

🛠️ 快速开始
1. 克隆项目
bash
git clone https://github.com/yourname/gomoku_ai.git
cd gomoku_ai
2. 使用 uv 安装依赖
bash
创建虚拟环境（推荐）
uv venv
激活环境（Linux/macOS）
source .venv/bin/activate
Windows (PowerShell)
.\.venv\Scripts\Activate.ps1
安装最小依赖集（适用于 PythonAnywhere）
uv pip install torch==2.4.0+cpu -f https://download.pytorch.org/whl/torch_stable.html
uv pip install flask flask-babel numpy
💡 如需完整开发依赖（含数据分析），请参考 requirements.txt。
3. 启动本地测试服务器
bash
python web/app.py

访问 http://localhost:5000 即可开始对弈。

📁 项目结构

gomoku_ai/
├── data/ # 棋谱与训练数据
├── models/ # 保存的AI模型（.pt文件）
├── src/
│ ├── game_engine/ # 五子棋规则与状态管理
│ ├── ai/ # AlphaZero模型、MCTS、训练逻辑
│ └── utils/ # 工具函数（日志、序列化等）
├── web/ # Flask Web 应用
│ ├── templates/ # HTML模板
│ └── static/ # CSS/JS资源
├── requirements.txt # 依赖列表
└── README.md

📈 评估指标
对贪心算法胜率：衡量模型基本能力
平均对局长度：反映决策效率
人类胜率趋势：监控模型是否真正进步
关键位置决策准确率：分析战术理解能力

🌍 部署说明

本项目专为 PythonAnywhere 等 CPU-only 共享主机优化：
仅使用 CPU 版 PyTorch
模型推理轻量化（6层 CNN，参数量 < 1M）
棋谱存储采用 JSON 格式，无需数据库

部署时只需上传代码并配置 WSGI 文件即可运行。

📚 参考文献
Silver, D., et al. (2017). [Mastering Chess and Shogi by Self-Play with a General Reinforcement Learning Algorithm](https://arxiv.org/abs/1712.01815). arXiv:1712.01815.
Allis, L. V. (1994). Searching for Solutions in Games and Artificial Intelligence. PhD Thesis.
[AlphaZero_Gomoku 开源实现](https://github.com/junxiaosong/AlphaGomoku)

🤝 贡献与反馈

欢迎提交 Issue 或 Pull Request！
当前项目处于 基础开发阶段，重点完善以下方向：
[ ] 6×6 小棋盘快速验证
[ ] 贪心算法基准实现
[ ] Flask 前端交互优化
[ ] 棋谱自动上传与清洗

🎯 目标：打造一个“越玩越强”的五子棋 AI，让每位玩家都成为 AI 进化的贡献者。