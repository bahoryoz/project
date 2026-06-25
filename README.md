# Talabalar CRUD — Django CBV 2-qism Uy vazifasi (loyiha skeleti)

Bu — **"CBV bilan CRUD"** uy vazifasi uchun tayyor Django loyiha skeleti.
Sozlamalar (`settings.py`, papka tuzilishi, ba'zi shablonlar) ishlaydigan
holatda tayyor — siz asosiy CBV mantiqni (Create/Update/Delete, Mixin
tartibi, URL'lar) o'zingiz yozasiz.

> ⚠️ **Hujjatdan:** "Namunalardan nusxa ko'chirmang! Ulardagi usulni
> tushunib, o'z modelingizdagi boshqa maydonlarga moslang. Aynan
> ko'chirilgan ish qabul qilinmaydi."

Shu sababli bu loyihada hujjatdagi **"Mashina"** namunasi yo'q. Usulni
tushunish uchun butunlay uchinchi, kichik bir misol — **"Kitob"** — har
bir faylda izoh (comment) sifatida berilgan.

---

## 1. Papka tuzilishi

```
talaba_crud_uy_vazifasi/
├── manage.py
├── requirements.txt
├── talaba_crud/                    ← loyiha sozlamalari (TAYYOR, tegmang)
│   ├── settings.py                 (LOGIN_URL admin'ga yo'naltirilgan)
│   ├── urls.py
│   ├── wsgi.py
│   └── asgi.py
└── talabalar/                      ← sizning ilovangiz
    ├── models.py                   ← TODO: Talaba modeli
    ├── admin.py                    ← TODO: admin.site.register
    ├── views.py                    ← TODO: List/Create/Update/Delete + Mixin
    ├── urls.py                     ← TODO: create/update/delete path'lari
    ├── migrations/
    └── templates/
        ├── base.html               ← TAYYOR (navigatsiya + messages)
        └── talabalar/
            ├── royxat.html         ← TODO: jadval/for-loop, Tahrir/O'chirish
            ├── talaba_form.html    ← TAYYOR (Create va Update bitta shablon)
            └── talaba_confirm_delete.html  ← TODO: tasdiqlash matnini moslang
```

---

## 2. O'rnatish va ishga tushirish

```bash
# 1) Virtual muhit
python -m venv venv
source venv/bin/activate      # Windows: venv\Scripts\activate

# 2) Paketlar
pip install -r requirements.txt

# 3) Talaba modelini yozib bo'lgach:
python manage.py makemigrations
python manage.py migrate

# 4) Admin foydalanuvchi (LoginRequiredMixin'ni sinash uchun ham kerak)
python manage.py createsuperuser

# 5) Server
python manage.py runserver
```

### LoginRequiredMixin'ni qanday sinab ko'rish kerak?

Vazifa Create/Update/Delete'ni faqat tizimga kirgan foydalanuvchiga
ochiq qilishni talab qiladi. Alohida login sahifa qurish shart emas —
`settings.py`da `LOGIN_URL = '/admin/login/'` qilib qo'yilgan, shuning
uchun:

1. `http://127.0.0.1:8000/admin/login/` orqali (createsuperuser bilan
   yaratgan hisobingiz bilan) tizimga kiring.
2. Shundan keyin `http://127.0.0.1:8000/yangi/` kabi himoyalangan
   sahifalarga kira olasiz.
3. Tizimga kirmagan holda ochishga urinsangiz — avtomatik shu login
   sahifasiga yo'naltirilishingiz kerak (agar shunday bo'lmasa,
   Mixin noto'g'ri yozilgan bo'lishi mumkin).

---

## 3. Asosiy vazifa — fayl bo'yicha TODO xaritasi

| Band | Fayl | Nima qilish kerak |
|---|---|---|
| 1 | `talabalar/models.py` | `Talaba` modeliga 5 ta maydonni qo'shing |
| 2.1 | `talabalar/views.py`, `royxat.html` | `TalabaList` + ro'yxatni jadvalda chiqarish, Tahrir/O'chirish havolalari |
| 2.2 | `talabalar/views.py` | `TalabaCreate` — `model`, `fields`, `template_name`, `success_url` |
| 2.3 | `talabalar/views.py` | `TalabaUpdate` — Create bilan bitta shablon (`talaba_form.html`) |
| 2.4 | `talabalar/views.py`, `talaba_confirm_delete.html` | `TalabaDelete` — `success_url = reverse_lazy('royxat')` |
| 2.5 | `talabalar/views.py` | Create/Update/Delete'ni `LoginRequiredMixin` bilan himoyalash (**chapda!**) |
| 2.6 | `talabalar/urls.py` | `create`, `update` (`<int:pk>`), `delete` (`<int:pk>`) path'lari |

Bonus (ixtiyoriy, +3 balldan): `PermissionRequiredMixin`,
`get_absolute_url()`, `messages` xabarlari (bazaviy shablon `base.html`
allaqachon `{% if messages %}` blokini ko'rsatadi — siz faqat
view'larda `messages.success(...)` chaqirishingiz kerak bo'ladi),
modelsiz "Aloqa" formasi `FormView` bilan, va ro'yxatda
Qo'shish/Tahrir/O'chirish tugmalari.

---

## 4. Misol — "Kitob" modeli asosida to'liq CRUD (faqat tushunish uchun)

Har bir faylda bu misol izoh sifatida ham bor. Naqshni o'qib, xuddi
shunday — lekin **Talaba** maydonlari bilan — yozing:

```python
# models.py
class Kitob(models.Model):
    nomi = models.CharField(max_length=150)
    muallif = models.CharField(max_length=100)
    narx = models.DecimalField(max_digits=10, decimal_places=2)
    mavjud = models.BooleanField(default=True)

    def __str__(self):
        return self.nomi


# views.py — DIQQAT: LoginRequiredMixin doim CHAPDA!
from django.views.generic import ListView, CreateView, UpdateView, DeleteView
from django.contrib.auth.mixins import LoginRequiredMixin
from django.urls import reverse_lazy

class KitobList(ListView):
    model = Kitob
    template_name = 'talabalar/kitob_royxat.html'
    context_object_name = 'kitoblar'

class KitobCreate(LoginRequiredMixin, CreateView):
    model = Kitob
    fields = ['nomi', 'muallif', 'narx', 'mavjud']
    template_name = 'talabalar/kitob_form.html'
    success_url = reverse_lazy('kitob_royxat')

class KitobUpdate(LoginRequiredMixin, UpdateView):
    model = Kitob
    fields = ['nomi', 'muallif', 'narx', 'mavjud']
    template_name = 'talabalar/kitob_form.html'   # Create bilan bir xil
    success_url = reverse_lazy('kitob_royxat')

class KitobDelete(LoginRequiredMixin, DeleteView):
    model = Kitob
    template_name = 'talabalar/kitob_confirm_delete.html'
    success_url = reverse_lazy('kitob_royxat')
```

```python
# urls.py
urlpatterns = [
    path('', KitobList.as_view(), name='kitob_royxat'),
    path('yangi/', KitobCreate.as_view(), name='kitob_create'),
    path('<int:pk>/tahrir/', KitobUpdate.as_view(), name='kitob_update'),
    path('<int:pk>/ochir/', KitobDelete.as_view(), name='kitob_delete'),
]
```

**Diqqat:** `Kitob` — sizning vazifangiz emas, faqat naqshni ko'rsatish
uchun. Haqiqiy ishingizda `Talaba`, `ism`, `familiya`, `guruh` va
boshqa o'z maydonlaringiz bo'lishi kerak.

---

## 5. Eng ko'p uchraydigan xatolar (hujjatdan)

- `LoginRequiredMixin`ni o'ngda yozish — u har doim **chapda** bo'lishi
  shart: `class TalabaCreate(LoginRequiredMixin, CreateView):`
- `success_url` ham, `get_absolute_url()` ham bo'lmasa — xato chiqadi.
- `DeleteView` shablon nomi noto'g'ri bo'lishi — aniq
  `..._confirm_delete.html` shaklida bo'lishi kerak.
- URL'da `.as_view()`ni unutish.

---

## 6. Topshirishdan oldin tekshirish ro'yxati

- [ ] `Talaba` modeli yozilgan va migrate qilingan
- [ ] `ListView` ro'yxatni, tahrir/o'chirish havolalari bilan ko'rsatadi
- [ ] `CreateView` yangi talaba qo'shadi (`success_url` bilan)
- [ ] `UpdateView` tahrirlaydi — `CreateView` bilan bitta shablon
- [ ] `DeleteView` tasdiqlash sahifasi bilan o'chiradi
- [ ] `LoginRequiredMixin` Create/Update/Delete'ni himoyalaydi (chapda)
- [ ] URL'larda `.as_view()` ishlatilgan
- [ ] Ish namunadan ("Mashina") ko'chirilmagan — o'z modelimga moslangan
- [ ] 3 ta skrinshot tayyor: qo'shish formasi, ro'yxat, o'chirishni tasdiqlash

## 7. Baholash (qisqacha, 100 ball + 12 bonus)

Model+ListView (15), CreateView (20), UpdateView (20), DeleteView (20),
LoginRequiredMixin (15), URL'lar va shablonlar (10), bonuslar (+3 dan).
Aniq mezonlar — asl vazifa hujjatida.

---

**Eslatma:** Bu skelet faqat boshlanishni osonlashtirish uchun. Asosiy
o'rganish — `models.py`, `views.py` va `urls.py`dagi TODO'larni
o'zingiz, tushunib to'ldirishingizda. Omad!
