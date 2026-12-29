[REGRESAR AL ÍNDICE](UNIDAD2.md)

# Semana 7: Latches y Señal de Reloj (Lógica Secuencial)

---

## 1. Definición de conceptos

### Fundamentos de lógica secuencial
- **Circuito combinacional:** su salida depende solo de las entradas actuales; no guarda historial.
- **Circuito secuencial:** su salida depende de las entradas actuales y del estado guardado en memoria.
- **Realimentación:** conexión donde la salida vuelve a la entrada para mantener un valor lógico.
- **Biestable (lazo par):** lazo cerrado con un número par de inversores (por ejemplo, 2). El valor regresa igual, por lo que tiene dos estados estables (`Q = 0` y `Q = 1`) y almacena **1 bit**.
- **Oscilador (lazo impar):** lazo cerrado con un número impar de inversores (por ejemplo, 3). El valor regresa invertido, contradice el estado anterior y no se estabiliza.

| Tipo de lazo | Cantidad de inversores | Comportamiento | Uso principal |
| :--- | :--- | :--- | :--- |
| Biestable | Par (ej. 2) | El valor regresa igual y se sostiene | Guardar 1 bit |
| Oscilador | Impar (ej. 3) | El valor regresa invertido y cambia sin parar | Generar oscilación |

