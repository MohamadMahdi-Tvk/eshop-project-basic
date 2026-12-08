**کلاس Meta :**

در Django، کلاس داخلی `Meta` یکی از بخش‌های مهم مدل‌ها (Models) است. با استفاده از آن می‌توانیم اطلاعات و رفتارهای جانبی مدل را تنظیم کنیم؛ بدون اینکه این تنظیمات را به‌عنوان فیلدهای دیتابیس تعریف کنیم. بهتر است تنظیمات `Meta` را به دو گروه تقسیم کنیم:
1. تنظیمات پرکاربرد که در پروژه‌های معمولی Django زیاد استفاده می‌شوند.
2. تنظیمات پیشرفته که برای کنترل ساختار دیتابیس، روابط، مجوزها و رفتار ORM کاربرد دارند.
نکته مهم این است که `Meta` یک کلاس داخلی (Inner Class) است و تنظیمات آن به خود مدل مربوط می‌شوند، نه به رکوردهای مدل؛ همچنین استفاده از کلاس `Meta` اجباری نیست. فقط زمانی آن را تعریف می‌کنیم که بخواهیم یکی از تنظیمات آن را تغییر دهیم.

---
**فهرست تنظیمات کلاس Meta :**

در جدول زیر تمام گزینه‌های مستندشده برای `Meta` در Django 5.2 را آورده‌ایم :

|        نام تنظیم        |                              کاربرد                               |
| :---------------------: | :---------------------------------------------------------------: |
|       `abstract`        |                   تبدیل مدل به مدل پایه انتزاعی                   |
|       `app_label`       |                  تعیین نام اپلیکیشن متعلق به مدل                  |
|   `base_manager_name`   |                      تعیین Manager پایه مدل                       |
|       `db_table`        |                      تعیین نام جدول دیتابیس                       |
|   `db_table_comment`    |                    تعیین توضیحات جدول دیتابیس                     |
|     `db_tablespace`     |                    تعیین فضای ذخیره‌سازی جدول                     |
| `default_manager_name`  |                     تعیین Manager پیش‌فرض مدل                     |
| `default_related_name`  |                   تعیین نام پیش‌فرض رابطه معکوس                   |
|     `get_latest_by`     |     تعیین فیلد پیش‌فرض برای تشخیص جدیدترین و قدیمی‌ترین رکورد     |
|        `managed`        | تعیین اینکه Django مدیریت ساختار جدول را برعهده داشته باشد یا خیر |
| `order_with_respect_to` |              مرتب‌سازی رکوردها نسبت به یک فیلد مرتبط              |
|       `ordering`        |                 تعیین ترتیب پیش‌فرض نمایش رکوردها                 |
|      `permissions`      |                       تعریف مجوزهای اختصاصی                       |
|  `default_permissions`  |                     تعیین مجوزهای پیش‌فرض مدل                     |
|         `proxy`         |                     تبدیل مدل به Proxy Model                      |
| `required_db_features`  |       محدود کردن ایجاد مدل به دیتابیس‌های دارای قابلیت مشخص       |
|  `required_db_vendor`   |              محدود کردن مدل به نوع مشخصی از دیتابیس               |
|    `select_on_save`     |            استفاده از الگوریتم قدیمی ذخیره‌سازی Django            |
|        `indexes`        |                     تعریف ایندکس‌های دیتابیس                      |
|    `unique_together`    |                     یکتا بودن ترکیب چند فیلد                      |
|      `constraints`      |                     تعریف محدودیت‌های دیتابیس                     |
|     `verbose_name`      |                     تعیین نام نمایشی مفرد مدل                     |
|  `verbose_name_plural`  |                     تعیین نام نمایشی جمع مدل                      |

---
**تنظیم verbose_name :**

نام نمایشی مفرد مدل را مشخص می‌کند. این نام در بخش‌هایی مانند پنل مدیریت Django نمایش داده می‌شود. اگر این تنظیم را ننویسی، Django نام کلاس مدل را به شکل قابل‌خواندن تبدیل می‌کند.
```python
class Meta:
    verbose_name = 'محصول'
```

