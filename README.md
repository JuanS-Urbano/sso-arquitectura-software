# Plataforma de subastas · Arquitectura de microservicios

Sistema distribuido de **subastas en línea** construido para el curso de Arquitectura de Software (Pontificia Universidad Javeriana, 2026). Integra servicios en **Java/Spring Boot** y **C#/.NET** que se comunican por **REST** y por **mensajería asíncrona con RabbitMQ**, detrás de un **balanceador NGINX con HTTPS**.

> Este repositorio documenta la arquitectura. El código de cada servicio está en la organización [Proyecto-Entrega-Arquitectura-Dockers](https://github.com/Proyecto-Entrega-Arquitectura-Dockers).

## Diagrama

```mermaid
flowchart LR
    U[Navegador] --> SPA[Angular SPA<br/>portal clientes y admin]
    SPA -->|HTTPS| NX[NGINX<br/>TLS + balanceo least_conn]
    NX -->|/api/auth| AUTH[Autenticador<br/>Spring Boot]
    NX -->|/api| SSO1[SSO #1]
    NX -->|/api| SSO2[SSO #2]
    NX -->|/api| SSO3[SSO #3]
    NX -->|/yopago| YPF[YoPago Front<br/>ASP.NET MVC]
    YPF --> YPB[YoPago API<br/>ASP.NET + SQLite]

    subgraph SSO[SSO · lógica de negocio]
        SSO1
        SSO2
        SSO3
    end

    SSO -->|REST| OFAC[OFAC<br/>validación de listas restringidas]
    SSO -->|REST| YPB
    SSO <-->|AMQP| MQ[(RabbitMQ)]
    MQ <--> SEN[SEN<br/>sistema de envíos]
    MQ <--> SIN[SIN<br/>sistema de inventario]
    SSO -->|SMTP| MAIL[Correo]
```

## Servicios

| Servicio | Tecnología | Responsabilidad |
|---|---|---|
| [**Angular SPA**](https://github.com/Proyecto-Entrega-Arquitectura-Dockers/angular-spa) | Angular · TypeScript | Solo presentación: catálogo, subastas, carrito, compras y administración. |
| [**NGINX**](https://github.com/Proyecto-Entrega-Arquitectura-Dockers/infra) | NGINX | Terminación TLS, balanceo `least_conn` entre las 3 instancias de SSO con reintento ante fallos (`proxy_next_upstream`) y restricción por IP de la API de pagos. |
| [**Autenticador**](https://github.com/Proyecto-Entrega-Arquitectura-Dockers/autenticador) | Java 21 · Spring Boot | Inicio de sesión de clientes y administradores. |
| [**SSO**](https://github.com/Proyecto-Entrega-Arquitectura-Dockers/sso) | Java · Spring Boot · JPA · AMQP · Mail | Núcleo del negocio: catálogo, subastas y ofertas, carrito, compras, suscripciones y notificaciones. Orquesta el flujo de compra. |
| [**OFAC**](https://github.com/Proyecto-Entrega-Arquitectura-Dockers/ofac) | Java · Spring Boot | Valida que el comprador no esté en una lista restringida antes de continuar la compra. |
| **YoPago** ([API](https://github.com/Proyecto-Entrega-Arquitectura-Dockers/yopago-backend2) · [front](https://github.com/Proyecto-Entrega-Arquitectura-Dockers/yopago-frontend)) | C# · ASP.NET Core · SQLite | Pasarela de pagos simulada: solicitudes de pago, pendientes y confirmación. |
| [**SEN**](https://github.com/Proyecto-Entrega-Arquitectura-Dockers/sen) | Java · Spring Boot · RabbitMQ | Genera despachos a partir de las compras aprobadas. |
| [**SIN**](https://github.com/Proyecto-Entrega-Arquitectura-Dockers/sin) | Java · Spring Boot · RabbitMQ | Descuenta inventario de forma atómica (todo o nada) por compra. |

## Flujo de una compra

1. El cliente envía su carrito; SSO crea la compra en estado *pendiente*.
2. SSO consulta **OFAC** (REST). Si el comprador está restringido, la compra se rechaza.
3. SSO solicita el cobro a **YoPago** (REST) y el cliente lo confirma en el portal de pagos.
4. Con el pago aprobado, SSO publica mensajes en RabbitMQ: **SIN** descuenta el stock y **SEN** genera el despacho; ambos responden por colas de respuesta.
5. SSO notifica al cliente por correo y a los suscriptores de la subasta mediante eventos (`OfertaSuperada`, `EventosSubastas`, etc.).

## Decisiones de diseño

- **Escalado horizontal del núcleo:** SSO se replica en 3 instancias detrás del balanceador, que redirige a otra instancia si una falla.
- **Desacoplamiento con mensajería:** envíos, inventario y notificaciones son asíncronos; los consumidores descartan mensajes ilegibles en lugar de reencolarlos para evitar bucles infinitos de reentrega.
- **Consistencia en inventario:** SIN valida todos los ítems antes de modificar el stock.
- **Interoperabilidad Java ↔ .NET** mediante contratos REST/JSON.
- **Seguridad perimetral:** HTTPS en el punto de entrada y la API de pagos accesible solo desde hosts autorizados.

## Tecnologías

Java 21 · Spring Boot · Spring Data JPA · Spring AMQP · H2 · C# · ASP.NET Core · SQLite · Angular · RabbitMQ · NGINX · Docker Compose · OpenSSL

## Mi aporte

Desarrollé la mayor parte del sistema: el **servicio SSO** (núcleo de negocio), el **Autenticador**, **OFAC**, **SEN**, **SIN**, la **pasarela YoPago** (backend y frontend en .NET) y el **portal Angular**, además de la configuración de **NGINX y RabbitMQ**.

## Equipo

Proyecto en equipo de la organización *Proyecto-Entrega-Arquitectura-Dockers*.
