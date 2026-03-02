# Wiki Técnica: Yamaha Motos

## 1) Justificación de la estructura de carpetas elegida

Este proyecto usa una arquitectura por capas dentro de un monolito Django, separando presentación, aplicación y dominio para facilitar mantenimiento y escalabilidad.

### Estructura de carpetas y funciones

```
motos-yamaha/
│
├── yamaha_shop/                          # 1. Configuración del proyecto Django
│   ├── settings.py                       #    - Variables, apps instaladas, DB, REST Framework
│   ├── urls.py                           #    - Rutas globales (web + API v1)
│   ├── wsgi.py                           #    - Punto de entrada WSGI (producción)
│   └── asgi.py                           #    - Punto de entrada ASGI (websockets/async)
│
├── motos/                                # 2. Aplicación principal
│   ├── models.py                         #    - Entidades: Moto, Cliente, Pedido, Cita
│   ├── admin.py                          #    - Registro de modelos en Django Admin
│   ├── views.py                          #    - Vistas web (catálogo, login, citas)
│   ├── apps.py                           #    - Configuración de la app Django
│   │
│   ├── api/                              # 3. Capa API REST (DRF)
│   │   ├── urls.py                       #    - Rutas versionadas /api/v1/
│   │   ├── moto_views.py                 #    - Endpoints: listar y detalle de motos
│   │   ├── cliente_views.py              #    - Endpoints: CRUD y login de clientes
│   │   ├── pedido_views.py               #    - Endpoints: crear pedido, cambiar estado, factura
│   │   └── cita_views.py                 #    - Endpoints: agendar, confirmar, cancelar citas
│   │
│   ├── serializers/                      # 4. Validación y formato de datos
│   │   ├── moto_serializers.py           #    - Serialización de motos (lista y detalle)
│   │   ├── cliente_serializers.py        #    - Serialización y validación de clientes
│   │   ├── pedido_serializers.py         #    - Serialización de pedidos y cambio de estado
│   │   └── cita_serializers.py           #    - Serialización de citas
│   │
│   ├── services/                         # 5. Lógica de negocio (Service Layer)
│   │   ├── moto_service.py              #    - Consultas, disponibilidad, formato de precio
│   │   ├── cliente_service.py           #    - Registro, login, búsqueda de clientes
│   │   ├── pedido_service.py            #    - Crear pedido (Builder), estados, factura
│   │   ├── cita_service.py             #    - Agendar, confirmar, cancelar citas
│   │   └── notificacion_service.py     #    - Orquesta envío de notificaciones
│   │
│   ├── builders/                         # 6. Patrón Builder
│   │   └── pedido_builder.py            #    - Construye Pedido con cálculos (subtotal, IVA, total)
│   │
│   ├── factories/                        # 7. Patrón Factory
│   │   └── notificacion_factory.py      #    - Crea notificadores: Email, SMS, WhatsApp
│   │
│   ├── management/commands/              # 8. Comandos de administración
│   │   ├── cargar_motos.py              #    - Carga inicial del catálogo de motos
│   │   └── limpiar_motos_sin_foto.py    #    - Elimina motos sin imagen asignada
│   │
│   └── migrations/                       # 9. Migraciones de base de datos
│       ├── 0001_initial.py              #    - Esquema inicial (Moto, Cliente, Pedido, Cita)
│       └── 0002_remove_pago_envio.py    #    - Eliminación de modelos Pago y Envío
│
├── templates/                            # 10. Plantillas HTML (frontend)
│   ├── base.html                        #     - Layout base (navbar, footer, WhatsApp)
│   └── motos/
│       ├── home.html                    #     - Página principal con motos destacadas
│       ├── lista.html                   #     - Catálogo con filtros por categoría
│       ├── detalle.html                 #     - Detalle de moto con selector de color
│       ├── login.html                   #     - Inicio de sesión de cliente
│       ├── registro.html                #     - Registro de nuevo cliente
│       ├── agendar_cita.html            #     - Formulario para agendar cita
│       ├── mis_citas.html               #     - Panel de citas del cliente
│       ├── comprar.html                 #     - Formulario de compra
│       ├── mis_pedidos.html             #     - Historial de pedidos
│       └── detalle_pedido.html          #     - Factura / detalle de un pedido
│
├── static/                               # 11. Archivos estáticos
│   ├── css/styles.css                   #     - Estilos personalizados del sitio
│   ├── js/main.js                       #     - Navegación móvil, scroll, WhatsApp FAB
│   └── images/motos/                    #     - Imágenes del catálogo por modelo
│
├── media/motos/                          # 12. Archivos subidos (imágenes dinámicas)
├── fixtures/initial_data.json            # 13. Datos iniciales del catálogo
├── Dockerfile                            # 14. Imagen Docker del proyecto
├── docker-compose.yml                    # 15. Orquestación de contenedores
├── requirements.txt                      # 16. Dependencias Python (Django, DRF, Pillow)
└── manage.py                             # 17. CLI de Django
```

