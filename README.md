# Escáner 3D por fotogrametría

Proyecto final de **Computación Gráfica · VIII semestre** de la Escuela Profesional de Ciencia de la Computación, Universidad Nacional de San Agustín de Arequipa.

[**Abrir en Google Colab**](https://colab.research.google.com/github/Seb1824/Scanner3D-Fotogrametria/blob/main/Scanner3D_Colab_Progreso.ipynb) · [Código completo del cuaderno](Scanner3D_Colab_Progreso.ipynb)

El escáner convierte fotografías tomadas desde distintos ángulos en una nube de puntos en color. El modo de calidad calcula mapas de profundidad y genera una superficie triangular que se puede girar en el navegador. Cada ejecución guarda sus tiempos y resultados en una carpeta independiente de Google Drive.

| Botella · nube dispersa | Dos envases · nube densa | Los mismos envases desde otro ángulo |
|:---:|:---:|:---:|
| ![Nube dispersa con más puntos en la etiqueta que en el cuello transparente](docs/imagenes/botella.png) | ![Dos envases sobre su soporte vistos en diagonal](docs/imagenes/envases-1.png) | ![Vista opuesta de la misma nube densa](docs/imagenes/envases-2.png) |

Las vistas se generaron con los archivos PLY de las pruebas. El encuadre muestra los objetos. Los conteos que aparecen más abajo corresponden a la escena completa, incluido el fondo.

## Cómo funciona

1. **Captura.** La cámara se desplaza alrededor de una escena fija. Las tomas contiguas deben compartir detalles reconocibles.
2. **Reconstrucción dispersa.** PyCOLMAP extrae características SIFT y compara fotografías. *Structure from Motion* (SfM) estima las poses de cámara y triangula puntos 3D. Si se obtienen varios modelos, el programa elige el que registra más imágenes y desempata por número de puntos.
3. **Profundidad.** En modo `calidad`, COLMAP corrige la distorsión, estima profundidades con PatchMatch y fusiona los mapas compatibles mediante estéreo multivista (MVS).
4. **Superficie.** Open3D retira puntos aislados, estima normales y reconstruye la malla por Poisson. Las celdas opcionales reducen el número de triángulos y permiten conservar el componente conectado más grande.

## Requisitos

- Teléfono o cámara digital. Se usaron un HONOR ALI-NX3 y un Samsung SM-A135M. Se recomienda luz difusa y un objeto mate con textura.
- Navegador, conexión a internet y cuenta de Google con espacio en Drive para las fotos y los resultados.
- Entorno de Python en Google Colab. La nube dispersa funciona con CPU o GPU. La reconstrucción densa necesita una GPU NVIDIA con CUDA. El cuaderno sugiere una T4.
- El cuaderno instala `pycolmap==3.13.0` o `pycolmap-cuda12==3.13.0`, `plotly>=5,<7` y, para la malla, `open3d-cpu==0.20.0`. Usa también NumPy, IPython, tqdm y `google.colab`. La celda CUDA carga `nvidia-cuda-runtime-cu12==12.9.79` y `nvidia-curand-cu12==10.3.10.19`.

## Ejecución en Colab

El código está en Python y se ejecuta por celdas, sin compilación manual. Puedes abrirlo con el enlace superior o clonar el repositorio y subir el archivo `.ipynb` a Colab.

```bash
git clone https://github.com/Seb1824/Scanner3D-Fotogrametria.git
cd Scanner3D-Fotogrametria
```

1. Guarda una copia del cuaderno en Drive. Si vas a usar GPU, selecciónala en **Entorno de ejecución → Cambiar tipo de entorno de ejecución** antes de conectar.
2. Ejecuta la celda de montaje y autoriza el acceso a Drive. Coloca entre 30 y 40 fotos JPG, JPEG o PNG de una sola escena directamente en **Mi unidad/Scanner3D/fotos2/**. Evita subcarpetas. La introducción del cuaderno menciona `fotos`, pero la variable `FOTOS_DRIVE` apunta a `fotos2`. Si cambias el nombre, actualiza esa variable y vuelve a ejecutar la celda.
3. Comprueba que `Fotos compatibles` coincida con lo esperado. Para una primera prueba sin GPU, sustituye los valores de la celda de configuración por estos.

```python
MODO = "demo"
USAR_GPU = False
MATCHING = "exhaustivo"
MAX_FOTOS_DEMO = 40
```

4. Ejecuta las celdas con **Shift + Enter**. Con CPU puedes omitir la celda que carga CUDA 12. Ejecuta siempre la instalación de PyCOLMAP y luego la copia, la reconstrucción dispersa y la visualización. Gira la nube con el ratón. **Para la demostración rápida, detente aquí.**
5. Para obtener una malla, inicia un entorno con GPU y usa `MODO = "calidad"` y `USAR_GPU = True`. Ejecuta desde el montaje, incluida la celda de CUDA, hasta **Nube densa y malla**. El límite `MAX_FOTOS_DEMO` solo se aplica en `demo`.
6. Opcionalmente, ejecuta la celda **Low Poly**. Define `CARPETA_RESULTADO` con el nombre `scanner3d_…` de la ejecución deseada. El valor vacío selecciona la nube más reciente. Con `REUTILIZAR_MALLA = True` se usa `malla.obj` si existe. Si no existe, se intenta triangular la nube mediante *Ball Pivoting*. La siguiente celda exporta la vista HTML.
7. La última celda abre la **malla simplificada más reciente** y conserva un solo componente. Úsala con cuidado cuando haya varios objetos separados, pues puede descartar alguno.

## Capturas de ejecución

Estas vistas muestran la reconstrucción de una botella sobre una mesa. En la nube dispersa, los puntos se concentran en la etiqueta y la tapa. En la nube densa se distingue mejor la superficie de la mesa.

| Nube dispersa (SfM) | Nube densa (MVS) |
|:---:|:---:|
| ![Puntos dispersos en la etiqueta azul y la tapa de la botella](Capturas%20Ejecucion/newplot.png) | ![Vista oblicua de la botella y la mesa en la nube densa](Capturas%20Ejecucion/newplot%20%281%29.png) |
| ![Segunda vista de la nube dispersa con puntos alrededor de la base](Capturas%20Ejecucion/newplot%20%286%29.png) | ![Vista general de la nube densa con puntos del fondo y de la mesa](Capturas%20Ejecucion/newplot%20%287%29.png) |

La malla simplificada conserva fragmentos aislados del fondo. Al filtrar la malla, desaparecen esos fragmentos y se mantienen la botella y la mesa, que forman parte del mismo componente conectado.

| Malla simplificada (Low Poly) | Malla filtrada |
|:---:|:---:|
| ![Botella sobre la mesa con fragmentos de malla aislados a la izquierda](Capturas%20Ejecucion/newplot%20%282%29.png) | ![Vista cercana de la botella y la mesa después del filtrado](Capturas%20Ejecucion/newplot%20%283%29.png) |
| ![Segunda vista de la malla simplificada con fragmentos detrás de la botella](Capturas%20Ejecucion/newplot%20%285%29.png) | ![Vista lateral de la malla filtrada con la botella unida a la mesa](Capturas%20Ejecucion/newplot%20%284%29.png) |

La última celda del cuaderno usa el título fijo «Reconstrucción del rostro filtrada». En estas dos capturas de la malla filtrada, el objeto es la botella.

## Ejemplo y archivos generados

En la prueba de dos envases se usaron **42 fotos** con comparación exhaustiva. Para repetirla con la copia local, sube los JPG de `test2/fotos_t2/` a una carpeta de entrada vacía. También puedes usar tus propias fotos. Para incluir las 42 en modo `demo`, fija `MAX_FOTOS_DEMO = 42`. Los tiempos son sumas de etapas registradas y dependen del entorno.

| Escena y modo | Vistas registradas | Puntos SfM | Puntos densos | Caras de Poisson | Tiempo |
|---|---:|---:|---:|---:|---:|
| Dos envases · demo | 25/42 | 2 618 | — | — | 51,18 s |
| Dos envases · calidad | 32/42 | 6 512 | 114 204 | 259 432 | 7 min 50 s |
| Rostro · calidad | 84/115 | 8 648 | 601 421 | 129 507 | 32 min 42 s |

Cada ejecución crea `Mi unidad/Scanner3D/resultados/scanner3d_…/`. La consola muestra el nombre exacto.

| Archivo | Contenido |
|---|---|
| `metricas.json` | Configuración, imágenes, tiempos, conteos y error medio de reproyección en píxeles. |
| `nube_dispersa.ply` | Puntos triangulados por SfM. |
| `nube_densa.ply` y `malla.obj` | Nube fusionada antes del filtrado y superficie de Poisson del modo de calidad. |
| `malla_lowpoly.obj`, `.ply`, `.html` y `metricas_lowpoly.json` | Geometría simplificada, visor y tiempos de reducción. |
| `malla_rostro_limpia.obj`, `.ply` y `rostro_limpio.html` | Componente principal y visor interactivo de la última celda. |

## Demostración en vivo

Antes de exponer, deja el entorno instalado y abre un HTML de una ejecución anterior como respaldo. Durante la presentación, muestra cómo capturar varias fotos consecutivas sin cambiar el zoom, súbelas junto con el resto de la secuencia y ejecuta `demo`. Enseña el número de imágenes registradas y gira la nube. Si presentas después una malla precalculada, identifica la ejecución de la que procede.

- **Si faltan vistas**, revisa el enfoque, el solapamiento y el movimiento de la escena. Usa `exhaustivo` con imágenes desordenadas. `secuencial` compara vistas próximas y depende del orden de los nombres.
- **Si hay huecos**, observa si coinciden con superficies transparentes, reflejos o zonas ocultas. Da otra vuelta a distinta altura y mantén la escena fija.
- **Si no hay GPU**, usa `demo` con CPU. No actives `calidad` hasta disponer de CUDA.
- **¿Qué significa el error?** Mide en píxeles la discrepancia entre las observaciones y las proyecciones de los puntos 3D. Para estimar un error en milímetros se requiere una escala y una medida independiente de referencia.

## Equipo

- Calisaya Quispe, Jose Luis
- Zapana Pariapaza, Gonzalo Rodrigo
- Himan Burgos, Sebastian Felipe

**Docente** — Juan Carlos Gutierrez Caceres

## Documentación

[Tutorial de COLMAP](https://colmap.github.io/tutorial.html) · [Reconstrucción de superficies en Open3D](https://www.open3d.org/docs/release/tutorial/geometry/surface_reconstruction.html) · [Simplificación y componentes conectados](https://www.open3d.org/docs/release/tutorial/geometry/mesh.html)
