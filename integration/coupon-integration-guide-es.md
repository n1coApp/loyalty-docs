# Guía de Integración — API de Cupones

Guía paso a paso para integrar el **API de Redención de Cupones** (`n1-loyalty-core-redemption-api`) en tu sistema.

> Esta guía está dirigida a equipos integradores externos.

---

## Tabla de contenido

1. [Introducción](#1-introducción)
2. [Requisitos previos](#2-requisitos-previos)
3. [Environments](#3-environments)
4. [Autenticación](#4-autenticación)
5. [Cupones de prueba](#5-cupones-de-prueba-solo-develop)
6. [Validación vs. Redención](#6-validación-vs-redención)
7. [Patrones de integración](#7-patrones-de-integración)
8. [Anatomía del request](#8-anatomía-del-request)
9. [Anatomía del response](#9-anatomía-del-response)
10. [Códigos de rechazo (`rejectionCode`)](#10-códigos-de-rechazo-rejectioncode)
11. [Errores técnicos (HTTP no-200)](#11-errores-técnicos-http-no-200)
12. [Integración desde frontend (CORS)](#12-integración-desde-frontend-cors)
13. [Ejemplos `curl`](#13-ejemplos-curl)
14. [Checklist antes de pasar a producción](#14-checklist-antes-de-pasar-a-producción)
15. [Soporte](#15-soporte)

---

## 1. Introducción

El API expone dos operaciones sobre códigos de cupón:

- **Validar** un código (no consume el cupón).
- **Redimir** un código (consume el cupón).

Está pensado para uso **backend-to-backend**. Si necesitas llamarlo desde un frontend, revisa la sección [Integración desde frontend (CORS)](#12-integración-desde-frontend-cors).

> **Importante:** toda integración debe probarse primero en `develop`. No se otorga acceso a producción sin firma de pruebas en develop.

---

## 2. Requisitos previos

Antes de empezar, asegúrate de tener:

- **API Key.** Solicítala al **equipo tech**. Se genera **una key por integrador y por ambiente**, es decir, recibirás una key para `develop` y otra distinta para `producción`. **No son intercambiables.**
- **(Solo si tu integración es desde frontend)** Solicita al equipo tech agregar el dominio de tu aplicación a las reglas de CORS del ambiente correspondiente.
- Un cliente HTTP capaz de enviar `POST` con `Content-Type: application/json` y headers personalizados.

---

## 3. Environments

| Ambiente | Base URL |
|---|---|
| Develop (pruebas) | `https://n1-loyalty-core-redemption-api.n1co.dev` |
| Producción | `https://n1-loyalty-core-redemption-api.n1co.com` |

> Empieza siempre en `develop`. Una vez que tu integración funcione end-to-end allí, coordina con el equipo tech para promover a producción.

---

## 4. Autenticación

Todas las llamadas a `/api/v1/*` requieren el header:

```
X-Api-Key: <tu-api-key>
```

- Cada ambiente tiene **su propia key**: usa la key de `develop` contra la URL de develop y la key de `producción` contra la URL de producción. Mezclarlas resultará en `401`.
- Si el header falta o es incorrecto, la respuesta es:

```http
HTTP/1.1 401 Unauthorized
Content-Type: application/json

{
  "error": {
    "code": "UNAUTHORIZED",
    "message": "Invalid API key"
  }
}
```

---

## 5. Cupones de prueba (solo develop)

En `develop` están disponibles los siguientes códigos para que pruebes los escenarios principales:

| Código | Comportamiento esperado |
|---|---|
| `VALID` | Cupón válido. `success: true`. |
| `INVALID` | Cupón inválido. `success: false` con `rejectionCode`. |
| `EXPIRED` | Cupón expirado. `success: false` con `rejectionCode: COUPON_EXPIRED`. |

¿Necesitas más escenarios (ej. límite alcanzado, asignado a otro usuario, condición específica de campaña)? **Solicítalos al equipo tech** y se provisionarán los cupones correspondientes en develop.

---

## 6. Validación vs. Redención

Esta separación es clave para diseñar tu integración correctamente.

### Validación — `POST /api/v1/coupons/validate`

- **NO consume el cupón.** Solo verifica si es aceptable en este momento.
- Útil para preguntarle al usuario *"tu cupón es válido, ¿deseas aplicarlo?"* antes de confirmar la operación de negocio.
- Se puede llamar **múltiples veces** sin afectar el estado del cupón.

### Redención — `POST /api/v1/coupons/redeem`

- **Consume el cupón** (registra el uso contra Loyalty Core).
- Es la llamada que efectivamente "gasta" el beneficio.
- Si el cupón no es redimible, retorna `success: false` y **no lo consume**.

---

## 7. Patrones de integración

Existen dos flujos válidos. Elige según tu UX.

### Flujo A — Secuencial (validar antes de redimir)

Recomendado cuando hay un paso intermedio entre capturar el código y confirmar la operación final (ej. carrito, pantalla de revisión, modal de confirmación).

**Pasos:**

1. `POST /api/v1/coupons/validate` con el código → muestra al usuario el resultado.
2. Si `success: true`, continúa con tu flujo de negocio (cálculo de descuento, pantalla de confirmación, etc.).
3. Cuando el usuario confirme la operación final → `POST /api/v1/coupons/redeem` con el mismo código.

> **Importante:** la validación **NO reserva** el cupón. Entre `validate` y `redeem` el estado puede cambiar (por ejemplo, otro usuario lo agotó). Siempre revisa el resultado de `redeem`.

```mermaid
sequenceDiagram
    participant U as Usuario
    participant S as Sistema integrador
    participant API as Redemption API
    U->>S: Ingresa código de cupón
    S->>API: POST /coupons/validate {code}
    API-->>S: {success, rejectionCode, message}
    alt success = true
        S-->>U: "Cupón válido, ¿confirmas?"
        U->>S: Confirma operación
        S->>API: POST /coupons/redeem {code}
        API-->>S: {success, rejectionCode, message}
        alt success = true
            S-->>U: Beneficio aplicado
        else success = false
            S-->>U: Error (mostrar message)
        end
    else success = false
        S-->>U: Cupón no válido (mostrar message)
    end
```

### Flujo B — Directo (redimir sin pre-validación)

Recomendado cuando no hay paso intermedio o quieres minimizar latencia.

**Pasos:**

1. `POST /api/v1/coupons/redeem` con el código.
2. Si `success: true`, aplica el beneficio al usuario.
3. Si `success: false`, muestra `message` o mapea `rejectionCode` a tu propio texto.

> **Trade-off:** si el cupón no es válido, te enteras hasta el momento de la redención (no antes).

```mermaid
sequenceDiagram
    participant U as Usuario
    participant S as Sistema integrador
    participant API as Redemption API
    U->>S: Ingresa código y confirma
    S->>API: POST /coupons/redeem {code}
    API-->>S: {success, rejectionCode, message}
    alt success = true
        S-->>U: Beneficio aplicado
    else success = false
        S-->>U: Error (mostrar message)
    end
```

### ¿Qué flujo elegir?

```mermaid
flowchart TD
    A[¿Hay paso intermedio entre<br/>capturar el código y<br/>confirmar la operación?] -->|Sí| B[Flujo A: Secuencial]
    A -->|No| C[Flujo B: Directo]
    B --> D[validate, mostrar feedback,<br/>luego redeem al confirmar]
    C --> E[redeem directo,<br/>mostrar resultado al usuario]
```

---

## 8. Anatomía del request

Ambos endpoints (`/validate` y `/redeem`) reciben el mismo payload.

```http
POST /api/v1/coupons/validate
Host: n1-loyalty-core-redemption-api.n1co.dev
Content-Type: application/json
X-Api-Key: <tu-api-key>

{
  "code": "VALID"
}
```

| Campo | Tipo | Requerido | Descripción |
|---|---|---|---|
| `code` | `string` (mín 1 carácter) | Sí | Código del cupón a validar o redimir. |

---

## 9. Anatomía del response

Las respuestas exitosas (HTTP 200) tienen siempre la misma forma, sin importar si fue éxito o rechazo del cupón.

### Éxito

```json
{
  "success": true,
  "rejectionCode": null,
  "message": "Valid coupon"
}
```

### Rechazo (cupón existe pero no es aplicable)

```json
{
  "success": false,
  "rejectionCode": "COUPON_EXPIRED",
  "message": "The coupon expired on January 15, 2024 at 16:53."
}
```

### Campos

| Campo | Tipo | Descripción |
|---|---|---|
| `success` | `boolean` | `true` solo cuando el cupón fue aceptado (validate) o canjeado (redeem). |
| `rejectionCode` | `string \| null` | Código de rechazo estable (SCREAMING_SNAKE_CASE). `null` cuando `success = true`. |
| `message` | `string` | Texto en inglés para mostrar al usuario. |

> **Regla clave:** usa **`rejectionCode`** para tu lógica de negocio. Es estable y no depende del idioma. `message` está en inglés y solo sirve para mostrarse al usuario o como fallback. Si necesitas localizar a otro idioma, mantén tu propio diccionario indexado por `rejectionCode`.

---

## 10. Códigos de rechazo (`rejectionCode`)

Los más relevantes para cupones:

| `rejectionCode` | Significado |
|---|---|
| `CODE_EMPTY` | El código viene vacío. |
| `CODE_NOT_FOUND` | El código no existe en el sistema. |
| `COUPON_EXPIRED` | El cupón expiró (el `message` incluye la fecha/hora cuando está disponible). |
| `COUPON_NOT_YET_ACTIVE` | El cupón aún no inicia su vigencia. |
| `COUPON_LIMIT_REACHED` | Se alcanzó el límite de usos del cupón. |
| `COUPON_ASSIGNED_TO_ANOTHER_USER` | El cupón está asignado a otro usuario. |
| `COUPON_REJECTED_BY_CONDITION` | Rechazado por una condición específica de la campaña. |
| `COUPON_NOT_FOUND` | El cupón no se encontró. |
| `CODE_NOT_IN_TRIGGERED_CAMPAIGN` | El código no pertenece a la campaña en evaluación. |
| `INVALID_REDEMPTION_MODE` | El modo de redención del código no es válido. |
| `FEATURE_NOT_ENABLED` | La feature no está habilitada en la campaña. |
| `UNKNOWN_REASON` | Razón no clasificada (cualquier motivo no listado arriba). Trátalo como rechazo genérico. |

---

## 11. Errores técnicos (HTTP no-200)

Cuando algo falla a nivel de protocolo o servicio, la respuesta tiene esta forma:

```json
{
  "error": {
    "code": "ERROR_CODE",
    "message": "Human-readable message"
  }
}
```

| HTTP | `error.code` | Cuándo |
|---|---|---|
| 400 | `INVALID_REQUEST` | El campo `code` está ausente o vacío. |
| 401 | `UNAUTHORIZED` | El header `X-Api-Key` está ausente o no coincide. |
| 415 | `UNSUPPORTED_MEDIA_TYPE` | `Content-Type` no es `application/json`. |
| 500 | `INTERNAL` | Error inesperado del servicio. |
| 502 | `UPSTREAM_ERROR` | Loyalty Core respondió con error o hubo timeout. |
| 503 | `SERVICE_UNAVAILABLE` | Configuración del servicio incompleta (contactar equipo tech). |

> **Recomendación:** implementa retries con backoff exponencial **solo** para `502` y `503`. No reintentes `400`, `401` ni `415` (son problemas de tu request).

---

## 12. Integración desde frontend (CORS)

El API está pensado **principalmente para backend**. Si llamas desde el navegador:

- El equipo tech debe agregar el dominio de tu aplicación a `ALLOWED_ORIGINS` en el ambiente correspondiente.
- Sin esto, el browser **bloqueará** el request por política de CORS.
- Métodos permitidos por CORS: `POST`, `GET`, `OPTIONS`.
- Headers permitidos: `Content-Type`, `X-Api-Key`.

> **Cómo solicitarlo:** envíale al equipo tech el dominio exacto (incluyendo `https://`) que necesitas autorizar, y para qué ambiente(s).

---

## 13. Ejemplos `curl`

### Validar un cupón válido

```bash
curl -X POST 'https://n1-loyalty-core-redemption-api.n1co.dev/api/v1/coupons/validate' \
  -H 'Content-Type: application/json' \
  -H 'X-Api-Key: <tu-api-key>' \
  -d '{"code":"VALID"}'
```

Respuesta esperada:

```json
{
  "success": true,
  "rejectionCode": null,
  "message": "Valid coupon"
}
```

### Redimir un cupón expirado

```bash
curl -X POST 'https://n1-loyalty-core-redemption-api.n1co.dev/api/v1/coupons/redeem' \
  -H 'Content-Type: application/json' \
  -H 'X-Api-Key: <tu-api-key>' \
  -d '{"code":"EXPIRED"}'
```

Respuesta esperada:

```json
{
  "success": false,
  "rejectionCode": "COUPON_EXPIRED",
  "message": "The coupon expired on January 15, 2024 at 16:53."
}
```

---

## 14. Checklist antes de pasar a producción

- [ ] Probaste los tres cupones de prueba (`VALID`, `INVALID`, `EXPIRED`) en `develop`.
- [ ] Probaste tu manejo de errores HTTP (`401`, `502`).
- [ ] Si tu integración es frontend: el dominio de producción ya fue agregado a CORS por el equipo tech.
- [ ] Tu sistema usa **`rejectionCode`** (no `message`) para la lógica de negocio.
- [ ] Definiste qué flujo aplica (A secuencial / B directo) y está documentado de tu lado.
- [ ] Notificaste al equipo tech que vas a salir a producción.

---

## 15. Soporte

Para cualquiera de los siguientes casos, contacta al **equipo tech** del proyecto Loyalty Core:

- Solicitud de **API Key**.
- Alta de **cupones de prueba adicionales** en develop.
- Alta de **dominios en CORS**.
- Errores `503 SERVICE_UNAVAILABLE` o `502 UPSTREAM_ERROR` recurrentes.
- Promoción de la integración a producción.
