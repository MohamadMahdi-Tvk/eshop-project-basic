**Models**

ما میتونیم با ORM که خود جنگو پیاده سازی کرده بدون دانش زبان SQL، با دیتابیس به سادگی کار کنیم؛ کلاس های مدل خود را باید در فایل models.py در اپ خود ایجاد کنیم.

**روند ایجاد یک کلاس Model :**
1. باید یک کلاس برای مدل خود بسازیم و حتما باید از کلاس Model درون ماژول models ارث بری انجام دهد.
2. داخل این کلاس فیلد های مدنظر خود را تعریف میکنیم ولی مقدار دهی انجام نمیدهیم، صرفا یک شمای کلی ایجاد میکنیم.
3. در جنگو نوع فیلد های متفاوتی برای کلاس مدل وجود دارد که کاملش رو میتونیم با سرچ Django Models Fields و در داکیومنت خود Django مشاهده کنیم. چند مورد از آنها بصورت زیر است:

**نوع CharField :**
این نوع برای متن های کوتاه مناسب هست، مثل تایتل ها و غیره، در کانستراکتور حداکثر طول رشته رو مشخص میکنیم.

**نوع IntegerField :**
برای فیلدی که قرار هست نوع عددی صحیح داشته باشد.

**نوع DecimalField :**
برای فیلدی که قرار هست نوع عددی اعشاری داشته باشد.

4. در جنگو، نیازی نیست فیلد کلید اصلی یا همان آیدی رو ایجاد کنیم، این فیلد بصورت اتوماتیک به کلاس اضافه میشود، چونکه کلاس ما از مدل ارث بری کرده است؛ پس نیازی به افزودن فیلد آیدی نیست، مگر بخواهیم ساختار رو تغییر بدیم که بحث آن جداست.

---
**مبحث migrations :**

به واسطی که میاد پل یا ارتباطی بین اپلیکیشن و دیتابیس میشود ORM گفته میشوند.
فولدر های migrations، درون هر اپ پروژه وجود دارد. زمان هایی هست میخواهیم ویژگی جدیدی در پروژه ی خود اضافه کنیم؛ در این زمان باید دیتابیس هم از این تغییرات آگاه کنیم، مثلا دیتابیس متوجه این بشه که یک فیلد جدیدی ایجاد کردیم یا فیلدی تغییر داده ایم، یا یک مدل یا جدول جدیدی ایجاد کرده ایم؛ این تغییرات باید به نحوی به دیتابیس منتقل شود. پس اگر بخواهیم مدلی ایجاد یا تغییر دهیم باید با استفاده از مایگریشن ها تغییراتی که در کد ایجاد کرده ایم را به دیتابیس ارسال کنیم؛ با دستور python manage.py میتونیم مجموعه ای از دستورات رو مشاهده کنیم. دستورات makemigrations و migrate وظیفه ی شناسایی تغییرات و اعمال کردن آن درون دیتابیس را دارند.

**مراحل ایجاد یک migration جدید :**

1. برای بررسی تغییرات جدید، ابتدا باید دستور زیر را در ترمینال وارد کنیم:
```python
python manage.py makemigrations
```
وقتی این دستور را در ترمینال نوشتیم، میاد خودش یک فایل پایتون جدید درون فولدر migrations ایجاد میکند و خودش اتوماتیک مدل یا مدل هایی که در فایل models.py ایجاد کرده ایم رو میسازد.
اگر قصد تغییری در مدل داریم، هرگز و هرگز نباید به فایل های فولدر مایگریشنز دست بزنیم؛ این فایل ها اتوماتیک توسط پایتون ساخته میشوند و براساس تغییراتی هستند که ما در مدل هامون انجام میدهیم، اگر قصد داشتیم قبل از آپدیت دیتابیس تغییری ایجاد کنیم، باید بریم داخل مدل و آن مدل رو عوض کنیم و دوباره با دستور makemigrations  یک مایگریشن جدید ایجاد کنیم. پس قبل از اعمال تغییرات در دیتابیس خود، باید از این دستور استفاده کنیم.

2. برای اعمال تغییرات در دیتابیس باید دستور زیر را در ترمینال وارد کنیم:
```python
python manage.py migrate
```
این مرحله برای این هست که تمامی migration هایی که ایجاد شده اند به دیتابیس انتقال داده شود و تغییراتی که ایجاد شده اند رو در دیتابیس هم اعمال کند؛ با زدن این دستور، جنگو میره داخل تمامی فولدر های migrations درون تمامی اپ های پروژه و همه ی تغییراتی که اعمال نشده اند یا جدید هستند رو در دیتابیس اعمال میکند.

3. دیتابیس داخلی پروژه های جنگو، Sqlite3 است و میتونیم باهاش کار کنیم. اسمی که برای جداول درنظر میگیرد به این صورت هست که اگر اسم کلاس مدل Product باشد، اسم جدول را به این صورت قرار میدهد: product_module_porduct؛ در اینجا اسم اپ ما را یعنی product_module رو برداشته و سپس مدلی که داخلش ساخته شده یعنی product را به آن اضافه می کند.

---
**کلاس های مدل برای یادگیری** :

```python
from django.db import models  
from django.core.validators import MinValueValidator, MaxValueValidator  
from django.urls import reverse  
from django.utils.text import slugify


class ProductTag(models.Model):  
    tag = models.CharField(max_length=300, verbose_name='عنوان')  
  
    class Meta:  
        verbose_name = 'تگ محصول'  
        verbose_name_plural = 'تگ های محصولات'  
  
    def __str__(self):  
        return self.tag
        
        
class ProductCategory(models.Model):  
    title = models.CharField(max_length=300, verbose_name="عنوان")  
    url_title = models.CharField(max_length=300, verbose_name="عنوان در url")  
  
    def __str__(self):  
        return f'( {self.title} - {self.url_title} )'  
    class Meta:  
        verbose_name = 'دسته بندی'  
        verbose_name_plural = 'دسته بندی ها'
        

class ProductInformation(models.Model):  
    color = models.CharField(max_length=200, verbose_name='رنگ')  
    size = models.CharField(max_length=200, verbose_name='سایز')  
  
    def __str__(self):  
        return f'{self.size} - {self.color}'  
  
    class Meta:  
        verbose_name = 'اطلاعات تکمیلی'  
        verbose_name_plural = 'تمامی اطلاعات تکمیلی'
        

class Product(models.Model):  
    title = models.CharField(max_length=300, verbose_name='عنوان')  
    product_information = models.OneToOneField(ProductInformation, on_delete=models.CASCADE, null=True, blank=True, related_name='product', verbose_name='اطلاعات تکمیلی')  
    category = models.ForeignKey(ProductCategory, on_delete=models.CASCADE, null=True, related_name='products', verbose_name='دسته بندی')  
    product_tags = models.ManyToManyField(ProductTag, verbose_name='تگ های محصول')  
    price = models.IntegerField(verbose_name='قیمت')  
    rating = models.IntegerField(validators=[MinValueValidator(1), MaxValueValidator(5)], default=0, verbose_name='امتیاز')  
    short_description = models.CharField(max_length=360, null=True, verbose_name='توضیحات کوتاه')  
    is_active = models.BooleanField(default=False, verbose_name= 'وضعیت')  
    slug = models.SlugField(default="", null=False, db_index=True, blank=True)  
  
    def __str__(self):  
        return f"{self.title} ({self.price})"  
  
    class Meta:  
        verbose_name = 'محصول'  
        verbose_name_plural = 'محصولات'  
  
    def get_absolute_url(self):  
        return reverse('product_detail', args=[self.slug])  
  
    def save(self, *args, **kwargs):  
        self.slug = slugify(self.title)  
        super().save(*args, **kwargs)
        
```