**تنظیم verbose_name_plural :**

نام نمایشی جمع مدل را مشخص می‌کند.
```python
class Meta:
    verbose_name = 'محصول'
    verbose_name_plural = 'محصولات'
```
مثلاً در پنل Admin، نام مدل به شکل «محصولات» نمایش داده می‌شود. این دو تنظیم در پروژه‌های فارسی بسیار کاربردی هستند.

---
**تنظیم db_table :**

نام جدول مربوط به مدل را در دیتابیس مشخص می‌کند. به‌صورت پیش‌فرض Django نام جدول را از ترکیب نام اپلیکیشن و نام مدل می‌سازد. مثلاً اگر نام اپلیکیشن `product_module` و نام مدل `Product` باشد، نام جدول به‌صورت زیر خواهد بود:
```python
product_module_product
```
اما با استفاده از `db_table` می‌توانیم نام جدول را تغییر دهیم:
```python
class Meta:
    db_table = 'products'
```
در این حالت نام جدول در دیتابیس برابر با `products` خواهد بود.
کاربرد آن برای زمانی هست که بخواهیم نام جداول دیتابیس را خودمان مدیریت کنیم یا بخواهیم به یک جدول موجود در دیتابیس متصل شویم.

---
**تنظیم db_table_comment :**

برای ثبت توضیحات درباره جدول دیتابیس استفاده می‌شود.
```python
class Meta:
    db_table_comment = 'Table containing product information'
```
این توضیح می‌تواند برای افرادی که مستقیماً با دیتابیس کار می‌کنند مفید باشد.
البته پشتیبانی از توضیحات جدول به نوع دیتابیس بستگی دارد.

---
**تنظیم db_tablespace :**

برای مشخص کردن فضای ذخیره‌سازی جدول (Tablespace) استفاده می‌شود.
```python
class Meta:
    db_tablespace = 'my_tablespace'
```
مفهوم Tablespace در بعضی سیستم‌های مدیریت دیتابیس است که محل یا فضای ذخیره‌سازی اشیای دیتابیس را مدیریت می‌کند. این تنظیم بیشتر در پروژه‌های سازمانی و دیتابیس‌هایی مانند PostgreSQL کاربرد دارد و در همه دیتابیس‌ها پشتیبانی نمی‌شود.

---
**تنظیم ordering :**

یکی از کاربردی‌ترین تنظیمات `Meta` است. با استفاده از آن می‌توانیم ترتیب پیش‌فرض دریافت رکوردهای یک مدل را مشخص کنیم. فرض کن مدل Product دارای فیلدی به نام `price` است.
```python
class Meta:
    ordering = ['price']
```
حالا وقتی بنویسیم:
```python
Product.objects.all()
```
محصولات به‌صورت پیش‌فرض از ارزان‌ترین به گران‌ترین مرتب می‌شوند. برای مرتب‌سازی نزولی از علامت `-` استفاده می‌کنیم:
```python
class Meta:
    ordering = ['-price']
```
حالا محصولات از گران‌ترین به ارزان‌ترین مرتب خواهند شد.
می‌توان چند فیلد را نیز برای مرتب‌سازی مشخص کرد:
```python
class Meta:
    ordering = ['category', '-price']
```
در این مثال:
1. ابتدا براساس دسته‌بندی مرتب‌سازی انجام می‌شود.
2. سپس محصولات هر دسته‌بندی براساس قیمت، به‌صورت نزولی مرتب می‌شوند.

---
**تنظیم get_latest_by :**

