# 简介
在这里我会从头开始记录怎么打开ML-Agents训练我们在Unity做好的智能体，如果你还不知道什么是ML-Agents，那么我建议你先去学习 [访问 Google](https://github.com/Unity-Technologies/ml-agents)这篇博客，他已经很清楚的说明了如何在Unity上训练一个自己的智能体，并且还提供了很多已经训练好的例子方便我们学习。
## 步骤1
打开ML-aagents所在的盘，这里我们假设ML-agents在E盘，那么我们可以使用
```bush
E:
```
## 步骤二 启动conda环境
在[访问 Google](https://github.com/Unity-Technologies/ml-agents/blob/develop/docs/Installation.md)这里你应该已经学会了创建一个新的conda环境，我们可以使用下面的命令行查看已有的conda环境
```bush
conda env list
```
现在可以看见我们想要使用的conda环境了，那么我们可以使用下面的命令行打开
```bush
conda activate 文件名
```
## 步骤3 打开ml_agent所在文件夹
来到conda环境后使用下面命令行打开ml-agents环境
```bush
cd ml-agents所在的文件夹
```
这里我们往往只需要输入ml然后按“Tab”键就可以直接找到文件夹
## 步骤4 运行项目
```bush
mlagents-learn config/ppo/项目名 --run-id=名字 --resume
```
步骤5 查看图表
```bush
tensorboard --logdir results
```
在浏览器中打开弹出的网址就可以看见你的模型相关的结果了。
# 如果你已经来到了这里，那么恭喜你已经训练了第一个自己的智能体！！！





