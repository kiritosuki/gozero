```mer
flowchart LR
    %% =====================
    %% 外部服务
    %% =====================
    AmapAPI[高德地图 API<br/>Route Planning Service]
    TencentAPI[腾讯地图 API<br/>Route Planning Service]

    %% =====================
    %% CI/CD 工具节点
    %% =====================
    Jenkins[Jenkins Server<br/>CI/CD Pipeline]

    %% =====================
    %% 部署环境（Ubuntu Server / Docker）
    %% =====================
    subgraph Server[Ubuntu Server / Docker Host]
        direction TB

        Nginx[Nginx<br/>静态资源服务器<br/>反向代理]

        subgraph BackendPod[后端容器]
            Backend[Go Gin Backend Service<br/>GORM + Business Logic]
        end

        subgraph DBPod[数据库容器]
            DB[(MySQL / PostgreSQL<br/>车辆 / 订单 / 路线 数据库)]
        end
    end

    %% =====================
    %% 前端 Web 客户端
    %% =====================
    Browser[Web 前端（Vue）<br/>车辆调度可视化界面]

    %% =====================
    %% 通信关系
    %% =====================

    %% CI/CD
    Jenkins -->|构建/推送镜像| Server
    Jenkins -->|触发部署脚本| Backend

    %% 前端访问
    Browser -->|HTTP/HTTPS| Nginx
    Nginx -->|REST API / WebSocket| Backend

    %% 后端访问数据库
    Backend -->|SQL / ORM| DB

    %% 路径规划接口
    Backend -->|GET/POST 路径规划| AmapAPI
    Backend -->|可选路径规划| TencentAPI

    %% 地图展示资源
    Browser -->|地图 SDK 资源加载| AmapAPI
```

