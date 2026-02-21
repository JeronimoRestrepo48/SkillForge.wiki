# Contenido requerido para la Wiki del repositorio (Entregable 1)

Según el documento *Entregable_1.pdf*, la entrega se formaliza con una **Wiki técnica** que debe incluir los tres puntos siguientes. Este archivo es el contenido que debe llevarse a la Wiki del repo (por ejemplo como páginas *Home*, *Estructura del proyecto*, *Diagrama de secuencia* y *API Gateway*).

---

## 1. Justificación de la estructura de carpetas elegida

**Título sugerido en la Wiki:** *Estructura del proyecto*

### Texto propuesto

SkillForge está organizado por **dominios de negocio** y por **capas**, de forma que el núcleo (dominio y aplicación) quede desacoplado de la presentación (vistas web y API).

- **`config/`**  
  Configuración global de Django (settings por entorno, URLs raíz, WSGI). Centralizar aquí evita dispersar configuración y facilita distintos entornos (desarrollo, producción).

- **`core/`**  
  Funcionalidad transversal: login, landing, panel de administración, comandos de gestión (`crear_datos_iniciales`, etc.) y plantillas base. No contiene lógica de negocio propia de un dominio; actúa como orquestador de rutas y vistas que delegan en las apps de dominio.

- **`users/`**  
  Dominio de **usuarios y autenticación**: modelo `User`, perfiles (Estudiante, Instructor, UserProfile), registro, autenticación y API JWT (`/api/token/`, `/api/me/`). La lógica de negocio de usuarios vive en `users/services/` (por ejemplo `user_service`).

- **`catalog/`**  
  Dominio del **catálogo**: cursos, categorías, módulos, lecciones, progreso, calificaciones, certificados de curso y certificaciones de industria (material, examen, diplomas). Los flujos están en `catalog/services/` (course_service, certificate_service, rating_service). Las vistas solo delegan en estos servicios.

- **`transactions/`**  
  Dominio de **transacciones**: carrito, ítems (cursos y certificaciones), checkout, órdenes, pagos y facturas simuladas, cupones e inscripciones. Toda la lógica de “crear orden”, “confirmar pago” y “aplicar cupón” está en `transactions/services/` (cart_service, order_service, coupon_service).

- **`docs/`**  
  Documentación técnica: flujos, configuración, sprints y revisión del entregable.

- **`static/` y `media/`**  
  Archivos estáticos y subidas (imágenes de cursos, certificados), separados del código para servir en producción con un servidor de archivos o CDN.

Esta estructura permite:

- **Responsabilidad única (SRP):** cada app tiene un ámbito claro (usuarios, catálogo, transacciones).
- **Escalabilidad:** añadir un nuevo dominio (por ejemplo notificaciones o reportes) implica una nueva app y sus servicios, sin mezclar con los existentes.
- **Service Layer visible:** en cada app, la carpeta `services/` concentra la orquestación de los flujos de negocio; las vistas y la API solo llaman a estos servicios.

---

## 2. Diagrama de secuencia de la funcionalidad más compleja implementada

**Título sugerido en la Wiki:** *Diagrama de secuencia — Checkout y confirmación de pago*

La funcionalidad más compleja es el **flujo de checkout**: crear orden pendiente desde el carrito, redirigir a la pasarela de pago (simulada), procesar retorno (éxito/fallo/cancelación) y, en caso de éxito, confirmar la orden (inscripciones, accesos a certificaciones, descuento de cupos y vaciado del carrito).

A continuación el diagrama en texto (Mermaid) para pegar en la Wiki. GitHub y muchas wikis renderizan Mermaid.

```mermaid
sequenceDiagram
    participant U as Usuario
    participant V as Vista (CheckoutConfirmView)
    participant OS as order_service
    participant CS as cart_service
    participant M as Modelos (Orden, ItemOrden, Inscripcion, Pago, Factura, etc.)

    U->>V: POST /cart/checkout/confirm/
    V->>OS: crear_orden_pendiente_desde_carrito(carrito, cupon)
    OS->>OS: Validar ítems y cupos
    OS->>M: Orden.objects.create(...)
    OS->>M: ItemOrden / ItemOrdenCertificacion.create(...)
    OS->>M: cupon.incrementar_uso() si cupón
    OS-->>V: orden
    V->>V: Redirigir a pasarela con token

    U->>V: Pasarela simulada (Pagar / Fallar / Cancelar)
    V->>V: Redirigir a /cart/checkout/return/?token=...

    U->>V: GET/POST return (Vista CheckoutReturnView)
    V->>V: validate_payment_token(token)
    alt Pago exitoso
        V->>OS: confirmar_pago_orden(orden)
        OS->>M: orden.estado = CONFIRMADA
        OS->>M: Pago.objects.create(...)
        OS->>M: Factura.objects.create(...)
        loop Por cada curso en la orden
            OS->>M: Inscripcion.get_or_create(...)
            OS->>M: curso.cupos_disponibles -= cantidad
        end
        loop Por cada certificación
            OS->>M: AccesoCertificacion.get_or_create(...)
        end
        OS->>CS: vaciar_carrito(user)
        CS->>M: Borrar ItemCarrito, ItemCarritoCertificacion
        OS-->>V: True
        V->>U: Redirigir a detalle de orden
    else Pago fallido o cancelado
        V->>OS: marcar_pago_fallido_orden(orden)
        OS->>M: orden.estado = CANCELADA
        OS->>M: Pago (FALLIDO) si aplica
        V->>U: Redirigir a mensaje de error/cancelación
    end
```

