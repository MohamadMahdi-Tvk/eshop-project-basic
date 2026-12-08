**پروژه: دفترچه تلفن**

دفترچه ثبت مخاطبان، دارای لیست افراد، به همراه شماره تماس هر کدام، امکان ویرایش و حذف هر کدام هم وجود دارد.
پروژه دارای 2 app می باشد:
1. اپ config : اپ اصلی پروژه
2. اپ contact : اپ مربوط به دفترچه تماس
پروژه، هیچ دیتابیسی ندارد، و دیتای موجود، یک لیستی از دیکشنری ها است.

**مراحل انجام پروژه:**

1. ایجاد app های پروژه
2. فایل های static که استفاده میکنیم، فایل های مربوط به بوت استرپ هستند؛ در روت پروژه فولدر static را ایجاد کرده و داخل دو فولدر به نام های css و js، فایل های مورد نیاز را قرار میدهیم. برای اینکه کد ها کار کنند، باید در فایل settings.py، مشخص کنیم که فایل های استاتیک پروژه کجا هستند:
```python
STATICFILES_DIRS = [
    BASE_DIR / 'static'
]
```

3. در روت پروژه، فولدر templates را ایجاد می کنیم، این فولدر شامل فایل Layout اصلی پروژه و پارشیال ویوهای مربوط به رفرنس های header و footer هستند.

**فایل Layout.html_ :**
```django
<!DOCTYPE html>

<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    {% include 'header_references.html' %}
    <title>
      {% block title %}{% endblock %}
    </title>
  </head>

  <body dir="rtl">
    <div class="container">
      {% block content %}
      
      {% endblock %}
    </div>
  </body>
  
  {% include 'footer_references.html' %}
</html>
```
**پارشیال ویو مربوط به header_references :**
```django
{% load static %}

<link rel="stylesheet" href="{% static 'css/bootstrap.min.css' %}">
```
**پارشیال ویو مربوط به footer_references :**
```django
{% load static %}

<script src="{% static 'js/bootstrap.min.js' %}"></script>
```
برای شناسایی فولدر templates باید در settings.py و بخش TEMPLATES آن را معرفی کنیم :
```python
'DIRS': [BASE_DIR / 'templates'],
```

4. در اپ contact، فولدر templates و داخلش فولدر contact و داخل آن باید فایل های HTML مربوطه را ایجاد میکنیم.
5. در اپ contact، یک فایل پایتون با اسم forms.py ایجاد میکنیم، و این فایل یک فرم معمولی در جنگو ایجاد می کند، که بعدا از آن در ویو ها استفاده میکنیم:
```python
from django import forms

class ContactForm(forms.Form):
    full_name = forms.CharField(
        label='نام و نام خانوادگی',
        max_length=100,
        widget=forms.TelInput(attrs={
            'class': 'form-control',
            'placeholder': 'نام و نام خانوادگی خود را وارد کنید'
        })
    )

    phone = forms.CharField(
        label='شماره تماس',
        max_length=11,
        widget=forms.TextInput(attrs={
            'class': 'form-control',
            'placeholder': 'شماره تماس را وارد کنید',
            'dir': 'ltr'
        })
    )
```

