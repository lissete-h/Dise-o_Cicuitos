# Analisis y diseno de circuitos secuenciales sincronos: Maquinas de estados finitos (Moore y Mealy)

---

## 1. Definicion de conceptos

### Fundamentos de circuitos secuenciales sincronos
* **Circuito secuencial sincrono:** sistema digital cuyo cambio de estado y evaluacion de memoria estan gobernados por una senal de reloj (`CLK`), reduciendo carreras y problemas de temporizacion respecto a los circuitos asincronos.
* **Maquina de estados finitos (FSM):** modelo matematico y circuital compuesto por un conjunto finito de estados, entradas, salidas, una funcion de transicion de estado y una funcion de salida.
* **Estado:** condicion interna resumida de la historia relevante del sistema en un instante dado, almacenada en flip-flops.
* **Transicion de estado:** cambio de un estado actual `S(t)` a un estado siguiente `S(t+1)` en un flanco activo de reloj, determinado por `S(t)` y las entradas actuales `X(t)`.
* **Estado inicial (reset):** estado de partida conocido al encender o reiniciar el circuito (por lo general mediante entradas asincronas).

### Modelos de FSM y representacion
* **Modelo de Moore:** maquina de estados finitos en la que las salidas dependen **exclusivamente** del estado actual (`Y = g(S)`).
* **Modelo de Mealy:** maquina de estados finitos en la que las salidas dependen del estado actual **y** de las entradas presentes (`Y = h(S, X)`).
* **Diagrama de estados:** representacion grafica donde los nodos son estados y las aristas dirigidas muestran las transiciones (y salidas asociadas).
* **Tabla de estados:** representacion tabular de las funciones de proximo estado y salida para cada combinacion de estado y entrada.
* **Asignacion o codificacion de estados:** mapeo de cada estado simbolico a una combinacion binaria (por ejemplo, `00`, `01`, `10`) para implementarlo con flip-flops.
* **Ecuaciones de excitacion y salida:** expresiones booleanas simplificadas (por ejemplo, con mapas de Karnaugh) para las entradas de los flip-flops (`D`, `JK`, `T`) y para las salidas del circuito.

| Caracteristica | Modelo de Moore | Modelo de Mealy |
| :--- | :--- | :--- |
| Dependencia de la salida | Solo del estado actual (`S`) | Del estado actual (`S`) y la entrada (`X`) |
| Etiqueta en el diagrama | Salida dentro del nodo del estado | Salida sobre la transicion (`X / Y`) |
| Respuesta a cambios en `X` | Tras el flanco de reloj (al cambiar de estado) | Puede reflejarse en el mismo ciclo (sensible a glitches) |
| Cantidad de estados tipica | Suele requerir igual o mas estados | Suele requerir igual o menos estados |

### Metodologia de diseno sincrono
1. **Especificacion:** definir entradas, salidas y secuencia o condicion deseada.
2. **Diagrama y tabla de estados:** construir el grafo y la tabla simbolica (y reducir estados equivalentes si aplica).
3. **Codificacion de estados:** asignar vectores binarios a cada estado.
4. **Seleccion de flip-flops y excitacion:** usar las tablas de excitacion (`D`, `JK`, `T`) para obtener el proximo estado de cada flip-flop.
5. **Sintesis combinacional:** derivar ecuaciones minimas de excitacion y salida e implementar con compuertas y flip-flops.

---

## 2. Ejercicio elaborado paso a paso

### Enunciado

Diseña un detector sincrono de secuencia `11` (con solapamiento) sobre una entrada serial `X` y salida `Y`, donde `Y = 1` cuando se detecta el segundo `1` consecutivo:

1. Construye la **tabla de estados** y el **diagrama en texto** para un **modelo de Mealy** y para un **modelo de Moore**.
2. Realiza la **codificacion de estados** y obtén las **ecuaciones de diseno** usando **flip-flops D** para el modelo de Mealy.
3. Traza la **prueba de escritorio** para la secuencia de entrada `X = 0, 1, 1, 0, 1, 1` (partiendo del estado inicial).

