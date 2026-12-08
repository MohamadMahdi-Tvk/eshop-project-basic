**URL (Uniform Resource Locator)**

کاربر بوسیله آن URL که در مرورگر وارد میکند، میتواند به هر بخشی از سایت که خواست، دسترسی داشته باشد.

---
**مقدمه ای بر بعضی از Status Code ها :**

در طول انجام پروژه با یکسری Status Code هایی مواجه میشویم که هرکدام از آنها معنای خودشان را دارند؛ میتوانیم در حین اجرای پروژه در مرورگر در ترمینال Status Code ها را مشاهده کنیم.

**Status Code = 200 :**
به معنای موفقیت آمیز بودن هست؛ یعنی درخواستی که ما به سرور فرستادیم، Response مناسبی را دریافت کرده و همه چی OK هست.

**Status Code = 404 :**
اگر آدرسی در مرورگر وارد کنیم که در آدرس های اصلی پروژه وجود نداشته باشد، یا معرفی نشده باشد، این کد را دریافت میکنیم؛ اگر آیتم یا فایلی هم وجود نداشته باشد و یا نتواند لود شود هم این کد را دریافت میکند.

**Status Code = 500 :**
اگر دیتایی اشتباها به سمت سرور ارسال شود، این کد برگردانده میشود.

**Status Code = 300 :**
سری 300، مخصوص Redirect ها هست، یعنی درخواستی که به آدرس جدیدی ریدایرکت شده است.

---
**متد های GET و POST :**

**متد GET :**
زمانی که ما یک آدرسی را از طریق URL به سمت سرور ارسال میکنیم، متد از نوع GET خواهد بود؛ زمانی که متد یک فرم در سایت از نوع GET تعیین کنیم، اطلاعات در قالب URL به سمت سرور ارسال میشود، که به این نوع درخواست GET میگویند.

**متد POST :**
اگر درخواست از نوع POST باشد، اطلاعاتی در URL وجود نخواهد داشت، و بجای آن، اطلاعات در در Header درخواست میشود. این مورد را میتوان در بخش Inspect مرورگر و در قسمت Network مشاهده کنیم.

---
**مبحث Dynamic URL :**

میتوان در ورودی URL پارامتر هایی هم در نظر بگیریم، که در اینصورت URL ما با توجه به ورودی که دریافت میکند، پردازش در ویو انجام میگیرد؛ در نهایت ورودی هایی که باید ارسال شود را در قسمت آدرس مرورگر وارد میکنیم؛ در این مثال کاربر نام خود را در مسیر URL وارد میکند و در خروجی پیغام خوش آمدگویی دریافت میکند:

**در فایل views.py مربوط به app :**
```python
from django.http import HttpResponse

def dynamic_url(request, name):
	return HttpResponse(f'Hi, Welcome {name}')
```

**در فایل urls.py مربوط به app :**
در لیست urlpatterns، باید هم نام ورودی که در فانکشن تعریف کردیم را در path خود بصورت <> قرار دهیم :
```python
from django.urls import path
from . import views

urlpatterns = [
	path('<name>', views.dynamic_url)
]
```

**در فایل urls.py مربوط به app اصلی پروژه :**
باید url های مربوط به app خود را در urls.py اصلی هم معرفی کنیم :
```python
from django.contrib import admin
from django.urls import path, include

urlpatterns = [
	path('admin/', admin.site.urls),
	path('home/', include('home.urls'))
]
```

بصورت زیر URL را وارد میکنیم :
```python
http://127.0.0.1:8000/home/mohamadmahdi
```

خروجی در مرورگر به این صورت میشود : Hi, Welcome mohamadmahdi

**دریافت دو پارامتر یا بیشتر در URL :**
باید در path خود بوسیله / پارامتر های ورودی را از هم جدا کنیم:
```python
path('<name>/<age>', views.dynamic_url)
```
و در ویو هم باید همچین ساختاری داشته باشد :
```python
def dynamic_url(request, name, age):
	return HttpResponse(f'Hi, Welcome {name}, your age is: {age}')
```
در URL به این صورت پارامتر ها را پاس میدهیم :
```python
http://127.0.0.1:8000/home/mohamadmahdi/30
```
خروجی میشود : Hi, Welcome mohamadmahdi, your age is: 30

---
مثال : یک دیکشنری از روز های هفته داریم، کاربر هر کدام را در  URL وارد کرد، پیغامی با همان روزی که وارد کرده به او نشان داده میشود، یعنی محتوای کلید آن دیکشنری؛ و اگر هم روزی را وارد کرد که در آن دیکشنری نبود، با استفاده از HttpResponseNotFound، بیاد و status = 404 به همراه محتوایی که ما بهش میدیم رو برگرداند.

**در فایل views.py مربوط به app :**
```python
days = {
	'saturday': 'This is Saturday in Dictionary',
	'sunday': 'This is Sunday in Dictionary',
	'monday': 'This is Monday in Dictionary',
	'tuesday': 'This is Tuesday in Dictionary',
	'wednesday': 'This is Wednesday in Dictionary',
	'thursday': 'This is Thursday in Dictionary',
	'friday': 'This is Friday in Dictionary'
}

def dynamic_days(request, day):
	day_data = days.get(day)
	
	if day_data is not None:  
    response_data = f'<h1 style="color:blue">Day is: {day} and Data is: {day_data}</h1>'
	    return HttpResponse(response_data)
	return HttpResponseNotFound('Day Does not Exists!')
```

**در فایل urls.py مربوط به app :**
```python
path('<day>', views.dynamic_days)
```

