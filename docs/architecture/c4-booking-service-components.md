graph LR
subgraph BookingService
API_B[API Layer]
UC_List[List Resources]
UC_Book[Book Resource]
UC_Cancel[Cancel Booking]

        AVAIL[Availability Checker]
        OVERBOOK[Overbooking Guard]
        EVENTPUB[Event Publisher]

        REPO_Res[Resource Repository]
        REPO_Book[Booking Repository]
    end

    API_B --> UC_List
    API_B --> UC_Book
    API_B --> UC_Cancel

    UC_List --> REPO_Res

    UC_Book --> AVAIL
    UC_Book --> OVERBOOK
    UC_Book --> REPO_Book
    UC_Book --> EVENTPUB

    UC_Cancel --> REPO_Book
    UC_Cancel --> EVENTPUB

    REPO_Res --> DB_B[(Booking Schema)]
    REPO_Book --> DB_B

    EVENTPUB --> MQ[(RabbitMQ)]