این گزینه مشخص می‌کند وقتی از متدهای `latest` و `earliest` استفاده می‌کنیم، کدام فیلد مبنای تشخیص جدیدترین یا قدیمی‌ترین رکورد باشد. فرض کن مدل Blog دارای فیلدی به نام `published_date` است:
```python
class Meta:
    get_latest_by = 'published_date'
```
حالا می‌توانیم بنویسیم:
```python
latest_post = Blog.objects.latest()
```
جنگو، جدیدترین پست را براساس `published_date` برمی‌گرداند.
برای قدیمی‌ترین پست:
```python
earliest_post = Blog.objects.earliest()
```
حتی می‌توان چند فیلد را مشخص کرد:
```python
class Meta:
    get_latest_by = ['-priority', 'published_date']
```
این گزینه به‌ خصوص در مدل‌هایی که اطلاعات تاریخی دارند، مانند سفارش‌ها، مقالات و تراکنش‌ها کاربرد دارد.

---
**تنظیم indexes :**

برای ایجاد ایندکس در دیتابیس استفاده می‌شود. ایندکس باعث می‌شود جست‌وجو و فیلتر کردن اطلاعات در بسیاری از شرایط سریع‌تر انجام شود.
مثلاً در مدل Product:
```python
class Product(models.Model):
    title = models.CharField(max_length=300)
    price = models.IntegerField()

    class Meta:
        indexes = [
            models.Index(fields=['price'])
        ]
```
در این مثال، یک ایندکس روی فیلد `price` ایجاد می‌شود. اگر مرتباً چنین کوئری‌ای اجرا کنی:
```python
Product.objects.filter(price=1000000)
```
وجود ایندکس می‌تواند عملکرد جست‌وجو را بهبود دهد.همچنین امکان ایجاد ایندکس ترکیبی وجود دارد:
```python
class Meta:
    indexes = [
        models.Index(
            fields=['category', 'price'],
            name='category_price_idx'
        )
    ]
```
این ایندکس برای کوئری‌هایی که با هر دو فیلد دسته‌بندی و قیمت کار می‌کنند، می‌تواند مفید باشد.
نکته: ایندکس همیشه باعث افزایش سرعت نمی‌شود؛ ایجاد ایندکس فضای بیشتری مصرف می‌کند و ممکن است عملیات درج و ویرایش اطلاعات را نیز پرهزینه‌تر کند. پس بهتر است براساس الگوی کوئری‌های واقعی ایجاد شود.

---
**تنظیم constraints :**

برای تعریف محدودیت‌ها و قوانین مربوط به اطلاعات در سطح دیتابیس استفاده می‌شود. این گزینه بسیار مهم است؛ زیرا می‌توانیم از ذخیره شدن اطلاعات نامعتبر یا تکراری جلوگیری کنیم. دو مورد پرکاربرد آن را بررسی کنیم.

1. **مورد CheckConstraint :** فرض کن می‌خواهیم قیمت محصولات همیشه بیشتر از صفر باشد:
```python
from django.db import models


class Product(models.Model):
    title = models.CharField(max_length=300)
    price = models.IntegerField()

    class Meta:
        constraints = [
            models.CheckConstraint(
                condition=models.Q(price__gt=0),
                name='price_must_be_positive'
            )
        ]
```
در این حالت دیتابیس اجازه ثبت محصولی با قیمت صفر یا منفی را نمی‌دهد.

2. فرض کن نمی‌خواهیم دو دسته‌بندی با `url_title` یکسان داشته باشیم:
```python
class ProductCategory(models.Model):
    title = models.CharField(max_length=300)
    url_title = models.CharField(max_length=300)

    class Meta:
        constraints = [
            models.UniqueConstraint(
                fields=['url_title'],
                name='unique_category_url_title'
            )
        ]
```
حالا مقدار `url_title` باید در تمام رکوردهای جدول منحصربه‌فرد باشد.
تفاوت `constraints` با اعتبارسنجی معمولی این است که محدودیت‌های دیتابیس در سطح دیتابیس نیز اعمال می‌شوند؛ بنابراین صرفاً متکی به اعتبارسنجی فرم Django نیستند. البته اعتبارسنجی مدل و فرم همچنان می‌تواند جداگانه وجود داشته باشد.

