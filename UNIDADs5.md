# SEMANA 5

---

## 1. Multiplexores (MUX)
<a name="1-Multiplexores"></a>

### Definición
Un **multiplexor (MUX)** funciona como un interruptor electrónico controlado por señales digitales. Recibe múltiples entradas de datos (2 elevado a n) y selecciona únicamente una para transmitirla hacia una sola línea de salida. La elección depende de los bits presentes en las **líneas de selección** (n).

### Ejercicio
Implementar la función booleana F(A, B, C) = suma de minitérminos (1, 2, 4, 7) utilizando un multiplexor de 4 a 1, conectando las variables A y B a las líneas de selección S1 y S0.

1. **Tabla de verdad y agrupación:** Al usar A y B como selectores, cada par (A, B) agrupa dos filas donde varía C:

| A (S1) | B (S0) | C | Salida F | Entrada del MUX |
| :---: | :---: | :---: | :---: | :--- |
| 0 | 0 | 0 | 0 | I0 = C |
| 0 | 0 | 1 | 1 | |
| 0 | 1 | 0 | 1 | I1 = C negada |
| 0 | 1 | 1 | 0 | |
| 1 | 0 | 0 | 1 | I2 = C negada |
| 1 | 0 | 1 | 0 | |
| 1 | 1 | 0 | 0 | I3 = C |
| 1 | 1 | 1 | 1 | |

2. **Conexiones finales:**
   - S1 = A, S0 = B
   - I0 = C
   - I1 = C negada (usando una compuerta NOT)
   - I2 = C negada
   - I3 = C

[REGRESAR](UNIDAD2.md)

---

## 2. Demultiplexores (DEMUX)
<a name="2-Demultiplexores"></a>

### Definición
Un **demultiplexor (DEMUX)** realiza la operación inversa al multiplexor: toma una única entrada de datos y la redirige hacia una de sus salidas posibles. La ruta activa se determina mediante el código binario aplicado en las **líneas de selección**, mientras el resto de salidas permanece en estado inactivo (generalmente 0).

### Ejercicio
Un demultiplexor 1 a 4 recibe una señal de reloj (D = 1) en su entrada principal. Si las líneas de selección tienen los valores S1 = 1 y S0 = 0, determine el estado lógico de las cuatro salidas (Y0, Y1, Y2, Y3).

1. **Identificación del canal:** El número binario formado por los selectores es 10 en base 2, que equivale al número decimal **2**.
2. **Ecuaciones de salida:**
   - Y0 = D AND (S1 negada) AND (S0 negada) = 1 AND 0 AND 1 = 0
   - Y1 = D AND (S1 negada) AND S0 = 1 AND 0 AND 0 = 0
   - Y2 = D AND S1 AND (S0 negada) = 1 AND 1 AND 1 = 1
   - Y3 = D AND S1 AND S0 = 1 AND 1 AND 0 = 0
3. **Resultado:** Únicamente la salida **Y2** transmite el valor 1; las salidas Y0, Y1 y Y3 se mantienen en 0.

[REGRESAR](UNIDAD2.md)

---

## 3. Codificadores
<a name="3-Codificadores"></a>

### Definición
Un **codificador** es un circuito combinacional que convierte información desde un formato de múltiples líneas de entrada hacia un código binario compacto de salida. En los **codificadores con prioridad** (como el integrado TTL 74LS148), si dos o más entradas se activan al mismo tiempo, el circuito asigna el código binario correspondiente a la entrada de mayor prioridad.

### Ejercicio
En un sistema de atención con un codificador de prioridad 8 a 3 activo en nivel bajo (como el 74LS148), se activan al mismo tiempo las líneas de entrada I2 negada = 0 e I5 negada = 0, mientras el resto permanece en nivel alto (1). Determine la salida binaria negada (A2 negada, A1 negada, A0 negada).

1. **Evaluación de prioridad:** Entre las entradas activas (I2 e I5), la entrada **I5** tiene mayor prioridad por tener el número más alto.
2. **Conversión a binario:** El número decimal 5 en binario de 3 bits es 101 (A2 = 1, A1 = 0, A0 = 1).
3. **Aplicación de lógica inversa (activo en bajo):** Al invertir cada bit para obtener las salidas negadas del chip:
   - A2 negada = 0
   - A1 negada = 1
   - A0 negada = 0
4. **Resultado:** La salida entregada por el circuito es **010**.

[REGRESAR](UNIDAD2.md)

---

## 4. Decodificadores
<a name="4-Decodificadores"></a>

### Definición
Un **decodificador** ejecuta el proceso opuesto al codificador: recibe un código binario en su entrada y activa una línea específica entre las salidas disponibles. Se usan mucho para seleccionar direcciones de memoria o traducir números binarios hacia formatos fáciles de leer.

### Ejercicio
Un decodificador 3 a 8 con salidas activas en nivel alto recibe la combinación de entrada A2 = 1, A1 = 1, A0 = 0. Indique qué línea de salida se activa y escriba su expresión booleana.

1. **Cálculo del índice decimal:**
   Salida = (1 x 4) + (1 x 2) + (0 x 1) = 4 + 2 + 0 = 6
2. **Resultado:** Se activa únicamente la salida **Y6 = 1**, definida por la expresión Y6 = A2 AND A1 AND (A0 negada).

[REGRESAR](UNIDAD2.md)

---

## 5. Display de 7 Segmentos y Decodificador BCD
<a name="5-Display-de-7-segmentos-y-decodificador"></a>

### Definición
El **display de 7 segmentos** es un dispositivo con siete LED dispuestos en forma de "8" (identificados de la **a** hasta la **g**), más un punto decimal opcional. Existen dos configuraciones internas:
- **Ánodo común:** Todos los ánodos van conectados a voltaje positivo (VCC); cada segmento enciende con un 0 lógico (lógica negativa, usada por el decodificador 74LS47).
- **Cátodo común:** Todos los cátodos van conectados a tierra (GND); cada segmento enciende con un 1 lógico (lógica positiva, usada por el decodificador 74LS48).

### Ejercicio
Se desea mostrar el número decimal **4** en un display de 7 segmentos de **ánodo común** controlado por un decodificador BCD a 7 segmentos 74LS47. Determine la entrada BCD (D, C, B, A) y el estado lógico de los segmentos (a, b, c, d, e, f, g).

1. **Código BCD de entrada:** El número 4 en binario de 4 bits es **D = 0, C = 1, B = 0, A = 0** (0100).
2. **Segmentos necesarios para formar el "4":** Deben encenderse los segmentos **b, c, f, g** y mantenerse apagados los segmentos **a, d, e**.
3. **Tabla de estados para Ánodo Común (0 = encendido, 1 = apagado):**

| Segmento | a | b | c | d | e | f | g |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Estado visual** | Apagado | Encendido | Encendido | Apagado | Apagado | Encendido | Encendido |
| **Nivel lógico (74LS47)** | 1 | 0 | 0 | 1 | 1 | 0 | 0 |

[REGRESAR A UNIDAD 2](UNIDAD2.md) | [REGRESAR AL INICIO](README.md)

---
