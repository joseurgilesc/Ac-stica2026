# Sesiones 19 y 20: Reverberación y RT60 con REW

## Objetivo

Comprender el decaimiento sonoro de un recinto e interpretar las mediciones realizadas en el aula para evaluar su utilidad en grabación, mezcla y ensayo musical.

## 1. Reverberación

La reverberación es la persistencia del sonido después de apagar la fuente, producida por múltiples reflexiones en las superficies del recinto.

| Fenómeno | Característica |
|---|---|
| Sonido directo | Llega primero desde la fuente. |
| Reflexiones tempranas | Primeros rebotes; afectan claridad, timbre y percepción espacial. |
| Eco | Reflexión percibida como una repetición separada. |
| Reverberación | Reflexiones densas que forman una cola sonora. |

Cuando se enciende una fuente, la energía crece hasta alcanzar un equilibrio entre la energía aportada y la que se pierde. Al apagarla, la energía disminuye progresivamente por absorción y transmisión.

[🎛️ **Abrir simulación interactiva — Llena y vacía la sala**](../../../simulacion/reverberacion.html){ .md-button }

**Exploración:** modifica el volumen y la absorción en la simulación. ¿Qué cambia en el crecimiento y en el decaimiento del sonido?

## 2. Tiempo de reverberación (RT60)

Es el tiempo, en segundos, correspondiente a una disminución de 60 dB del nivel sonoro durante el decaimiento. En la práctica suele estimarse extrapolando un tramo menor de la curva.

Una caída de 60 dB equivale a una reducción de energía de un millón de veces. No implica necesariamente que el sonido se vuelva inaudible.

### Fórmula de Sabine

\[
RT60 \approx 0.161\frac{V}{A}, \qquad A=\sum_i \alpha_i S_i
\]

- V: volumen del recinto (m³).
- A: área de absorción equivalente (m² sabin).
- α: coeficiente de absorción de cada material; S: superficie correspondiente.

**Ejemplo:** para V = 80 m³ y A = 40 m² sabin, RT60 ≈ 0.32 s. Si duplicamos la absorción manteniendo el volumen, el resultado se reduce a 0.16 s.

Sabine es una aproximación para campos razonablemente difusos. La medición permite evaluar el comportamiento real por bandas de frecuencia.

## 3. Interpretar EDT, T20 y T30 en REW

REW obtiene la curva de decaimiento energético a partir de la respuesta impulsional y estima tiempos equivalentes a 60 dB mediante ajustes de pendiente.

| Indicador | Intervalo de ajuste | Extrapolación | Interpretación |
|---|---|---|---|
| EDT | 0 a −10 dB | ×6 | Decaimiento inicial, relacionado con la percepción de reverberación. |
| T20 | −5 a −25 dB | ×3 | Estimación del tiempo de reverberación con menor exigencia de rango dinámico que T30. |
| T30 | −5 a −35 dB | ×2 | Estimación con un tramo más largo; requiere suficiente relación señal/ruido. |

**Ejemplo idealizado:** si el tramo de 20 dB utilizado por T20 dura 0.20 s, T20 = 0.60 s. El resultado mostrado por REW ya está extrapolado: no debe multiplicarse otra vez.

Si EDT y T20 difieren, el decaimiento inicial y posterior podrían tener pendientes distintas. Conviene comprobar la curva y la calidad de la medición antes de atribuir la diferencia a la sala.

[Documentación oficial: RT60 en REW](https://www.roomeqwizard.com/help/help/html/graph_rt60.html)

## 4. ¿Qué tiempo es adecuado?

Valores didácticos orientativos en frecuencias medias, tomados como referencia del material original del curso. Dependen del volumen, uso y condiciones de ocupación.

| Espacio | Tiempo orientativo |
|---|---|
| Cabina vocal | 0.2–0.4 s |
| Sala de control | 0.2–0.4 s |
| Home studio | 0.3–0.5 s |
| Sala de grabación musical | 0.4–0.7 s |
| Sala de ensayo | 0.5–1.0 s |
| Aula | 0.5–0.8 s |
| Sala de conciertos sinfónicos | 1.8–2.2 s |

En producción musical buscamos un decaimiento adecuado al uso, no eliminar toda reverberación. En recintos pequeños las bajas frecuencias pueden estar dominadas por modos; conviene estudiarlas también con Waterfall o Decay.

## 5. Práctica: diagnóstico acústico del aula

### Material

Archivo **Acustica 7mo.mdat**, obtenido en la práctica anterior y entregado por el docente. No se requieren nuevas mediciones.

### Procedimiento

1. Abrir el archivo en REW (File → Open).
2. Elegir las mediciones asignadas por el docente. Anotar sus nombres y las condiciones originales conocidas; no suponer posiciones o configuraciones desconocidas.
3. Entrar en RT60, elegir bandas de octava y mostrar EDT, T20 y T30. Consultar el panel de datos.
4. Completar una tabla por medición. Priorizar 250 Hz–4 kHz para el diagnóstico y registrar 125 Hz y 8 kHz si hay datos válidos.
5. Comparar T20 de las mediciones en Overlays → RT60. Comparar EDT y T30 cuando sea pertinente. Si un valor falta o es poco fiable, indicarlo.
6. Si existen diferencias llamativas, consultar RT60 Decay cuando esté disponible y revisar el comportamiento del decaimiento.

| Banda (Hz) | EDT (s) | T20 (s) | T30 (s) |
|---|---|---|---|
| 125 | | | |
| 250 | | | |
| 500 | | | |
| 1000 | | | |
| 2000 | | | |
| 4000 | | | |
| 8000 | | | |

### Preguntas de análisis

- ¿En qué bandas el sonido permanece más tiempo? ¿En cuáles decae más rápido?
- ¿Qué diferencias existen entre EDT, T20 y T30? ¿Qué hipótesis explicaría esas diferencias?
- ¿Qué mediciones son similares y cuáles difieren? ¿Qué condiciones conocidas podrían explicarlo?
- ¿Es el espacio adecuado para grabar voces, mezclar o ensayar? Justifica con valores medidos y los rangos orientativos.
- Propón tres acciones de acondicionamiento acústico, indicando qué problema y qué bandas abordarías.

### Entrega

Por grupo: tablas de las mediciones asignadas, captura del gráfico RT60, captura comparativa de Overlays y conclusiones con tres propuestas de acondicionamiento. Identificar las mediciones y distinguir los datos observados de las hipótesis.

---

*Referencia: Everest, F. A. & Pohlmann, K. C. (2009). Master Handbook of Acoustics (5.ª ed.). McGraw-Hill, cap. 11–12. Documentación oficial de Room EQ Wizard.*
