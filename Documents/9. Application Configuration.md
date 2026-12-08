**فایل apps.py درون هر app جنگو**

فایل `apps.py` یکی از فایل‌های مهم هر اپلیکیشن در Django است که وظیفه اصلی آن تعریف تنظیمات و پیکربندی اپلیکیشن (Application Configuration) است.
در واقع، Django برای مدیریت اپلیکیشن‌های پروژه از کلاسی به نام `AppConfig` استفاده می‌کند که معمولاً در فایل `apps.py` تعریف می‌شود.

**ساختار پیش‌فرض فایل apps.py** :

هنگامی که یک اپلیکیشن ایجاد می‌کنی:
```python
python manage.py startapp product_module
```
جنگو فایلی به نام `apps.py` ایجاد می‌کند که محتوای پیش‌فرض آن معمولاً به شکل زیر است:
```python
from django.apps import AppConfig

class ProductModuleConfig(AppConfig):
    default_auto_field = 'django.db.models.BigAutoField'
    name = 'product_module'
```
این کلاس از `AppConfig` ارث‌بری می‌کند و تنظیمات اپلیکیشن را در خود نگهداری می‌کند.

---
**مهم‌ترین تنظیمات کلاس AppConfig :**

1. **تنظیم name :** نام و مسیر پایتونی اپلیکیشن را مشخص می‌کند.
```python
name = 'product_module'
```
این مقدار باید با مسیر واقعی اپلیکیشن در پروژه مطابقت داشته باشد.
برای مثال، اگر اپلیکیشن داخل یک پکیج دیگر قرار داشته باشد:
```python
name = 'apps.product_module'
```

2. **تنظیم default_auto_field :** نوع فیلد Primary Key پیش‌فرض مدل‌های این اپلیکیشن را مشخص می‌کند.
```python
default_auto_field = 'django.db.models.BigAutoField'
```
در این حالت اگر در مدل‌ها فیلد Primary Key را به‌صورت دستی تعریف نکنی، Django به‌صورت خودکار یک فیلد `BigAutoField` اضافه می‌کند. اگر این ویژگی در `AppConfig` تعریف نشود، مقدار تنظیم‌شده در `DEFAULT_AUTO_FIELD` فایل `settings.py` استفاده می‌شود.

3. **تنظیم verbose_name :** نام نمایشی اپلیکیشن را مشخص می‌کند. مثلا :
```python
verbose_name = 'مدیریت محصولات'
```
این نام در قسمت‌هایی مانند پنل مدیریت Django نمایش داده می‌شود. اگر تعریف نشود، Django از نام قابل‌خواندن اپلیکیشن استفاده می‌کند.

4. **تنظیم label :** یک نام کوتاه و منحصربه‌فرد برای شناسایی اپلیکیشن مشخص می‌کند.
```python
label = 'products'
```
به‌صورت پیش‌فرض، مقدار آن آخرین بخش از `name` است. مثلا اگر:
```python
name = 'apps.product_module'
```
باشد، مقدار پیش‌فرض `label` برابر با `product_module` خواهد بود.
نکته مهم: تغییر `label` پس از ایجاد و اجرای Migrationها می‌تواند باعث مشکلات جدی در Migrationها و شناسایی جداول دیتابیس شود؛ بنابراین بدون دلیل مشخص آن را تغییر ندهید.

5. **تنظیم path :** مسیر فیزیکی پوشه اپلیکیشن را مشخص می‌کند.
```python
path = '/project/apps/product_module'
```
در اکثر پروژه‌ها نیازی به تعریف آن نیست؛ زیرا Django مسیر را به‌صورت خودکار تشخیص می‌دهد. این تنظیم بیشتر در ساختارهای خاص مانند Namespace Packageها کاربرد دارد.

---
**فانکشن ready، یکی از مهم ترین بخش های apps.py :**

یکی از کاربردهای مهم `AppConfig`، استفاده از متد `ready` است. این متد زمانی اجرا می‌شود که Django اپلیکیشن‌های پروژه را بارگذاری کرده و App Registry آماده شده باشد. مهم‌ترین کاربرد آن ثبت Signalها (Signals) است. برای مثال فرض کن در اپلیکیشن خود فایلی به نام `signals.py` داری و می‌خواهی Signalهای آن هنگام راه‌اندازی Django ثبت شوند.
ساختار اپلیکیشن:
product_module/
│
├── __init__.py
├── admin.py
├── apps.py
├── models.py
├── signals.py
├── tests.py
└── views.py
داخل apps.py می نویسیم:
```python
from django.apps import AppConfig

class ProductModuleConfig(AppConfig):

    default_auto_field = 'django.db.models.BigAutoField'
    name = 'product_module'

    def ready(self):
        import product_module.signals
```
با این کار، هنگام راه‌اندازی Django، فایل `signals.py` نیز بارگذاری می‌شود و Signalهای تعریف‌شده در آن ثبت می‌شوند. برای مثال، ممکن است بخواهیم بعد از ذخیره یک محصول، عملیات خاصی انجام دهیم. می‌توانیم Signal مربوطه را در `signals.py` تعریف کنیم.

