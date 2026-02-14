# راهنمای ایجاد Release (انتشار نسخه)

## مشکل قبلی
قبلاً به دلیل وجود shallow clone در مخزن، امکان ایجاد release های جدید وجود نداشت.

## راه حل
این مشکل برطرف شد و اکنون می‌توانید release های جدید ایجاد کنید.

## چگونه یک Release جدید ایجاد کنیم؟

### روش اول: از طریق رابط گرافیکی GitHub

1. به صفحه مخزن خود در GitHub بروید
2. روی تب "Releases" کلیک کنید
3. روی دکمه "Create a new release" یا "Draft a new release" کلیک کنید
4. یک tag جدید ایجاد کنید (مثلاً `v1.0.0`)
5. عنوان و توضیحات release را وارد کنید
6. روی "Publish release" کلیک کنید

### روش دوم: از طریق خط فرمان (Command Line)

```bash
# ایجاد یک tag جدید
git tag -a v1.0.0 -m "نسخه اول"

# ارسال tag به GitHub
git push origin v1.0.0

# یا ارسال تمام tag ها
git push origin --tags
```

سپس می‌توانید از رابط گرافیکی GitHub release مربوط به این tag را ایجاد کنید.

## نکات مهم

- از semantic versioning استفاده کنید (مثلاً v1.0.0, v1.1.0, v2.0.0)
- برای هر tag یک پیام معنادار بنویسید
- در توضیحات release، تغییرات مهم را ذکر کنید
- می‌توانید فایل‌های باینری یا منابع اضافی را به release اضافه کنید

## منابع بیشتر

- [GitHub Docs: Managing releases](https://docs.github.com/en/repositories/releasing-projects-on-github/managing-releases-in-a-repository)
- [Semantic Versioning](https://semver.org/)
