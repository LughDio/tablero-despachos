# Cómo se calcula cada indicador

Estas definiciones valen para todo el proyecto: Excel, Power BI y, más adelante, SQL. Si un mismo indicador da distinto en dos herramientas, hay un error en alguna de las dos.

## Reglas generales

- **Período:** cada envío pertenece al mes de su `fecha_pedido`, igual que los archivos.
- **Universo:** todos los envíos, después de la limpieza (sin duplicados ni registros con valores imposibles). Se anota cuántos registros se sacaron o corrigieron, y por qué.
- **Envíos que no se pueden medir:** un envío con estado `Entregado` pero sin `fecha_entrega` no se puede medir en tiempo. Se saca de los indicadores de tiempo y se informa aparte como "envíos sin dato de entrega".

## 1. OTIF: a tiempo y completo

**Qué responde:** de cada 100 envíos, ¿cuántos llegaron cuando prometimos y con todo lo que pidió el cliente?

- **A tiempo:** el día de `fecha_entrega` (sin la hora) es igual o anterior a `fecha_compromiso`.
- **Completo:** `bultos_entregados` es igual a `bultos_pedidos`.
- **OTIF %** = envíos a tiempo y completos ÷ envíos medibles.
- Un envío devuelto cuenta como **no OTIF**: no llegó.

También se miran por separado:

- **A tiempo % (OT)** = envíos a tiempo ÷ envíos medibles.
- **Completo % (IF)** = envíos completos ÷ envíos medibles.

**Ejemplo.** Pedido el lunes, con compromiso el martes:

| Qué pasó | ¿A tiempo? | ¿Completo? | ¿OTIF? |
|---|---|---|---|
| Llegó el martes a las 17 con 10 de 10 bultos | Sí | Sí | Sí |
| Llegó el miércoles con 10 de 10 bultos | No | Sí | No |
| Llegó el martes con 9 de 10 bultos | Sí | No | No |

## 2. Lead time

**Qué responde:** ¿cuánto tarda un pedido desde que entra hasta que llega?

- **Lead time (días)** = (`fecha_entrega` − `fecha_pedido`) en horas ÷ 24. Solo para envíos entregados con fecha.
- Se informan el **promedio** y la **mediana**. En Power BI se suma el **percentil 90**: el 90 % de los envíos tarda eso o menos.
- Se puede partir en dos tramos:
  - **Tiempo en depósito** = `fecha_despacho` − `fecha_pedido`.
  - **Tiempo en tránsito** = `fecha_entrega` − `fecha_despacho`.

## 3. Costo por envío

**Qué responde:** ¿cuánto cuesta, en promedio, cada envío?

- **Costo por envío** = suma de `costo_envio_ars` ÷ cantidad de envíos. Incluye los devueltos, porque también se pagan.
- Otros dos que sirven para comparar: **costo por bulto** y **costo por kg**.
- Los importes están en pesos de cada mes. Para comparar meses en serio hay que ajustar por inflación; eso se hace en el Proyecto 2, con el IPC del INDEC.

## 4. Incidencias

**Qué responde:** ¿cuántos envíos tienen problemas, de qué tipo y dónde?

- **Tasa de incidencias %** = envíos con al menos una incidencia ÷ total de envíos.
- **Incidencias por tipo, corredor y transportista** = cantidad de registros de `incidencias.csv`, cruzados con los envíos.
- No todos los problemas quedan registrados: un envío puede llegar tarde sin ninguna incidencia cargada.

## Cortes del tablero

Todos los indicadores se pueden ver por mes, corredor, partido, transportista, rubro y segmento del cliente.

## Cómo validar

1. Contar las filas antes y después de cada paso de limpieza, y anotar por qué cambiaron.
2. Elegir 10 envíos al azar y calcular a mano si son OTIF y su lead time. Tiene que dar lo mismo que el tablero.
3. Comparar el OTIF total en Excel, en Power BI y en SQL. Tiene que coincidir.