6. در فایل views.py، ابتدا یک لیستی از دیکشنری افراد با شماره تماس های آنها را ایجاد میکنیم:
```python
from django.shortcuts import render, redirect
from django.http import Http404
from .forms import ContactForm

contacts = [
    {
        'id': 1,
        'full_name': 'MohamadMahdi Tavakoli',
        'phone': '09102279344'
    },
    {
        'id': 2,
        'full_name': 'Mohamadreza Razaghi',
        'phone': '09120256363'
    },
    {
        'id': 3,
        'full_name': 'Mehdi Amiraslanlou',
        'phone': '09125632523'
    },
    {
        'id': 4,
        'full_name': 'Borhan Darvishi',
        'phone': '09121256363'
    }
]
```
ادامه کدهای بالا، مربوط به فرآینده های نمایش لیست مخاطب ها، نمایش جزئیات یک مخاطب، افزودن یک مخاطب، ویرایش یک مخاطب و حذف مخاطب می باشد:
```python
next_contact_id = 5

# ------ پیدا کردن مخاطب با شناسه ------
def find_contact(contact_id):
    contact = next((
        item for item in contacts
        if item['id'] == contact_id
    ), None)
    if contact is None:
        raise Http404('Contact Not Found!')
    return contact
    
# ------ لیست مخاطبان ------
def contact_list(request):
    context = {
        'contacts': contacts
    }
    return render(request, 'contact/contact_list.html', context)
    
    
# ------ نمایش یک مخاطب بوسیله شناسه ------
def get_contact(request, contact_id):
    contact = find_contact(contact_id)
    context = {
        'contact': contact
    }
    return render(request, 'contact/contact_detail.html', context)
    
    
# ------ ایجاد مخاطب ------   
def create_contact(request):
    global next_contact_id
    
    if request.method == 'POST':
        form = ContactForm(request.POST)
        if form.is_valid():
            new_contact = {
                'id': next_contact_id,
                'full_name': form.cleaned_data['full_name'],
                'phone': form.cleaned_data['phone']
            }
            contacts.append(new_contact)
            next_contact_id += 1
            return redirect('contact-list-page')
    else:
        form = ContactForm()
        
    context = {
        'form': form,
        'form_title': 'افزودن مخاطب جدید',
        'submit_label': 'ثبت مخاطب'
    }
    return render(request, 'contact/contact_form.html', context)
    
    
# ------ ویرایش مخاطب ------
def edit_contact(request, contact_id):
    contact = find_contact(contact_id)

    if request.method == 'POST':
        form = ContactForm(request.POST)
        if form.is_valid():
            contact['full_name'] = form.cleaned_data['full_name']
            contact['phone'] = form.cleaned_data['phone']
            
            return redirect('contact-list-page')
    else:

        form = ContactForm(initial={
            'full_name': contact['full_name'],
            'phone': contact['phone']
        })

    context = {
        'form': form,
        'contact': contact,
        'form_title': 'ویرایش مخاطب',
        'submit_label': 'ذخیره تغییرات'
    }
    return render(request, 'contact/contact_form.html', context)
    
# ------ حذف مخاطب ------
def delete_contact(request, contact_id):
    contact = find_contact(contact_id)
    if request.method == 'POST':
        contacts.remove(contact)
        return redirect('contact-list-page')
    context = {
        'contact': contact
    }
    return render(request, 'contact/contact_confirm_delete.html', context)
```

**توضیحات متد next:**
متد next، اولین عضوی را که با شرط موردنظر مطابقت داشته باشد، برمی‌گرداند؛ و `item for item in contacts` یعنی روی تمام اعضای لیست پیمایش کن، متد casefold، مقایسه متن را نسبت به بزرگی و کوچکی حروف حساس نمی‌کند، None مشخص می‌کند که اگر مخاطبی پیدا نشد، مقدار پیش‌فرض `None` برگردد. و Http404، زمانی اجرا می‌شود که مخاطب موردنظر در لیست وجود نداشته باشد.

7. در فایل templates/contact، فایل های HTML مربوطه را ایجاد میکنیم:

**contact_list.html :**
```django
{% extends '_layout.html' %}

{% block title %}
  لیست مخاطبان
{% endblock %}

{% block content %}
  <h2>لیست مخاطبان</h2>
  <a href="{% url 'contact-create-page' %}" class="btn btn-success mb-3">افزودن مخاطب جدید</a>
  <table class="table table-hover table-bordered table-responsive table-striped text-center">
    <tr>
      <th>شناسه</th>
      <th>نام و نام خانوادگی</th>
      <th>شماره تماس</th>
    </tr>
    {% for contact in contacts %}
      <tr>
        <td>{{ contact.id }}</td>      
        <td>
          <a href="{% url 'contact-detail-page' contact.id %}" class="link-success text-decoration-none fw-bold">{{ contact.full_name }}</a>
        </td>
        <td>{{ contact.phone }}</td>
      </tr>
    {% empty %}
      <tr>
        <td colspan="2">مخاطبی وجود ندارد.</td>
      </tr>
    {% endfor %}
  </table>
{% endblock %}
```

**contact_detail.html :**
```Django
{% extends '_layout.html' %}

{% block title %}
  جزئیات مخاطب
{% endblock %}

{% block content %}
  <h2>جزئیات مخاطب</h2>
  <table class="table table-bordered text-center">
    <tr>
      <th>شناسه</th>
      <td>{{ contact.id }}</td>
    </tr>

    <tr>
      <th>نام و نام خانوادگی</th>
      <td>{{ contact.full_name }}</td>
    </tr>

    <tr>
      <th>شماره تماس</th>
      <td>{{ contact.phone }}</td>
    </tr>
  </table>
  
  <a href="{% url 'contact-edit-page' contact.id %}" class="btn btn-warning">ویرایش مخاطب</a>

  <a href="{% url 'contact-delete-page' contact.id %}" class="btn btn-danger">حذف مخاطب</a>

  <a href="{% url 'contact-list-page' %}" class="btn btn-primary">بازگشت به لیست مخاطبان</a>

{% endblock %}
```

