[REGRESAR AL ÍNDICE](UNIDAD2.md)

# Semana 9: Análisis y diseño de circuitos secuenciales síncronos: Máquinas de estados finitos (Moore y Mealy)

---

## 1. Definición de conceptos

### Fundamentos de circuitos secuenciales síncronos
- **Circuito secuencial síncrono:** sistema digital cuyo cambio de estado y evaluación de memoria están gobernados por una señal de reloj (`CLK`), reduciendo carreras y problemas de temporización respecto a los circuitos asíncronos.
- **Máquina de estados finitos (FSM):** modelo matemático y circuital compuesto por un conjunto finito de estados, entradas, salidas, una función de transición de estado y una función de salida.
- **Estado:** condición interna resumida de la historia relevante del sistema en un instante dado, almacenada en flip-flops.
- **Transición de estado:** cambio de un estado actual `S(t)` a un estado siguiente `S(t+1)` en un flanco activo de reloj, determinado por `S(t)` y las entradas actuales `X(t)`.
- **Estado inicial (reset):** estado de partida conocido al encender o reiniciar el circuito (por lo general mediante entradas asíncronas).

[REGRESAR AL ÍNDICE](UNIDAD2.md#semana-9-análisis-y-diseño-de-circuitos-secuenciales-síncronos-máquinas-de-estados-finitos-modelos-de-moore-y-de-mealy)

### Modelos de FSM y representación
- **Modelo de Moore:** máquina de estados finitos en la que las salidas dependen **exclusivamente** del estado actual (`Y = g(S)`).
- **Modelo de Mealy:** máquina de estados finitos en la que las salidas dependen del estado actual **y** de las entradas presentes (`Y = h(S, X)`).
- **Diagrama de estados:** representación gráfica donde los nodos son estados y las aristas dirigidas muestran las transiciones (y salidas asociadas).
- **Tabla de estados:** representación tabular de las funciones de próximo estado y salida para cada combinación de estado y entrada.
- **Asignación o codificación de estados:** mapeo de cada estado simbólico a una combinación binaria (por ejemplo, `00`, `01`, `10`) para implementarlo con flip-flops.
- **Ecuaciones de excitación y salida:** expresiones booleanas simplificadas (por ejemplo, con mapas de Karnaugh) para las entradas de los flip-flops (`D`, `JK`, `T`) y para las salidas del circuito.

| Característica | Modelo de Moore | Modelo de Mealy |
| :--- | :--- | :--- |
| Dependencia de la salida | Solo del estado actual (`S`) | Del estado actual (`S`) y la entrada (`X`) |
| Etiqueta en el diagrama | Salida dentro del nodo del estado | Salida sobre la transición (`X / Y`) |
| Respuesta a cambios en `X` | Tras el flanco de reloj (al cambiar de estado) | Puede reflejarse en el mismo ciclo (sensible a glitches) |
| Cantidad de estados típica | Suele requerir igual o más estados | Suele requerir igual o menos estados |

[REGRESAR AL ÍNDICE](UNIDAD2.md#semana-9-análisis-y-diseño-de-circuitos-secuenciales-síncronos-máquinas-de-estados-finitos-modelos-de-moore-y-de-mealy)

### Metodología de diseño síncrono
1. **Especificación:** definir entradas, salidas y secuencia o condición deseada.
2. **Diagrama y tabla de estados:** construir el grafo y la tabla simbólica (y reducir estados equivalentes si aplica).
3. **Codificación de estados:** asignar vectores binarios a cada estado.
4. **Selección de flip-flops y excitación:** usar las tablas de excitación (`D`, `JK`, `T`) para obtener el próximo estado de cada flip-flop.
5. **Síntesis combinacional:** derivar ecuaciones mínimas de excitación y salida e implementar con compuertas y flip-flops.

[REGRESAR AL ÍNDICE](UNIDAD2.md)

---

## 2. Ejercicio elaborado paso a paso

### Enunciado
Diseña una máquina de Moore con flip-flops D que detecte la secuencia `101` en una entrada serie `X`, permitiendo solapamiento. La salida `Z` vale `1` cuando se completa la secuencia.

### Paso 1: Estados y codificación

| Estado | Significado | `Q1 Q0` | `Z` |
| :---: | :--- | :---: | :---: |
| S0 | Sin avance | 00 | 0 |
| S1 | Se recibió `1` | 01 | 0 |
| S2 | Se recibió `10` | 10 | 0 |
| S3 | Se recibió `101` | 11 | 1 |

### Paso 2: Diagrama de estados

```mermaid
stateDiagram-v2
    direction LR
    [*] --> S0
    S0 --> S0: X=0
    S0 --> S1: X=1
    S1 --> S1: X=1
    S1 --> S2: X=0
    S2 --> S0: X=0
    S2 --> S3: X=1
    S3 --> S2: X=0
    S3 --> S1: X=1
```

### Paso 3: Tabla de transición
Con flip-flops D se cumple que `D = Q(t+1)`.

| Estado actual | `Q1 Q0` | `X` | Estado siguiente | `D1 D0` | `Z` actual |
| :---: | :---: | :---: | :---: | :---: | :---: |
| S0 | 00 | 0 | S0 | 00 | 0 |
| S0 | 00 | 1 | S1 | 01 | 0 |
| S1 | 01 | 0 | S2 | 10 | 0 |
| S1 | 01 | 1 | S1 | 01 | 0 |
| S2 | 10 | 0 | S0 | 00 | 0 |
| S2 | 10 | 1 | S3 | 11 | 0 |
| S3 | 11 | 0 | S2 | 10 | 1 |
| S3 | 11 | 1 | S1 | 01 | 1 |

### Paso 4: Ecuaciones simplificadas
- `D1 = Q0·X' + Q1·Q0'·X`
- `D0 = X`
- `Z = Q1·Q0`

### Paso 5: Implementación
Se usan 2 flip-flops D con el mismo reloj, 2 compuertas NOT (`X'`, `Q0'`), 1 AND de 2 entradas para `Q0·X'`, 1 AND de 3 entradas para `Q1·Q0'·X`, 1 OR para `D1` y 1 AND para `Z`. `D0` se conecta directamente a `X`. El reset asíncrono lleva ambos flip-flops a `00`.

### Paso 6: Verificación
Partiendo de S0 con la entrada `101011`:

| Flanco | 1 | 2 | 3 | 4 | 5 | 6 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| `X` | 1 | 0 | 1 | 0 | 1 | 1 |
| Estado tras el flanco | S1 | S2 | S3 | S2 | S3 | S1 |
| `Z` | 0 | 0 | 1 | 0 | 1 | 0 |

La secuencia `101` se detecta en los flancos 3 y 5, y la segunda detección reutiliza el `1` de la primera.

[REGRESAR AL ÍNDICE](UNIDAD2.md)
