# Catálogo de datasets

Propósito: elegir datasets por laboratorio sin investigar desde cero, dejar constancia de **licencia y atribución**, y mantener comparaciones justas (mismo dataset y mismo split entre modelos).

> **Estado de verificación.** La información de esta tabla proviene de búsquedas web y de la documentación citada; **no se descargó ni se inspeccionó cada dataset**. Antes de usar uno en un lab (y sobre todo en un producto), confirma licencia, clases y splits en la **fuente primaria** y registra la versión descargada. Las celdas marcadas ⚠️ están pendientes de verificar.

## Cómo leer las licencias
- **CC BY 4.0 / MIT / CC0:** uso comercial permitido (CC BY exige atribución).
- **CC BY-NC-SA:** solo uso **no comercial**; las obras derivadas deben compartirse igual.
- **Sin licencia explícita:** ambiguo; pide permiso a los autores antes de uso comercial.
- La licencia del dataset **no** cambia la del modelo (YOLO26/Ultralytics: AGPL-3.0 o licencia Enterprise).

## Detección de objetos (Lab 01 YOLO26, Lab 02 RF-DETR)

| Dataset | Tarea / contenido | Tamaño y clases | Formato | Licencia | Notas |
|---|---|---|---|---|---|
| **Construction-PPE** (Ultralytics) — *usado en Lab 01* | EPP en obras, incluye clases de EPP ausente (`no_helmet`, `no_vest`…) y `forklift` | ≈1,000 imágenes, 12 clases, split fijo train/val sin test. ⚠️ Fuentes difieren (1,000 vs ≈1,012; 14,863 vs ≈15,012 cajas): confirmar con tu descarga | YOLO | CC BY 4.0 (atribuir a Ultralytics) | Docs: https://docs.ultralytics.com/datasets/detect/construction-ppe. Existe una versión anterior con test y 11 clases (licencia indicada como AGPL-3.0 en páginas traducidas): registra cuál descargaste |
| **SH17** | EPP y seguridad en entornos industriales; objetos pequeños y densos | ≈8,099 imágenes, ≈75,994 instancias, 17 clases (person, head, helmet, safety-vest, gloves, shoes, tools…) | YOLO y Pascal VOC | ⚠️ Pensado para educación/investigación; imágenes originales de Pexels. Verificar términos exactos y si permite uso comercial | Repo: https://github.com/ahmadmughees/SH17dataset (también en Kaggle). Buen segundo dataset para probar generalización y alternativa más grande |
| **Roboflow Universe** (búsquedas: PPE, hard hat, mining, excavator, forklift) | Muchos datasets de comunidad | Varía | YOLO, COCO y otros (exportable) | **Por dataset**: CC BY 4.0, CC0, o licencia propia de Roboflow | Mucha duplicación entre datasets derivados: riesgo de solapamiento con entrenamiento. Anotar URL, versión y licencia de cada uno que se use. Es la vía más probable para encontrar minería y maquinaria |
| **Kaggle** (p. ej. "Hard Hat Workers") | EPP básico | ⚠️ Varía | Varía (a veces requiere conversión) | **Por dataset** | Requiere token en Colab Secrets. Revisar calidad de etiquetas y procedencia |
| **COCO** | Detección general (personas, vehículos) | ~80 clases | COCO | Anotaciones CC BY 4.0; ⚠️ imágenes con licencias de Flickr variadas | Benchmark estándar; sin EPP. Útil para comparar RF-DETR vs YOLO26 en general |

## Segmentación (SAM, Lab 03+)
| Dataset | Uso | Licencia | Notas |
|---|---|---|---|
| ⚠️ Por definir | Imágenes con máscaras de maquinaria, personas o vehículos (Roboflow Universe con exportación COCO-seg; Cityscapes; ADE20K) | ⚠️ Verificar cada uno (Cityscapes y ADE20K tienen condiciones propias) | SAM funciona con prompts, por lo que también puede probarse con imágenes sin etiquetas (p. ej. las de `test_media`) |

## Anomalías y defectos (DINOv3, `05_Anomaly_Detection`)
| Dataset | Contenido | Licencia | Notas |
|---|---|---|---|
| **MVTec AD** | Defectos en objetos y texturas industriales | **CC BY-NC-SA 4.0 (no comercial)** | Estándar de referencia. **Solo aprendizaje e investigación** |
| **VisA** | 12 categorías industriales con máscaras de defecto | CC BY 4.0 (uso comercial con atribución) | Mejor opción si se quiere seguir un camino comercial |
| **NEU Surface Defect** | Defectos en acero laminado en caliente (6 tipos, escala de grises) | ⚠️ Sin licencia explícita del original; copias en Figshare o Roboflow pueden indicar otra | Pide permiso antes de uso comercial |

## Profundidad y 3D (Depth Anything 3, `06_Depth_Estimation_3D`)
| Dataset | Contenido | Licencia | Notas |
|---|---|---|---|
| **DIODE** | Interior y exterior con profundidad densa | MIT | Permisivo; buena primera opción |
| **KITTI** | Conducción urbana con profundidad (LiDAR) | **CC BY-NC-SA 3.0 (no comercial)** | Solo aprendizaje e investigación |
| **NYU Depth V2** | Interiores RGB-D | ⚠️ Términos académicos/no comerciales; revisar la fuente original | Las copias en Kaggle o Hugging Face pueden mostrar otras licencias: usar la del origen |

## Material de prueba del Lab 01 (no es un dataset de entrenamiento)
Imágenes y videos de **Pexels** (Pexels License) guardados en Drive (`outputs/test_media/`). **No se versionan en GitHub.** Sirven para una prueba cualitativa distinta al dataset. Nota: SH17 también se construyó con imágenes de Pexels, por lo que podrías encontrar solapamiento si algún día entrenas con SH17 y pruebas con Pexels.

## Plantilla para añadir un dataset
```
- Nombre / URL:
- Versión y fecha de descarga:
- Tarea y clases:
- Tamaño y splits (train/val/test):
- Formato:
- Licencia (con enlace) y atribución requerida:
- ¿Uso comercial?:
- Laboratorio donde se usa:
- Verificado por / fecha:
```