**contact_confirm_delete.html :**
```Django
{% extends '_layout.html' %}

{% block title %}
  حذف مخاطب
{% endblock %}

{% block content %}
  <div class="container mt-5">
    <div class="row justify-content-center">
      <div class="col-md-8 col-lg-6">
        <div class="card shadow-sm border-0">
          <div class="card-header bg-danger text-white py-3">
            <h5 class="mb-0">حذف مخاطب</h5>
          </div>
          <div class="card-body p-4">
            <div class="alert alert-warning" role="alert">
              <strong>توجه!</strong>
              اطلاعات مخاطب پس از حذف از لیست مخاطبان پاک خواهد شد.
            </div>
            <p class="mb-4 text-center">آیا از حذف مخاطب زیر اطمینان دارید؟</p>
            <div class="bg-light rounded p-3 mb-4">
              <div class="mb-2">
                <strong>نام و نام خانوادگی:</strong>
                <span>{{ contact.full_name }}</span>
              </div>
              <div>
                <strong>شماره تماس:</strong>
                <span dir="ltr">{{ contact.phone }}</span>
              </div>
            </div>
            <form method="post">
              {% csrf_token %}
              <div class="d-flex justify-content-between">
                <button type="submit" class="btn btn-danger">بله، حذف شود</button>
                <a href="{% url 'contact-detail-page' contact.id %}" class="btn btn-outline-secondary">انصراف</a>  
              </div>
            </form>
          </div>
        </div>
      </div>
    </div>
  </div>
{% endblock %}
```

**contact_form.html :**
```Django
{% extends '_layout.html' %}

{% block title %}
  {{ form_title }}
{% endblock %}

{% block content %}
  <div class="container mt-4">
    <div class="row justify-content-center">
      <div class="col-md-8 col-lg-6">
        <div class="card shadow-sm border-0">
          <div class="card-header bg-primary text-white py-3">
            <h5 class="mb-0">{{ form_title }}</h5>
          </div>      
          <div class="card-body p-4">
            <form method="post">
              {% csrf_token %}
              {% if form.non_field_errors %}
                <div class="alert alert-danger">{{ form.non_field_errors }}</div>
              {% endif %}
              
              <div class="mb-3">
                <label for="{{ form.full_name.id_for_label }}" class="form-label">{{ form.full_name.label }}</label>
                {{ form.full_name }}
                {% for error in form.full_name.errors %}
                  <div class="text-danger small mt-1">{{ error }}</div>
                {% endfor %}
              </div>
              <div class="mb-4">
                <label for="{{ form.phone.id_for_label }}" class="form-label">{{ form.phone.label }}</label>
                {{ form.phone }}
                {% for error in form.phone.errors %}
                  <div class="text-danger small mt-1">{{ error }}</div>
                {% endfor %}
              </div>
              <div class="d-flex justify-content-between">
                <button type="submit" class="btn btn-success">
                  <i class="bi bi-check-circle"></i>
                  {{ submit_label }}
                </button>
                {% if contact %}
                  <a href="{% url 'contact-detail-page' contact.id %}" class="btn btn-outline-secondary">انصراف</a>
                {% else %}
                  <a href="{% url 'contact-list-page' %}" class="btn btn-outline-secondary">انصراف</a>
                {% endif %}
              </div>
            </form>
          </div>
        </div>
      </div>
    </div>
  </div>
{% endblock %}
```

8. **تنظیم url ها :**
```python
from django.urls import path
from . import views

urlpatterns = [
    path('', views.contact_list, name='contact-list-page'),
    path('add/', views.create_contact, name='contact-create-page'),
    path('<int:contact_id>/', views.get_contact, name='contact-detail-page'),
    path('<int:contact_id>/edit/', views.edit_contact, name='contact-edit-page'),
    path('<int:contact_id>/delete/', views.delete_contact, name='contact-delete-page')
]
```
**در فایل urls.py اصلی:**
```python
from django.contrib import admin
from django.urls import path, include

urlpatterns = [
    path('admin/', admin.site.urls),
    path('', include('contact.urls'))
]
```
