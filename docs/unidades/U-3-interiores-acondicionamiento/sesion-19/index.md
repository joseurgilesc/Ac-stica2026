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

!!! tip "Analogía: una pelota que rebota"
    Imagina una pelota que sueltas sobre un piso de cemento. Continúa rebotando, cada vez con menos energía. Si la sueltas sobre un colchón, los rebotes desaparecen mucho antes. Las paredes duras se parecen al cemento y los materiales absorbentes al colchón. El sonido no es una pelota, pero la analogía ayuda a entender cómo pierde energía en cada reflexión.

    **Experimento:** da una palmada en un baño y otra en una habitación con cortinas y muebles. ¿Dónde se escucha una cola más larga?

Cuando se enciende una fuente, la energía crece hasta alcanzar un equilibrio entre la energía aportada y la que se pierde. Al apagarla, la energía disminuye progresivamente por absorción y transmisión.

!!! tip "Analogía: un recipiente con agua"
    Abre un grifo sobre un recipiente que tiene un desagüe. Al principio sube el nivel de agua; si la entrada y la salida se equilibran, el nivel se estabiliza. Cuando cierras el grifo, el recipiente comienza a vaciarse.

    El grifo representa la fuente sonora; el agua almacenada, la energía sonora de la sala; el desagüe, las pérdidas de energía. Un desagüe mayor representa mayor absorción. La analogía explica el proceso, no la forma matemática exacta del decaimiento.

[🎛️ **Abrir simulación interactiva — Llena y vacía la sala**](../../../simulacion/reverberacion.html){ .md-button }

**Exploración:** modifica el volumen y la absorción en la simulación. ¿Qué cambia en el crecimiento y en el decaimiento del sonido?

## 2. Tiempo de reverberación (RT60)

Es el tiempo, en segundos, correspondiente a una disminución de 60 dB del nivel sonoro durante el decaimiento. En la práctica no siempre podemos medir los 60 dB completos de caída, porque el ruido ambiental puede ocultar la parte final del decaimiento.

!!! example "¿Qué significa extrapolar?"
    Imagina que el nivel inicial de referencia es 85 dB. Para observar una caída completa de 60 dB tendríamos que llegar a 25 dB. Pero si el ruido ambiental está en 40 dB, la parte final del decaimiento quedará enmascarada.

    REW analiza un tramo de la caída que puede medir con suficiente fiabilidad y estima cuánto tardaría el nivel en disminuir 60 dB si mantuviera esa misma pendiente. A esto se le llama **extrapolar**.

    **Analogía:** si un automóvil recorre 20 km en 10 minutos a velocidad constante, podemos estimar que recorrerá 60 km en 30 minutos sin observar todo el recorrido.

    **Ejemplo acústico:** si el nivel disminuye 20 dB en 0.2 segundos, y el decaimiento mantiene la misma pendiente, la caída equivalente a 60 dB tardaría 0.6 segundos. Esta es la idea del T20.

    REW realiza un ajuste lineal sobre el tramo correspondiente. Si la pendiente cambia o la medición tiene demasiado ruido, la estimación puede no representar bien todo el decaimiento.

Una caída de 60 dB equivale a una reducción de energía de un millón de veces. No implica necesariamente que el sonido se vuelva inaudible.

!!! example "RT60: el cronómetro de la cola sonora"
    Imagina dos habitaciones donde das la misma palmada. En una, el nivel cae 60 dB en 0.3 segundos; en la otra, en 2 segundos. La segunda conserva la energía sonora durante más tiempo.

    Si el nivel inicial de referencia fuera 90 dB, una caída de 60 dB correspondería a 30 dB, no a 0 dB. El RT60 mide una diferencia de nivel, no el tiempo hasta el silencio absoluto.

    En un DAW, piensa en el control **Decay** de una reverberación artificial: un tiempo mayor produce una cola más persistente. No todos los plugins definen ese control exactamente como RT60.

