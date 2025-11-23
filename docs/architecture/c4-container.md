graph LR
subgraph Client
Web[وب اپ]
Mobile[کلاینت موبایل]
end

    subgraph Edge
        APIGW[API Gateway]
    end

    subgraph Backend
        AUTH[Auth & User Service]
        BOOK[Booking Service]
        MKT[Marketplace Service]
        EXAM[Exam Service]
        NOTIF[Notification Service]
        IOT[IoT Service]
        SHUTTLE[Shuttle Service]
    end

    subgraph Infra
        MQ[RabbitMQ]
        DB[(Relational DB Cluster\nMulti-Tenant)]
        CACHE[(Redis)]
    end

    Web --> APIGW
    Mobile --> APIGW

    APIGW --> AUTH
    APIGW --> BOOK
    APIGW --> MKT
    APIGW --> EXAM
    APIGW --> IOT
    APIGW --> SHUTTLE

    AUTH --> DB
    BOOK --> DB
    MKT --> DB
    EXAM --> DB
    IOT --> DB
    SHUTTLE --> DB

    BOOK --> MQ
    MKT --> MQ
    EXAM --> MQ
    IOT --> MQ

    MQ --> NOTIF
    NOTIF --> CACHE