اگر دیتایی در URL وارد کنیم که در دیکشنری وجود داشته باشد:
```python
http://127.0.0.1:8000/day/saturday

# Day is: saturday and Data is: This is Saturday in Dictionary
```

 اما اگر دیتایی در URL وارد کنیم که در دیکشنری وجود نداشته باشد:
 ```python
 http://127.0.0.1:8000/day/test
 
 # Error: Day Does not exists!
 ```

---
**Redirect URL :**

برای ریدایرکت کردن کاربر به آدرس دیگر، میتوانیم در return خود از HttpResponseRedirect استفاده کنیم؛ ما همیشه باید در تعریف path خود، یک name هم برای آدرس درنظر بگیریم؛ به این دلیل که اگر زمانی آدرس عوض شد، در جاهای دیگر پروژه دچار مشکل نشویم، و به این صورت URL خود را داینامیک کرده ایم.

**دستور reverse :**
در Django، دستور reverse برای پیدا کردن URL از روی name که به آن اختصاص داده شده، استفاده میشود؛ یعنی به‌جای اینکه آدرس را مستقیماً بنویسیم، نامی را که در فایل `urls.py` تعریف کرده‌ایم به آن می‌دهیم تا آدرس مناسب و کامل را خودش برای ما بسازد.
در مثال زیر، عدد روز هفته را در URL قرار میدهیم و بعد از آن میگردیم در دیکشنری و متن مربوط به آن روز را برمیگردانیم، اگر هم کاربر متن وارد URL کرد، او را به یک آدرس دیگری ریدایرکت می کنیم:
```python
from django.http import HttpResponse, HttpResponseNotFound, HttpResponseRedirect
from django.urls import reverse

days = {  
    'saturday': 'This is Saturday in Dictionary',  
    'sunday': 'This is Monday in Dictionary',  
    'monday': 'This is Monday in Dictionary',  
    'tuesday': 'This is Tuesday in Dictionary',  
    'wednesday': 'This is Wednesday in Dictionary',  
    'thursday': 'This is Thursday in Dictionary',  
    'friday': 'This is Friday in Dictionary'
}

def dynamic_days_by_number(request, day):
	days_names = list(days.keys())
	if day > len(days.keys()):
		return HttpResponseNotFound("Day Does not Exists!")
	redirect_day = days_names[day - 1]
	redirect_url = reverse('days-of-week', args=[redirect_day])
	return HttpResponseRedirect(redirect_url)
```
در این مثال، کاربر باتوجه به اون ورودی که در URL بصورت عدد وارد کرده است، به ویوی dynamic_days ریدایرکت میشود؛ یعنی فانشکن ویوی زیر:
```python
def dynamic_days(request, day):
	day_data = days.get(day)
	
	if day_data is not None:  
    response_data = f'<h1 style="color:blue">Day is: {day} and Data is: {day_data}</h1>'
	    return HttpResponse(response_data)
	return HttpResponseNotFound('Day Does not Exists!')
```
ما الان نیاز به دو تا URL در فایل urls.py داریم، ما میتوانیم نوع دیتاتایپ ورودی در URL هم مشخص کنیم، مثلا در URL اول میگیم اگر نوع ورودی پارامتر int بود، بیاد داخل این URL، در اینجا سعی میکند پارامتر ارسال شده که همان day هست رو به int تبدیل کند، اگر توانست، میاد سراغ همین مسیر، اگر نتوانست میره سراغ مسیر بعدی که از نوع string است؛ در اینجا دو تا ویو به یک آدرس اشاره میکنند، یعنی اگر ورودی از نوع عدد باشد، سراغ ویوی اول میرود واگر ورودی رشته باشد، سراغ ویوی دوم میرود؛ در نوع str، مشخص میکنیم دیتایی که میخواهیم دریافت کنیم از نوع رشته باشد، البته پیش فرض همیشه در URL پارامتر بصورت رشته دریافت میشود، و در آدرس زیر، خودش تشخصی میدهد که اگر رشته باشد، سراغ آن آدرس برود.

**نام name  برای URL:**
برای مبحث داینامیک شدن آدرس هاست که ریدایرکت به درستی انجام شود، میتونیم نام رو هرچی خواستیم قرار بدیم؛ اما نامی که برای یک URL درنظر میگیریم باید یکتا باشد و اگر از این نام جای دیگه ای استفاده کنیم، ارور داپلیکیشن میدهد، برای هرکدام از Path هامون میتونیم نام تعیین کنیم؛ پس توانستیم آدرس خود را بر اساس اسمی که بهشون دادیم بصورت داینامیک بدست بیاریم. در پروژه های واقعی همیشه باید برای URL هایمان name رو قرار دهیم؛ چون اگر زمانی خواسته باشیم آدرس را عوض کنیم، کل پروژه دچار مشکل نشود، و بصورت کلی پروژه ی ما ساختارمندتر میشود.

```python
from django.urls import path  
from . import views

urlpatterns = [
	path("<int:day>", views.dynamic_days_by_number),
	path("<str:day>", views.dynamic_days, name='days-of-week')
]
```

---
مثال: فانکشن ویوی لیست روز های هفته

```python
days = {  
    'saturday': 'This is Saturday in Dictionary',  
    'sunday': 'This is Sunday in Dictionary',  
    'monday': 'This is Monday in Dictionary',  
    'tuesday': 'This is Tuesday in Dictionary',  
    'wednesday': 'This is Wednesday in Dictionary',  
    'thursday': 'This is Thursday in Dictionary',  
    'friday': 'This is Friday in Dictionary'
}

def days_list(request):
	days_list = list(days.keys())
	list_items = ""
	for day in days_list:
		url_path = reverse('days-of-week', args=[day])
		list_items += f'<li> <a href="{url_path}"> {day} </a> </li>\n'
		content = f'<ul>{list_items}</ul>'
		return HttpResponse(content)
```

**در url.py :**
```python
path('', views.days_list),
```