---
**فانکشن def str(self) :**

وظیفه این متد معرفی اون نمونه ی ایجاد شده از کلاس هست و میتونیم خودمون خروجی دلخواهی برایش درنظر بگیریم؛ و اگر جای دیگری آن نمونه فراخوانی شد، خروجی ای که ما در این فانکشن گفته ایم نمایش داده میشود؛ این فانکشن را میتوانیم خودمان بازنویسی یا override کنیم و خروجی دلخواهی رو برای آن درنظر بگیریم.
```python
def __str__(self):  
	return f"{self.title} ({self.price})"
```

---
**کلاس Meta :**

در Django، کلاس داخلی `Meta` یکی از بخش‌های مهم مدل‌ها (Models) است. با استفاده از آن می‌توانیم اطلاعات و رفتارهای جانبی مدل را تنظیم کنیم؛ چندتا آیتم درون این کلاس وجود دارد که جنگو آنها را شناسایی میکند، مثلا verbose_name، نام جایگزین آیتم نمایشی داخل ادمین بصورت تکی هست و verbose_name_plural، اسم جمع آن هست و میتوان هرکدام را مقداردهی کرد. 

---
**مبحث Validators :**

یکسری فانکشن های معمولی هستند که در صورتی که عملیات معتبر نباشد، یک ارور raise میکند. اما یکسری Built-in validator هایی هم هستند که میتونیم ازشون استفاده کنیم و در داکیومنت خود سایت جنگو هم کامل وجود دارند؛ برای استفاده از آنها، باید آنها را داخل فایل مدل import کنیم، مثلا یک validator داریم برای اینکه فیلد نوع عددی یک min و max داشته باشد، باید ماژول زیر را در فایل مدل import کنیم:
```python
from django.core.validators import MinValueValidator, MaxValueValidator
```
در اینجا گفتیم validation های مربوط به min و max اعداد رو برامون import کند؛ حالا میتونیم از validator ها برای هر فیلد کلاس مدل خودمون استفاده کنیم؛ که یک لیست هست و در لیست اعتبارسنجی ها را معرفی میکنیم:
```python
rating = models.IntegerField(validators=[MinValueValidator(1), MaxValueValidator(5)], default=0, verbose_name='امتیاز') 
```

---
**آپدیت کلاس مدل (افزودن فیلد جدید) :**

اگر هر تغییری در مدل ایجاد کنیم باید حتما عملیات های migration رو انجام دهیم، اگر فیلد جدیدی رو اضافه کرده باشیم و مایگریشن کنیم، اخطار دریافت میکنیم، زیرا که ما رکوردهایی در دیتابیس داریم؛ اگر فیلد جدیدی رو اضافه کرده باشیم و migration کنیم، اخطار دریافت میکنیم، زیرا که ما رکوردهایی در دیتابیس داریم، که آن فیلد جدید رو ندارند، به همین دلیل میبایست تصمیم بگیریم که:
1. یا یک مقدار default برای فیلد درنظر بگیریم:
```python
is_active = models.BooleanField(default=False)
```
2. یا  اینه که مقدار null = True قرار بدیم که در اینصورت دیگر نیاز نیست حتما یک مقدار default برایش درنظر بگیریم و میتونه این فیلد null باشد و هیچ دیتایی درون آن وجود نداشته باشد:
```python
is_active = models.BooleanField(null=True)
```

---
**کار با محیط Shell جنگو :**

محیط Python Console در pycharm برای کار کردن با پروژه هست و برای بیشتر تست و آموزش هست و میتونیم مثلا یک آبجکت جدیدی ایجاد کنیم و کار های دیگر؛ ما میتوانیم دستورات خود را داخل این قسمت بنویسیم و با برنامه خود کار کنیم و با هر بار دستوری که مینویسیم باید اینتر رو بزنیم تا به لیست سمت راست منتقل شود؛ مثلا یک مدلی رو ادد کنیم میاد سمت راست، یا یک آبجکت جدید از مدل ایجاد کنیم دوباره میاد در لیست سمت راست، و در کل یک محیط برای آزمایش کد ها می باشد.

**مراحل import مدل، ساخت آبجکت جدید از آن و ثبت آن در دیتابیس :**

1. **وارد کردن مدل :**
```python
from product_module.models import Product
```
با این دستور سمت راست، مدل Product با مشخصات آن ظاهر میشود؛ این دستورات در پشت پرده تبدیل به دستورات SQL میشوند تا بتوانند کاری که ما میخواهیم رو در دیتابیس انجام دهند.

2. **ایجاد یک آبجکت جدید از کلاس مدل :**
```python
new_product = Product(title='samsung galaxy s26', price=120000)
```

3. **ذخیره آبجکت در دیتابیس :** اگر کلاسی از Model ارث بری کرده باشه (مثل کلاس Product) عملا میشه جزو جداول دیتابیس ما و اگر نمونه ای از آن کلاس ساخته بشه، یک متدی به آن نمونه اضافه میشه تحت عنوان save که میتونیم ازش استفاده کنیم:
```python
new_product.save()
```
4. دستور زیر، برای واکشی اطلاعات مورد استفاده قرار میگیرد، یعنی دیتاها یا object های موجود درون جدول Product درون دیتابیس را واکشی کن:
```python
Product.objects
```
5. بعد از objects، میتوان از فانکشن های متنوعی استفاده کرد.
6. مثلا دستور زیر، queryset شامل objectt های ما را برمیگرداند؛ میتونیم آبجکت های ادد شده رو مشاهده کنیم:
```python
Product.objects.all()
```
7. مشاهده اولین آبجکت ادد شده :
```python
Product.objects.all()[0]
```
8. مشاهده فیلد title برای اولین آبجکت ادد شده برای جدول Product :
```python
Product.objects.all()[0].title
```

نکته: در استفاده از فانکشن Product.objects.all اگر متد `__str__` کلاس مدل رو  override کرده باشیم ، خروجی آن نمایش داده میشود.

