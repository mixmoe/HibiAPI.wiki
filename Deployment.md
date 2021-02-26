# 部署指南

## 准备环境

部署本项目, 你需要:

- Python 3.8 及以上

- 一个通畅的网络
  - 为了使用Pixiv等API功能, 您可能需要设置一个HTTP代理
  - 如果依赖安装过慢, 请更换一个在您地区速度较快的pip镜像

## 克隆本仓库

我们提供[GitHub](https://github.com/mixmoe/HibiAPI)和[Gitee(只读镜像)](https://gitee.com/mixmoe/HibiAPI)仓库进行下载

同步状态: [![Gitee Mirror](https://github.com/mixmoe/HibiAPI/actions/workflows/mirror.yml/badge.svg)](https://github.com/mixmoe/HibiAPI/actions/workflows/mirror.yml)

你可以在直接下载.zip文件进行部署, 或者如果你想用git进行持续更新, 你可以用`git clone`进行仓库克隆

## 安装依赖

### 使用传统 `pip`

> `requirements.txt` 生成状态: ![Generate Requirements](https://github.com/mixmoe/HibiAPI/workflows/Generate%20Requirements/badge.svg)

1. **(推荐)** 使用 `virtualenv` 等工具设置虚拟环境

2. 安装依赖
    - 通常来讲,你只需要执行 `pip install -r requirements.txt`
    - 如果你遇到一些权限问题或者安装后无法使用, 请自行解决

### 使用 `poetry` (推荐)

1. [安装`poetry`](https://python-poetry.org/docs/#installation)

2. 激活虚拟环境
    - `poetry install` 安装本项目依赖 (可能需要较长时间)
    - `poetry shell` 进入激活了虚拟环境的shell

## 运行程序

1. 首次运行生成配置文件
    - `python main.py` 直接运行, 如果有未生成的配置文件会报错退出
    - 进入`config`目录修改对应的配置文件
    - **注意!后缀为.default.yml的配置文件为默认配置文件,不建议修改**
    - 你也可以选择[通过环境变量进行配置](https://github.com/mixmoe/HibiAPI/wiki/Advanced#%E4%BD%BF%E7%94%A8%E7%8E%AF%E5%A2%83%E5%8F%98%E9%87%8F%E4%BB%A3%E6%9B%BF%E9%85%8D%E7%BD%AE%E6%96%87%E4%BB%B6)

2. 运行程序
    - 在虚拟环境中直接输入 `python main.py` 即可