---
**تنظیم unique_together :**

این تنظیم برای مشخص کردن یکتا بودن ترکیب چند فیلد استفاده می‌شود. مثلاً فرض کن می‌خواهیم یک نام کاربری در هر شرکت فقط یک بار ثبت شود؛ اما همان نام کاربری در شرکت دیگری مجاز باشد.
```python
class Meta:
    unique_together = [
        ['company', 'username']
    ]
```
یعنی ترکیب `company` و `username` باید منحصربه‌فرد باشد.

در نسخه‌های جدید Django بهتر است به‌جای `unique_together` از `UniqueConstraint` داخل `constraints` استفاده کنیم.

نسخه پیشنهادی:
```python
class Meta:
    constraints = [
        models.UniqueConstraint(
            fields=['company', 'username'],
            name='unique_company_username'
        )
    ]
```
تنظیم `UniqueConstraint` امکانات بیشتری نسبت به `unique_together` دارد و انتخاب مناسب‌تری برای کدنویسی جدید است.

---
**تنظیم abstract :**

با استفاده از این گزینه می‌توانیم یک مدل انتزاعی (Abstract Model) ایجاد کنیم. مدل انتزاعی خودش جدول مستقلی در دیتابیس نخواهد داشت؛ بلکه فیلدهای آن به مدل‌هایی که از آن ارث‌بری می‌کنند منتقل می‌شوند.
مثال :
```python
class BaseModel(models.Model):
    created_at = models.DateTimeField(
        auto_now_add=True
    )
    updated_at = models.DateTimeField(
        auto_now=True
    )
    class Meta:
        abstract = True
```
حالا می‌توانیم در مدل‌های دیگر از آن ارث‌بری کنیم:
```python
class Product(BaseModel):
    title = models.CharField(max_length=300)
    price = models.IntegerField()
```
در این حالت مدل `Product` علاوه بر `title` و `price`، فیلدهای `created_at` و `updated_at` را نیز خواهد داشت.
این روش برای جلوگیری از تکرار فیلدهای مشترک در مدل‌های مختلف بسیار کاربردی است.

---
**تنظیم proxy :**

با استفاده از این گزینه می‌توانیم یک Proxy Model ایجاد کنیم. Proxy Model از یک مدل دیگر ارث‌بری می‌کند، اما جدول دیتابیس جدیدی ایجاد نمی‌کند.
مثال:
```python
class Product(models.Model):
    title = models.CharField(max_length=300)
    price = models.IntegerField()

class ExpensiveProduct(Product):
    class Meta:
        proxy = True
        ordering = ['-price']
```
در این مثال:
- مدل `Product` جدول اصلی دیتابیس را دارد.
- مدل `ExpensiveProduct` جدول جدیدی ایجاد نمی‌کند.
- هر دو مدل از همان اطلاعات و جدول استفاده می‌کنند.
- می‌توانیم رفتار Python-level، Manager یا ترتیب پیش‌فرض را برای مدل پروکسی تغییر بدهیم.
برای مثال :
```python
ExpensiveProduct.objects.all()
```
محصولات را براساس قیمت، از گران به ارزان دریافت می‌کند.

تفاوت `abstract` و `proxy` را فراموش نکن:

|           ویژگی            |               Abstract Model                | Proxy Model |
| :------------------------: | :-----------------------------------------: | :---------: |
|         جدول مستقل         |                    ندارد                    |    ندارد    |
| انتقال فیلدها به مدل فرزند |                     بله                     |     خیر     |
|    استفاده از جدول والد    | خیر، در مدل‌های معمولی جدول‌های مستقل دارند |     بله     |
|   امکان تغییر رفتار مدل    |                     بله                     |     بله     |

---
**تنظیم managed :**

