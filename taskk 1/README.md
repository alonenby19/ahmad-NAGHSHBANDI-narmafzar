# سامانه ورود و ثبت‌نام با SQLite

## پیش‌نیاز
Node.js نسخه ۲۰ یا جدیدتر و npm.

## اجرا
در ترمینال وارد پوشه `taskk 1` شوید و اجرا کنید:

```bash
npm install
```

یک کلید محرمانه تصادفی بسازید و آن را در متغیر محیطی JWT_SECRET قرار دهید (حداقل ۳۲ کاراکتر). نمونه در Linux/macOS:

```bash
export JWT_SECRET="$(node -e "console.log(require('crypto').randomBytes(48).toString('hex'))")"
npm start
```

در Windows PowerShell:

```powershell
$env:JWT_SECRET = node -e "console.log(require('crypto').randomBytes(48).toString('hex'))"
npm start
```

سپس http://localhost:3000 را باز کنید. دیتابیس `users.db` در اولین اجرا ساخته می‌شود. رمزها با bcrypt هش می‌شوند و فایل دیتابیس و کلید محرمانه در Git ذخیره نمی‌شوند.

## API
- `POST /api/register` ثبت‌نام
- `POST /api/login` ورود و ایجاد نشست
- `GET /api/me` اطلاعات حساب واردشده
- `POST /api/logout` خروج

برای انتشار عمومی از HTTPS و فضای ذخیره‌سازی پایدار استفاده کنید. SQLite روی میزبانی‌های بدون دیسک پایدار مناسب نیست؛ در آن حالت از دیتابیس مدیریت‌شده استفاده کنید.
