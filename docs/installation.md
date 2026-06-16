# 安装部署

## 系统要求

| 组件 | 最低配置 | 推荐配置 |
|:----|:--------:|:--------:|
| CPU | 2 核 | 4 核+ |
| 内存 | 4 GB | 8 GB+ |
| 磁盘 | 1 GB 可用空间 | 10 GB+（大量处理时用于临时文件）|
| 操作系统 | Windows 10 / Ubuntu 20.04+ / macOS 12+ | — |
| Python | 3.9+ | 3.11+ |

## 浏览器即用（推荐）

无需安装，打开 [ChromaParse.com](https://chromaparse.com) 即可使用。
所有数据在浏览器本地处理，不上传任何文件到云端。

## pip 安装

```bash
pip install chromaparse
```

## Docker 部署

```bash
docker pull chromaparse/server:latest

docker run -d \
  --name chromaparse \
  -p 8501:8501 \
  -v /data/chromaparse:/data \
  chromaparse/server:latest
```

访问 `http://localhost:8501` 即可使用。

## 离线 / 隔离网络部署

1. 在联网环境拉取 Docker 镜像或下载安装包
2. 通过 U 盘 / 内部文件传输工具拷贝到目标机器
3. 按 Docker 部署方式启动

所有模型文件预装在镜像中，无需额外下载。

## 验证安装

```bash
chromaparse --version
# 预期输出: ChromaParse v1.x.x

chromaparse parse "sample.pdf" -o output.xlsx
# 预期输出: 解析成功，已保存至 output.xlsx
```