### Justificación técnica

- Aplica principios SOLID (especialmente SRP y OCP).
- Reduce acoplamiento entre API, reglas de negocio y persistencia.
- Permite cambiar interfaces (web/API) sin reescribir la lógica central.
- Prepara una transición gradual de monolito a servicios desacoplados.

---

## 2) Diagrama de secuencia de la funcionalidad más compleja implementada

La funcionalidad más compleja es la **creación de un pedido**, ya que involucra varias capas del sistema: validación de datos, consulta de cliente y moto, construcción del pedido con cálculos (Builder), persistencia en base de datos, descuento de stock y envío de notificación.

```mermaid
sequenceDiagram
    actor Cliente
    participant API as PedidoView
    participant SVC as PedidoService
    participant Builder as PedidoBuilder
    participant BD as Base de Datos
    participant Notif as NotificacionService

    Cliente->>API: POST /api/v1/pedidos/
    API->>API: Validar datos de entrada
    API->>BD: Consultar cliente y moto
    BD-->>API: Datos obtenidos
    API->>SVC: crear_pedido(cliente, moto, cantidad)
    SVC->>Builder: Asignar cliente, moto, cantidad
    Builder->>Builder: Calcular subtotal, IVA y total
    Builder->>BD: Guardar pedido y descontar stock
    BD-->>SVC: Pedido persistido
    SVC-->>API: Pedido creado
    API->>Notif: Notificar pedido creado
    Notif->>Notif: Factory crea canal (email)
    Notif-->>API: Notificación enviada
    API-->>Cliente: 201 Created + datos del pedido
```

---

## 3) Explicación de cómo el sistema está preparado para un API Gateway (visión de escalabilidad)

El proyecto ya incluye decisiones que facilitan integrarse detrás de un API Gateway:

### Capacidades actuales
- **Versionado de API**: prefijo `api/v1/` para enrutar versiones paralelas sin romper clientes.
- **Endpoints orientados a recursos**: segmentación por dominios (`motos`, `clientes`, `pedidos`, `citas`), útil para políticas por ruta.
- **Lógica desacoplada de HTTP**: reglas de negocio en `services`, mientras la API funciona como adaptador.
- **Contratos de entrada/salida**: `serializers` centralizan validación y formato de datos.
- **Componentes extensibles**: `NotificacionFactory` permite cambiar proveedores sin modificar controladores.
- **Contenerización**: Docker facilita réplica horizontal inicial.

### Ruta de escalabilidad recomendada
- Incorporar autenticación robusta (JWT/OAuth2), autorización por rol y rate limiting en gateway.
- Asegurar transacciones atómicas en creación de pedido y descuento de stock.
- Migrar de SQLite a PostgreSQL para mayor concurrencia y confiabilidad.
- Añadir observabilidad (logs estructurados, métricas, trazas y correlation id).
- Aplicar idempotencia en operaciones críticas y notificaciones asíncronas con cola.

---