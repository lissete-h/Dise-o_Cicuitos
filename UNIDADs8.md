[REGRESAR AL INDICE](UNIDAD2.md)

# Semana 8: Flip-flops disparados por flanco: D, JK y T

---

## 1. Definicion de conceptos

### Fundamentos de disparo y sincronizacion
- **Flip-flop disparado por flanco:** elemento de memoria de 1 bit que solo cambia de estado en un instante preciso de la señal de reloj (`CLK`), ya sea en el flanco de subida (`0 -> 1`) o en el flanco de bajada (`1 -> 0`). A diferencia de un latch transparente, evita que cambios intermedios de la entrada afecten a `Q` durante todo el pulso.
- **Tiempo de configuracion o setup (`t_su`):** intervalo mínimo que las entradas síncronas deben mantenerse estables **antes** del flanco activo de reloj.
- **Tiempo de mantenimiento o hold (`t_h`):** intervalo mínimo que las entradas síncronas deben mantenerse estables **después** del flanco activo de reloj.
- **Entradas asíncronas:** entradas de control que actuan de forma inmediata sin esperar al flanco de reloj. Las mas comunes son `PRE` / `SET` (fuerza `Q = 1`) y `CLR` / `RESET` (fuerza `Q = 0`).

[REGRESAR AL INDICE](UNIDAD2.md#semana-8-flip-flops-disparados-por-flanco-d-jk-y-t-entradas-asincronas-tablas-caracteristica-y-de-excitacion)

### Tipos de flip-flops
- **Flip-flop D:** captura y almacena el valor de `D` en el flanco activo del reloj (`Q(t+1) = D`). Se usa en registros, buffers y sincronizacion de senales.
- **Flip-flop JK:** elimina la condicion prohibida del latch SR. Con `J = 0, K = 0` retiene; con `J = 1, K = 0` pone en `1`; con `J = 0, K = 1` pone en `0`; y con `J = 1, K = 1` conmuta (`Q(t+1) = Q'(t)`).
- **Flip-flop T (Toggle):** biestable de un solo control síncrono. Con `T = 0` conserva el estado actual y con `T = 1` invierte la salida en cada flanco activo (`Q(t+1) = T XOR Q(t)`). Es la base de contadores y divisores de frecuencia.

[REGRESAR AL INDICE](UNIDAD2.md#semana-8-flip-flops-disparados-por-flanco-d-jk-y-t-entradas-asincronas-tablas-caracteristica-y-de-excitacion)

### Tablas y ecuaciones
- **Tabla característica:** describe el proximo estado `Q(t+1)` en función del estado actual `Q(t)` y de las entradas síncronas aplicadas en el flanco activo.
- **Tabla de excitación:** indica que entradas síncronas se necesitan para pasar desde `Q(t)` (estado actual) hacia `Q(t+1)` (estado deseado). Es la herramienta principal para sintetizar circuitos secuenciales.

| Flip-flop | Ecuación característica | Comportamiento en `0` activo | Comportamiento en `1` activo |
| :--- | :--- | :--- | :--- |
| D | `Q(t+1) = D` | Guarda `0` | Guarda `1` |
| JK | `Q(t+1) = J*Q'(t) + K'*Q(t)` | `J=0, K=0` retiene; `J=0, K=1` limpia | `J=1, K=0` activa; `J=1, K=1` conmuta |
| T | `Q(t+1) = T XOR Q(t)` | Retiene (`Q(t)`) | Conmuta (`Q'(t)`) |

#### Tablas caracteristicas

| FF D: `D` | `Q(t)` | `Q(t+1)` | Acción |
| :---: | :---: | :---: | :--- |
| 0 | 0 | 0 | Reset / Cargar 0 |
| 0 | 1 | 0 | Reset / Cargar 0 |
| 1 | 0 | 1 | Set / Cargar 1 |
| 1 | 1 | 1 | Set / Cargar 1 |

| FF JK: `J` | `K` | `Q(t)` | `Q(t+1)` | Acción |
| :---: | :---: | :---: | :---: | :--- |
| 0 | 0 | 0 | 0 | Memoria |
| 0 | 0 | 1 | 1 | Memoria |
| 0 | 1 | 0 | 0 | Reset |
| 0 | 1 | 1 | 0 | Reset |
| 1 | 0 | 0 | 1 | Set |
| 1 | 0 | 1 | 1 | Set |
| 1 | 1 | 0 | 1 | Conmutar (Toggle) |
| 1 | 1 | 1 | 0 | Conmutar (Toggle) |

| FF T: `T` | `Q(t)` | `Q(t+1)` | Acción |
| :---: | :---: | :---: | :--- |
| 0 | 0 | 0 | Memoria |
| 0 | 1 | 1 | Memoria |
| 1 | 0 | 1 | Conmutar (Toggle) |
| 1 | 1 | 0 | Conmutar (Toggle) |

#### Tablas de excitacion

| Transición `Q(t) -> Q(t+1)` | D | J | K | T |
| :---: | :---: | :---: | :---: | :---: |
| `0 -> 0` | `0` | `0` | `X` | `0` |
| `0 -> 1` | `1` | `1` | `X` | `1` |
| `1 -> 0` | `0` | `X` | `1` | `1` |
| `1 -> 1` | `1` | `X` | `0` | `0` |

#### Resumen de entradas asincronas (activas en bajo)

| `CLR'` | `PRE'` | `Q(t+1)` | Efecto |
| :---: | :---: | :---: | :--- |
| 0 | 1 | `0` | Borrado asíncrono (ignora reloj y entradas síncronas) |
| 1 | 0 | `1` | Preajuste asíncrono (ignora reloj y entradas síncronas) |
| 0 | 0 | Prohibido / Inestable | Conflicto entre forzar `0` y forzar `1` |
| 1 | 1 | Segun `CLK` | Operacion síncrona normal |

[REGRESAR AL INDICE](UNIDAD2.md#semana-8-flip-flops-disparados-por-flanco-d-jk-y-t-entradas-asincronas-tablas-caracteristica-y-de-excitacion)

---

## 2. Ejercicio elaborado paso a paso

### Enunciado

1. Determina la salida `Q` de un **flip-flop JK disparado por flanco de subida** con entradas asíncronas activas en bajo (`CLR'` y `PRE'`) a lo largo de 6 intervalos de reloj:

| Intervalo | 1 | 2 | 3 | 4 | 5 | 6 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| `CLR'` | 0 | 1 | 1 | 1 | 1 | 1 |
| `PRE'` | 1 | 1 | 1 | 1 | 0 | 1 |
| `J` | 1 | 1 | 0 | 1 | 1 | 1 |
| `K` | 0 | 1 | 1 | 0 | 0 | 1 |
| Flanco `CLK` | Si | Si | Si | Si | No (pulso asíncrono) | Si |

2. Encuentra las entradas de excitación necesarias para que un **flip-flop JK** y un **flip-flop T** realicen la secuencia de estados `Q: 0 -> 1 -> 1 -> 0 -> 0 -> 1`.

---

### Parte A: Analisis paso a paso del flip-flop JK con entradas asincronas

- **Intervalo 1 (`CLR' = 0, PRE' = 1`):** `CLR'` activo en bajo domina sobre el reloj y fuerza `Q = 0`.
- **Intervalo 2 (`CLR' = 1, PRE' = 1, J = 1, K = 1`, flanco):** operación síncrona normal. Como `J = K = 1`, el flip-flop conmuta de `0` a `1`.
- **Intervalo 3 (`CLR' = 1, PRE' = 1, J = 0, K = 1`, flanco):** `J = 0, K = 1` ejecuta Reset, pasando `Q` de `1` a `0`.
- **Intervalo 4 (`CLR' = 1, PRE' = 1, J = 1, K = 0`, flanco):** `J = 1, K = 0` ejecuta Set, pasando `Q` de `0` a `1`.
- **Intervalo 5 (`CLR' = 1, PRE' = 0`, sin flanco):** `PRE'` activo en bajo fuerza `Q = 1` de manera inmediata.
- **Intervalo 6 (`CLR' = 1, PRE' = 1, J = 1, K = 1`, flanco):** con `Q = 1` previo y `J = K = 1`, conmuta a `Q = 0`.

| Intervalo | `CLR'` | `PRE'` | `J` | `K` | `Q(t)` | `Q(t+1)` | Modo / Acción |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| 1 | 0 | 1 | 1 | 0 | `?` | `0` | Asíncrono: Clear (`Q = 0`) |
| 2 | 1 | 1 | 1 | 1 | `0` | `1` | Síncrono: Toggle |
| 3 | 1 | 1 | 0 | 1 | `1` | `0` | Síncrono: Reset |
| 4 | 1 | 1 | 1 | 0 | `0` | `1` | Síncrono: Set |
| 5 | 1 | 0 | 1 | 0 | `1` | `1` | Asíncrono: Preset (`Q = 1`) |
| 6 | 1 | 1 | 1 | 1 | `1` | `0` | Síncrono: Toggle |

[REGRESAR AL INDICE](UNIDAD2.md#semana-8-flip-flops-disparados-por-flanco-d-jk-y-t-entradas-asincronas-tablas-caracteristica-y-de-excitacion)

---

### Parte B: Calculo de excitacion para `Q: 0 -> 1 -> 1 -> 0 -> 0 -> 1`

Se aplica la tabla de excitación transición por transición:

- `0 -> 1`: `J = 1, K = X` y `T = 1`.
- `1 -> 1`: `J = X, K = 0` y `T = 0`.
- `1 -> 0`: `J = X, K = 1` y `T = 1`.
- `0 -> 0`: `J = 0, K = X` y `T = 0`.
- `0 -> 1`: `J = 1, K = X` y `T = 1`.

| Paso | Transición `Q(t) -> Q(t+1)` | Excitación JK (`J, K`) | Excitación T (`T`) |
| :---: | :---: | :---: | :---: |
| 1 | `0 -> 1` | `1, X` | `1` |
| 2 | `1 -> 1` | `X, 0` | `0` |
| 3 | `1 -> 0` | `X, 1` | `1` |
| 4 | `0 -> 0` | `0, X` | `0` |
| 5 | `0 -> 1` | `1, X` | `1` |

**Respuesta final del ejercicio**

- Parte A: la salida en los 6 intervalos es `Q = 0, 1, 0, 1, 1, 0`.
- Parte B: para el flip-flop JK, `(J, K) = (1,X), (X,0), (X,1), (0,X), (1,X)`; para el flip-flop T, `T = 1, 0, 1, 0, 1`.

[REGRESAR AL INDICE](UNIDAD2.md)
