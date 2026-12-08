**پنل مدیریت جنگو (Admin Panel Django) :**

برای ورود به پنل مدیریت باید به مسیر admin/ برویم؛ باید کاربری در جدول auth_user ثبت شده باشد، از طرفی هر کاربری هم به پنل ادمین دسترسی ندارد، باید یک سری شرایطی باشد، مثلا در جدول auth_user باید فیلد های is_super وis_staff و is_active آن کاربر برابر True باشد.
1. فیلد is_staff = True : به معنی کارمند بودن در سایت است.
2. فیلد is_active = True، به معنای فعال بودن حساب کاربری شخص در سایت است.

---
**ثبت نام یک SuperUser :**

برای ثبت یک super user که دسترسی کامل به پنل ادمین دارد، میبایست به ترمینال رفته و دستورات زیر را به ترتیب اعمال کنیم:

1. دستور ساخت یک superuser :
```python
python manage.py createsuperuser
```
2. تعیین username :
```python
Username (leave blank to use 'asus'): mohamadmahdi
```
3. تعیین email :
```python
Email address: admin@admin.com
```
4. تعیین password :
```python
Password: 123456
```
5. تکرار password :
```python
Password (again): 123456
```
6. اگر password ساده باشد، این پیغام را میدهد که برای تایید باید y را تایپ کنیم:
```python
Bypass password validation and create user anyway? [y/N]: y
```
7. کاربر superuser، با موفقیت ایجاد شد.
```python
Superuser created successfully.
```
8. در url زیر، با username و password که ساخته ایم، میتونیم وارد پنل ادمین جنگو شویم:
```python
/admin
```

---
**بخش های مختلف Django Admin :**

1. بخش Users : برای مدیریت کاربران سایت
2. بخش Groups : ما یکسری دسترسی هایی در ادمین داریم و اینجا میتونیم یکسری نقش های کاربری ایجاد کنیم که هرکدام به بخش هایی از اپلیکیشن دسترسی دارند، مثلا نقش مدیر منابع انسانی، نقش مدیر محصولات و ...

---
**کانفیگ اپ های ایجاد شده توسط خودمان در پنل مدیریت:**

میتوانیم مدیریت ماژول ها یا اپ هایی که خودمان ایجاد کردیم هم در این پنل داشته باشیم مثل Product، برای اینکار باید کانفیگ آن را انجام دهیم، فقط کافیه، مدلی که ایجاد کرده ایم رو به ادمین اصلی جنگو معرفی کنیم تا برایمان آن را بسازد؛ در app های ما یک فایل admin.py وجود دارد؛ داخل این فایل میتونیم مشخص کنیم که مدل هایی که داخل این ماژول هستند، توی ادمین وجود داشته باشند یا خیر؛ پس داخلش models رو import میکنیم و بعدش:
```python
from django.contrib import admin  
from . import models

admin.site.register(models.Product)
```
با ایجاد این کد اپ Product به پنل ادمین اضافه میشود و قابلیت CRUD آن مدل هم وجود دارد.

---
**فایل admin.py در app ها :**

فرضا یک اپ داریم به اسم product_module، برای این اپ میتوانیم یکسری تنظیماتی را در فایل admin.py آن اپ قرار بدهیم؛ نحوه نام گذاری کلاس براساس قرارداد به این شکل هست که ابتدا نام کلاس مدل و سپس کلمه Admin باید بعد از آن قرار بگیرد.
این کلاس را برای شخصی سازی بیشتر میتوانیم ایجاد کنیم، ولی اگر حالت عادی تنظیمات را نیاز داشتیم، همان admin.site.register کافی خواهد بود. 
فرضا این تنظیمات را در فایل admin.py اپ مربوط به product_module داریم:
```python
from django.contrib import admin  
from . import models  
  
  
class ProductAdmin(admin.ModelAdmin):    
	readonly_fields = ['slug']
    prepopulated_fields = {  
        'slug': ['title']  
    }  
    list_display = ['__str__', 'price', 'rating', 'is_active',        'category']  
    list_filter = ['rating', 'is_active']  
    list_editable = ['rating', 'is_active']  
   
admin.site.register(models.Product, ProductAdmin)  
admin.site.register(models.ProductCategory)  
admin.site.register(models.ProductInformation)  
admin.site.register(models.ProductTag)
```

**تنظیم readonly_fields:**
درون آن فیلد هایی که میخوایم readonly باشند رو معرفی میکنیم، مثلا فیلد slug رو بعنوان readonly بهش معرفی کردیم؛ حالا اگر بریم داخل پنل مدیریت، این فیلد فقط خواندنی هست و دیگر قابلیت ویرایش آن وجود ندارد، فقط مقدارش را نمایش میدهد.

**تنظیم prepopulated_fields:**
زمانی که میخواهیم فیلدی تحت تاثیر قرار بگیرد از این تنظیم استفاده میکنیم؛ مثلا در اینجا میخواهیم زمانی که title رو در پنل مدیریت تایپ کردیم، فیلد slug هم تحت تاثیر قرار گرفته و اتوماتیک تولید شود، تا کاربر مشاهده کند چه چیزی قرار هست درون فیلد slug قرار گیرد؛ برای آنکه به درستی کار کند نباید فیلد slug رو بصورت readonly تعریف کرده باشیم.

**تنظیم list_display:**
برای اینکه مشخص کنیم چه فیلد هایی در لیست کلاس مدل ما در پنل ادمین نمایش داده شوند.

**تنظیم list_filter:** 
مشخص میکنیم بر چه اساسی آیتم های لیست فیلتر شوند، که با این کار یک تبی در سمت چپ صفحه باز میشود و میتونیم روی لیست نمایش فیلتر اعمال کنیم.

**تنظیم list_editable:**
برای آنکه بتوانیم در خود صفحه ی نمایش، فیلد هایی را بدون وارد شدن به صفحه آیتم ویرایش کنیم، فیلد های مورد نظر را در قالب یک لیست به آن معرفی میکنیم.