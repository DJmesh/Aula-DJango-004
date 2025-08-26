# Django – Aula 5: Auth (Session/JWT), Permissões por Ação, Versionamento de API, Filtros Avançados, Throttling & Caching

Nas aulas anteriores você criou o projeto **blog**, templates e a **API** com DRF + Swagger.  
Nesta **Aula 5**, vamos elevar o nível da API:

- ✅ **Autenticação**: SessionAuth (admin login) e **JWT** (via `djangorestframework-simplejwt`)
- ✅ **Permissões por ação** com `get_permissions()` e exemplo de **object-level permission**
- ✅ **Versionamento de API** com `URLPathVersioning` (rotas `/api/v1/...` e `/api/v2/...`)
- ✅ **Filtros avançados** com `django-filter`
- ✅ **Throttling** (limites de requisição) e **caching** (cache de respostas)

> Objetivo: ter uma API segura, organizada por versões, filtrável e com boa performance.

---

## 📦 Instalação de pacotes

No seu **venv**:

```bash
pip install djangorestframework-simplejwt django-filter
```

Atualize `requirements.txt`:

```
Django>=5.0,<6.0
djangorestframework>=3.15
drf-yasg>=1.21
djangorestframework-simplejwt>=5.3
django-filter>=24.2
```

---

## ⚙️ Settings (`src/blog/blog/settings.py`)

Adicione apps e configure DRF, autenticação, versionamento, filtros, throttling e cache.

```python
INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',

    'rest_framework',
    'drf_yasg',
    'django_filters',

    'core',
]

REST_FRAMEWORK = {
    "DEFAULT_AUTHENTICATION_CLASSES": [
        "rest_framework.authentication.SessionAuthentication",
        "rest_framework_simplejwt.authentication.JWTAuthentication",
    ],

    "DEFAULT_PERMISSION_CLASSES": [
        "rest_framework.permissions.IsAuthenticatedOrReadOnly",
    ],

    "DEFAULT_VERSIONING_CLASS": "rest_framework.versioning.URLPathVersioning",
    "DEFAULT_VERSION": "v1",
    "ALLOWED_VERSIONS": ("v1", "v2"),

    "DEFAULT_FILTER_BACKENDS": [
        "django_filters.rest_framework.DjangoFilterBackend",
        "rest_framework.filters.SearchFilter",
        "rest_framework.filters.OrderingFilter",
    ],

    "DEFAULT_PAGINATION_CLASS": "rest_framework.pagination.PageNumberPagination",
    "PAGE_SIZE": 10,

    "DEFAULT_THROTTLE_CLASSES": [
        "rest_framework.throttling.AnonRateThrottle",
        "rest_framework.throttling.UserRateThrottle",
        "rest_framework.throttling.ScopedRateThrottle",
    ],
    "DEFAULT_THROTTLE_RATES": {
        "anon": "60/minute",
        "user": "120/minute",
        "posts-stats": "10/minute",
    },
}

CACHES = {
    "default": {
        "BACKEND": "django.core.cache.backends.locmem.LocMemCache",
        "LOCATION": "blog-aula5-cache",
    }
}
```

> Com isso, a API já exige **autenticação para métodos de escrita** (POST/PATCH/DELETE) por padrão. Você ainda poderá afrouxar/ajustar por view/ação com `get_permissions()`.

---

## 🔐 URLs (JWT + Versionamento) – `src/blog/blog/urls.py`

Vamos expor **rotas versionadas** `/api/v1/` e as URLs de **token JWT** (obter/refresh).

