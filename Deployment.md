# 部署指南

## 准备环境

部署本项目, 你需要:

- `Python 3.8` 及以上

- 一个通畅的网络
  - 为了使用Pixiv等API功能, 您可能需要设置一个HTTP代理
  - 如果依赖安装过慢, 请更换一个在您地区速度较快的pip镜像

## 安装项目

### 从仓库安装最新版本

1. 克隆本仓库

   - 我们提供[GitHub](https://github.com/mixmoe/HibiAPI)和[Gitee(只读镜像)](https://gitee.com/mixmoe/HibiAPI)仓库进行下载
     - 同步状态: [![Gitee Mirror](https://github.com/mixmoe/HibiAPI/actions/workflows/mirror.yml/badge.svg)](https://github.com/mixmoe/HibiAPI/actions/workflows/mirror.yml)

   - 你可以在直接下载.zip文件进行部署, 或者如果你想用git进行持续更新, 你可以用`git clone`进行仓库克隆

2. 安装本项目

   - **(推荐)** 使用`virtualenv`等工具设置虚拟环境以隔离依赖

   ```shell
   pip install .
   ```

### 从`PyPI`直接安装

- **直接安装可能不能及时使用到未发版的最新功能, 相对的, 也会较为稳定**

```shell
pip install hibiapi
```

## 运行程序

- 选择一个你喜欢的目录作为程序的工作目录

- 在该目录下终端输入`hibiapi run`直接运行
  - 如果出错, 可以尝试用`python -m hibiapi run`代替 

- 如果您是第一次启动, 可以使用 `hibiapi config` 命令来生成配置文件
  - 此时请进入`config`目录修改对应的配置文件
    - 改完以后记得退回上层目录
  - 你也可以选择[通过环境变量进行配置](https://github.com/mixmoe/HibiAPI/wiki/Advanced#%E4%BD%BF%E7%94%A8%E7%8E%AF%E5%A2%83%E5%8F%98%E9%87%8F%E4%BB%A3%E6%9B%BF%E9%85%8D%E7%BD%AE%E6%96%87%E4%BB%B6)

