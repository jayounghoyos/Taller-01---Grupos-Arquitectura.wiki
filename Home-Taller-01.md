**Integrantes:** Juan Andrés Young, Isabela Mendoza

## **Actividad 2**

### 1. Usabilidad

**Fortalezas:**

* Interfaz clara con plantillas organizadas (`products/templates/*.html`) y un layout común en `templates/base.html`.
* Se cubren los flujos básicos: registro/login, CRUD de productos y wishlist.
* Mensajería de retroalimentación implementada con `templates/partials/_messages.html`.

**Oportunidades de mejora:**

* Mejorar la **consistencia visual** y la accesibilidad (contraste, tamaños, roles ARIA, foco visible).
* Validaciones más específicas en formularios (`products/forms.py`) y mensajes de error más claros.
* Funcionalidades avanzadas: búsqueda, filtrado y paginación en catálogos.
* Internacionalización de los textos en plantillas.

**Posible inversión:**

* Diseño UI/UX con un sistema de componentes reutilizables.
* Auditoría de accesibilidad (WCAG 2.1 AA) y pruebas de usabilidad.
* Implementar búsqueda avanzada, paginación y filtrado con índices optimizados.

### 2. Compatibilidad

**Fortalezas:**

* Uso de stack estándar (**Django 5 + DRF**) con documentación Swagger (`drf_yasg` en `AI_API/urls.py`) para facilitar integración.
* Plantillas renderizadas en servidor, lo que asegura buena compatibilidad entre navegadores.

**Oportunidades de mejora:**

* Actualmente se usa **SQLite** en desarrollo, poco adecuada para producción y concurrencia.
* No hay aún empaquetado con **Docker** ni CI/CD para despliegues reproducibles.
* Falta versionado de API en `AI_API/urls.py` para futuros cambios.

**Posible inversión:**

* Migrar a **PostgreSQL** y configurar entornos separados.
* Implementar contenerización (Docker) y CI/CD.
* Definir contratos OpenAPI versionados y pruebas de compatibilidad.


### 3. Rendimiento

**Fortalezas:**

* Consultas ORM normalizadas (`products/models.py`, `AI_API/models.py`).
* Soporte actual de imágenes con **Pillow**.

**Oportunidades de mejora:**

* Evitar consultas N+1 en listados y detalles de productos mediante `select_related`/`prefetch_related`.
* Implementar paginación en listados y endpoints DRF.
* Uso de caché en páginas más visitadas (home, categorías).
* Optimizar imágenes (lazy loading, compresión).
* Indexación de campos más usados (categoría, estado, tags).

**Posible Inversión :**

* Integración de Redis para caché y limitación de peticiones.
* Uso de un CDN para assets e imágenes.
* Monitoreo APM (New Relic/Elastic APM) para métricas y trazabilidad.


### 4. Seguridad

**Fortalezas:**

* Django provee seguridad por defecto: CSRF, sesiones y middleware.
* Autenticación implementada en vistas y plantillas.

**Oportunidades de mejora:**

* Falta control más fino de permisos en la API (`AI_API/views.py`) y en operaciones de productos (propiedad del recurso).
* Gestión de secretos: actualmente no está externalizada (debe usarse variables de entorno).
* Faltan headers de seguridad (HSTS, CSP, X-Frame-Options).
* Validación de archivos subidos (imágenes) y límites de tamaño.
* Rate limiting para proteger login y endpoints públicos.
* Auditoría de logs en cambios críticos.

** Posible Inversión: **

* Configurar un **reverse proxy (nginx) con TLS y headers de seguridad.
* Realizar pruebas de penetración (pentest) y análisis de código (SAST/DAST) en CI.
* Implementar un gestor de secretos (Azure Key Vault, AWS Secrets Manager).


## **Actividad 3**

En esta actividad aplicamos el principio de Inversión de Dependencias (DIP) para desacoplar la lógica de negocio del proyecto respecto al proveedor específico de IA.

Antes, el servicio de productos estaba directamente conectado a **Gemma** como proveedor. Ahora:

* Definimos una **interfaz** (`AIGenerationClient`) que representa lo que cualquier cliente de IA debe poder hacer (por ejemplo, generar una respuesta y hacer un health check).
* Hicimos que la clase `ProductAIService` **dependa de esa interfaz** en lugar de un proveedor concreto, y reciba el cliente como parámetro en su constructor (inyección de dependencias).
* Creamos una **fábrica (`factory.py`)** para decidir dinámicamente qué proveedor usar (Gemma, OpenAI u otro) según la configuración.
* Actualizamos las vistas para que trabajen con el servicio desacoplado en vez de estar atadas a Gemma.
* Añadimos un **cliente falso (FakeAIClient)** que se puede inyectar en pruebas unitarias, lo que permite testear sin hacer llamadas reales a APIs externas.


### Ejemplo simplificado del cambio

**1. Interfaz (puerto)**

```python
# AI_API/ports.py
class AIGenerationClient(Protocol):
    def generate_response(...): ...
    def health_check(...): ...
```

