# Computer Vision Projects

Laboratorio práctico de Computer Vision con Python y Google Colab Pro.

## Objetivos
- Estudiar modelos y técnicas de visión artificial mediante implementaciones reproducibles.
- Trabajar con datasets públicos (principalmente Kaggle y repositorios oficiales).
- Evaluar resultados y comparar modelos.
- Explorar aplicaciones en entornos industriales y mineros.

## Entorno de trabajo
- Google Colab Pro
- Python, PyTorch y OpenCV
- GitHub para código, notebooks y documentación
- Google Drive para datasets, checkpoints y resultados voluminosos

## Estructura
| Carpeta | Contenido |
|---|---|
| `00_Resources` | Referencias, documentación y catálogo de datasets |
| `01_Object_Detection` | Detección de objetos: YOLO26, RF-DETR |
| `02_Instance_Segmentation` | Segmentación: SAM 3.x y otros |
| `03_Image_Classification` | Clasificación de imágenes |
| `04_Feature_Extraction` | Backbones y representaciones: DINOv3 |
| `05_Anomaly_Detection` | Detección de anomalías |
| `06_Depth_Estimation_3D` | Profundidad y reconstrucción 3D |
| `07_Object_Tracking` | Seguimiento de objetos |
| `08_Integrated_Projects` | Soluciones que integran varias técnicas |

## Notebooks (abrir en Colab)
| Laboratorio | Modelo | Abrir |
|---|---|---|
| 01 — Detección de EPP | YOLO26n (Construction-PPE) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Wheatley06/computer-vision-projects/blob/main/01_Object_Detection/YOLO26/YOLO26_Object_Detection_Lab01.ipynb) |
| 01b — Escalado de EPP (más datos + modelo Small) | YOLO26s (SH17) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Wheatley06/computer-vision-projects/blob/main/01_Object_Detection/YOLO26/YOLO26s_SH17_Lab01b.ipynb) |

## Convenciones
Cada implementación tendrá, cuando corresponda:
- Notebook ejecutable en Google Colab.
- README con objetivo, dataset, preparación, ejecución y resultados.
- Código reutilizable en `src/` cuando aporte valor.
- Resultados y pesos grandes almacenados fuera de GitHub (Google Drive).

Los datasets y pesos de modelos no se versionarán en GitHub salvo que sean pequeños, redistribuibles y tengan licencia compatible.

## Ruta inicial
1. YOLO26 — detección de objetos.
2. RF-DETR — comparación de detectores.
3. SAM 3.x — segmentación.
4. DINOv3 — extracción de características.
5. Depth Anything 3 — estimación de profundidad.

> Cada proyecto documentará las versiones de librerías, requisitos de hardware, licencia del modelo y procedencia/licencia del dataset.