نکته: اگر خواستیم داخل محیط terminal یا خارج از محیط pycharm این اعمال را انجام دهیم، میبایست اول دستور python manage.py shell رو بنویسیم، سپس میتونیم دستورات بالا را داخل ترمینال بنویسیم، ولی همان محیط پایتون کنسول بهتر هست و پیشنهاد میشود.

نکته: با دستور new_product = None میتونیم متغییر ایجاد شده درون کنسول را خالی از دیتا کنیم.

**توضیحات تکمیلی :**

اگر در محیط pycharm کدنویسی می کنیم، یک بخشی دارد به اسم Python Console، که برای کار با کلاس های مدل عالی است، ولی اگر در محیط Vs Code کدنویسی می کنیم، باید دستور زیر را در ترمینال تایپ کنیم تا محیط Shell برای ما باز شود:
```python
python manage.py shell
```

الان میتوانیم با مدل های پروژه در محیط Shell کار کنیم. مرحله به مرحله پیش میرویم:

1. وارد کردن کلاس مدل مورد نظر در Shell :
```python
from product_module.models import Product
```
2. ایجاد یک آیتم جدید:
```python
Product.objects.create(title="samsung galaxy s9", price=20000)
```

3. گرفتن اولین آیتم بوسیله ایندکس آن:
```python
first_product = Product.objects.all()[0]
```
4. گرفتن مقدار فیلد مورد نظر بوسیله اسم فیلد:
```python
first_product.title
```
5. تغییر مقدار فیلد مورد نظر:
```python
first_product.short_description = 'گوشی سامسونگ گلکسی اس 26'
first_product.is_active = True
```
6. بعد از تغییرات باید فانکشن save را روی آن دیتا اعمال کنیم تا تغییرات در دیتابیس ذخیره شود:
```python
first_product.save()
```
7. حذف یک آیتم:
```python
second_product = Product.objects.all()[1] # گرفتن آیتم مورد نظر
second_product.delete() # حذف آیتم
```

**فانکشن get :**

این دستور فقط یک دیتا را بنابه یک شرایط واکشی میکند مثلا آیتمی رو از جدول بیار که id آن یک عدد خاصی باشد، ما از این دستور زمانی استفاده میکنیم، که مطمئن هستیم از اون آیتم حتما یک دونه وجود دارد وگرنه اگه دوتا باشد ارور میدهد:
```python
# واکشی یک آیتم براساس شرط آیدی آن
Product.objects.get(id=4)

# واکشی یک آیتم براساس شرط عنوان یا اسم آن
Product.objects.get(title="samsung galaxy s26")
```

**فانکشن filter :**

مثل فانکشن get هست، ولی این بار چندین آیتم هم میتواند برگرداند و میتونیم دیتای فیلتر شده را برگردانیم. اگر آیتمی وجود نداشت، به ما ارور نمیدهد و فقط یک QuerySet خالی برمیگرداند.
**فیلتر با یک شرط:**
```python
Product.objects.filter(is_active=True)
```
**فیلتر با دو شرط:**
```python
Product.objects.filter(is_active=True, rating=5)
```

**داکیومنت تمامی filter ها:**
`https://docs.djangoproject.com/en/6.1/topics/db/queries/`

**دستور (lower than) و (lower than or equal):**
برای شروط کوچکتر و یا کوچکتر مساوی استفاده میشود.
```python
Product.objects.filter(rating__lt=4)
Product.objects.filter(rating__lte=4)
```
**دستور (greater than) و (greater than or equal):**
برای شروط بزرگتر و یا بزرگتر مساوی استفاده میشود.
```python
Product.objects.filter(rating__gt=4)
Product.objects.filter(rating__gte=4)
```

**دستور contains:**
اون متن یا حروفی که شامل آن چیزی باشد که بهش میدیم رو برمیگرداند؛ در این دستور حروف بزرگ و کوچک اهمیت دارد:
```python
Product.objects.filter(title__contains="s20")
```
**دستور icontains:**
مثل دستور contains است، ولی حروف کوچک و بزرگ برایش اهمیتی ندارد:
```python
Product.objects.filter(title__icontains="Samsung")
```
**نکته مهم:** چون دستوراتی که ما مینویسیم به دستورات دیتابیسی تبدیل میشوند، برخی دیتابیس ها در یکسری موارد تفاوت دارند، مثلا در sqlite مهم نیست برایش دستور contains یا icontains رو مشخص کنیم و در نهایت برایش حروف کوچک و بزرگ اهمیتی ندارد ولی برای دیتابیسی مثل MySql حروف بزرگ و کوچک اهمیت دارد؛ پس باید در انتخاب دستورات خود به نوع دیتابیس هم توجه شود که در نهایت چه خروجی به ما میدهد.

**نکته filter چند شرطی:**
اگر چند شرط را در متد filter استفاده کنیم، میاد و And آن را بررسی میکند، یعنی هر دو شرط حتما باید برقرار باشند تا دستور اجرا شود، مثلا:
```python
Product.objects.filter(is_active=True, rating__gt=3)
```
اگر خواسته باشیم که شرط Or بررسی شود، باید کوئری پیشرفته با Q بنویسیم.

---
**ایجاد کوئری های پیشرفته با Q :**

میتونیم کوئری های پیشرفته تری رو برای کلاس مدل خود ایجاد کنیم، اول باید فایل مربوطه به آن را ایمپورت کنیم:
```python
form django.db.models import Q
```

**نمونه کوئری های پیشرفته ای که میتوان ایجاد کرد:**

1. کوئری میخواهیم ایجاد کنیم که یا is_active=True باشد یا rating آنها بزرگتر از 3 باشد؛ با این سینتکس مینویسیم:
```python
Product.objects.filter(Q(is_active=True) | Q(rating__gt=3))
```

2. میتوانیم ترکیبی از And و Or به این صورت استفاده کنیم؛ یعنی در اینجا، اونهایی رو بیاره که یا is_active=True یا rating > 3، و علاوه بر آن، اونهایی که rating < 5 باشد:
```python
Product.objects.filter(Q(is_active=True) | Q(rating__gt=3), rating__lt=5)
```

3. اگر ترکیبی استفاده میکنیم باید حتما قسمت Q اول نوشته شود و سپس در پارامتر های بعدی میتونیم بصورت حالت پیش فرض عادی بنویسیم، اما میتونیم گزاره عادی هم داخل Q ایجاد کنیم و مشکلی ندارد:
```python
Product.objects.filter(Q(is_active=True) | Q(rating__gt=3), Q(rating__lt=5))
```
الان چون در گزاره عادی از Q استفاده کردیم، میتونیم اولین پارامتر هم آن را بنویسیم:
```python
Product.objects.filter(Q(rating__lt=5), Q(is_active=True) | Q(rating__gt=3))
```

