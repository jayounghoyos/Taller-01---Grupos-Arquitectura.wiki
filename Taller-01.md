**Taller-01---Grupo-Arquitectura **

**Integrantes:** Juan Andrés Young, Isabela Mendoza

### **Actividad 1**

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

** Posible Inversión:**

* Configurar un **reverse proxy (nginx) con TLS y headers de seguridad.
* Realizar pruebas de penetración (pentest) y análisis de código (SAST/DAST) en CI.
* Implementar un gestor de secretos (Azure Key Vault, AWS Secrets Manager).







