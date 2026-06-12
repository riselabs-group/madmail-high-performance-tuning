# قدم پنجم: کانفیگ madmail برای استفاده از دیتابیس PostgreSQL

همان‌طور که در نقشه راه اشاره شد، دیتابیس پیش‌فرض madmail (یعنی SQLite) برای سرورهای دلتاچت با بیش از ۵۰ کاربر یا سرورهای پرمخاطب مناسب نیست و به سرعت دچار قفل‌شدگی (Lock) می‌شود. در این بخش، پایگاه داده را به PostgreSQL منتقل می‌کنیم تا پایداری و سرعت سرور تضمین شود.

## ۱. نصب PostgreSQL
ابتدا پکیج‌های مربوط به دیتابیس را روی سرور نصب کنید:

```bash
sudo apt update
sudo apt install -y postgresql postgresql-client
```

## ۲. ساخت دیتابیس و کاربر جدید
وارد محیط خط فرمان دیتابیس شوید:
```bash
sudo -u postgres psql
```
سپس دستورات زیر را برای ساخت دیتابیس و کاربر (Role) جدید اجرا کنید. 
> 🛑 **مهم:** حتماً کلمه `your_secure_password` را به یک رمز عبور قوی تغییر دهید.

```sql
CREATE DATABASE maddy;
CREATE USER maddy WITH ENCRYPTED PASSWORD 'your_secure_password';
GRANT ALL PRIVILEGES ON DATABASE maddy TO maddy;
\q
```

## ۳. اصلاح سطح دسترسی‌ها (Authentication)
به‌صورت پیش‌فرض، PostgreSQL روی حالت `peer` تنظیم شده است که اجازه اتصال با رمز عبور را به برنامه‌ها نمی‌دهد. باید فایل `pg_hba.conf` را ویرایش کنیم.

با توجه به نسخه PostgreSQL نصب شده روی سیستم خود (به عنوان مثال نسخه ۱۶)، فایل پیکربندی را باز کنید:
```bash
sudo nano /etc/postgresql/16/main/pg_hba.conf
```
*(نکته: اگر نسخه دیتابیس شما متفاوت است، عدد 16 را در مسیر بالا با نسخه خود جایگزین کنید. مثلاً در اوبونتو ۲۴.۰۴ پیش‌فرض ۱۶ است).*

خط زیر را در فایل پیدا کنید:
```text
local   all             all                                     peer
```
و کلمه `peer` را به `md5` تغییر دهید تا احراز هویت با پسورد فعال شود:
```text
local   all             all                                     md5
```
سپس سرویس دیتابیس را ری‌استارت کنید تا تغییرات اعمال شود:
```bash
sudo systemctl restart postgresql
```

## ۴. اعطای دسترسی‌های Schema
در نسخه‌های جدید PostgreSQL، باید دسترسی‌های مربوط به Schema را نیز صراحتاً به کاربر بدهیم تا maddy بتواند جداول خود را در اولین اجرا بسازد. مجدداً وارد دیتابیس شوید:
```bash
sudo -u postgres psql
```
و دستورات زیر را به ترتیب اجرا کنید:
```sql
\c maddy
ALTER SCHEMA public OWNER TO maddy;
GRANT ALL PRIVILEGES ON DATABASE maddy TO maddy;
ALTER DEFAULT PRIVILEGES IN SCHEMA public GRANT ALL PRIVILEGES ON TABLES TO maddy;
ALTER DEFAULT PRIVILEGES IN SCHEMA public GRANT ALL PRIVILEGES ON SEQUENCES TO maddy;
\q
```

## ۵. کانفیگ madmail برای اتصال به دیتابیس جدید
حالا باید به madmail بگوییم که به جای SQLite از PostgreSQL استفاده کند. فایل کانفیگ اصلی سرور را باز کنید:
```bash
sudo nano /etc/madmail/madmail.conf
```

### الف) تنظیمات احراز هویت (auth.pass_table)
بلاک `auth.pass_table` را پیدا کرده و بخش مربوط به جدول دیتابیس را مانند زیر تغییر دهید (رمز عبور را با رمزی که در مرحله ۲ ساختید جایگزین کنید و دقت کنید که فقط مقدار driver و dsn تغییر کرده است):
```text
auth.pass_table local_authdb {
    table sql_table {
        driver postgres
        dsn "host=127.0.0.1 port=5432 dbname=maddy user=maddy password=your_secure_password sslmode=disable"
        table_name passwords
    }
}
```

### ب) تنظیمات ذخیره‌سازی (storage.imapsql)
بلاک مربوط به ذخیره‌سازی پیام‌ها را نیز پیدا کرده و به شکل زیر ویرایش کنید:
```text
storage.imapsql local_mailboxes {
    driver postgres
    dsn "host=127.0.0.1 port=5432 dbname=maddy user=maddy password=your_secure_password sslmode=disable"
}
```

## ۶. راه‌اندازی مجدد و بررسی لاگ‌ها
برای اعمال تغییرات، سرویس maddy را مجدداً راه‌اندازی کنید:
```bash
sudo systemctl restart madmail
```
بلافاصله لاگ‌های سرور را بررسی کنید تا مطمئن شوید سرویس بدون خطا به دیتابیس متصل شده و جداول را ساخته است:
```bash
sudo journalctl -u madmail -f
```
> 💡 **نکته:** اگر از قبل سروری با کاربران زیاد داشته‌اید و اکنون در حال مهاجرت به پستگرس هستید، نیاز هستش که از اکانت‌های روی سرورتون export بگیرید و بعد از اینکه به پستگرس تغییر داد کانفیگ رو، اکانت ها را ایمپورت کنید.

## ۷. پاک‌سازی فایل‌های قدیمی (اختیاری)
اگر سرور بدون هیچ مشکلی اجرا شد و لاگ‌ها وضعیت پایداری را نشان دادند (یا سرور را از نو ساخته‌اید و دیتای قبلی برایتان اهمیتی ندارد)، می‌توانید فایل‌های دیتابیس SQLite قبلی را پاک کنید تا فضای دیسک بیهوده اشغال نشود:
```bash
# پیشنهاد می‌شود برای امنیت بیشتر، قبل از حذف نهایی از این فایل‌ها یک کپی بگیرید
sudo rm /var/lib/madmail/credentials.db
sudo rm /var/lib/madmail/imapsql.db*
```

---
[ارتباط با من](https://dc.arsalandalvand.ir/contact.html)