نکته مهم : در زمانی که ما دستوری را ایجاد میکنیم و داخل یک متغییری میریزیم مثل:
```python
active_products = Product.objects.filter(is_active=True)
```
این دستور فقط ایجاد میشود ولی دیتایی واکشی نمیشود؛ حتی میتوان در سمت راست به آن متغییر رفته و query رو view کنیم؛ اما اگر بخواهیم بره سمت دیتابیس و دیتا را واکشی کند باید عملیاتی مثل print و غیره انجام شود مثلا:
```python
print(active_products)
```

ممکن هست ما کوئری رو بارها تغییر بدهیم و بخواهیم که آخر سر سراغ دیتابیس برود و آنرا اعمال کند، چون که هربار که تغییری ایجاد شود و بخواهد سراغ دیتابیس برود، درست نیست؛ در مثال زیر دوبار کوئری رو با فیلتر عوض کرده ایم و آخر سر گفتیم اجرا شود:
کوئری اول:
```python
active_products = Product.objects.filter(is_active=True)
```
کوئری دوم که جدیدتر هست:
```python
new_filtered_data = active_products.filter(price__gt=6000000)
```
در این مرحله، این کوئری هنوز اعمال نشده است؛ لحظه ای اعمال میشه که دستوری مثل print فراخوانی بشه؛ یعنی:
```python
print(new_filtered_data)
```
اگر دوبار این دستور print را بزنیم برای دفعه دوم دیتا را از دیتابیس واکشی نمیکند، بلکه میاد آن دیتای واکشی شده را cache میکند؛ یعنی درون مموری آن را نگه میدارد تا زمانی که نیازش داشته باشیم و کار ما با آن تمام شود؛ این یکی از قدرت های فوق العاده فریمورک Django هست؛ زمانی هم که کوئری های بالا رو نوشتیم و سپس با print اعمالش کردیم، تمامی اطلاعات فقط در یک کانکشنی که به دیتابیس باز میشود، فراخوانی میشوند و چندین کانکشن به دیتابیس باز نمیشود؛ برای کنترل منابع، باید تعداد کانکشن هایی که به دیتابیس زده میشوند رو کاهش بدهیم و این موضوع در فریمورک Django بصورت اتوماتیک به بی نظیر ترین حالت ممکن پیاده سازی شده است، البته ما در اینجا کوئری رو درون متغییر ها ریخته ایم، اگر این کار را نکنیم، به ازای هربار اجرای مثلا یک فیلتر روی کلاس مدل، داریم عملا به دیتابیس یک کوئری میزنیم، پس زمانی خود جنگو آن را cache میکند که ما کوئری که ایجاد کرده ایم رو داخل یک متغییر ذخیره کرده باشیم.

**این سیستمی که در Django ORM پیاده سازی شده است، به چه دردی میخورد؟**
مثال واقعی این قضیه زمانی هست که میایم در سایتی انواع فیلتر ها و گزینه های دلخواه خود را وارد میکنیم تا جستجوی ما بر اساس آن فیلتر ها انجام شود، مثل سایت دیجی کالا که محصول خود را براساس سلیقه و خواسته ی خود براساس گزینه های موجود انتخاب میکنیم و سپس دکمه ی جستجوی محصول را میزنیم، در اینجا، هر بار که یک فیلتری رو انتخاب میکنیم، سراغ دیتابیس نمیرود، بلکه در آخرین لحظه که روی دکمه جستجو کلیک شد، کوئری نهایی براساس فیلتر های ما ساخته میشود و دیتا به یکباره واکشی میشود و نتیجه را مشاهده میکنیم.

---
**فانکشن get_absolute_url :**

این متد داخل مدل های جنگو هست و میتوانیم ایجادش کنیم و با استفاده از reverse یک url تولید کرده و داخل بدنه ی این فانکشن حتما باید آدرس خود مدل یا محصول را return کنیم، کاری که دستور reverse انجام میدهد، دقیقا همان کاری هست که دستور url در template هایمان انجام میدادند؛ یعنی عملا، اسم ویو رو میگیرد، آرگومان ها را هم میگیرد، سپس url را generate میکند و میتونیم ازش استفاده کنیم:
```python
def get_absolute_url(self):  
    return reverse('product_detail', args=[self.id])
```
**فانکشن بیس ویو product_detail :**
```python
def product_detail(request, id):
    product = Product.objects.get(id=id)
    context = {
        'product': product
    }
    return render(request, 'product/product_detail.html', context)
```
**مسیر url آن :**
```python
path('product/<int:id>', views.product_detail,name='product_detail')
```

و از آن طرف در ویو تمپلیت، میتوانیم از متد get_absolute_url استفاده کنیم:
```django
<a href="{{ product.get_absolute_url }}">  
    {{ product.title }} | Price: {{ product.price }}  
</a>
```

**فیلد SlugField :**
برای بهتر نمایش داده شدن url میتوان برای کلاس های مدل خودمان یک فیلد slug قرار دهیم؛ و بهترین گزینه برای استفاده کردن در url همین slug است، مقدار Default آن را روی یک رشته خالی قرار میدهیم، چون نمیخوایم خودش اتوماتیک یک مقداری درنظر بگیرد و نمیخوایم داخل دیتابیس در زمانی که پر نشده، اروری بدهد؛ از طرفی مقدار null را روی False قرار میدهیم، چون حتما باید مقدارش پر شود. بصورت زیر یک فیلد اسلاگ را برای کلاس مدل خود تعریف می کنیم:
```python
slug = models.SlugField(default="", null=False, db_index=True, blank=True, editable=False)
```
حالا برای مدیریت آن باید دستور save مربوط به کلاس مدل رو override کنیم، در متد سیو، super همان مدل اصلی هست، ما ساختار اصلی متد سیو رو دست نمیزنیم، بلکه میایم اون عملیاتی که مدنظر داریم یعنی تنظیم مقدار slug رو انجام میدیم؛ کار متد slugify چسباندن کلمات یک متن هست، مثلا ما میخواهیم متن عنوان با - بهم بچسبند؛ حال در موقع سیو کردن slug مربوط به هر آیتم درون جدول ساخته میشود؛ پس برای اینکه موقع سیو، فیلد slug ما پر شود، باید متد save را فراخوانی کرده و عملیات مربوطه را پیاده سازی کنیم:
```python
def get_absolute_url(self):  
    return reverse('product_detail', args=[self.slug])

def save(self, *args, **kwargs):  
    self.slug = slugify(self.title)  
    super().save(*args, **kwargs)
```
برای اینکه تازه slug را به مدل اضافه کرده ایم، درون جدول برای آیتم های قبلی فیلد slug خالی هست، با نوشتن این دستور برای آیتم ها درون محیط Python Console میتونیم save کنیم تا دوباره slug آنها ساخته شود؛ چون ما داخل بازنویسی فانکشن save گفتیم slug را ایجاد کند، پس درون محیط پایتون کنسول بعد از ایمپورت Product میگیم: سیو کردن آیتم اول جدول که کلید اصلی یک دارد:
```python
Product.objects.get(pk=1).save()
```
برای مابقی آیتم ها هم همین کار را میکنیم تا زمان ذخیره شدن، اتوماتیک اسلاگ فیلد آن نیز پر شود.