این گزینه مشخص می‌کند که آیا Django مسئول مدیریت چرخه عمر جدول دیتابیس این مدل باشد یا خیر.
مقدار پیش‌فرض:
```python
managed = True
```
یعنی Django از طریق Migrationها ساختار جدول را ایجاد، تغییر و حذف می‌کند. اما اگر بنویسیم:
```python
class Meta:
    managed = False
```
جنگو، جدول این مدل را از طریق Migrationها ایجاد، تغییر یا حذف نمی‌کند.
این گزینه زمانی کاربرد دارد که بخواهیم به جدولی متصل شویم که از قبل توسط سیستم دیگری ایجاد شده است؛ مثلاً یک جدول قدیمی یا Database View.

نکته مهم: `managed=False` به معنی فقط‌خواندنی شدن مدل نیست. همچنان می‌توانی از ORM برای خواندن، درج یا ویرایش اطلاعات استفاده کنی؛ البته موفقیت عملیات به ساختار واقعی جدول و مجوزهای دیتابیس بستگی دارد.

---
**تنظیم app_label :**

این گزینه مشخص می‌کند یک مدل متعلق به کدام اپلیکیشن است. معمولاً Django با توجه به محل تعریف مدل و اپلیکیشن ثبت‌شده در `INSTALLED_APPS`، این موضوع را تشخیص می‌دهد. اما در شرایط خاص، مثلاً زمانی که مدل را خارج از ساختار معمول اپلیکیشن تعریف کرده‌ایم، می‌توانیم از آن استفاده کنیم:
```python
class Product(models.Model):
    title = models.CharField(max_length=300)

    class Meta:
        app_label = 'product_module'
```
در پروژه‌های معمولی نیازی به تعریف دستی این گزینه نداریم.

---
**تنظیم default_related_name :**

این گزینه نام پیش‌فرض رابطه معکوس را برای روابطی که به این مدل اشاره می‌کنند مشخص می‌کند. مثلاً:
```python
class Product(models.Model):
    title = models.CharField(max_length=300)

    class Meta:
        default_related_name = 'products'
```
حالا اگر مدل دیگری به `Product` یک ForeignKey داشته باشد و برای آن `related_name` جداگانه مشخص نشده باشد، می‌توان از نام `products` برای رابطه معکوس استفاده کرد. برای مثال:
```python
class ProductReview(models.Model):

    product = models.ForeignKey(
        Product,
        on_delete=models.CASCADE
    )
```
دسترسی از سمت محصول:
```python
product.products.all()
```
البته در این مثال، نام‌گذاری `products` مناسب نیست؛ چون در واقع به‌جای خود محصولات، نظرات مرتبط با محصول را دریافت می‌کنیم. بهتر است مثلاً از `reviews` استفاده کنیم. این گزینه همچنین `related_query_name` را تنظیم می‌کند.

نکته: اگر از `default_related_name` در مدل‌های پایه انتزاعی استفاده می‌کنی، باید مراقب تداخل نام‌ها بین مدل‌های فرزند باشی.

---
**تنظیم default_manager_name :**

این گزینه نام Manager پیش‌فرض مدل را مشخص می‌کند. در Django، Manager ابزاری است که از طریق آن عملیات Query روی مدل انجام می‌شود. مثلاً به‌صورت پیش‌فرض:
```python
Product.objects.all()
```
در این مثال `objects` همان Manager پیش‌فرض است. فرض کن Manager اختصاصی به نام `available_products` تعریف کرده‌ای:
```python
class ProductManager(models.Manager):
    def get_queryset(self):
        return super().get_queryset().filter(is_active=True)
```
حالا می‌توانی آن را به مدل متصل کنی:
```python
class Product(models.Model):

    title = models.CharField(max_length=300)
    is_active = models.BooleanField(default=False)

    available_products = ProductManager()

    class Meta:
        default_manager_name = 'available_products'
```
حالا Manager پیش‌فرض مدل به `available_products` تغییر کرده است. در نتیجه:
```python
Product._default_manager.all()
```
از Manager جدید استفاده می‌کند.

