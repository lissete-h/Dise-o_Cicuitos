[REGRESAR AL INDICE](UNIDAD2.md)

# Semana 9: Analisis y diseno de circuitos secuenciales sincronos: Maquinas de estados finitos (Moore y Mealy)

---

## 1. Definicion de conceptos

### Fundamentos de circuitos secuenciales sincronos
- **Circuito secuencial sincrono:** sistema digital cuyo cambio de estado y evaluacion de memoria estan gobernados por una senal de reloj (`CLK`), reduciendo carreras y problemas de temporizacion respecto a los circuitos asincronos.
- **Maquina de estados finitos (FSM):** modelo matematico y circuital compuesto por un conjunto finito de estados, entradas, salidas, una funcion de transicion de estado y una funcion de salida.
- **Estado:** condicion interna resumida de la historia relevante del sistema en un instante dado, almacenada en flip-flops.
- **Transicion de estado:** cambio de un estado actual `S(t)` a un estado siguiente `S(t+1)` en un flanco activo de reloj, determinado por `S(t)` y las entradas actuales `X(t)`.
- **Estado inicial (reset):** estado de partida conocido al encender o reiniciar el circuito (por lo general mediante entradas asincronas).

[REGRESAR AL INDICE](UNIDAD2.md#semana-9-analisis-y-diseno-de-circuitos-secuenciales-sincronos-maquinas-de-estados-finitos-modelos-de-moore-y-de-mealy)

### Modelos de FSM y representacion
- **Modelo de Moore:** maquina de estados finitos en la que las salidas dependen **exclusivamente** del estado actual (`Y = g(S)`).
- **Modelo de Mealy:** maquina de estados finitos en la que las salidas dependen del estado actual **y** de las entradas presentes (`Y = h(S, X)`).
- **Diagrama de estados:** representacion grafica donde los nodos son estados y las aristas dirigidas muestran las transiciones (y salidas asociadas).
- **Tabla de estados:** representacion tabular de las funciones de proximo estado y salida para cada combinacion de estado y entrada.
- **Asignacion o codificacion de estados:** mapeo de cada estado simbolico a una combinacion binaria (por ejemplo, `00`, `01`, `10`) para implementarlo con flip-flops.
- **Ecuaciones de excitacion y salida:** expresiones booleanas simplificadas (por ejemplo, con mapas de Karnaugh) para las entradas de los flip-flops (`D`, `JK`, `T`) y para las salidas del circuito.

| Caracteristica | Modelo de Moore | Modelo de Mealy |
| :--- | :--- | :--- |
| Dependencia de la salida | Solo del estado actual (`S`) | Del estado actual (`S`) y la entrada (`X`) |
| Etiqueta en el diagrama | Salida dentro del nodo del estado | Salida sobre la transicion (`X / Y`) |
| Respuesta a cambios en `X` | Tras el flanco de reloj (al cambiar de estado) | Puede reflejarse en el mismo ciclo (sensible a glitches) |
| Cantidad de estados tipica | Suele requerir igual o mas estados | Suele requerir igual o menos estados |

[REGRESAR AL INDICE](UNIDAD2.md#semana-9-analisis-y-diseno-de-circuitos-secuenciales-sincronos-maquinas-de-estados-finitos-modelos-de-moore-y-de-mealy)

### Metodologia de diseno sincrono
1. **Especificacion:** definir entradas, salidas y secuencia o condicion deseada.
2. **Diagrama y tabla de estados:** construir el grafo y la tabla simbolica (y reducir estados equivalentes si aplica).
3. **Codificacion de estados:** asignar vectores binarios a cada estado.
4. **Seleccion de flip-flops y excitacion:** usar las tablas de excitacion (`D`, `JK`, `T`) para obtener el proximo estado de cada flip-flop.
5. **Sintesis combinacional:** derivar ecuaciones minimas de excitacion y salida e implementar con compuertas y flip-flops.

[REGRESAR AL INDICE](UNIDAD2.md#semana-9-analisis-y-diseno-de-circuitos-secuenciales-sincronos-ma