**2. Servicio que depende de la interfaz (no del proveedor específico)**

```python
# AI_API/services.py
class ProductAIService:
    def __init__(self, ai_client: AIGenerationClient):
        self.ai_client = ai_client

    def analyze_product_complete(self, image_url: str, user=None):
        return self.ai_client.generate_response(
            prompt="...", image_urls=[image_url]
        )
```

**3. Fábrica para seleccionar el proveedor**

```python
# AI_API/factory.py
def create_ai_client(provider=None) -> AIGenerationClient:
    if provider == "openai":
        return OpenAIService()
    return Gemma3Service()  # default
```

**4. Uso en vistas (sin depender de Gemma directamente)**

```python
# AI_API/views.py
ai_client = create_ai_client()
ai_service = ProductAIService(ai_client)
```

**5. Cliente falso para pruebas**

```python
class FakeAIClient:
    def generate_response(self, *args, **kwargs):
        return {"response": '{"title":"Demo"}'}
    def health_check(self):
        return {"status": "healthy"}

service = ProductAIService(ai_client=FakeAIClient())
```

Este cambio es útil porque hace que el sistema sea más **flexible y fácil de mantener**: ahora podemos cambiar de proveedor de IA sin tocar la lógica del negocio, hacer pruebas sin depender de servicios externos, y mantener el código más limpio y ordenado al separar las reglas de negocio de los detalles técnicos.


## **Actividad 4**

La funcionalidad de IA del proyecto debe poder trabajar con distintos proveedores (hoy **Gemma**, mañana **OpenAI** u otros). Para no tener que reescribir vistas ni reglas de negocio cada vez que cambie el proveedor, se decidió usar los siguientes patrones:

* **Strategy:** define una interfaz común que encapsula cómo responde cada proveedor de IA. Permite intercambiarlos sin tocar la lógica de negocio.
* **Simple Factory:** centraliza la creación del proveedor en un solo lugar (`factory.py`), leyendo la configuración (`settings.AI_PROVIDER`) y evitando condicionales repetidos en el código.


### Beneficios de estos patrones

* **Extensibilidad:** es fácil agregar o cambiar proveedores sin modificar el dominio ni las vistas.
* **Testeabilidad:** se pueden inyectar fakes o mocks para pruebas locales sin consumir APIs reales.
* **Mantenibilidad:** los detalles de red, claves o headers quedan aislados; el negocio se mantiene limpio y desacoplado.


### Cambios implementados

* **Interfaz (puerto):** `AI_API/ports.py` → `AIGenerationClient`
* **Fábrica:** `AI_API/factory.py` → `create_ai_client()`
* **Adaptadores:** `AI_API/services.py` (Gemma3Service) y `AI_API/openai_service.py` (stub inicial)
* **Servicio de aplicación:** `AI_API/services.py` (`ProductAIService` ahora depende de la interfaz, no de un proveedor fijo)
* **Vistas:** `AI_API/views.py` → usan `create_ai_client()`, sin importar proveedores concretos
* **Documentación:** actualizado el README con sección *“Design Patterns in Python (Actividad 4)”*


```python
# AI_API/ports.py
class AIGenerationClient(Protocol):
    def generate_response(...): ...
    def health_check(self) -> dict: ...

# AI_API/factory.py
def create_ai_client():
    return OpenAIService() if getattr(settings, 'AI_PROVIDER', 'gemma') == 'openai' else Gemma3Service()

# AI_API/services.py
class ProductAIService:
    def __init__(self, ai_client: AIGenerationClient | None = None):
        self.ai_client = ai_client or Gemma3Service()
```


## **Actividad 5**


1. **Controladores/Vistas CRUD**

   * **Problema:** funciones con mucho código repetido, validaciones duplicadas y permisos mezclados.
   * **Solución:** migración a **Class-Based Views (CBV)** para estandarizar el CRUD, aplicar permisos con mixins y reducir redundancia.

2. **Modelo/Consultas**

   * **Problema:** filtros de productos repetidos en varias vistas, difíciles de mantener y probar.
   * **Solución:** implementación de un **Custom QuerySet/Manager**, encapsulando consultas comunes, reutilizables y encadenables.


### Patrones usados 

* **Class-Based Views (CBV):** reducen duplicación, organizan mejor formularios/validaciones y permiten integrar permisos con mixins como `LoginRequiredMixin`.
* **Custom QuerySet/Manager:** centraliza las consultas típicas (`published()`, `for_seller()`, etc.), haciéndolas más claras, declarativas y fáciles de probar.


### Ventajas

* **CBVs:**

  * Menos código repetido y responsabilidades más claras.
  * Mayor seguridad al usar `LoginRequiredMixin` y personalizar `get_queryset()` para limitar resultados por vendedor.

* **Custom QuerySet/Manager:**

  * Consultas declarativas y fáciles de encadenar (`published()`, `for_seller()`, `price_between()`).
  * Reuso y testabilidad: cambios en filtros centralizados en un único lugar.


