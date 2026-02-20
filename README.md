# Agent-AI-customer-service

本项目用于进行[大模型与智能体2026春季班级](https://www.educoder.net/classrooms/hbszkger)和[智能客服系统开发2026春季班级](https://www.educoder.net/classrooms/l5mqafrv)的课堂实验

## 创建安装
```
conda create -n Agent_AI_customer_service python=3.10 -y
conda activate Agent_AI_customer_service
```

## 安装依赖
```
pip install -i https://pypi.tuna.tsinghua.edu.cn/simple torch==2.6 torchvision==0.21.0
pip install -i https://pypi.tuna.tsinghua.edu.cn/simple matplotlib
pip install -i https://pypi.tuna.tsinghua.edu.cn/simple tqdm
pip install -i https://pypi.tuna.tsinghua.edu.cn/simple jieba
pip install -i https://pypi.tuna.tsinghua.edu.cn/simple modelscope
```

## 数据下载

```
cd data
bash dowmlaod.sh
```

## 快速开始
打开对应实验的.ipynb文件，逐步执行即可