# seeker- 复现项目

https://github.com/thewhiteh4t/seeker?tab=readme-ov-file

本项目是对seeker的复现实现，旨在重现项目功能。

------

## 📖 简介

本项目复现了seeker的核心功能，主要目标包括：

- ✅ 

- Seeker 托管一个请求位置权限的虚假网站，如果目标允许，我们可以获取：

  - 经度
  - 纬度
  - 准确性
  - 海拔 - 并非始终可用
  - 方向 - 仅当用户移动时可用
  - 速度 - 仅当用户移动时可用

  除了位置信息之外，我们还可以在没有任何权限的情况下获取**设备信息**：

  - 使用 Canvas 指纹识别的唯一 ID
  - 设备型号 - 并非总是可用
  - 操作系统
  - 平台
  - CPU 核心数 - 近似结果
  - RAM 容量 - 近似结果
  - 屏幕分辨率
  - GPU 信息
  - 浏览器名称和版本
  - 公共 IP 地址
  - 本地 IP 地址
  - 本地端口

  收到上述信息后，将执行**自动 IP 地址侦察。**

------

## 🚀 快速开始

### 复现环境及相关依赖

- Windows11
- Docker
- Google Drive

### 复现过程

使用docker命令安装seeker

```
docker pull thewhiteh4t/seeker
```

或者在docker hub搜索seeker，即thewhiteh4t/seeker

<img width="2534" height="1270" alt="image-20250909101010001" src="https://github.com/user-attachments/assets/60ce40f4-6862-43c5-9644-961379ac7f9b" />




### 下载并安装ngork

链接：https://ngrok.com/

下载完成后解压，双击执行

然后输入（端口号自选，但补药使用常见端口，同时与一会docker中seeker和Google Drive的设置同步

```
ngrok http http://localhost:8090  
```

（需要注册并配置域名：可选临时或永久免费）

### 注册并使用Google Drive

链接：https://workspace.google.com/intl/en_uk/products/drive/

新建文档


复制链接以备seeker使用

<img width="2455" height="493" alt="image-20250909101950312" src="https://github.com/user-attachments/assets/93e5fc94-2b84-4c03-a832-9502d517d4c7" />


### 使用过程

在docker使用下面的命令运行

```
docker run --rm -it --net ngroknet --name seeker thewhiteh4t/seeker
```

选择 1 

输入google网址

（参考原文档中的视频链接）

https://odysee.com/@thewhiteh4t:2/seeker_v126_demo:e

```

```



------

## 📊 复现结果

> 用户点击链接之后会弹出位置使用提示
>
> 允许使用位置之后会将信息发送到docker中
>
> 位置偏差约一公里（与设备及网络有关）

------

## 🗂 项目结构

目前暂未集成该项目，如需使用需分部下载

```

```



------

## ⚠️ 复现说明

- 本复现基于原项目的内容
- 时间为2025/9/9
- 仅作个人记录所用

------

## 🤝 参与贡献

欢迎提交 Issue 和 Pull Request！
如有复现问题或改进建议，请参考 [CONTRIBUTING.md](https://contributing.md/)。

------

## 📜 许可证

本项目基于 [MIT License](https://license/) 开源。
原项目许可证： [MIT License](https://license/) 

------

## 🙏 致谢

- 感谢 thewhiteh4t 提供的 seeker 
- 

------

## 📞 联系方式

如有问题，请提供issue

- 
