# 安装部署

## 系统要求

| 组件 | 最低配置 | 推荐配置 |
|:----|:--------:|:--------:|
| CPU | 2 核 | 4 核+ |
| 内存 | 4 GB | 8 GB+ |
| 磁盘 | 1 GB 可用空间 | 10 GB+（大量处理时用于临时文件）|
| 操作系统 | Windows 10 / Ubuntu 20.04+ / macOS 12+ | — |

## 浏览器即用（云端 SaaS）

无需安装，打开 [ChromaParse.com](https://chromaparse.com) 注册登录后即可直接在线使用（云端 SaaS 模式，免去本地安装与维护成本，方便快速验证）。

> 💡 **数据安全与合规提示**：如果您的 QC 实验室有严格的 GMP 合规要求或数据保密政策（数据不能上传公网），推荐选用下方的 **Docker 部署** 或 **离线 / 隔离网络部署** 方案，将 ChromaParse 部署在您企业内部受控的局域网中，保障数据完全不出内网。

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

若您的 QC 实验室网络处于完全断网的“物理隔离”（Air-Gap）状态，请按照以下步骤部署：

1. **在联网机器上拉取并保存镜像**：
   ```bash
   # 拉取最新镜像
   docker pull chromaparse/server:latest
   
   # 将镜像保存为打包文件
   docker save -o chromaparse_server.tar chromaparse/server:latest
   ```

2. **拷贝镜像文件**：将生成的 `chromaparse_server.tar` 镜像归包，通过 U 盘、内部共享盘或经审核的文件传输媒介拷贝到隔离内网的目标机器上。

3. **在隔离机器上加载镜像**：
   ```bash
   # 从打包文件载入镜像
   docker load -i chromaparse_server.tar
   ```

4. **启动服务**：按照上述 [Docker 部署](#docker-部署) 方式使用 `docker run` 命令启动容器。

所有离线算法包和模型文件已预置在 Docker 镜像中，运行期间 100% 独立计算，无需拉取任何外部数据。