**دلیل تعریف db_index = True چیست ؟**
ما از این فیلد زیاد استفاده میکنیم، مخصوصا در واکشی اطلاعات زمانی که آنرا میدهیم تا آن آبجکت را پیدا کنیم. زمانی که ما در هر فیلدی مقدار db_index را روی True تنظیم میکنیم، نحوه ی واکشی اطلاعات رو جور دیگری درنظر میگیرد، یعنی باعث میشه دیتای ما در دیتابیس به نحوی ذخیره شود که query زدن روی آن، سرعت و پرفرمنس بالاتری داشته باشد، مقدار id هم بصورت اتوماتیک index هست و نیازی نیست دوباره آن را index کنیم. هر فیلدی رو نباید index کنیم، زیرا هرچقدر تعداد ایندکس ها بیشتر باشد، میزان پرفرمنس کوئری ما کاهش پیدا میکند، ترجیحا باید روی فیلد هایی این کار را انجام بدیم که مطمئن هستیم روی اون فیلد، کوئری های زیادی قرار هست انجام شود. مثلا همین slug field زیاد برای واکشی اطلاعات استفاده میشود به همین دلیل db_index=True قرار داده ایم.

**تنظیم فیلد blank = True :**
در زمانی که True باشد، در زمان پر کردن مقدار آن فیلد، میتواند خالی باشد.

**تنظیم فیلد editable = False :**
یعنی امکان ویرایش آن فیلد وجود نداشته باشد، در پنل ادمین این فیلد حذف میشود.

**تفاوت های null و blank :**

|  **گزینه**   |                 **وظیفه**                 |
| :----------: | :---------------------------------------: |
| `null=True`  |     اجازه ذخیره مقدار NULL در دیتابیس     |
| `blank=True` | اجازه خالی بودن فیلد در اعتبارسنجی فرم‌ها |

---
**رابطه یک به چند (One To Many) :**

بین کلاس های ProductCategory و Product رابطه یک به چند به این صورت تعریف میشود:
```python
class ProductCategory(models.Model):  
    title = models.CharField(max_length=300, verbose_name="عنوان")  
    url_title = models.CharField(max_length=300, verbose_name="عنوان در url")  
  
    def __str__(self):  
        return f'( {self.title} - {self.url_title} )'  
    class Meta:  
        verbose_name = 'دسته بندی'  
        verbose_name_plural = 'دسته بندی ها'
        
        
class Product(models.Model):  
    title = models.CharField(max_length=300, verbose_name='عنوان')  
    product_information = models.OneToOneField(ProductInformation, on_delete=models.CASCADE, null=True, blank=True, related_name='product_information', verbose_name='اطلاعات تکمیلی')  
    category = models.ForeignKey(ProductCategory, on_delete=models.CASCADE, null=True, related_name='products', verbose_name='دسته بندی')  
    product_tags = models.ManyToManyField(ProductTag, verbose_name='تگ های محصول')  
    price = models.IntegerField(verbose_name='قیمت')  
    rating = models.IntegerField(validators=[MinValueValidator(1), MaxValueValidator(5)], default=0, verbose_name='امتیاز')  
    short_description = models.CharField(max_length=360, null=True, verbose_name='توضیحات کوتاه')  
    is_active = models.BooleanField(default=False, verbose_name= 'وضعیت')  
    slug = models.SlugField(default="", null=False, db_index=True, blank=True)  
  
    def __str__(self):  
        return f"{self.title} ({self.price})"  
  
    class Meta:  
        verbose_name = 'محصول'  
        verbose_name_plural = 'محصولات'  
  
    def get_absolute_url(self):  
        return reverse('product_detail', args=[self.slug])  
  
    def save(self, *args, **kwargs):  
        self.slug = slugify(self.title)  
        super().save(*args, **kwargs)
```

باید در یکی از مدل ها، فیلد رابطه ای را ایجاد کنیم، ما در Product این کار را میکنیم؛ ساختار کلی تعریف فیلد برای رابطه یک به چند، بصورت زیر است:
```python
category = models.ForeignKey(to, on_delete)
```
**کلمه to :**
مشخص می‌کند ForeignKey به کدام Model متصل شود.

**کلمه on_delete :**
این آرگومان مشخص می‌کند وقتی رکوردی که ForeignKey به آن اشاره می‌کند حذف شود، Django با رکوردهای مرتبط چه رفتاری داشته باشد. میتوان مقادیر مختلفی را برای on_delete درنظر گرفت.

**مقدار CASCADE :**
یعنی اگر یک دسته‌بندی حذف شود، تمام محصولاتی که به آن دسته‌بندی وابسته هستند نیز حذف می‌شوند:
```python
category = models.ForeignKey(
    ProductCategory,
    on_delete=models.CASCADE
)
```
فرض کن دسته‌بندی موبایل شامل دو محصول است:

| Product ID | Product Title | Category ID |
| :--------: | :-----------: | :---------: |
|     1      |   iPhone 17   |      1      |
|     2      |  Samsung S26  |      1      |
و در جدول دسته‌بندی‌ها داریم:

| ID  | Title  |
| :-: | :----: |
|  1  | موبایل |
حالا اگر دستور زیر اجرا شود:
```python
category = ProductCategory.objects.get(id=1)
category.delete()
```
با توجه به اینکه از `CASCADE` استفاده کرده‌ایم:
- دسته‌بندی موبایل حذف می‌شود.
- محصول iPhone 17 حذف می‌شود.
- محصول Samsung S26 نیز حذف می‌شود.
یعنی حذف دسته‌بندی باعث حذف تمام محصولات وابسته به آن خواهد شد.

**مقدار SET_NULL :**
در این حالت، اگر یک دسته‌بندی حذف شود، محصولات مرتبط با آن حذف نمی‌شوند؛ بلکه مقدار فیلد `category` آن‌ها برابر با `NULL` قرار می‌گیرد.
```python
category = models.ForeignKey(
    ProductCategory,
    on_delete=models.SET_NULL,
    null=True
)
```

مثلاً قبل از حذف:

|   Product   | Category ID |
| :---------: | :---------: |
|  iPhone 17  |      1      |
| Samsung S26 |      1      |

بعد از حذف دسته‌بندی:

|   Product   | Category ID |
| :---------: | :---------: |
|  iPhone 17  |    NULL     |
| Samsung S26 |    NULL     |

بنابراین محصولات همچنان در دیتابیس باقی می‌مانند، اما دیگر دسته‌بندی مشخصی ندارند. همچنین استفاده از `SET_NULL` فقط زمانی امکان‌پذیر است که فیلد موردنظر `null=True` داشته باشد.

