# Django klasės pagrindu sukurti vaizdai (Class‐Based Views)

***

# Tikslai
* Suprasti, kuo klasės pagrindu kuriami vaizdai (CBV) skiriasi nuo funkcinių vaizdų (FBV).
* Išmokti naudoti `ListView`, `DetailView`, `CreateView`, `UpdateView`, `DeleteView`.
* Suprasti, kaip naudoti `get_context_data()` papildomiems duomenims perduoti į šabloną.
* Naudoti `success_url` nurodant, kur peradresuoti po sėkmingos operacijos.

***

# Teorija
# Kuo skiriasi FBV ir CBV?

Funkciniai vaizdai (Function-Based Views) – tai įprastos Python funkcijos, kurios apdoroja užklausą ir grąžina atsakymą.

Klasiniai vaizdai (Class-Based Views, CBV) – tai Python klasės, kurios paveldi iš `django.views` ir leidžia naudoti objektinį požiūrį.

CBV padeda sutrumpinti kodą, ypač kai kuriamos CRUD operacijos (sukurti, peržiūrėti, redaguoti, ištrinti objektus).

***
# Dažniausiai naudojamos CBV klasės
* `ListView` – objektų sąrašo atvaizdavimas
* `DetailView` – vieno objekto detalus vaizdas
* `CreateView` – naujo objekto kūrimas
* `UpdateView` – esamo objekto redagavimas
* `DeleteView` – objekto ištrynimas

***
# Pavyzdys: `ListView`
```
from django.views.generic import ListView
from .models import Post

class PostListView(ListView):
    model = Post
    template_name = 'post_list.html'
    context_object_name = 'posts'
```

***

# `DetailView`
```
from django.views.generic import DetailView

class PostDetailView(DetailView):
    model = Post
    template_name = 'post_detail.html'
```

***
# `CreateView` ir `UpdateView`
```
from django.views.generic.edit import CreateView, UpdateView
from django.urls import reverse_lazy

class PostCreateView(CreateView):
    model = Post
    fields = ['title', 'body']
    template_name = 'post_form.html'
    success_url = reverse_lazy('post_list')

class PostUpdateView(UpdateView):
    model = Post
    fields = ['title', 'body']
    template_name = 'post_form.html'
    success_url = reverse_lazy('post_list')
```

***

# `DeleteView`
```
from django.views.generic.edit import DeleteView

class PostDeleteView(DeleteView):
    model = Post
    template_name = 'post_confirm_delete.html'
    success_url = reverse_lazy('post_list')
```
***
# `get_context_data()`

Jeigu reikia papildomų duomenų šablonui, galima perrašyti `get_context_data()` metodą:
```
class PostListView(ListView):
    model = Post

    def get_context_data(self, **kwargs):
        context = super().get_context_data(**kwargs)
        context['kintamasis'] = 'Papildoma info'
        return context
```

***
# Praktika

1. Sukurk `ListView` ir `DetailView`, kurie rodo įrašų sąrašą ir atskirus įrašus.
2. Sukurk `CreateView`, `UpdateView` ir `DeleteView`, kurie leidžia atlikti visas CRUD operacijas.
3. Įrašyk maršrutus į `urls.py`, panaudodamas `as_view()` metodą.
```
from django.urls import path
from .views import PostListView, PostDetailView, PostCreateView, PostUpdateView, PostDeleteView

urlpatterns = [
    path('', PostListView.as_view(), name='post_list'),
    path('<int:pk>/', PostDetailView.as_view(), name='post_detail'),
    path('naujas/', PostCreateView.as_view(), name='post_create'),
    path('<int:pk>/redaguoti/', PostUpdateView.as_view(), name='post_update'),
    path('<int:pk>/istrinti/', PostDeleteView.as_view(), name='post_delete'),
]
```
4. Sukurk atitinkamus šablonus: `post_list.html`, `post_detail.html`, `post_form.html`, `post_confirm_delete.html`.
5. Patikrink, ar veikia naujo objekto kūrimas, redagavimas, peržiūra ir ištrynimas.

***

# Klausimai savikontrolei
1. Kuo skiriasi CBV nuo FBV ir kada verta naudoti CBV?
2. Kam naudojamas `success_url`?
3. Kaip pritaikyti `get_context_data()` konkretiems poreikiams?
4. Kokiais atvejais CBV tampa efektyvesni už funkcinius vaizdus?
5. Kodėl `reverse_lazy` naudojamas vietoje `reverse` CBV kontekste?

***