[REGRESAR AL ÍNDICE](UNIDAD2.md#semana-7-latches-y-señal-de-reloj-lógica-secuencial)

### Latches básicos y habilitados
- **Latch SR con compuertas NOR:** entradas activas en **1**. `S = 1, R = 1` es prohibido porque fuerza `Q = Q' = 0` (pierden complementariedad) y al soltar ambas a la vez puede ocurrir una carrera con resultado impredecible. Regla: `S * R = 0`.
- **Latch S'R' con compuertas NAND:** entradas activas en **0** y reposo en `S' = 1, R' = 1`. `S' = 0, R' = 0` es prohibido porque fuerza `Q = Q' = 1`.
- **Latch D:** combina una etapa de control y un latch `S'R'` (4 compuertas NAND, implementable con un `74LS00`) para eliminar el estado prohibido. Cuando `EN = 1` es transparente y copia `D`; cuando `EN = 0` retiene el bit guardado.

| Latch | Compuerta base | Reposo (memoria) | Set (`Q = 1`) | Reset (`Q = 0`) | Estado prohibido |
| :--- | :--- | :--- | :--- | :--- | :--- |
| SR | NOR | `S = 0, R = 0` | `S = 1, R = 0` | `S = 0, R = 1` | `S = 1, R = 1` (`Q = Q' = 0`) |
| S'R' | NAND | `S' = 1, R' = 1` | `S' = 0, R' = 1` | `S' = 1, R' = 0` | `S' = 0, R' = 0` (`Q = Q' = 1`) |
| D | 4 NAND (`74LS00`) | `EN = 0, D = X` | `EN = 1, D = 1` | `EN = 1, D = 0` | Ninguno |

[REGRESAR AL ÍNDICE](UNIDAD2.md#semana-7-latches-y-señal-de-reloj-lógica-secuencial)

### Señal de reloj y temporización
- **Señal de reloj:** onda cuadrada periódica que sincroniza cambios o capturas de datos.
- **Flancos de subida y bajada:** transición de `0` a `1` (flanco de subida) y de `1` a `0` (flanco de bajada).
- **Metaestabilidad:** estado inestable que puede ocurrir si no se cumplen `t_su` o `t_h`, haciendo que la salida tarde en estabilizarse o tome un valor incierto.
- **NE555 astable:** configuración del temporizador `NE555` que genera una onda cuadrada continua usando `R1`, `R2` y `C`.

| Parámetro | Significado | Fórmula o referencia |
| :--- | :--- | :--- |
| `T` | Periodo (duración de un ciclo completo) | `T = t_H + t_L` |
| `f` | Frecuencia (ciclos por segundo) | `f = 1 / T` |
| `D` | Ciclo de trabajo (porcentaje en alto) | `D = (t_H / T) * 100%` |
| `t_pd` | Retardo de propagación de entrada a `Q` | Tiempo desde el cambio hasta ver `Q` |
| `t_su` | Tiempo de establecimiento | `D` estable antes de que `EN` baje |
| `t_h` | Tiempo de mantenimiento | `D` estable después de que `EN` baje |
| `t_H` (NE555) | Tiempo de salida en alto | `t_H = 0.693 * (R1 + R2) * C` |
| `t_L` (NE555) | Tiempo de salida en bajo | `t_L = 0.693 * R2 * C` |
| `f` (NE555) | Frecuencia aproximada del astable | `f = 1.44 / ((R1 + 2 * R2) * C)` |

[REGRESAR AL ÍNDICE](UNIDAD2.md#semana-7-latches-y-señal-de-reloj-lógica-secuencial)

---

## 2. Ejercicio elaborado paso a paso

1. Completa `Q` y `Q'` intervalo por intervalo para un **latch S'R' con compuertas NAND** con la secuencia del taller:

| Intervalo | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| `S'` | 1 | 0 | 1 | 1 | 1 | 0 | 0 | 1 |
| `R'` | 1 | 1 | 1 | 0 | 1 | 1 | 0 | 0 |

2. Calcula `t_H`, `t_L`, `T`, `f` y el ciclo de trabajo `D` de un **NE555 astable** con `R1 = 10 kOhm`, `R2 = 68 kOhm` y `C = 10 uF`.

---

### Parte A: Solución paso a paso del latch S'R' (NAND)

Regla: un `0` en la entrada fuerza `1` en la salida de esa compuerta, y el reposo en memoria es `S' = 1, R' = 1`.

- **Intervalo 1 (`S' = 1, R' = 1`):** estado inicial de **memoria**. Sin dato previo conocido, `Q = ?` y `Q' = ?`.
- **Intervalo 2 (`S' = 0, R' = 1`):** `S' = 0` activa **Set**, fijando `Q = 1`. Ese `1` realimenta a la compuerta inferior con `R' = 1`, dando `Q' = 0`.
- **Intervalo 3 (`S' = 1, R' = 1`):** estado de **memoria**. Se conserva el valor anterior: `Q = 1` y `Q' = 0`.
- **Intervalo 4 (`S' = 1, R' = 0`):** `R' = 0` activa **Reset**, fijando `Q' = 1`. Ese `1` realimenta a la compuerta superior con `S' = 1`, dando `Q = 0`.
- **Intervalo 5 (`S' = 1, R' = 1`):** estado de **memoria**. Se conserva el `0` guardado: `Q = 0` y `Q' = 1`.
- **Intervalo 6 (`S' = 0, R' = 1`):** se activa **Set**. Cambia a `Q = 1` y `Q' = 0`.
- **Intervalo 7 (`S' = 0, R' = 0`):** estado **prohibido**. Ambas entradas están en `0`, forzando `Q = 1` y `Q' = 1` al mismo tiempo.
- **Intervalo 8 (`S' = 1, R' = 0`):** `S'` regresa a `1`, pero `R'` sigue en `0`. Como no se sueltan ambas entradas a la vez, se aplica **Reset**: `Q = 0` y `Q' = 1`.

| Intervalo | `S'` | `R'` | `Q` | `Q'` | Acción |
| :---: | :---: | :---: | :---: | :---: | :--- |
| 1 | 1 | 1 | `?` | `?` | Inicio / Memoria |
| 2 | 0 | 1 | `1` | `0` | Set |
| 3 | 1 | 1 | `1` | `0` | Memoria |
| 4 | 1 | 0 | `0` | `1` | Reset |
| 5 | 1 | 1 | `0` | `1` | Memoria |
| 6 | 0 | 1 | `1` | `0` | Set |
| 7 | 0 | 0 | `1` | `1` | Prohibido |
| 8 | 1 | 0 | `0` | `1` | Reset |

Nota: si en el intervalo 8 se hubieran soltado ambas entradas a la vez (`S' = 1, R' = 1` tras el estado prohibido), el resultado quedaria indefinido.

[REGRESAR AL ÍNDICE](UNIDAD2.md#semana-7-latches-y-señal-de-reloj-lógica-secuencial)

---

### Parte B: Solución paso a paso del reloj NE555 astable

#### Paso 1: Convertir valores a unidades base

| Componente | Valor dado | Valor en unidades base |
| :--- | :--- | :--- |
| `R1` | `10 kOhm` | `10,000 Ohm` |
| `R2` | `68 kOhm` | `68,000 Ohm` |
| `C` | `10 uF` | `0.00001 F` (`1e-5 F`) |

#### Paso 2: Resolver cada parámetro

| Magnitud | Fórmula | Sustitución | Resultado |
| :--- | :--- | :--- | :--- |
| Tiempo en alto (`t_H`) | `0.693 * (R1 + R2) * C` | `0.693 * (10,000 + 68,000) * 0.00001` | `0.54054 s` (`~0.541 s`) |
| Tiempo en bajo (`t_L`) | `0.693 * R2 * C` | `0.693 * 68,000 * 0.00001` | `0.47124 s` (`~0.471 s`) |
| Periodo (`T`) | `t_H + t_L` | `0.54054 + 0.47124` | `1.01178 s` (`~1.012 s`) |
| Frecuencia (`f`) | `1 / T` | `1 / 1.01178` | `0.9884 Hz` (`~0.99 Hz`) |
| Ciclo de trabajo (`D`) | `(t_H / T) * 100%` | `(0.54054 / 1.01178) * 100%` | `53.42%` (`~53%`) |

Verificación:

`f = 1.44 / ((R1 + 2 * R2) * C) = 1.44 / ((10,000 + 2 * 68,000) * 0.00001) = 1.44 / (146,000 * 0.00001) = 1.44 / 1.46 = 0.9863 Hz` (`~0.99 Hz`).

Respuesta: `t_H = 0.541 s`, `t_L = 0.471 s`, `T = 1.012 s`, `f = 0.99 Hz` y `D = 53%` (un LED parpadea aproximadamente una vez por segundo).

[REGRESAR AL ÍNDICE](UNIDAD2.md)