### Cambios principales

* **QuerySet/Manager (`products/models.py`):**

  * `ProductQuerySet` con métodos como `published`, `for_seller`, `search_title`, `by_category_id`, `price_between`.
  * Integración con `objects = ProductQuerySet.as_manager()`.

* **Class-Based Views (`products/views.py`):**

  * Nuevas clases: `ProductCreateView`, `ProductUpdateView`, `ProductDeleteView`, `ProductDetailView` (con `LoginRequiredMixin`).
  * Refactorización de `home` para usar el manager con filtros encadenados.

* **Rutas:**

  * `products/urls.py` ahora apunta a las CBVs.
  * `productplatform/urls.py` delega en `products/urls.py`.


### Fragmento mínimo de código

```python
# products/models.py
class ProductQuerySet(models.QuerySet):
    def published(self): 
        return self.filter(status='published')
    def for_seller(self, user): 
        return self.filter(seller=user)

class Product(models.Model):
    objects = ProductQuerySet.as_manager()
```

```python
# products/views.py
class ProductUpdateView(LoginRequiredMixin, UpdateView):
    def get_queryset(self):
        return Product.objects.for_seller(self.request.user)
```


## **BONO**
Nueva funcionalidad: Reseñas de Productos (Reviews)
<img width="852" height="321" alt="image" src="https://github.com/user-attachments/assets/a32730b8-6121-4dff-85d8-9292785605b3" />

### ¿Qué hace?

* Permite a usuarios autenticados calificar productos (1–5 estrellas) y dejar un comentario.
* Muestra en el detalle de cada producto el **promedio de calificaciones** y la lista de reseñas.
* Evita duplicados: cada usuario solo puede dejar una reseña por producto; si envía otra, se actualiza.
* Incluye una moderación básica que bloquea enlaces o contenido tipo “spam”.


### Patrones usados

* **Observer (Django Signals):** permite recalcular el promedio de calificaciones cuando se crea, actualiza o elimina una reseña, sin acoplar esa lógica al modelo ni a las vistas.
* **Strategy (moderación):** la validación del comentario se maneja como estrategia independiente, lo que permite cambiar fácilmente la política (bloquear enlaces, palabras prohibidas, o usar servicios externos) sin alterar el flujo principal.

---

### Ventajas

* **Experiencia de usuario:** reseñas claras, promedio visible y feedback inmediato.
* **Mantenibilidad:** la lógica de promedio está desacoplada y centralizada gracias a las señales.
* **Flexibilidad:** la estrategia de moderación se puede extender o reemplazar sin tocar el resto del sistema.

---

### codigo
```python
# Modelo con restricción de una reseña por usuario/producto
class Review(models.Model):
    product = models.ForeignKey(Product, on_delete=models.CASCADE, related_name='reviews')
    user = models.ForeignKey(User, on_delete=models.CASCADE)
    rating = models.PositiveSmallIntegerField(validators=[MinValueValidator(1), MaxValueValidator(5)])
    comment = models.TextField(blank=True)

    class Meta:
        unique_together = ("product", "user")
```

```python
# Observer: recalcula promedio tras crear/editar/borrar reseñas
@receiver(post_save, sender=Review)
@receiver(post_delete, sender=Review)
def recompute_average(sender, instance, **kwargs):
    avg = instance.product.reviews.aggregate(v=Avg('rating'))['v'] or 0
    instance.product.average_rating = round(float(avg), 2)
    instance.product.save(update_fields=['average_rating'])
```

```python
# Strategy simple: bloquea enlaces y spam en comentarios
class SubmitReviewView(LoginRequiredMixin, FormView):
    form_class = ReviewForm
    def form_valid(self, form):
        comment = form.cleaned_data.get('comment', '')
        if any(bad in (comment or '').lower() for bad in ['spam', 'http://', 'https://']):
            messages.error(self.request, 'Tu reseña parece contener spam o enlaces no permitidos.')
            return redirect('product_detail', pk=self.kwargs['pk'])
        Review.objects.update_or_create(
            product=get_object_or_404(Product, pk=self.kwargs['pk']),
            user=self.request.user,
            defaults={'rating': form.cleaned_data['rating'], 'comment': comment},
        )
        messages.success(self.request, '¡Gracias por tu reseña!')
        return redirect('product_detail', pk=self.kwargs['pk'])
```

```html
<!-- Plantilla: sección de reseñas -->
<span class="text-warning">⭐ Promedio: {{ product.average_rating }}</span>
{% for r in reviews %}
  <div><strong>{{ r.user.username }}</strong> · {{ r.rating }}/5 ⭐</div>
  {% if r.comment %}<div class="text-muted">{{ r.comment }}</div>{% endif %}
{% endfor %}
<form method="post" action="{% url 'submit_review' product.pk %}">
  {% csrf_token %}
  {{ review_form.rating }} {{ review_form.comment }}
  <button type="submit">Enviar reseña</button>
</form>
```




