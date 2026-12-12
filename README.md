# Fuente aislada para un analizador de audio

Proyecto académico de Ingeniería Electrónica, UNLP (2026). La fuente convierte una entrada de **5 V USB** en **+5 V y ±12 V**, con aislación galvánica entre la entrada y las salidas, para las etapas analógicas de un analizador de audio.

![Vista 3D en KiCad de la PCB final](images/pcb-perspectiva.png)

## Diseño e implementación

- Convertidor push-pull en lazo abierto, con control SG3525A, transformador de tres secundarios y regulación lineal por salida.
- El oscilador trabaja a 200 kHz y cada llave conmuta a 100 kHz.
- Se validaron los bloques en placas perforadas antes de integrarlos. La PCB final es de una capa, usa componentes de inserción y mide 182,5 × 99 mm.
- **Mi aporte (Francisco Lerra):** simulaciones, pruebas de los bloques en banco y diseño de la PCB en KiCad junto con Franco. El prototipo y el informe fueron un trabajo de equipo.

[Vista superior de la PCB](images/pcb-superior.png) · [Prototipo perforado del controlador](images/prototipo-controlador.png)

## Qué se midió

Con carga y una entrada entre 4,6 y 5,5 V, las tres salidas quedaron dentro de su tolerancia. El rendimiento total fue **45,9 % a 5,0 V**, por debajo del 70 % especificado. Los ensayos con el osciloscopio permitieron observar los transitorios de conmutación; **no validaron el ruido entre 20 Hz y 20 kHz**.

![Capturas de las tres salidas bajo carga](images/salidas-con-carga.png)

[Notas y resultados de las mediciones](docs/mediciones.md) · [Tabla del ensayo de 100 nF en CSV](data/ensayo-100nf.csv)

Las imágenes corresponden a la versión documentada en el informe final. El repositorio contiene una síntesis de la fuente y material seleccionado para el portafolio, no el informe grupal completo. Incluye el [layout editable de la PCB](hardware/fuente.kicad_pcb) de la revisión documentada, para abrir en KiCad 10. No incluye un proyecto KiCad completo ni un esquema editable que no se haya contrastado con esa revisión.

[Capturas de osciloscopio en CSV](data/capturas/) · [Correspondencia de las capturas](data/capturas/README.md)
