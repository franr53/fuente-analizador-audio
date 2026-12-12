# Capturas de osciloscopio del 10/12/2026

Se conservan las dos columnas de muestras de cada exportación original (tiempo en segundos y tensión en voltios), sin reescalado ni filtrado. Se omitieron los metadatos del instrumento. Cada archivo contiene 3000 muestras tomadas con carga, a intervalos de 20 ns. Las cargas exactas no quedaron anotadas.

| Archivo | Captura original | Condición |
|---|---|---|
| menos12-sin.csv | WA000043 | −12 V, sin 100 nF adicional |
| mas12-sin.csv | WA000045 | +12 V, sin 100 nF adicional |
| mas5.csv | WA000047 | +5 V |
| menos12-con-100nf.csv | WA000049 | −12 V, con 100 nF adicional |
| mas12-con-100nf.csv | WA000050 | +12 V, con 100 nF adicional |

Se verificaron el pico a pico y el RMS tras restar la media contra los valores registrados. Las ventanas no sirven para estimar el ruido integrado en la banda de audio; ver [notas de medición](../../docs/mediciones.md).