---

### Parte A: Modelo de Mealy (tabla, codificacion y ecuaciones con FF D)

#### Paso 1: Definir estados simbolicos
* `S0` (Inicio / sin `1` previo): espera el primer `1`.
* `S1` (Vio un `1`): espera el segundo `1` para completar `11`.

| Estado actual | `X = 0` -> Sig. estado | `X = 0` -> Salida `Y` | `X = 1` -> Sig. estado | `X = 1` -> Salida `Y` |
| :---: | :---: | :---: | :---: | :---: |
| `S0` | `S0` | `0` | `S1` | `0` |
| `S1` | `S0` | `0` | `S1` | `1` |

Diagrama de transiciones (formato `entrada / salida`):
* `S0 --(0/0)--> S0`
* `S0 --(1/0)--> S1`
* `S1 --(0/0)--> S0`
* `S1 --(1/1)--> S1` (solapamiento: permanece en `S1` porque el ultimo `1` puede iniciar otro `11`).

#### Paso 2: Codificar estados y obtener ecuaciones
Se usa 1 flip-flop `D` con estado `Q`: `S0 = 0` y `S1 = 1`.

| `Q(t)` | `X` | `Q(t+1)` | `D = Q(t+1)` | `Y` |
| :---: | :---: | :---: | :---: | :---: |
| 0 | 0 | 0 | `0` | `0` |
| 0 | 1 | 1 | `1` | `0` |
| 1 | 0 | 0 | `0` | `0` |
| 1 | 1 | 1 | `1` | `1` |

* Ecuacion de excitacion: `D = X`
* Ecuacion de salida: `Y = Q * X`

---

### Parte B: Modelo de Moore (tabla de estados)

En Moore, la salida va asociada al estado, por lo que se separa el estado en el que ya se completo `11`:

* `M0` (Inicio / sin `1` previo): `Y = 0`.
* `M1` (Un `1` acumulado): `Y = 0`.
* `M2` (Secuencia `11` detectada): `Y = 1`.

| Estado actual | Salida `Y` | `X = 0` -> Sig. estado | `X = 1` -> Sig. estado |
| :---: | :---: | :---: | :---: |
| `M0` | `0` | `M0` | `M1` |
| `M1` | `0` | `M0` | `M2` |
| `M2` | `1` | `M0` | `M2` |

---

### Parte C: Prueba de escritorio (Mealy y Moore)

Entrada: `X = 0, 1, 1, 0, 1, 1` (iniciando en `S0` / `M0`).

| Ciclo | `X` | Mealy: `Q(t)` | Mealy: `Y` | Mealy: `Q(t+1)` | Moore: Estado `t` | Moore: `Y` | Moore: Estado `t+1` |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| 1 | 0 | 0 (`S0`) | `0` | 0 (`S0`) | `M0` | `0` | `M0` |
| 2 | 1 | 0 (`S0`) | `0` | 1 (`S1`) | `M0` | `0` | `M1` |
| 3 | 1 | 1 (`S1`) | `1` | 1 (`S1`) | `M1` | `0` | `M2` |
| 4 | 0 | 1 (`S1`) | `0` | 0 (`S0`) | `M2` | `1` | `M0` |
| 5 | 1 | 0 (`S0`) | `0` | 1 (`S1`) | `M0` | `0` | `M1` |
| 6 | 1 | 1 (`S1`) | `1` | 1 (`S1`) | `M1` | `0` | `M2` |

Respuesta final del ejercicio:
* **Mealy:** 2 estados (`S0`, `S1`), `D = X`, `Y = Q * X`, salidas `Y = [0, 0, 1, 0, 0, 1]`.
* **Moore:** 3 estados (`M0`, `M1`, `M2`), salidas `Y = [0, 0, 0, 1, 0, 0]` (observa el desfase de 1 ciclo respecto a Mealy por depender solo del estado).
