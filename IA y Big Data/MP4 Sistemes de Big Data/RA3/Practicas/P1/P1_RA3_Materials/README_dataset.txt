FLEETOPS — DATASET P1 RA3
==========================

Contexto
--------
Dataset sintético de alta fidelidad que representa eventos operativos de una empresa de reparto de última milla.
Cada fila es un evento asociado a un envío. Las métricas de ruta (distancia, duración planificada, duración real y retraso)
se repiten en los eventos del mismo envío porque provienen de un sistema de enriquecimiento operativo posterior.

Periodo nominal válido
----------------------
2026-01-01 00:00:00 a 2026-04-30 23:59:59

Grano
-----
1 fila = 1 evento logístico.

Valores válidos principales
----------------------------
region:
- MEDITERRANEAN
- CENTRAL
- NORTH
- SOUTH
- NORTHWEST

priority:
- STANDARD
- EXPRESS
- SAME_DAY

event_type:
- PICKUP
- HUB_ARRIVAL
- SORTED
- OUT_FOR_DELIVERY
- DELIVERY_ATTEMPT
- INCIDENT
- DELIVERY

status esperado según event_type:
- PICKUP -> PICKED_UP
- HUB_ARRIVAL -> AT_HUB
- SORTED -> SORTED
- OUT_FOR_DELIVERY -> OUT_FOR_DELIVERY
- DELIVERY_ATTEMPT -> DELIVERY_ATTEMPT
- INCIDENT -> INCIDENT_OPEN
- DELIVERY -> DELIVERED o FAILED

Reglas de negocio
-----------------
- distance_km > 0
- 0 < package_weight_kg <= 80
- planned_duration_min > 0
- actual_duration_min > 0
- delay_minutes = max(actual_duration_min - planned_duration_min, 0)
- attempt_number >= 1
- hub_id, region, priority y event_timestamp son campos críticos.
- Algunos errores de formato/capitalización pueden ser normalizados si la intención es inequívoca.
- Registros imposibles, inconsistentes o fuera del periodo nominal deben justificarse y tratarse.

Definición recomendada de retraso
---------------------------------
Para comparar entregas: una DELIVERY se considera retrasada si delay_minutes > 15.

Notas pedagógicas
-----------------
El dataset contiene de forma intencionada:
- duplicados exactos;
- errores de capitalización/espacios;
- timestamps en formato alternativo;
- valores críticos ausentes;
- valores numéricos imposibles;
- incoherencias event_type/status;
- timestamps inválidos o fuera de periodo;
- patrones operativos reales ocultos en el tiempo, hub y prioridad.

El objetivo NO es adivinar los errores, sino construir un pipeline justificable y reproducible.
