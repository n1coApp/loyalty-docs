# loyalty-docs

Documentación pública para integradores externos de **Loyalty Core** de n1co.

Este repositorio reúne las guías técnicas necesarias para integrar los distintos APIs del ecosistema Loyalty.

---

## Guías disponibles

### Integración

- [Guía de Integración — API de Cupones (ES)](integration/coupon-integration-guide-es.md) — Cómo validar y redimir cupones contra `n1-loyalty-core-redemption-api`. Incluye autenticación, environments, flujos recomendados, códigos de rechazo y checklist de paso a producción.

---

## Audiencia

Equipos integradores externos que consumen los APIs de Loyalty Core. Cada guía indica si está pensada para uso backend-to-backend o si admite integración desde frontend (CORS).

## Environments

| Ambiente | Uso |
|---|---|
| `develop` | Pruebas. Toda integración debe validarse aquí primero. |
| `producción` | Solo después de firma de pruebas en develop. |

Las URLs específicas y las API keys se documentan en cada guía.

## Soporte

Para solicitudes de **API Keys**, **alta de dominios en CORS**, **cupones de prueba adicionales** o **promoción a producción**, contacta al equipo tech del proyecto Loyalty Core.
