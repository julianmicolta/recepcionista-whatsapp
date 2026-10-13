# Alcance del MVP

## Objetivo
Primer cliente pagando en 1-2 meses, sin necesitar audiencia previa.

## Dentro del alcance
1. Agendar cita: el cliente final escribe por WhatsApp y elige horario libre.
2. Confirmar cita: mensaje de confirmación con fecha y hora.
3. Recordatorio: aviso automático antes de la cita.
4. Reprogramar/cancelar: el cliente cambia su cita y el calendario se actualiza.

## Fuera del alcance (por ahora)
- Otros calendarios (Outlook, agendas propias).
- Varios sectores a la vez.
- Conversación libre con IA sin flujo definido.
- Pagos dentro del chat.

## Decisiones pendientes
- [ ] Elegir BSP (comparar precio por conversación, soporte en Colombia, plantillas).
- [ ] Elegir sector inicial y conseguir 1-2 negocios piloto.
- [ ] Stack (propuesta: Python + FastAPI + Postgres).
- [ ] Hosting.

## Riesgos
- Fallas en horario laboral: el cliente lo nota de inmediato. Requiere monitoreo y alertas desde el día uno.
- Competencia: validar con pilotos antes de construir de más.
