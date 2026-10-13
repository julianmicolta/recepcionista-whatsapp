# Recepcionista WhatsApp

Asistente por WhatsApp para negocios de citas en Colombia (veterinarias, estética). Agenda, confirma, recuerda y reprograma citas conectado a Google Calendar.

## Alcance del MVP (3-4 semanas)

- Proveedor de WhatsApp API ya hecho (BSP), sin integración directa con Meta.
- Solo Google Calendar.
- Un solo sector al inicio (veterinarias o estética).
- Flujos fijos: agendar, confirmar, recordar, reprogramar.

Detalle en [docs/mvp-scope.md](docs/mvp-scope.md).

## Estructura

```
src/        código de la aplicación
docs/       decisiones y alcance
tests/      pruebas
```

## Puesta en marcha

```bash
cp .env.example .env   # completa las credenciales
```

## Estado

Fase 0: definición del alcance y elección del BSP.