```python
from django.contrib import admin
from django.urls import path, include
from rest_framework.routers import DefaultRouter

from core.api_v1 import PostViewSetV1
from core.api_v2 import PostViewSetV2

from drf_yasg.views import get_schema_view
from drf_yasg import openapi
from rest_framework import permissions

from rest_framework_simplejwt.views import (
    TokenObtainPairView,
    TokenRefreshView,
)

router_v1 = DefaultRouter()
router_v1.register(r'posts', PostViewSetV1, basename='post')

router_v2 = DefaultRouter()
router_v2.register(r'posts', PostViewSetV2, basename='post-v2')

schema_view = get_schema_view(
    openapi.Info(
        title="Blog API",
        default_version='v1',
        description="API de Posts com versionamento, auth, filtros e throttling",
        contact=openapi.Contact(email="dev@example.com"),
        license=openapi.License(name="MIT"),
    ),
    public=True,
    permission_classes=(permissions.AllowAny,),
)

urlpatterns = [
    path('admin/', admin.site.urls),
    path('', include('core.urls')),

    path('api/token/', TokenObtainPairView.as_view(), name='token_obtain_pair'),
    path('api/token/refresh/', TokenRefreshView.as_view(), name='token_refresh'),

    path('api/v1/', include((router_v1.urls, 'v1'), namespace='v1')),
    path('api/v2/', include((router_v2.urls, 'v2'), namespace='v2')),

    path('api/docs/', schema_view.with_ui('swagger', cache_timeout=0), name='schema-swagger-ui'),
    path('api/redoc/', schema_view.with_ui('redoc', cache_timeout=0), name='schema-redoc'),
    path('api/schema.json', schema_view.without_ui(cache_timeout=0), name='schema-json'),
]
```

---

## 🧱 Serializers – `src/blog/core/serializers.py`

```python
from rest_framework import serializers
from .models import Post

class PostSerializerV1(serializers.ModelSerializer):
    class Meta:
        model = Post
        fields = ["id", "title", "slug", "content", "is_published", "created_at", "updated_at"]
        read_only_fields = ["id", "created_at", "updated_at"]

class PostSerializerV2(PostSerializerV1):
    summary = serializers.SerializerMethodField()

    class Meta(PostSerializerV1.Meta):
        fields = PostSerializerV1.Meta.fields + ["summary"]

    def get_summary(self, obj):
        return (obj.content or "")[:120]
```

---

## 🧠 Permissões por ação + object-level

### `src/blog/core/permissions.py`
```python
from rest_framework.permissions import BasePermission, SAFE_METHODS

class IsOwnerOrReadOnly(BasePermission):
    """
    Permite edição apenas ao dono do objeto (exemplo didático).
    Assumimos que Post tenha um campo 'owner' (não temos ainda),
    então aqui vamos só ilustrar; ajuste para seu caso real.
    """
    def has_object_permission(self, request, view, obj):
        if request.method in SAFE_METHODS:
            return True
        owner = getattr(obj, "owner", None)
        return owner is None or owner == request.user
```

### `src/blog/core/filters.py`
```python
import django_filters
from .models import Post

class PostFilter(django_filters.FilterSet):
    is_published = django_filters.BooleanFilter()
    created_at_after = django_filters.DateTimeFilter(field_name="created_at", lookup_expr="gte")
    created_at_before = django_filters.DateTimeFilter(field_name="created_at", lookup_expr="lte")

    class Meta:
        model = Post
        fields = ["is_published"]
```

### `src/blog/core/api_v1.py`
```python
from django.utils.decorators import method_decorator
from django.views.decorators.cache import cache_page

from rest_framework import viewsets, permissions
from rest_framework.decorators import action
from rest_framework.response import Response
from rest_framework.throttling import ScopedRateThrottle

from .models import Post
from .serializers import PostSerializerV1
from .filters import PostFilter
# from .permissions import IsOwnerOrReadOnly

class PostViewSetV1(viewsets.ModelViewSet):
    queryset = Post.objects.all()
    serializer_class = PostSerializerV1
    filterset_class = PostFilter
    search_fields = ["title", "slug", "content"]
    ordering_fields = ["created_at", "updated_at", "title"]
    ordering = ["-created_at"]

    throttle_classes = [ScopedRateThrottle]
    throttle_scope = None

    def get_permissions(self):
        if self.action in ["list", "retrieve", "stats"]:
            return [permissions.AllowAny()]
        return [permissions.IsAuthenticated()]

    @method_decorator(cache_page(30))
    def list(self, request, *args, **kwargs):
        return super().list(request, *args, **kwargs)

    @action(detail=False, methods=["get"])
    def stats(self, request, *args, **kwargs):
        self.throttle_scope = "posts-stats"
        total = Post.objects.count()
        publicados = Post.objects.filter(is_published=True).count()
        rascunhos = total - publicados
        return Response({"total": total, "publicados": publicados, "rascunhos": rascunhos})
```

