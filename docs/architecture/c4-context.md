graph LR
    subgraph Users
        S[دانشجو]
        T[استاد]
        FA[مدیر دانشکده / فروشنده]
        UA[ادمین سامانه]
    end

    subgraph SmartUni[پلتفرم مدیریت هوشمند دانشگاه]
        GW[API Gateway]
    end

    S --> GW
    T --> GW
    FA --> GW
    UA --> GW

    subgraph External[سیستم‌های خارجی]
        PG[درگاه پرداخت]
        MAP[سرویس نقشه]
        SMS[سرویس ایمیل / پیامک]
    end

    GW --> PG
    GW --> MAP
    GW --> SMS