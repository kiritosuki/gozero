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

```plantuml
@startuml
title FleetSim 部署图

node "开发者浏览器" as Browser {
}

node "Jenkins CI/CD Server" as Jenkins {
}

node "高德地图 API" as Amap
node "腾讯地图 API" as Tencent

node "Ubuntu Server (Docker Host)" as Server {
    node "Nginx\n(静态资源 + 反向代理)" as Nginx

    node "Backend Container" as BackendPod {
        component "Gin Backend\n(GORM + 业务逻辑)" as Backend
    }

    node "DB Container" as DBPod {
        database "MySQL 数据库" as DB
    }
}

Browser --> Nginx : HTTP/HTTPS
Nginx --> Backend : REST API / WS
Backend --> DB : SQL

Backend --> Amap : 路线规划 API
Backend --> Tencent : 备用路线 API

Jenkins --> Server : 镜像部署 / 启动容器
@enduml
```
