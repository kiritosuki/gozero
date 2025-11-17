```mermaid
flowchart LR

    %% 外部地图服务
    AmapAPI["高德地图API"]
    TencentAPI["腾讯地图API"]

    %% CI/CD
    Jenkins["Jenkins CI/CD Server"]

    %% 服务器
    subgraph Server["Ubuntu Server / Docker Host"]
        Nginx["Nginx 静态资源与反向代理"]

        subgraph BackendPod["后端容器"]
            Backend["Gin 后端服务 (GORM)"]
        end

        subgraph DBPod["数据库容器"]
            DB["MySQL 数据库"]
        end
    end

    %% 前端
    Browser["前端 Web 页面 (Vue)"]

    %% 通信
    Jenkins -->|"构建镜像并触发部署"| Server

    Browser -->|"HTTP/HTTPS"| Nginx
    Nginx -->|"REST API / WS"| Backend

    Backend -->|"SQL 访问"| DB

    Backend -->|"路线规划请求"| AmapAPI
    Backend -->|"备用路线规划"| TencentAPI

    Browser -->|"加载地图SDK"| AmapAPI
```

```mermaid
flowchart TD

    A[开发者提交代码到 GitHub main 分支] --> B[GitHub Webhook 触发 Jenkins]

    B --> C[Jenkins 拉取代码]
    C --> D[构建 Docker 镜像]
    D --> E[推送镜像到仓库]

    E --> F[Jenkins SSH 登录服务器]
    F --> G[停止旧容器并清理]
    G --> H[拉取最新镜像]

    H --> I[启动 Backend 容器]
    H --> J[启动 Nginx 容器]
    J --> K[更新静态资源]

    I --> L[Backend 连接 MySQL]
    J --> M[Nginx 提供前端服务]

    L --> N[服务可用]
    M --> N[服务可用]

    N[部署完成 FleetSim 运行成功]
```

