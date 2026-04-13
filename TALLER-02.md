# Migración a Microservicios — Taller02
INTEGRANTES: Camilo Sanchez S, Yessetk Rodriguez Q, Juan Andres Prieto.

---

## 1. Módulo Estrangulado: Procesamiento de Pagos (MercadoPago)

El módulo seleccionado para migrar es el **procesamiento de pagos con MercadoPago**, que en el monolito Django vive en `motos/gateways/mercadopago_gateway.py` y `motos/services/pago_service.py`.

---

## 2. Matriz de Decisión

| Módulo | Consumo de Recursos | Frecuencia de Cambio | Acoplamiento con DB | Decisión |
|---------------------|---------------------|----------------------|---------------------|----------------------------|
| Autenticación | Bajo | Baja | Alto | Mantener en Django |
| Catálogo de Motos | Bajo | Media | Alto | Mantener en Django |
| Citas de Servicio | Bajo | Baja | Alto | Mantener en Django |
| **Pagos MercadoPago** | **Alto** (I/O externo bloqueante) | **Alta** | Medio | **Estrangular → Flask** |

### Justificación

El módulo de pagos realiza **llamadas HTTP síncronas y bloqueantes** a la API de MercadoPago (`https://api.mercadopago.com/checkout/preferences`). Esto ocupa el hilo principal de Django durante hasta 20 segundos (timeout configurado), **bloqueando** la atención de otras peticiones concurrentes.

Adicionalmente:
- La lógica del gateway **cambia con frecuencia**: actualizaciones de la API de MercadoPago, nuevos métodos de pago, cambios en URLs de sandbox/producción.
- Su **acoplamiento con la base de datos es medio**: solo necesita los datos del pedido (monto, referencia, cliente), que se pueden pasar vía JSON sin necesidad de acceder directamente al ORM de Django.

Al pasarlo a Flask aislamos el consumo de I/O externo y el microservicio puede escalar independientemente del monolito.

---

## 3. Arquitectura Nueva (Topología de Red)

![Diagrama de Arquitectura](https://mermaid.ink/img/Z3JhcGggVEQKICAgIEFbTmF2ZWdhZG9yIC8gUmVhY3RdIC0tPiBCW05naW54IHB1ZXJ0byA4MF0KICAgIEIgLS0+fC9hcGkvdjEvfCBDW0RqYW5nbyBwdWVydG8gODAwMF0KICAgIEIgLS0+fC9hcGkvdjIvcGFnb3MvfCBEW0ZsYXNrIHB1ZXJ0byA1MDAwXQogICAgQyAtLT4gRVsoU1FMaXRlKV0KICAgIEQgLS0+IEZbTWVyY2Fkb1BhZ28gQVBJXQ==)

**Nginx actúa como la "fachada estranguladora"**: los clientes siguen apuntando a un único punto de entrada (`localhost:80`) y no saben si hablan con Django o Flask.

---

## 4. Separación Técnica

### 4.1 Endpoints Migrados

| Ruta Antigua (Django) | Ruta Nueva (Flask) | Descripción |
|-----------------------------------------|------------------------------------------|------------------------------------------|
| `POST /api/v1/pagos/iniciar/` | `POST /api/v2/pagos/iniciar/` | Crea preferencia en MercadoPago y retorna URL de checkout |
| `POST /api/v1/pagos/confirmar-retorno/` | `POST /api/v2/pagos/confirmar-retorno/` | Normaliza parámetros de retorno de MercadoPago |
| — | `GET /api/v2/pagos/health/` | Health check del microservicio |

### 4.2 Configuración Nginx

```nginx
# nginx/nginx.conf
upstream django_web { server web:8000; }
upstream flask_payments { server flask_payments:5000; }

server {
 listen 80;

 # Ruta estrangulada → Microservicio Flask
 location /api/v2/pagos/ {
 proxy_pass http://flask_payments/;
 }

 # Rutas legacy → Monolito Django
 location /api/v1/ {
 proxy_pass http://django_web/;
 }

 # Frontend React y resto → Django
 location / {
 proxy_pass http://django_web/;
 }
}
```

### 4.3 Estructura de Archivos Creados

```
motos-yamaha/
├── Taller02/
│ └── flask_payments/
│ ├── app.py # Microservicio Flask (lógica MercadoPago aislada)
│ ├── Dockerfile # Imagen independiente del monolito
│ └── requirements.txt # flask + gunicorn (sin Django)
├── nginx/
│ └── nginx.conf # Orquestador de tráfico (Strangler Facade)
└── docker-compose.yml # Levanta web + flask_payments + nginx
```

---

## 5. Cómo Levantar el Sistema

```bash
# Construir y levantar los 3 servicios: web (Django), flask_payments, nginx
docker-compose up --build

# Verificar que Flask responde
curl http://localhost/api/v2/pagos/health/

# Verificar que Django sigue respondiendo en /api/v1/
curl http://localhost/api/v1/motos/
```

---

## 6. Impacto Esperado en el Sistema

| Aspecto | Antes (solo Django) | Después (Strangler Pattern) |
|----------------------|----------------------------------------------|----------------------------------------------|
| Bloqueo de hilos | Llamadas a MercadoPago bloquean Django | Contenidas en Flask, Django libre |
| Escalabilidad | Se escala todo el monolito | Solo se escala `flask_payments` si hay picos de pagos |
| Despliegue de pagos | Requiere redeploy completo del monolito | Redeploy independiente del microservicio |
| Resiliencia | Un timeout en MercadoPago afecta todo | Error aislado en Flask, Django sigue operando |

---

## 7. Manejo de Errores (Resiliencia)

El microservicio Flask devuelve errores estructurados en JSON para todos los casos:

```json
// 400 — Validación
{ "error": "Campos requeridos faltantes: monto, external_reference" }

// 502 — Error de gateway externo
{ "error": "MercadoPago HTTP 401: Unauthorized" }

// 404 — Ruta inexistente
{ "error": "Endpoint no encontrado." }