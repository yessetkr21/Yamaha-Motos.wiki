# Wiki Técnica: Yamaha Motos

## 1) Justificación de la estructura de carpetas elegida

Este proyecto usa una arquitectura por capas dentro de un monolito Django, separando claramente presentación, aplicación y dominio para facilitar mantenimiento y escalabilidad.

### Capa de presentación web
- `templates/`: interfaz HTML para catálogo, detalle, login, registro y agenda de citas.
- `static/`: estilos, comportamiento frontend e imágenes estáticas.

### Capa de entrada API
- `motos/api/`: endpoints REST versionados por recurso (`motos`, `clientes`, `pedidos`, `citas`).
- `motos/serializers/`: validación y transformación de datos de entrada/salida.

### Capa de lógica de negocio
- `motos/services/`: reglas de negocio y casos de uso (consultas, validaciones, transiciones de estado, facturación).
- `motos/builders/`: construcción de objetos complejos (`Pedido`) con cálculo de subtotal, IVA y total.
- `motos/factories/`: selección de estrategia/canal de notificación (`email`, `sms`, `whatsapp`).

### Capa de dominio y persistencia
- `motos/models.py`: entidades principales (`Moto`, `Cliente`, `Pedido`, `Cita`) y reglas de integridad.
- `motos/migrations/`: trazabilidad del esquema y evolución de base de datos.

### Capa operativa
- `motos/management/commands/`: carga de catálogo y utilidades de mantenimiento.
- `yamaha_shop/`: configuración raíz (`settings.py`, `urls.py`, `asgi.py`, `wsgi.py`).
- `Dockerfile` y `docker-compose.yml`: despliegue contenedorizado.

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

## 4) Observaciones técnicas de la revisión completa

- La parte API está más consolidada que la parte web de pedidos.
- Existen plantillas de pedidos/compra (`comprar`, `mis_pedidos`, `detalle_pedido`) no conectadas actualmente en `urls.py`/`views.py`.
- Hay un comando de mantenimiento con referencias de campos no consistentes con el modelo actual (`nombre` vs `modelo`), lo que conviene corregir antes de escalar.

Estas observaciones no bloquean el flujo principal de catálogo y citas, pero sí son relevantes para una fase de crecimiento.