نکته: تغییر Manager پیش‌فرض ممکن است روی رفتار بخش‌هایی از Django مانند Admin و فرم‌های مبتنی بر مدل تأثیر بگذارد؛ بنابراین باید با دقت انجام شود.

---
**تنظیم base_manager_name :**

این گزینه مشخص می‌کند Django از کدام Manager به‌عنوان Manager پایه مدل استفاده کند.
```python
class Meta:
    base_manager_name = 'all_objects'
```

تفاوت دو گزینه:

|         تنظیم          |         ویژگی         |
| :--------------------: | :-------------------: |
| `default_manager_name` | تعیین Manager پیش‌فرض |
|  `base_manager_name`   |  تعیین Manager پایه   |
در Manager پایه (`_base_manager`) به‌خصوص هنگام دسترسی به رکوردهای مرتبط اهمیت دارد. مثلاً اگر Manager پیش‌فرض فقط محصولات فعال را نمایش دهد، Manager پایه باید طوری طراحی شود که بتواند رکوردهای مرتبط را بدون فیلترهای محدودکننده پیدا کند. این دو تنظیم بیشتر در پروژه‌هایی کاربرد دارند که Managerهای اختصاصی و فیلترهای سراسری دارند.

---
**تنظیم default_permissions :**

جنگو به‌صورت خودکار برای هر مدل چهار مجوز پیش‌فرض ایجاد می‌کند:
```python
('add', 'change', 'delete', 'view')
```
این مجوزها به‌ترتیب اجازه افزودن، تغییر، حذف و مشاهده رکوردهای مدل را می‌دهند. با استفاده از `default_permissions` می‌توانیم این مجموعه را تغییر دهیم. مثلاً:
```python
class Meta:
    default_permissions = ('add', 'change', 'view')
```
در این حالت مجوز حذف به‌صورت پیش‌فرض برای مدل ایجاد نمی‌شود. یا:
```python
class Meta:
    default_permissions = ()
```
یعنی هیچ‌کدام از مجوزهای پیش‌فرض برای مدل ایجاد نشوند.

نکته مهم: اگر می‌خواهی مجوزهای پیش‌فرضی ایجاد نشوند، باید این تنظیم را پیش از اجرای Migration اولیه مدل مشخص کنی.

---
**تنظیم permissions :**

اگر بخواهیم علاوه بر مجوزهای پیش‌فرض، مجوزهای اختصاصی داشته باشیم، از این گزینه استفاده می‌کنیم. مثلاً در فروشگاه بخواهیم مجوزی برای تأیید محصولات تعریف کنیم:
```python
class Meta:
    permissions = [
        (
            'can_approve_product',
            'امکان تأیید محصول'
        )
    ]
```
اینجا یک مجوز اختصاصی به نام `can_approve_product` ایجاد می‌شود. می‌توانیم برای بررسی مجوز کاربر از دستور زیر استفاده کنیم:
```python
request.user.has_perm(
    'product_module.can_approve_product'
)
```
اگر کاربر این مجوز را داشته باشد، نتیجه `True` خواهد بود. توجه کن که تعریف مجوز به‌تنهایی باعث نمی‌شود یک عملیات در View مسدود شود؛ باید در کد برنامه نیز مجوز کاربر را بررسی کنیم.

---
**تنظیم order_with_respect_to :**