**مقدار PROTECT :**
در این حالت، اگر دسته‌بندی دارای محصول وابسته باشد، اجازه حذف آن دسته‌بندی داده نمی‌شود.
```python
category = models.ForeignKey(
    ProductCategory,
    on_delete=models.PROTECT
)
```
برای مثال، اگر بخواهیم دسته‌بندی موبایل را حذف کنیم، اما هنوز محصولاتی در آن وجود داشته باشند، Django خطای `ProtectedError` زیر را ایجاد می‌کند.

در نتیجه:
- دسته‌بندی حذف نمی‌شود.
- محصولات حذف نمی‌شوند.
- اطلاعات هر دو مدل حفظ می‌شوند.

برای مثال در یک فروشگاه اینترنتی، ممکن است نخواهیم دسته‌بندی‌ که محصولات فعال یا غیرفعال به آن وابسته هستند، به‌صورت اتفاقی حذف شود. در چنین شرایطی `PROTECT` انتخاب مناسبی است.

**سایر گزینه‌های on_delete** :

|     گزینه     |                      عملکرد                      |
| :-----------: | :----------------------------------------------: |
|   `CASCADE`   |     حذف رکوردهای وابسته هنگام حذف رکورد مرجع     |
|  `SET_NULL`   |        قراردادن مقدار NULL در ForeignKey         |
|   `PROTECT`   |  جلوگیری از حذف رکورد مرجع در صورت وجود وابستگی  |
|  `RESTRICT`   |     محدود کردن حذف رکورد مرجع با قواعد مشخص      |
| `SET_DEFAULT` |      قرار دادن مقدار پیش‌فرض در ForeignKey       |
|    `SET()`    | قرار دادن یک مقدار مشخص یا مقدار بازگشتی یک تابع |
| `DO_NOTHING`  |           عدم انجام اقدام توسط Django            |

**یک تفاوت تکمیلی بین `PROTECT` و `RESTRICT` وجود دارد:**
مقدار PROTECT، در صورت وجود رکورد وابسته، حذف را مسدود می‌کند.
اما `RESTRICT` انعطاف بیشتری در عملیات حذف هم‌زمان دارد؛ یعنی در شرایطی که رکورد وابسته خودش از طریق یک رابطه `CASCADE` در همان عملیات حذف شود، ممکن است حذف رکورد مرجع مجاز باشد. متداول ترین حالت حذف، CASCADE است.

**وظیفه related_name چیست ؟**

در مدل این قسمت وجود دارد:
```python
related_name='products'
```
این آرگومان مشخص می‌کند از سمت مدل مقصد، با چه نامی بتوانیم به اشیای مرتبط دسترسی داشته باشیم. برای مثال:
```python
class Product(models.Model):
    category = models.ForeignKey(
        ProductCategory,
        on_delete=models.CASCADE,
        related_name='products'
    )
```
حالا فرض کنید بخواهیم تمام محصولات یک دسته‌بندی را دریافت کنیم. ابتدا دسته‌بندی را دریافت می‌کنیم:
```python
category = ProductCategory.objects.get(id=1)
```
سپس:
```python
products = category.products.all()
```
تمام محصولاتی که به آن دسته‌بندی متصل هستند، برگردانده می‌شوند.
چرا از `products` استفاده کردیم؟
چون هنگام تعریف ForeignKey در مدل `Product`، مقدار `related_name` را برابر با `products` قرار داده‌ایم.اگر `related_name` تعریف نمی‌کردیم، نام پیش‌فرض رابطه معکوس به‌صورت زیر بود:
```python
category.product_set.all()
```
بنابراین:

|       جهت دسترسی        |            کد             |
| :---------------------: | :-----------------------: |
|  از محصول به دسته‌بندی  |    `product.category`     |
| از دسته‌بندی به محصولات | `category.products.all()` |
این قابلیت در Django با عنوان Reverse Relationship شناخته می‌شود.

علاوه بر فانکشن all، میتوان از فانکشن های get و filter یا دیگر فانکشن ها هم در رابطه معکوس استفاده کرد:
```python
mobile.products.get(title='iphone 12')
```

---
**نحوه ایجاد دیتا در محیط Shell در دو جدولی که با هم ارتباط دارند:**

1. وارد کردن مدل ها:
```python
from product_module.models import Product, ProductCategory
```
2. یک دسته بندی با عنوان موبایل اضافه می کنیم:
```python
mobile = ProductCategory(title='موبایل', url_title='mobile')
```
3. دسته بندی را ذخیره میکنیم:
```python
mobile.save()
```
4. یک محصول جدید (موبایل آیفون) اضافه می کنیم و مقدار فیلد دسته بندی آن را همان دسته بندی موبایل که در بخش 2 تعریف کرده بودیم، میدهیم:
```python
apple = Product(title='iphone 12', price=20000000, rating=3, short_description='short description',is_active=True, category=mobile)
```
5. محصول را ذخیره میکنیم:
```python
apple.save()
```

**توضیحات:**
در مرحله 4، اومدیم مستقیم خود mobile که در بالا بعنوان category دادیم به نمونه کلاس مدل، و خودش تشخیص میدهد و در جدول میاد category_id آن را ذخیره میکند.
فیلد category همان فیلد مربوط به relation ماست.

**بدست آوردن عنوان دسته بندی از طریق فیلد category که فیلد ارتباطی مدل است:**
1. **وارد کردن مدل ها:**
```python
from product_module.models import Product, ProductCategory
```
2. **واکشی محصول آیفون از جدول Product:**
```python
iphone = Product.objects.all()[0]
```
3. **بدست آوردن title از فیلد ارتباطی:**
```python
iphone.category.title
```
عملا ما از داخل محصول، به دسته بندی که آن محصول دارد، دسترسی داریم و میتونیم فیلد های آن را واکشی کنیم.

---
**نحوه واکشی اطلاعات در محیط Shell برای مدل هایی که رابطه دارند:**

1. وارد کردن کلاس های مدل:
```python
from product_module.models import Product, ProductCategory
```

2. محصولاتی که در دسته بندی موبایل هستند را بیاور:
```python
product_by_category = Product.objects.filter(category__url_title='mobile')
```
3. چاپ کن:
```python
product_by_category
```
4. خروجی:
```python
<QuerySet [<Product: iphone 12 (20000000)>]>
```

**استفاده از دستورات دیگر در واکشی اطلاعات:**

محصولاتی که دسته بندی آن ها شامل کلمه play باشد:
```python
product_by_category = Product.objects.filter(category__url_title__contains='play')
```

**بدست آوردن Product ها بوسیله ProductCategory :**