**نکات مهم درباره `ready`:**
- این متد معمولاً یک بار در فرایند راه‌اندازی Django اجرا می‌شود.
- هنگام اجرای دستورات مدیریتی مانند `runserver`، `migrate` و `test` نیز اجرا می‌شود.
- نباید داخل آن کوئری دیتابیس اجرا کنیم.
- بهتر است Import مربوط به مدل‌ها در سطح خود متد `ready` انجام شود، نه در سطح بالای فایل `apps.py`.
- در برخی شرایط آزمایشی ممکن است چند بار اجرا شود؛ بنابراین باید مراقب ثبت تکراری Signalها باشیم.

---
**ارتباط apps.py با settings.py** :

یکی دیگر از نکات مهم این است که Django باید بداند اپلیکیشن تو در پروژه نصب شده است. برای این کار وارد فایل `settings.py` می‌شویم و در قسمت `INSTALLED_APPS` اپلیکیشن را معرفی می‌کنیم. مثلاً:
```python
INSTALLED_APPS = [

    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',

    'product_module.apps.ProductModuleConfig',
]
```
این عبارت:
```python
'product_module.apps.ProductModuleConfig'
```
به Django می‌گوید از کلاس `ProductModuleConfig` برای پیکربندی اپلیکیشن استفاده کند.
نکته: در ساختارهای متداول Django می‌توان فقط نام اپلیکیشن را نیز در `INSTALLED_APPS` قرار داد:
```python
'product_module',
```
و Django معمولاً کلاس `AppConfig` را به‌صورت خودکار شناسایی می‌کند؛ اما استفاده صریح از مسیر کلاس، روش روشنی برای مشخص کردن تنظیمات موردنظر است.

---
**یک نمونه کامل از apps.py برای یک پروژه ساده فروشگاهی :**

```python
from django.apps import AppConfig

class ProductModuleConfig(AppConfig):

    default_auto_field = 'django.db.models.BigAutoField'
    name = 'product_module'
    verbose_name = 'مدیریت محصولات'

    def ready(self):
        import product_module.signals
```
البته خط مربوط به `ready()` و Import کردن `signals` فقط زمانی لازم است که واقعاً فایل `signals.py` داشته باشی و بخواهی Signalها را ثبت کنی.

---
**خلاصه داکیومنت apps.py :**

فایل `apps.py` برای پیکربندی اپلیکیشن‌های Django استفاده می‌شود. این فایل معمولاً شامل کلاسی است که از `AppConfig` ارث‌بری می‌کند.

وظایف اصلی این فایل:
1. تعیین نام و مسیر اپلیکیشن با `name`.
2. تعیین نوع Primary Key پیش‌فرض مدل‌ها با `default_auto_field`.
3. تعیین نام نمایشی اپلیکیشن با `verbose_name`.
4. تعریف متد `ready` برای اجرای عملیات موردنیاز هنگام راه‌اندازی اپلیکیشن، مانند ثبت Signalها.
5. تنظیم شناسه و مسیر اپلیکیشن با `label` و `path` در شرایط خاص.

نکته: کلاس AppConfig باید از طریق `INSTALLED_APPS` به Django معرفی شود تا تنظیمات آن مورد استفاده قرار بگیرد.

|     تنظیم یا متد     |                  کاربرد                   |           میزان استفاده            |
| :------------------: | :---------------------------------------: | :--------------------------------: |
|        `name`        |        تعیین مسیر پایتونی اپلیکیشن        |               ضروری                |
| `default_auto_field` |       تعیین نوع Primary Key پیش‌فرض       |              پرکاربرد              |
|    `verbose_name`    |         تعیین نام نمایشی اپلیکیشن         |              پرکاربرد              |
|       `label`        |        تعیین شناسه کوتاه اپلیکیشن         |             موارد خاص              |
|        `path`        |        تعیین مسیر فیزیکی اپلیکیشن         |             موارد خاص              |
|      `ready()`       | اجرای عملیات هنگام آماده شدن App Registry | پرکاربرد در پروژه‌های دارای Signal |
دو ویژگی دیگر نیز وجود دارند:

**ویژگی default :**
برای کنترل انتخاب خودکار کلاس AppConfig، به‌خصوص وقتی چند کلاس AppConfig در یک فایل وجود دارد.

**ویژگی module و models_module :**
ویژگی‌های فقط‌خواندنی که Django برای دسترسی به ماژول اصلی اپلیکیشن و ماژول مدل‌های آن ارائه می‌کند.