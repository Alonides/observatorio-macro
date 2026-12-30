# Informe Debt/NOK · 2026-12-30

**Estado oficial: Normal.** Sin configuración activa de crisis; vigilancia estructural normal

El detector no identifica actualmente una configuración de crisis de deuda/dólar ni estrés material de NOK.

**Actualizado en Oslo:** 2026-12-30 15:46. **Último dato oficial disponible:** 2026-12-29. **Bloque oficial más retrasado:** URR (66 días hábiles).

## Frescura oficial de los bloques

| Bloque | Datos a | Retraso aproximado | Estado |
|---|---|---:|---|
| URP | 2026-12-24 | 3 días hábiles | Retrasado |
| URR | 2026-09-28 | 66 días hábiles | Obsoleto |
| DSS | 2026-12-24 | 3 días hábiles | Retrasado |
| NKS | 2026-12-22 | 5 días hábiles | Obsoleto |
| NRS | 2026-12-22 | 5 días hábiles | Obsoleto |

## Panel oficial de bloques

| Bloque | Actual | Estado | Datos a | Hace 5 sesiones | Δ |
|---|---:|---|---|---:|---:|
| URP · Rechazo USA | 0.00 | inactive | 2026-12-24 | 0.00 | +0.00 |
| URR · Persistencia USA | 0.00 | inactive | 2026-09-28 | 0.00 | +0.00 |
| DSS · Escasez de dólares | 0.00 | inactive | 2026-12-24 | 0.00 | +0.00 |
| NKS · Estrés NOK | 7.91 | normal | 2026-12-22 | 14.11 | -6.20 |
| NRS · Reversión NOK | 0.00 | inactive | 2026-12-22 | 0.00 | +0.00 |

## Variables discriminantes oficiales

- Treasury 30 años, cambio 10 sesiones: **13.0 pb**.
- Dólar amplio, caída 10 sesiones: **-0.14 %**.
- VIX: **14.82**.
- EUR/NOK, cambio 20 sesiones: **-1.11 %**.
- Debilidad NOK frente a SEK, 20 sesiones: **-1.41 %**.
- Residual NOK: **-0.44σ**.
- Norway–Bund, cambio 20 sesiones: **17.9 pb**.

## Lectura operativa oficial

- Ningún bloque operativo supera sus umbrales de vigilancia.

## Lectura rápida provisional

**Normal.** La vía rápida provisional no eleva el nivel de la lectura oficial.

La vía rápida usa proxies primarios o secundarios expresamente identificados y validados. No confirma por sí sola un cambio de régimen; la lectura oficial conserva prioridad.

| Bloque | Oficial | Provisional | Δ | Estado provisional | Datos provisionales a |
|---|---:|---:|---:|---|---|
| URP | 0.00 | 0.00 | 0.00 | inactive | 2026-12-24 |
| URR | 0.00 | 0.00 | 0.00 | inactive | 2026-09-28 |
| DSS | 0.00 | 0.00 | 0.00 | inactive | 2026-12-24 |
| NKS | 7.91 | 7.91 | 0.00 | normal | 2026-12-24 |
| NRS | 0.00 | 0.00 | 0.00 | inactive | 2026-12-24 |

### Puentes de datos

| Serie | Estado | Oficial hasta | Proxy hasta | Extensión hasta | Correlación | Error medio |
|---|---|---|---|---|---:|---:|
| DEXUSEU | rejected | 2026-12-24 | 2026-12-29 | — | 0.578 | 0.254 pp |
| DEXNOUS | active | 2026-12-24 | 2026-12-29 | 2026-12-29 | 0.664 | 0.332 pp |
| DEXSDUS | active | 2026-12-24 | 2026-12-29 | 2026-12-29 | 0.666 | 0.297 pp |
| DTWEXBGS | rejected | 2026-12-24 | 2026-12-29 | — | 0.522 | 0.194 pp |
| DCOILBRENTEU | active | 2026-12-22 | 2026-12-29 | 2026-12-29 | 0.699 | 2.102 pp |

**Fuentes rápidas no disponibles:**
- CME_WTI_SETTLEMENT: CME WTI settlements unavailable: 2026-12-14: https://www.cmegroup.com/CmeWS/mvc/Settlements/Futures/Settlements/425/FUT?tradeDate=12%2F14%2F2026: HTTP Error 403: Forbidden

## Método y límites

El agente es determinista y auditable. No ejecuta operaciones ni ofrece recomendaciones de inversión. Separa rechazo del dólar, escasez de dólares, estrés NOK y reversión NOK. Cada bloque oficial usa su propia fecha completa de datos; los datos ausentes no se imputan como cero.

La vía rápida provisional utiliza únicamente rendimientos de proxies primarios o secundarios expresamente identificados y validados, reanclados al último nivel oficial. No sobrescribe historia, caduca automáticamente y nunca sustituye la lectura oficial.

La frescura no altera scores, pesos ni umbrales. Una señal provisional divergente solicita revisión humana; sólo la publicación oficial puede confirmarla dentro del modelo operativo.

Cadencia: Lunes, 07:30 UTC para el informe completo; Martes a viernes, 07:00 UTC para comprobaciones intermedias y alertas materiales.