**Resumen:** La vista no contiene lógica de negocio; solo obtiene el carrito y el cupón, llama a `crear_orden_pendiente_desde_carrito` y redirige. En el retorno, valida el token y llama a `confirmar_pago_orden` o `marcar_pago_fallido_orden`. Toda la creación de órdenes, ítems, pagos, facturas, inscripciones y accesos está encapsulada en el Service Layer (`order_service`).

Si la Wiki no soporta Mermaid, se puede incluir el mismo flujo como lista numerada o como imagen exportada desde una herramienta (Draw.io, PlantUML, etc.).

---

## 3. Cómo el sistema está preparado para un API Gateway (visión de escalabilidad)

**Título sugerido en la Wiki:** *API Gateway y escalabilidad*

### Texto propuesto

El backend de SkillForge está pensado para que un **API Gateway** (Kong, AWS API Gateway, Azure API Management, Nginx, etc.) pueda sentarse delante de uno o varios servicios sin cambiar la lógica de negocio.

- **Rutas REST claras y estables**  
  Las rutas están agrupadas por dominio (`/courses/`, `/cart/`, `/my-account/`, `/api/`). El Gateway puede enrutar por prefijo (por ejemplo todo lo que empiece por `/api/` hacia el backend Django, y opcionalmente `/courses/` y `/cart/` al mismo backend o a una réplica). No hay lógica de negocio en la URL; solo recursos y acciones.

- **Autenticación desacoplada**  
  La API usa **JWT** (`/api/token/`, `/api/token/refresh/`, cabecera `Authorization: Bearer <access>`). El Gateway puede validar o cachear tokens, o delegar la validación al backend. En el futuro, el mismo Gateway puede exponer varias APIs (web, móvil, partners) con las mismas rutas y el mismo esquema de autenticación.

- **Stateless**  
  El servidor no depende de sesión en memoria para la API; el estado va en el JWT y en la base de datos. Esto permite escalar horizontalmente: varias instancias del backend detrás del Gateway sin afinidad de sesión.

- **Service Layer único**  
  Toda la lógica de negocio está en la capa de servicios. Tanto las vistas HTML como los endpoints REST (actuales o futuros) pueden reutilizar los mismos servicios. Si más adelante se expone más funcionalidad por API (cursos, carrito, órdenes), los nuevos endpoints solo tendrán que llamar a los mismos `course_service`, `order_service`, etc., y el Gateway podrá enrutar esas nuevas rutas al mismo backend.

- **Posible descomposición futura**  
  Si se quisiera separar en microservicios (por ejemplo “Catálogo”, “Transacciones”, “Usuarios”), la estructura actual por dominios y servicios facilita extraer cada app a su propio proyecto y exponer cada uno detrás del Gateway con prefijos distintos (por ejemplo `https://api.ejemplo.com/catalog/`, `https://api.ejemplo.com/transactions/`). El Gateway se encargaría de enrutar, limitar tasa y centralizar CORS y logs.

En resumen: la aplicación ya ofrece una API REST con JWT y rutas por dominio; la ausencia de lógica en vistas y el uso de un Service Layer único permiten añadir un API Gateway delante del backend actual y, si se desea, evolucionar hacia varios backends o microservicios sin reescribir la lógica de negocio.

---

## Cómo publicar esto en la Wiki de GitHub

1. En el repositorio, pestaña **Wiki** → **Create the first page** o **New Page**.
2. Crear páginas por ejemplo:
   - **Home:** breve descripción del proyecto y enlaces a “Estructura del proyecto”, “Diagrama de secuencia” y “API Gateway”.
   - **Estructura del proyecto:** copiar la sección 1 de este documento.
   - **Diagrama de secuencia:** copiar la sección 2 (incluir el bloque Mermaid o la imagen).
   - **API Gateway:** copiar la sección 3.
3. Ajustar formato (encabezados, listas) al editor de la Wiki y guardar.

Este contenido cumple con lo que el Entregable 1 exige para la Wiki: justificación de la estructura de carpetas, diagrama de secuencia de la funcionalidad más compleja y explicación de la preparación para un API Gateway.
