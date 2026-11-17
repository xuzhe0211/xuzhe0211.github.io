---
title: AI 工具
icon: fa6-solid:robot
order: 1
article: false
dir:
  text: AI
  link: true
---

AI Agent ---AI人工智能体
## 前言
AI主要有分为三大块内容
- AI绘图--AI Painting
- AI语言--AI Language 会话等
- AI视频- AI Video

## 一般工具
### 会话
chatGPT

### 文生图,文生ppt
MJ + GPT

Midjourney--MJ

[Stable Diffusion](https://github.com/CompVis/stable-diffusion)

AIPPT

- 文生图关键词公式
    
    内容描述+ 风格说明+ 构图镜头+ 属性设定

    内容描述: 你想呈现的画面 人/物、动作、低点等，例如：一个女孩子正拿着一本书阅读

    风格说明：你需要的风格 插画、游戏、UI设计、照片、漫画、二次元、3D、VR、AR等,例如迪士尼动画

    构图镜头: 你想要的构图/镜头形式 全身、半身、特点、头像、广角等，例如：Blender3d,人设图

    属性设定：后缀词，质量、尺寸、版本，例如长宽比



### 文生视频，图生视频


## ollama
https://ollama.com/library/deepseek-r1 官方 
监听11434端口

ai模型交互客户端 chetbox


使用硅基流动，可以使用满血版的deepseek

https://www.runoob.com/ollama/ollama-commands.html

1. 可用命令

    - server：启动ollama服务
    - create：更加一个Modefile创建一个模型
    - show：显示某个模型的详细信息
    - run：运行一个模型
    - stop: 停止一个正在运行的模型
    - pull：从一个模型仓库(registry)拉取一个模型
    - push:将一个模型推送到模型仓库
    - list: 列出所有模型
    - ps: 列出所有正在运行的模型
    - rm: 删除一个模型
    - logs: 显示某个模型的日志
    - mount: 挂载一个文件或文件夹到模型
    - unmount: 取消挂载一个文件或文件夹
    - tag: 给一个模型打标签
    - untag: 取消一个模型的标签
    - generate: 生成一个文本
    - embed: 生成一个文本的嵌入向量
    - completion: 生成一个文本的补全
    - chat: 与一个模型进行对话
    - image: 生成一个图片
    - modify: 修改一个模型的配置
    - version: 显示ollama的版本信息
    - help: 显示帮助信息
    - config: 显示ollama的配置信息