این گزینه زمانی کاربرد دارد که بخواهیم رکوردهای مرتبط با یک رکورد والد، ترتیب اختصاصی داشته باشند. مثلاً فرض کن هر محصول چندین نظر دارد و می‌خواهیم ترتیب نمایش نظرات هر محصول را جداگانه مدیریت کنیم.
```python
class Product(models.Model):
    title = models.CharField(max_length=300)


class ProductComment(models.Model):

    product = models.ForeignKey(
        Product,
        on_delete=models.CASCADE
    )

    text = models.TextField()

    class Meta:
        order_with_respect_to = 'product'
```
با این تنظیم، Django یک فیلد داخلی به نام `_order` به جدول `ProductComment` اضافه می‌کند. همچنین متدهای زیر برای مدیریت ترتیب نظرات در اختیارمان قرار می‌گیرند:
```python
product.get_productcomment_order()
```
دریافت ترتیب شناسه نظرات:
```python
product.set_productcomment_order([3, 1, 2])
```
تعیین ترتیب نظرات:
برای هر نظر نیز متدهای زیر فراهم می‌شوند:
```python
comment.get_next_in_order()
comment.get_previous_in_order()
```

نکته: وقتی `order_with_respect_to` استفاده شود، Django به‌صورت خودکار `ordering` را براساس فیلد داخلی `_order` تنظیم می‌کند؛ بنابراین نمی‌توان هم‌زمان در همان Meta از `ordering` استفاده کرد.

---
**تنظیم required_db_features :**

این گزینه مشخص می‌کند یک مدل فقط در دیتابیس‌هایی که قابلیت‌های خاصی دارند، در فرایند Migration در نظر گرفته شود. مثلاً:
```python
class Meta:
    required_db_features = ['gis_enabled']
```
در این مثال، مدل فقط زمانی در Migrationها در نظر گرفته می‌شود که دیتابیس مورد استفاده از قابلیت GIS پشتیبانی کند.
این گزینه بیشتر برای پروژه‌هایی با چند نوع دیتابیس یا قابلیت‌های تخصصی دیتابیس استفاده می‌شود.

---
**تنظیم required_db_vendor :**

با این گزینه می‌توانیم مشخص کنیم یک مدل فقط برای یک نوع دیتابیس مشخص در نظر گرفته شود. مثلاً:
```python
class Meta:
    required_db_vendor = 'postgresql'
```
در این حالت، مدل فقط در صورت استفاده از PostgreSQL در فرایند Migration لحاظ می‌شود. مقادیر شناخته‌شده برای دیتابیس‌های داخلی Django عبارت‌اند از:
```python
'sqlite'
'postgresql'
'mysql'
'oracle'
```
این تنظیمات پیشرفته هستند و در پروژه‌های معمولی فروشگاهی اغلب به آن‌ها نیازی نداریم.

---
**تنظیم select_on_save :**

این گزینه مشخص می‌کند Django هنگام ذخیره اطلاعات از الگوریتم قدیمی ذخیره‌سازی استفاده کند یا خیر.
```python
class Meta:
    select_on_save = True
```
در حالت عادی Django ابتدا تلاش می‌کند با `UPDATE` اطلاعات رکورد موجود را تغییر دهد و در شرایط لازم `INSERT` انجام دهد. با فعال کردن `select_on_save`، از الگوریتم قدیمی‌تری استفاده می‌شود که پیش از تصمیم‌گیری درباره درج یا به‌روزرسانی، وجود رکورد را با `SELECT` بررسی می‌کند. این گزینه در شرایط خاص، مثلاً در برخی تعاملات با Triggerهای PostgreSQL، می‌تواند کاربرد داشته باشد. مقدار پیش‌فرض آن `False` است و معمولاً نیازی به تغییر آن نداریم.

---
**دو ویژگی فقط‌خواندنی Meta :**

علاوه بر تنظیماتی که معرفی کردیم، Django دو ویژگی مهم دیگر در اختیارمان قرار می‌دهد:

**ویژگی label :**
```python
Product._meta.label
```
**خروجی فرضی :**
```python
product_module.Product
```

**ویژگی label_lower :**
همان اطلاعات را با حروف کوچک برمیگرداند:
```python
Product._meta.label_lower
```
خروجی:
```python
product_module.product
```
این دو ویژگی از طریق `_meta` قابل دسترسی هستند و نباید آن‌ها را به‌عنوان تنظیماتی که داخل کلاس `Meta` تعریف می‌کنیم در نظر بگیریم.