### `src/blog/core/api_v2.py`
```python
from rest_framework import viewsets, permissions
from .models import Post
from .serializers import PostSerializerV2
from .filters import PostFilter

class PostViewSetV2(viewsets.ModelViewSet):
    queryset = Post.objects.all()
    serializer_class = PostSerializerV2
    filterset_class = PostFilter
    search_fields = ["title", "slug", "content"]
    ordering_fields = ["created_at", "updated_at", "title"]
    ordering = ["-created_at"]

    def get_permissions(self):
        if self.action in ["list", "retrieve"]:
            return [permissions.AllowAny()]
        return [permissions.IsAuthenticated()]
```

---

## 🔑 Fluxo de autenticação

### 1) Obter JWT
```bash
curl -X POST http://127.0.0.1:8000/api/token/ \
  -H "Content-Type: application/json" \
  -d '{"username":"admin","password":"admin"}'
```
Resposta (exemplo):
```json
{
  "refresh": "<REFRESH>",
  "access": "<ACCESS>"
}
```

### 2) Usar o token de acesso
```bash
curl http://127.0.0.1:8000/api/v1/posts/ \
  -H "Authorization: Bearer <ACCESS>"
```

### 3) Atualizar o token (refresh)
```bash
curl -X POST http://127.0.0.1:8000/api/token/refresh/ \
  -H "Content-Type: application/json" \
  -d '{"refresh":"<REFRESH>"}'
```

---

## 🔍 Filtros avançados, busca e ordenação

- Filtros: `GET /api/v1/posts/?is_published=true&created_at_after=2025-01-01T00:00:00&created_at_before=2025-12-31T23:59:59`
- Busca: `GET /api/v1/posts/?search=primeiro`
- Ordenação: `GET /api/v1/posts/?ordering=title` ou `?ordering=-created_at`
- Paginação: `GET /api/v1/posts/?page=2`

---

## 🚦 Throttling (limites)

- Anônimo: `60/minute`
- Usuário autenticado: `120/minute`
- Ação `stats`: `10/minute`

---

## ⚡ Caching

- `cache_page(30)` na `list` do v1 (30s).
- Em produção, prefira Redis/Memcached.

---

## ✅ Checklist da Aula 5

- [ ] `simplejwt` e `django-filter` instalados
- [ ] `REST_FRAMEWORK` com auth, versioning, filtros, throttle configurados
- [ ] Rotas JWT expostas (`/api/token/` e `/api/token/refresh/`)
- [ ] Rotas versionadas (`/api/v1/` e `/api/v2/`)
- [ ] ViewSets v1/v2 criados, com `get_permissions()`
- [ ] `PostFilter` com intervalos de data e booleano
- [ ] Throttling (escopos) funcional
- [ ] Cache aplicado em `list` (exemplo)

---

## 🧭 Próximos passos (Aula 6 – ideias)

- Upload de arquivos/imagens (media) com validações
- Signals (post_save) e webhooks
- Permissões por objeto de verdade (owner/editor)
- Testes de API (pytest + DRF APITestCase)
- Deploy (Gunicorn/Uvicorn + Nginx) e `collectstatic`

---

## 📚 Referências

- DRF Auth: https://www.django-rest-framework.org/api-guide/authentication/
- SimpleJWT: https://django-rest-framework-simplejwt.readthedocs.io/
- Versioning: https://www.django-rest-framework.org/api-guide/versioning/
- django-filter: https://django-filter.readthedocs.io/
- Throttling: https://www.django-rest-framework.org/api-guide/throttling/
- Caching (Django): https://docs.djangoproject.com/en/5.0/topics/cache/