واکشی دسته بندی که عنوان url آن mobile باشد:
```python
mobile = ProductCategory.objects.get(url_title='mobile')
```
با این دستور چاپ می کنیم:
```python
mobile
```
خروجی:
```python
<ProductCategory: موبایل>
```
دستور product_set، برای خود Django است، که اگر متد all رو بعد از آن فراخوانی کنیم، محصولاتی که در آن دسته بندی هستند را واکشی میکند:
```python
mobile.product_set.all()
```
خروجی:
```python
<QuerySet [<Product: iphone 12 (20000000)>]>
```

مثال: زمانی که برای فیلد رابطه  related_name درنظر گرفته ایم:
```python
from product_module.models import Product, ProductCategory
mobile = ProductCategory.objects.get(url_title='mobile')
mobile
<ProductCategory: موبایل>
mobile.products.all()
<QuerySet [<Product: iphone 12 (20000000)>]>
```

---
**رابطه یک به یک (One to One) :**

در دو کلاس مدلی که رابطه یک به یک دارند:
```python
class ProductInformation(models.Model):  
    color = models.CharField(max_length=200, verbose_name='رنگ')  
    size = models.CharField(max_length=200, verbose_name='سایز')  
  
    def __str__(self):  
        return f'{self.size} - {self.color}'  
  
    class Meta:  
        verbose_name = 'اطلاعات تکمیلی'  
        verbose_name_plural = 'تمامی اطلاعات تکمیلی'

class Product(models.Model):  
    title = models.CharField(max_length=300, verbose_name='عنوان')  
    product_information = models.OneToOneField(ProductInformation, on_delete=models.CASCADE, null=True, blank=True, related_name='product', verbose_name='اطلاعات تکمیلی')  
    category = models.ForeignKey(ProductCategory, on_delete=models.CASCADE, null=True, related_name='products', verbose_name='دسته بندی')  
    product_tags = models.ManyToManyField(ProductTag, verbose_name='تگ های محصول')  
    price = models.IntegerField(verbose_name='قیمت')  
    rating = models.IntegerField(validators=[MinValueValidator(1), MaxValueValidator(5)], default=0, verbose_name='امتیاز')  
    short_description = models.CharField(max_length=360, null=True, verbose_name='توضیحات کوتاه')  
    is_active = models.BooleanField(default=False, verbose_name= 'وضعیت')  
    slug = models.SlugField(default="", null=False, db_index=True, blank=True)  
  
    def __str__(self):  
        return f"{self.title} ({self.price})"  
  
    class Meta:  
        verbose_name = 'محصول'  
        verbose_name_plural = 'محصولات'  
  
    def get_absolute_url(self):  
        return reverse('product_detail', args=[self.slug])  
  
    def save(self, *args, **kwargs):  
        self.slug = slugify(self.title)  
        super().save(*args, **kwargs)

```

این فیلد:
```python
product_information = models.OneToOneField(
    ProductInformation,
    on_delete=models.CASCADE,
    null=True,
    blank=True,
    related_name='product',
    verbose_name='اطلاعات تکمیلی'
)
```
یک رابطه One-to-One (یک به یک) ایجاد می‌کند.

یعنی:
- هر محصول حداکثر یک رکورد اطلاعات تکمیلی دارد.
- هر رکورد اطلاعات تکمیلی حداکثر به یک محصول متصل است.

در این پروژه، یک مدل جدید داریم به اسم ProductInformation که با خود مدل Product رابطه ی یک به یک دارد؛ اینجور که هر Product یک ProductInformation دارد و هر ProductInformation مربوط به یک Product است؛ براساس قاعده میایم و اون فیلد و رابطه رو در مدل اصلی خود پیاده سازی میکنیم، چون Product ما مدل اصلی این ماژول هست و بهترین کار این است که داخل همین بیایم و رابطه ها را معرفی کنیم، چون که اگر Product وجود نداشته باشد، عملا ProductInformation هم وجود نخواهد داشت؛ پس داخل Product، فیلد رابطه رو ایجاد میکنیم.
برای تست، اگر در پنل ادمین برای محصولی یک اطلاعات تکمیلی در نظر بگیریم و ذخیره کنیم، دیگر نمیتوانیم برای محصول دیگری آن اطلاعات تکمیلی را انتخاب کنیم و به ما ارور میدهد، به این دلیل که رابطه یک به یک است و هر اطلاعات تکمیلی برای فقط و فقط یک محصول درنظر گرفته میشود، و اگر بخواهیم اعمال شود، باید اطلاعات تکمیلی آن یکی محصول را نال و خالی کرده و سپس آن اطلاعات تکمیلی را برای این یکی محصول انتخاب کنیم.

---
**رابطه چند به چند (Many to Many)**

کلاس های مدل ما :
```python
class ProductTag(models.Model):  
    tag = models.CharField(max_length=300, verbose_name='عنوان')  
  
    class Meta:  
        verbose_name = 'تگ محصول'  
        verbose_name_plural = 'تگ های محصولات'  
  
    def __str__(self):  
        return self.tag
        

class Product(models.Model):  
    title = models.CharField(max_length=300, verbose_name='عنوان')  
    product_information = models.OneToOneField(ProductInformation, on_delete=models.CASCADE, null=True, blank=True, related_name='product_information', verbose_name='اطلاعات تکمیلی')  
    category = models.ForeignKey(ProductCategory, on_delete=models.CASCADE, null=True, related_name='products',         verbose_name='دسته بندی')  
    product_tags = models.ManyToManyField(ProductTag,                 verbose_name='تگ های محصول')  
    price = models.IntegerField(verbose_name='قیمت')  
    rating = models.IntegerField(validators=[MinValueValidator(1), MaxValueValidator(5)], default=0, verbose_name='امتیاز')  
    short_description = models.CharField(max_length=360, null=True, verbose_name='توضیحات کوتاه')  
    is_active = models.BooleanField(default=False, verbose_name= 'وضعیت')  
    slug = models.SlugField(default="", null=False, db_index=True, blank=True)  
  
    def __str__(self):  
        return f"{self.title} ({self.price})"  
  
    class Meta:  
        verbose_name = 'محصول'  
        verbose_name_plural = 'محصولات'  
  
    def get_absolute_url(self):  
        return reverse('product_detail', args=[self.slug])  
  
    def save(self, *args, **kwargs):  
        self.slug = slugify(self.title)  
        super().save(*args, **kwargs)

```

در مدل:
 ```python
 product_tags = models.ManyToManyField(
    ProductTag,
    verbose_name='تگ های محصول'
)
 ```
 این فیلد یک رابطه Many-to-Many (چند به چند) ایجاد می‌کند.
 یعنی:
- هر محصول می‌تواند چندین تگ داشته باشد.
- هر تگ می‌تواند به چندین محصول اختصاص داده شود.

برای مثال:

