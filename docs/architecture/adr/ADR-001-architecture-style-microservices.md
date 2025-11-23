# ADR-001: انتخاب معماری میکروسرویس

## وضعیت
قبول شده (Accepted) – فاز ۱

## زمینه
پلتفرم باید:
- در آینده قابلیت توسعه ماژول‌های جدید (IoT، Shuttle و ...) را داشته باشد.
- زیر بار بالا (مثلاً زمان انتخاب واحد) مقیاس‌پذیر باشد.
- داده‌های چند دانشکده/فروشنده را به صورت ایزوله مدیریت کند.

## گزینه‌های بررسی‌شده
1. Monolithic Application
2. Modular Monolith
3. Microservices Architecture

## تصمیم
استفاده از معماری **Microservices** با سرویس‌های مستقل (Auth، Booking، Marketplace، Exam، Notification، IoT، Shuttle) و یک API Gateway مشترک.

## پیامدها
- (+) امکان مقیاس افقی هر سرویس به صورت مستقل
- (+) هم‌راستا بودن با نیازمندی‌های NFR (Scalability, Reliability, Multi-tenancy)
- (−) افزایش پیچیدگی DevOps و نیاز به زیرساخت (Message Broker، Monitoring، Logging)
- (−) پیچیدگی مدیریت تراکنش‌ها → نیاز به الگوی Saga