### Fórmula de Sabine

\[
RT60 \approx 0.161\frac{V}{A}, \qquad A=\sum_i \alpha_i S_i
\]

- V: volumen del recinto (m³).
- A: área de absorción equivalente (m² sabin).
- α: coeficiente de absorción de cada material; S: superficie correspondiente.

**Ejemplo:** para V = 80 m³ y A = 40 m² sabin, RT60 ≈ 0.32 s. Si duplicamos la absorción manteniendo el volumen, el resultado se reduce a 0.16 s.

**Volviendo al recipiente:** si aumenta la cantidad de energía que puede almacenar la sala (mayor volumen, manteniendo la absorción), el decaimiento se prolonga. Si aumenta la absorción (como ampliar el desagüe), el decaimiento se acorta.

Sabine es una aproximación para campos razonablemente difusos. La medición permite evaluar el comportamiento real por bandas de frecuencia.

## 3. Interpretar EDT, T20 y T30 en REW

REW obtiene la curva de decaimiento energético a partir de la respuesta impulsional y estima tiempos equivalentes a 60 dB mediante ajustes de pendiente.

| Indicador | Intervalo de ajuste | Extrapolación | Interpretación |
|---|---|---|---|
| EDT | 0 a −10 dB | ×6 | Decaimiento inicial, relacionado con la percepción de reverberación. |
| T20 | −5 a −25 dB | ×3 | Estimación del tiempo de reverberación con menor exigencia de rango dinámico que T30. |
| T30 | −5 a −35 dB | ×2 | Estimación con un tramo más largo; requiere suficiente relación señal/ruido. |

!!! tip "Analogía: bajar una pendiente"
    Imagina una carretera que desciende 60 metros de altura. Si conoces la velocidad vertical de descenso en un tramo recto, puedes estimar cuánto tardarías en bajar los 60 metros sin recorrerlos completamente.

    - **EDT:** observas el primer tramo de 10 metros de desnivel.
    - **T20:** observas un tramo de 20 metros, después de los primeros 5.
    - **T30:** observas un tramo de 30 metros, también después de los primeros 5.

    Los tres estiman el tiempo para bajar 60 metros. Si la pendiente cambia, las estimaciones pueden ser diferentes. En REW los metros de desnivel de esta analogía son decibelios de caída, y el tiempo se expresa en segundos.

    | Tramo observado (ejemplo ideal) | Tiempo del tramo | Tiempo equivalente a 60 dB |
    |---|---|---|
    | 10 dB (EDT) | 0.10 s | 0.60 s |
    | 20 dB (T20) | 0.20 s | 0.60 s |
    | 30 dB (T30) | 0.30 s | 0.60 s |

    Si el ruido de fondo oculta la parte final de la caída, REW puede no disponer de un tramo fiable para T30. No se debe interpretar un dato ausente como cero.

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

!!! example "Del concepto a la música: un bombo y un hi-hat"
    Imagina que tocas un bombo y un hi-hat y ambos dejan de sonar al mismo tiempo. Si los graves decaen más lentamente que los agudos, la sala conserva la energía del bombo durante más tiempo. Esto puede hacer que los golpes sucesivos se solapen.

    En una de las mediciones reales del aula, T20 a 125 Hz fue 1.759 s y a 1 kHz fue 0.559 s. La estimación de decaimiento en la banda de 125 Hz es aproximadamente tres veces mayor. En graves, hay que comprobar si se trata de resonancias modales antes de interpretarlo como reverberación difusa.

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

!!! tip "Overlays: superponer fotografías"
    El gráfico RT60 normal muestra distintos indicadores de una misma medición. Overlays permite superponer el mismo indicador (por ejemplo, T20) de distintas mediciones, como comparar fotografías tomadas desde distintos puntos del aula. Si un comportamiento se repite, merece especial atención; si cambia, investiga la posición y las condiciones de medición.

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