|          تگ‌ها           |    محصول    |
| :----------------------: | :---------: |
| Apple، موبایل، گران‌قیمت |  iPhone 17  |
|      Apple، لپ‌تاپ       | MacBook Pro |
|     موبایل، Samsung      | Samsung S26 |
در این رابطه جنگو به‌صورت خودکار یک جدول واسط (Intermediate Table) برای نگهداری ارتباط بین محصولات و تگ‌ها ایجاد می‌کند.
برای دریافت تگ‌های یک محصول:
```python
product = Product.objects.get(id=1)
tags = product.product_tags.all()
```

برای دریافت محصولات مرتبط با یک تگ نیز می‌توانی از رابطه معکوس استفاده کنیم.

**توضیحات تکمیلی:**
مثال این نوع رابطه میتواند، رابطه ی بین مدل های یک محصول با برچسب ها یا تگ های آن محصول باشد، یعنی یک محصول میتواند لیستی از تگ ها را داشته باشد، از آن طرف هر تگ میتواند برای چندین محصول باشد و لیستی از محصولات را شامل شود، هرکدام از طرفین یک رابطه ی یک به چند با طرف مقابل خودش دارد، فیلد رابطه را هم طبق قاعده در مدل Product ایجاد میکنیم و با فانکشن ManyToManyField میتوان ایجاد کرد.
در این رابطه برعکس دو رابطه قبلی، از on_delete استفاده نمیشود؛ در رابطه یک به یک و یک به چند، اطلاعات رابطه در یک سمت رابطه ذخیره میشود، یعنی یک طرف، آیدی اون کلید خارجی رو در خودش نگهداری میکند، اما در رابطه چند به چند این اتفاق نمیفتد و جنگو بصورت اتوماتیک، بجای اینکه دو جدول درگیر کند، یک جدول واسط ایجاد میکند و اطلاعاتی که لازم دارد را آنجا ذخیره میکند، به همین دلیل نیاز به دستور on_delete نداریم:
```python
product_tags = models.ManyToManyField(ProductTag, verbose_name='تگ های محصول')
```

---
**کار با مدل هایی که رابطه چند به چند دارند در محیط Shell (کار با آن مثل دو رابطه قبلی نیست و کمی متفاوت است)**:

1. وارد کردن کلاس های مدل درون Shell پایتون کنسول:
```python
from product_module.models import Product, ProductTag
```
2. بدست آوردن کل تگ ها:
```python
ProductTag.objects.all()
```
3. بدست آوردن کل محصولات:
```python
Product.objects.all()
```
4. بدست آوردن آیتم اول لیست محصولات:
```python
iphone = Product.objects.all()[0]
```
5. واکشی تمامی تگ هایی که آیفون دارد:
```python
iphone.product_tags.all()
```
6. ایجاد یک تگ جدید:
```python
iphone_tag = ProductTag(tag='iphone')
```
7. ذخیره تگ در دیتابیس:
```python
iphone_tag.save()
```
8. افزودن تگی که خط قبلی ایجاد کردیم به آیفون:
```python
iphone.product_tags.add(iphone_tag)
```
9. دوباره تگ های آیفون را واکشی میکنیم و میبینیم که تگی که ساخته بودیم اضافه شده:
```python
iphone.product_tags.all()
```

**بدست آوردن لیست محصولاتی که یک تگی دارند:**

1. بدست آوردن کل تگ ها:
```python
ProductTag.objects.all()
```
2. گرفتن آیتم اول از لیست تگ ها که موبایل است:
```python
mobile = ProductTag.objects.all()[0]
```
3. بدست آوردن لیست محصولات:
```python
mobile.product_set.all()
```
4. مورد product_set، اشاره میکنه به جدول Product (چون برای حالتی که از  ProductTag میایم اسمی قرار ندادیم) و با اسم پیش فرضی که خود جنگو تولید میکند بهش دسترسی داریم.
---
**پروژه Sample :**

**در اپ product_module و فایل views.py:**

```python
from django.shortcuts import render, get_object_or_404  
# . -> اشاره به اپ یا ماژولی که داخلش هستیم 
from .models import Product, ProductCategory   
from django.http import Http404  
# ماژول برای بدست آوردن میانگین، ماکزیمم، مینیموم و غیره
from django.db.models import Avg, Min, Max  

def product_list(request):
	products = Product.objects.all().order_by('-price')  
	number_of_products = products.count()  
	avg_rating = products.aggregate(Avg("rating")) 
	return render(request, 'product_module/product_list.html', {  
    'products': products,  
    'total_number_of_products': number_of_products,  
    'average_ratings': avg_rating  
})

def product_detail(request, slug):
	product = get_object_or_404(Product, slug=slug)  
  
	return render(request,'product_module/product_detail.html',       {'product': product})

```

**توضیحات :**

**فانکشن order_by :**
مرتب سازی رو نباید درون کد های پایتون انجام بدیم، یعنی نباید اول دیتاها رو لود کنیم سپس مرتب کنیم؛ بلکه مرتب سازی باید در بخش دیتابیس انجام شود، یعنی بعد همان بخشی که فانکشن all رو فراخوانی کرده ایم.

**مرتب سازی لیست براساس قیمت محصولات بصورت صعودی :**
```python
order_by('price')
```

**مرتب سازی لیست براساس قیمت محصولات بصورت نزولی :**
```python
order_by('-price')
```

**فانکشن get_object_or_404** :
طرز فیلتر شدن آیتم ها براساس فیلدی مثل آیدی (کوئری), کلاس مدل؛ این دستور یا آبجکت رو بدست میاورد و به ما برمیگرداند، یا درصورت عدم وجود آن، صفحه 404 را برمیگرداند و کد تمیز تری هست؛ برای مدیریت عدم وجود آیتم در جدول این روش بهتر و تمیز تر است.

**بدست آوردن مجموع یک لیست :** با دستور count میتوانیم این عمل را انجام دهیم:
```python
number_of_products = products.count()
```

**انجام مجموعه ای از اعمال، مثل avg و min و max:** با دستور aggregate این عمل را میتوانیم پیاده سازی کنیم، پس میتونیم آیتم های مختلف رو در یک کوئری بصورت گروهی اعمال کنیم:

**در فایل views.py :**
```python
avg_rating = products.aggregate(Avg("rating"), Min("price"), Max("price"))
```
**در فایل html :**
```python
average rating of product ratings: {{ average_ratings }}
```
**در نتیجه:**
```python
average rating of product ratings: {'rating__avg': 2.6666666666666665, 'price__min': 20000, 'price__max': 6500000}
```
در خروجی یک دیکشنری برمیگرداند، چون در فانکشن میتونیم آرگومان های مختلفی ارسال کنیم. اگر خواسته باشم فقط مقدار عددی را نمایش دهد باید به این صورت در فایل ویو بنویسیم:
**در فایل html:**
```python
average rating of product ratings: {{ average_ratings.rating__avg }}
```
در خروجی:
```python
average rating of product ratings: 2.6666666666666665
```

---
