**Template**

در Django این امکان وجود دارد که بتوانیم یک صفحه کامل HTML را با استفاده از فایل های HTML رندر کنیم؛ یعنی یک فایل HTML میسازیم و آن را به فایل پایتونی خود متصل میکنیم، اگر نیازی به دیتا هم باشد به فایل HTML ارسال میکنیم و در نهایت Response از طریق آن فایل HTML ایجاد میشود. براساس قرداد برای ایجاد یک template بصورت زیر عمل میکنیم:
1. در آن app که میخواهیم، یک فولدر به اسم templates ایجاد میکنیم.
2. داخل همین فولدر، یک فولدر دیگر هم نام با نام app ایجاد میکنیم.
3. داخل این فولدر، فایل های Html میسازیم.

---
**دستور render :**

ورودی اول این فانکشن، همان request هست که در ویو دریافت شده است، ورودی بعدی context هست که دیتا را میتوانیم در قالب یک دیکشنری به سمت فایل HTML ارسال کنیم؛ context بصورت کلید و مقدار میاد یکسری دیتا را دریافت میکند، یعنی دیتا بهش میدهیم و به صفحه HTML آن دیتاها را ارسال میکنیم.
```python
from django.shortcuts import render

days = {
    'saturday': 'this is saturday in dictionary',
    'sunday': 'this is sunday in dictionary',
    'monday': 'this is monday in dictionary',
    'tuesday': 'this is tuesday in dictionary',
    'wednesday': 'this is wednesday in dictionary',
    'thursday': 'this is thursday in dictionary',
    'friday': None
}

def days_list(request):
    days_list = list(days.keys())
    context = {
        'days': days_list
    }
    return render(request, "day/index.html", context)
```

تا اینجا، لیست رو به HTML فرستادیم و در آنجا با استفاده از Template Tag ها، میتوانیم آیتم ها را نمایش دهیم:

```html
<!DOCTYPE html>

<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Days List</title>
</head>
<body>
    <ul>
        {% for day in days %}
        <li>
			<a href="{% url 'days-of-week' day %}">
				{{day | title}}
			</a>
        </li>
        {% endfor %}
    </ul>
</body>
</html>
```

دیتای داینامیکی که قرار هست در تمپلیت نمایش داده شود را داخل {{ }} قرار میدهیم.

---
**مبحث Django Template Filter :**

امکانی در Django هست که در لحظه ای که دیتا به کاربر نمایش داده میشود، یکسری تغییراتی هم برای آن دیتا درنظر بگیریم؛ صرفا مقداری که داره نمایش داده میشود، تغییر پیدا میکند. داکیومنت کامل Template Filter های درونی Django را مشاهده کنیم:
```
https://docs.djangoproject.com/en/6.1/ref/templates/
```

**نحوه استفاده از Template Filter ها:**

```django
{{ فیلتر مورد نظر | دیتا }}
```

| : نشان دهنده استفاده از Template Filter است.

**مبحث Built-in Filter :**
به فیلتر هایی که از قبل ساخته شده اند و در پروژه میتوانیم از آنها استفاده کنیم؛ مثلا در دو مثال زیر add، به مقدار دیتا اضافه میکند، یا title، دیتا را Capitalize میکند.
```django
{{value|add:"2"}} <!-- دو واحد به دیتا اضافه کن بعد نمایش بده -->
{{value|title}}   <!-- حرف اول هر کلمه را بزرگ میکند -->
```

تعداد Template Tag ها زیاد هستند و در سایت میتوان کامل آن هارا بررسی کرد:
```
https://docs.djangoproject.com/en/6.1/ref/templates/builtins/#built-in-filter-reference
```
فیلتر های شخصی هم میتوان ایجاد کرد.

---
**مبحث Template Tags :**

با استفاده از Template Tag ها، میتوانیم از دستورات پایتون، مثل گزاره های شرطی، حلقه ها و ... داخل تمپلیت ویوی خود استفاده کنیم. با استفاده از {% %} میتوان در تمپلیت ویو این کار را انجام داد.
بطور مثال برای URL به این شکل میتوان استفاده کرد ، و به دو صورت میتوان پارامتر ها را برای آن آدرس ارسال کرد:
```django
{% url 'اسم آدرس' V1 V2 %}
{% url 'اسم آدرس' args1=V1 args2=V2 %}
```
این دستور هم مشابه دستور reverse که داشتیم میاد اسمی که به url خود در فایل urls.py اختصاص داده ایم استفاده میکند، و برای ما آدرس url را برمیگرداند تا بتوانیم آدرسی داینامیک داشته باشیم. در Template Tag بالا، V1 و V2 پارامتر های url هستند.
یا برای استفاده از گزاره های شرطی با ساختار زیر میتوان انجام داد :
```django
{% if value > 0 %}
	عدد شما بزرگتر از صفر است
{% endif %}
```

**فانکشن ویو نمایش روز هفته:**
```python
def dynamic_day(request, day):
	day_data = days.get(day)
	context = {
		'data': day_data,
		'day': f'Selected day is: {day}'
	}
	return render(request, 'day/day_page.html', context)
```
از آن طرف در فایل Html به Context دسترسی داریم:
```html
<!doctype html>  
<html lang="en">
  <head> 
    <meta charset="UTF-8" />  
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />  
    <title>Days Info</title>  
  </head> 
   <body>  
    <h1>{{day|title}}</h1>  
    {% if data is not None %}  
    <h2>{{data}}</h2>  
    {% else %}  
    <p>There is no Data!</p>  
    {% endif %}  
  </body>  
</html>
```

---
**توضیحاتی درمورد settings.py :**

**متغییر BASE_DIR :**
مکانی هست که اپلیکیشن داخلش قرار گرفته؛ یعنی مکان فیزیکی فایل های پروژه ما داخل آن است.
```python
BASE_DIR = Path(__file__).resolve().parent.parent
```

**لیست TEMPLATES :**

**کلید DIRS :**
آدرس ها یا تمپلیت هایی که Django میگردد دنبال فایل های template یا همان html، اگر نخواسته باشیم app خود را در قسمت INSTALLED_APPS معرفی کنیم، میتوان در اینجا آدرس دقیق آن را معرفی کنیم، مثلا:
```python
TEMPLATES = [
	{
	 'DIRS': [
		BASE_DIR / "day" / "templates"
	 ]
	}
]
```
پس این برای زمانی هست که در INSTALLED_APPS، آن app را معرفی نکرده ایم، اگر معرفی کنیم نیازی نیست دستی بیایم و بگیم برو به BASE_DIR سپس app مربوط به day و سپس فولدر templates؛ اما این روش اصلا منطقی نیست؛ چون عملا میخواهیم از تمامی امکانات آن اپ استفاده کنیم، پس نباید بیایم دستی دونه دونه آنها را اضافه کنیم؛ بجای آن مقدار زیر را True میکنیم:
```python
'APP_DIRS': True
```
این روش دوم را همیشه انجام میدهیم؛ یعنی آدرس های template موجود درون app هایی که ما در پروژه خودمان ایجاد کرده ایم؛ پس چون فعال هست کار ما راحت هست و نیازی نیست بریم بصورت دستی مثل روش اول، آدرس template ها را اضافه کنیم، و فقط کافیست اسم app را داخل لیست INSTALLED_APPS اضافه کنیم.