# Informe Debt/NOK · 2026-12-03

**Estado oficial: Normal.** Sin configuración activa de crisis; vigilancia estructural normal

El detector no identifica actualmente una configuración de crisis de deuda/dólar ni estrés material de NOK.

**Actualizado en Oslo:** 2026-12-03 09:22. **Último dato oficial disponible:** 2026-12-02. **Bloque oficial más retrasado:** URR (47 días hábiles).

## Frescura oficial de los bloques

| Bloque | Datos a | Retraso aproximado | Estado |
|---|---|---:|---|
| URP | 2026-11-27 | 3 días hábiles | Retrasado |
| URR | 2026-09-28 | 47 días hábiles | Obsoleto |
| DSS | 2026-11-27 | 3 días hábiles | Retrasado |
| NKS | 2026-11-23 | 7 días hábiles | Obsoleto |
| NRS | 2026-11-23 | 7 días hábiles | Obsoleto |

## Panel oficial de bloques

| Bloque | Actual | Estado | Datos a | Hace 5 sesiones | Δ |
|---|---:|---|---|---:|---:|
| URP · Rechazo USA | 0.00 | inactive | 2026-11-27 | 0.00 | +0.00 |
| URR · Persistencia USA | 0.00 | inactive | 2026-09-28 | 0.00 | +0.00 |
| DSS · Escasez de dólares | 0.00 | inactive | 2026-11-27 | 0.00 | +0.00 |
| NKS · Estrés NOK | 21.29 | normal | 2026-11-23 | 0.96 | +20.33 |
| NRS · Reversión NOK | 0.00 | inactive | 2026-11-23 | 0.00 | +0.00 |

## Variables discriminantes oficiales

- Treasury 30 años, cambio 10 sesiones: **-10.0 pb**.
- Dólar amplio, caída 10 sesiones: **-1.18 %**.
- VIX: **23.81**.
- EUR/NOK, cambio 20 sesiones: **2.90 %**.
- Debilidad NOK frente a SEK, 20 sesiones: **1.96 %**.
- Residual NOK: **0.26σ**.
- Norway–Bund, cambio 20 sesiones: **-18.2 pb**.

## Lectura operativa oficial

- Ningún bloque operativo supera sus umbrales de vigilancia.

## Lectura rápida provisional

**Normal.** La vía rápida provisional no eleva el nivel de la lectura oficial.

La vía rápida usa proxies primarios o secundarios expresamente identificados y validados. No confirma por sí sola un cambio de régimen; la lectura oficial conserva prioridad.

| Bloque | Oficial | Provisional | Δ | Estado provisional | Datos provisionales a |
|---|---:|---:|---:|---|---|
| URP | 0.00 | 0.00 | 0.00 | inactive | 2026-11-27 |
| URR | 0.00 | 0.00 | 0.00 | inactive | 2026-09-28 |
| DSS | 0.00 | 0.00 | 0.00 | inactive | 2026-11-27 |
| NKS | 21.29 | 21.29 | 0.00 | normal | 2026-11-23 |
| NRS | 0.00 | 0.00 | 0.00 | inactive | 2026-11-23 |

### Puentes de datos

| Serie | Estado | Oficial hasta | Proxy hasta | Extensión hasta | Correlación | Error medio |
|---|---|---|---|---|---:|---:|
| DEXUSEU | expired | 2026-11-23 | 2026-12-02 | — | 0.612 | 0.215 pp |
| DEXNOUS | expired | 2026-11-23 | 2026-12-02 | — | 0.689 | 0.276 pp |
| DEXSDUS | expired | 2026-11-23 | 2026-12-02 | — | 0.697 | 0.257 pp |
| DTWEXBGS | active | 2026-11-27 | 2026-12-02 | 2026-12-02 | 0.619 | 0.173 pp |
| DCOILBRENTEU | active | 2026-11-24 | 2026-12-02 | 2026-12-02 | 0.739 | 1.952 pp |

**Fuentes rápidas no disponibles:**
- CME_WTI_SETTLEMENT: CME WTI settlements unavailable: 2026-11-16: https://www.cmegroup.com/CmeWS/mvc/Settlements/Futures/Settlements/425/FUT?tradeDate=11%2F16%2F2026: HTTP Error 403: Forbidden
- EIA_WTI_SPOT: https://api.eia.gov/v2/petroleum/pri/spt/data/?api_key=DEMO_KEY&frequency=daily&data[0]=value&facets[series][]=RWTC&start=2025-07-21&sort[0][column]=period&sort[0][direction]=asc&offset=0&length=5000: HTTP Error 503: Service Unavailable

## Método y límites

El agente es determinista y auditable. No ejecuta operaciones ni ofrece recomendaciones de inversión. Separa rechazo del dólar, escasez de dólares, estrés NOK y reversión NOK. Cada bloque oficial usa su propia fecha completa de datos; los datos ausentes no se imputan como cero.

La vía rápida provisional utiliza únicamente rendimientos de proxies primarios o secundarios expresamente identificados y validados, reanclados al último nivel oficial. No sobrescribe historia, caduca automáticamente y nunca sustituye la lectura oficial.

La frescura no altera scores, pesos ni umbrales. Una señal provisional divergente solicita revisión humana; sólo la publicación oficial puede confirmarla dentro del modelo operativo.

Cadencia: Lunes, 07:30 UTC para el informe completo; Martes a viernes, 07:00 UTC para comprobaciones intermedias y alertas materiales.
