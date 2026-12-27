# Diccionario de datos

> **Datos 100 % simulados.** DistriSim es una distribuidora ficticia del AMBA, inventada para este proyecto. Los partidos son reales (geografía pública), pero la empresa, los clientes, los transportistas, las tarifas y los envíos son inventados. No hay datos de ninguna empresa real.

- **Período:** pedidos del 1 de diciembre de 2025 al 30 de noviembre de 2026 (12 meses).
- **Formato:** CSV separado por comas, en UTF-8. Fechas como `AAAA-MM-DD hh:mm:ss`.
- **Importes:** pesos argentinos de cada mes, sin centavos y sin ajustar por inflación.

## Archivos

| Archivo | Qué tiene | Filas |
|---|---|---|
| `datos/envios/envios_AAAA-MM.csv` | Un archivo por mes, como lo exportaría el sistema. Una fila por envío. | ~50.600 en total |
| `datos/incidencias.csv` | Problemas registrados durante la entrega. Un envío puede no tener ninguno, tener uno o varios. | ~4.900 |
| `datos/clientes.csv` | Maestro de clientes. | 430 |
| `datos/transportistas.csv` | Maestro de transportistas. Los nombres son inventados. | 5 |
| `datos/zonas.csv` | Partidos del AMBA agrupados en corredores, con distancia aproximada y plazo de entrega comprometido. | 25 |

## envios (12 archivos mensuales)

| Columna | Tipo | Qué significa |
|---|---|---|
| `id_envio` | texto | Identificador del envío, por ejemplo `ENV-000001`. |
| `fecha_pedido` | fecha y hora | Cuándo entró el pedido. Define en qué archivo mensual está. |
| `fecha_despacho` | fecha y hora | Cuándo salió del depósito. |
| `fecha_compromiso` | fecha | Día en que se prometió la entrega: el día del pedido más los días hábiles de plazo de su zona (`zonas.sla_dias_habiles`). |
| `fecha_entrega` | fecha y hora | Cuándo se entregó. Vacía si el envío se devolvió. |
| `id_cliente` | texto | Se relaciona con `clientes.csv`. |
| `partido_destino` | texto | Partido de entrega, tal como lo cargó la persona de data entry. |
| `id_transportista` | texto | Se relaciona con `transportistas.csv`. |
| `bultos_pedidos` | entero | Bultos que pidió el cliente. |
| `bultos_entregados` | entero | Bultos que recibió. 0 si el envío se devolvió. |
| `peso_kg` | entero | Peso total del envío, en kilos. |
| `costo_envio_ars` | entero | Lo que cobró el transportista por ese envío. |
| `estado` | texto | `Entregado`, `Entregado parcial` o `Devuelto`. |

## incidencias

| Columna | Tipo | Qué significa |
|---|---|---|
| `id_incidencia` | texto | Identificador, por ejemplo `INC-00001`. |
| `id_envio` | texto | Se relaciona con los archivos de envíos. |
| `fecha_registro` | fecha y hora | Cuándo se registró la incidencia. |
| `tipo_incidencia` | texto | `Cliente ausente`, `Dirección incorrecta`, `Rechazo del cliente`, `Demora del transportista`, `Faltante de mercadería` o `Mercadería dañada`. |
| `responsable` | texto | Quién originó el problema: `Cliente`, `Comercial`, `Transportista` o `Depósito`. |

## clientes

| Columna | Tipo | Qué significa |
|---|---|---|
| `id_cliente` | texto | Identificador, por ejemplo `CLI-0001`. |
| `rubro` | texto | `Almacén`, `Kiosco`, `Ferretería`, `Farmacia`, `Supermercado`, `Corralón`, `Librería` o `Bazar`. |
| `segmento` | texto | `Chico`, `Mediano` o `Grande`, según cuánto compra. |

## transportistas

| Columna | Tipo | Qué significa |
|---|---|---|
| `id_transportista` | texto | De `T01` a `T05`. |
| `nombre_transportista` | texto | Nombre del transportista (inventado). |

## zonas

| Columna | Tipo | Qué significa |
|---|---|---|
| `partido` | texto | Nombre oficial del partido. |
| `corredor` | texto | `CABA`, `Sur`, `Oeste`, `Norte` o `Noroeste`. |
| `distancia_km` | entero | Distancia aproximada desde el depósito. |
| `sla_dias_habiles` | entero | Plazo de entrega comprometido, en días hábiles. |

## Cómo se relacionan las tablas

```
envios.id_cliente        → clientes.id_cliente
envios.id_transportista  → transportistas.id_transportista
envios.partido_destino   → zonas.partido      (primero hay que limpiarlo: se cargó a mano)
incidencias.id_envio     → envios.id_envio
```

## Cómo funciona la operación

- Hay un solo depósito, en Avellaneda.
- Se trabaja de lunes a sábado. El depósito despacha por la tarde de lunes a viernes, y al mediodía los sábados.
- **Día hábil:** de lunes a sábado, sin contar los feriados nacionales fijos, Carnaval ni Semana Santa. Es una simplificación.
- El área comercial promete a cada cliente el plazo de su zona, contado desde el día del pedido.