---
**مثال کاربردی برای پروژه فروشگاهی :**

حالا فرض کن بخواهیم در مدل `ProductCategory` چند مورد از تنظیمات `Meta` را استفاده کنیم:
```python
class ProductCategory(models.Model):

    title = models.CharField(
        max_length=300,
        verbose_name='عنوان'
    )

    url_title = models.CharField(
        max_length=300,
        verbose_name='عنوان در URL'
    )

    def __str__(self):
        return f'{self.title} - {self.url_title}'

    class Meta:

        # نام نمایشی مفرد
        verbose_name = 'دسته بندی'

        # نام نمایشی جمع
        verbose_name_plural = 'دسته بندی ها'

        # ترتیب پیش فرض نمایش دسته بندی ها
        ordering = ['title']

        # نام جدول در دیتابیس
        db_table = 'product_categories'

        # یکتا بودن عنوان در URL
        constraints = [
            models.UniqueConstraint(
                fields=['url_title'],
                name='unique_category_url_title'
            )
        ]
```
در این مثال از پنج قابلیت استفاده کرده‌ایم:

- `verbose_name`
- `verbose_name_plural`
- `ordering`
- `db_table`
- `constraints`
البته این فقط یک نمونه آموزشی است و باید یکتا بودن `url_title` با نیاز واقعی فروشگاهت مطابقت داشته باشد.

---
**توضیحات تکمیلی:**

نکته اول: استفاده از Meta اجباری نیست. فقط زمانی آن را تعریف می‌کنیم که بخواهیم رفتار پیش‌فرض مدل را تغییر بدهیم یا Metadata خاصی برای آن تعیین کنیم.
نکته دوم: تغییر بعضی تنظیمات Meta نیازمند Migration است.
برای مثال، تغییر `db_table`، اضافه کردن `constraints` یا `indexes` و تغییر `order_with_respect_to` ممکن است نیازمند ایجاد و اجرای Migration باشد.
```python
python manage.py makemigrations
python manage.py migrate
```
نکته سوم: هر تنظیمی که در کلاس Meta استفاده می‌شود، الزاماً تنظیم مربوط به مدل دیتابیس نیست. برای مثال، `verbose_name` برای نام نمایشی مدل است، اما `constraints` محدودیت‌هایی در سطح دیتابیس ایجاد می‌کند.
همچنین تنظیم `DEFAULT_AUTO_FIELD` که قبلاً درباره هشدار آن صحبت کردیم، داخل `settings.py` یا تنظیمات `AppConfig` قرار می‌گیرد، نه داخل `Model.Meta`.

یک نکته پایانی: کلاس `Meta` در `ModelForm` هم وجود دارد، اما تنظیمات آن با `Meta` مدل متفاوت است. مثلاً در `ModelForm.Meta` با گزینه‌هایی مثل `model`، `fields`، `exclude` و `widgets` سروکار داریم. 

---
**پیشنهاد برای اولویت یادگیری :**

لازم نیست تمام تنظیمات را از ابتدا حفظ کنیم. برای کار با مدل‌های Django، این دسته‌بندی را پیشنهاد می‌کنیم:

**اولویت اول؛ پرکاربرد:**

1. `verbose_name`
2. `verbose_name_plural`
3. `ordering`
4. `db_table`
5. `indexes`
6. `constraints`
7. `default_permissions`
8. `permissions`

**اولویت دوم؛ توسعه مدل‌ها و روابط:**
1. `abstract`
2. `proxy`
3. `default_related_name`
4. `get_latest_by`
5. `order_with_respect_to`
6. `managed`

**اولویت سوم؛ تنظیمات پیشرفته :**
1. `app_label`
2. `base_manager_name`
3. `default_manager_name`
4. `db_tablespace`
5. `db_table_comment`
6. `required_db_features`
7. `required_db_vendor`
8. ``select_on_save``
9. `unique_together`

---
