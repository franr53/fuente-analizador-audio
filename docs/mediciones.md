# Mediciones en banco

## Ensayo bajo carga, 10 de diciembre de 2026

Las tres salidas se observaron con un LeCroy WaveAce 112. Las capturas de la figura usan una muestra cada 20 ns. Los picos observados coinciden con las conmutaciones, separados aproximadamente 5 µs. La masa larga de la sonda captaba parte del campo de conmutación: al achicar el lazo, los picos disminuían. Las amplitudes observadas son una cota superior en ese montaje, no un valor de ruido intrínseco de la fuente.

La componente de 200 kHz resultó de 32 µV RMS en +5 V, 79 µV RMS en +12 V y 1,3 mV RMS en −12 V. El riel negativo mostró además una oscilación cercana a 1 MHz entre picos. Con estas capturas no se puede atribuir toda la diferencia entre rieles a la placa ni calcular el ruido integrado en banda de audio.

## Comparación con y sin 100 nF

| Riel | Sin capacitor: mVpp | Sin capacitor: mV RMS de CA | Con 100 nF: mVpp | Con 100 nF: mV RMS de CA |
|---|---:|---:|---:|---:|
| +12 V | 172 | 8,51 | 36,8 | 3,25 |
| −12 V | 192 | 19,51 | 78,4 | 10,59 |

Comparación en ventanas de 60 µs bajo carga, con el mismo tipo de conexión de masa en la punta. El ensayo se refiere a los transitorios observados, no a ruido de 20 Hz a 20 kHz. El CSV es una transcripción de esta tabla; no contiene las formas de onda originales.

## Próximas verificaciones

- Repetir la comparación con el menor lazo de masa posible y con condiciones equivalentes en ambos rieles.
- Medir el ruido de banda de audio con un método y piso de instrumento adecuados.
- Cuantificar el rechazo de la etapa de salida para cada riel, sin confundir valores simulados con el piso medido del analizador.
