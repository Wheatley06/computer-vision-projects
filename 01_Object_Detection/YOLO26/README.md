# YOLO26 — Laboratorio 01: detección de objetos

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Wheatley06/computer-vision-projects/blob/main/01_Object_Detection/YOLO26/YOLO26_Object_Detection_Lab01.ipynb)

## Objetivo
Entrenar y evaluar YOLO26n mediante *transfer learning* para detectar personas, equipos de protección personal (EPP) y carretillas elevadoras en imágenes de entornos industriales y de construcción.

## Entorno
- Google Colab Pro con GPU.
- Python + PyTorch + Ultralytics.
- Google Drive para dataset, checkpoints y resultados.

## Dataset
**Ultralytics Construction-PPE**  
Documentación: https://docs.ultralytics.com/datasets/detect/construction-ppe  
Licencia de imágenes y anotaciones: **CC BY 4.0**.  
Atribución sugerida: Ultralytics Construction-PPE Dataset, Ultralytics team, November 2026, CC BY 4.0 (confirmar en la documentación según la versión descargada).

La documentación actual describe 1,000 imágenes (800 train, 200 validation), 12 clases y sin test split independiente. **Ojo:** versiones anteriores del mismo dataset (1,416 imágenes con split de test, 11 clases y licencia indicada como AGPL-3.0) comparten la misma URL de descarga. El notebook lee el `data.yaml` real, cuenta imágenes por split y usa test solo si existe. Anota en tus resultados qué versión descargaste y verifica la licencia vigente en la página oficial.

## Clases
| ID | Clase | Descripción |
|---:|---|---|
| 0 | helmet | Casco |
| 1 | gloves | Guantes |
| 2 | vest | Chaleco de alta visibilidad |
| 3 | boots | Calzado de protección |
| 4 | goggles | Gafas de protección |
| 5 | Person | Persona |
| 6 | no_helmet | Cabeza visible sin casco |
| 7 | no_goggle | Zona de ojos sin gafas |
| 8 | no_gloves | Mano sin guante |
| 9 | no_boots | Pie sin calzado de protección |
| 10 | forklift | Carretilla elevadora |
| 11 | no_vest | Torso sin prenda de alta visibilidad |

## Ejecución
1. Abre el notebook en Google Colab.
2. Selecciona una GPU en **Entorno de ejecución → Cambiar tipo de entorno de ejecución**.
3. Ejecuta las celdas en orden y autoriza Google Drive.
4. El notebook descarga el dataset una vez y conserva el ZIP en Drive.
5. Los pesos, curvas, predicciones y resumen se guardan en Drive bajo `Computer-Vision/01_Object_Detection/YOLO26/`.

## Configuración inicial
- Modelo: `yolo26n.pt`
- Épocas: 40 (con parada anticipada)
- Resolución: 640
- Batch: autoajustado cuando hay GPU

Los resultados dependerán de la GPU asignada y de la ejecución. No se deben asumir métricas antes de entrenar.

## Material de prueba (imágenes y video propios o externos)

El notebook (etapas 11 y 11b) lee `outputs/test_media/images/` y `outputs/test_media/videos/` en Drive. Usa material **distinto al dataset de entrenamiento**; si usas fotos de Construction-PPE o derivados, el modelo ya las vio y la prueba no es válida.

Fuentes gratuitas sugeridas (búsquedas en Pexels, **Pexels License**: uso libre; revisa siempre la licencia de cada archivo antes de redistribuirlo y no lo subas al repositorio):

- Fotos: <https://www.pexels.com/search/construction%20workers%20safety%20gear/>
- Videos: <https://www.pexels.com/search/videos/construction%20workers%20hard%20hats/> y <https://www.pexels.com/search/videos/forklift/>

Casos recomendados: EPP completo, persona sin casco o sin chaleco, escena lejana, poca luz, montacargas. Registra en tus conclusiones qué falló y en qué condiciones. Los archivos de prueba **no** se versionan en GitHub.

Nota: con `RETRAIN = False` (por defecto) el notebook reutiliza `best.pt` si ya existe en Drive y no reentrena; pon `True` para entrenar de nuevo.
## Métricas
Se reportan Precision, Recall, mAP@50 y mAP@50–95. Revisa también las métricas por clase, la matriz de confusión y los ejemplos visuales.

### Resultados registrados (`lab01_summary.json` — 2026-12-15)
- **Entorno ejecutado:** Google Colab · GPU `Tesla T4` · PyTorch `2.14.1+cu130` · Ultralytics `8.4.239`
- **Dataset confirmado:** versión de **12 clases**, sin split de test (`split_test: false`)
- **Métricas en validación (`best.pt`, `imgsz=640`, 40 épocas):**
  - **Precision:** `0.856`
  - **Recall:** `0.672`
  - **mAP@50:** `0.736`
  - **mAP@50–95:** `0.524`

### Observaciones en material externo (video e imágenes de Pexels)
- **Aciertos:** buena detección en objetos despejados y cercanos (`Person`, `vest`, `helmet` visibles).
- **Falsos negativos por oclusión:** en video, cuando un elemento queda parcialmente tapado (p. ej., un casco cubierto por una herramienta al hombro), el modelo deja de detectarlo. Coincide con un `Recall` de `0.672` (~33% de omisiones en objetos difíciles).
- **Falsos positivos puntuales:** detecciones erróneas de baja/media confianza en detalles ambiguos (p. ej., `goggles` con `0.47` sobre la cinta trasera de un casco).
- **Sin memoria temporal:** `predict()` evalúa cada fotograma de forma independiente, por lo que una oclusión breve provoca pérdida inmediata de la caja hasta que el objeto vuelve a verse completo.

*(Las conclusiones finales y el análisis por clase quedan pendientes de completar por el autor).*

## Limitaciones
- Según la versión descargada puede no existir un conjunto de prueba independiente; en ese caso las métricas de validación son optimistas.
- Las imágenes generadas pueden introducir diferencias respecto a cámaras reales.
- El rendimiento debe comprobarse con datos representativos del entorno final.
- La detección automática de EPP es una ayuda y no debe sustituir la supervisión ni los procedimientos de seguridad.

## Licencia del modelo
YOLO26 se distribuye bajo las condiciones de Ultralytics AGPL-3.0 o licencia Enterprise. Revisa https://www.ultralytics.com/license antes de integrar el modelo en productos, servicios o herramientas privadas/comerciales. La licencia CC BY 4.0 del dataset no cambia la licencia del modelo.

## Referencias
- YOLO26: https://docs.ultralytics.com/models/yolo26
- Entrenamiento: https://docs.ultralytics.com/modes/train
- Dataset: https://docs.ultralytics.com/datasets/detect/construction-ppe
- CC BY 4.0: https://creativecommons.org/licenses/by/4.0/

---

## Experimento Lab 01b — `yolo26s.pt` + SH17 (Kaggle)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Wheatley06/computer-vision-projects/blob/main/01_Object_Detection/YOLO26/YOLO26s_SH17_Lab01b.ipynb)

- **Objetivo:** evaluar el impacto de escalar a **`yolo26s.pt`** (variante *Small*) y a un dataset ~8× más grande (**SH17**, ~8,099 imágenes, 17 clases) sobre los mismos videos e imágenes externas en `outputs/test_media/`.
- **Dataset:** `mugheesahmad/sh17-dataset-for-ppe-detection` (Kaggle) — requiere configurar `KAGGLE_USERNAME` y `KAGGLE_KEY` en **Colab Secrets** (nunca en el repositorio).
- **Licencia del dataset:** orientado a educación, investigación y entrenamiento ML con imágenes provenientes de Pexels; verificar términos antes de uso comercial.
- **Resultados:** pendientes de ejecución en Colab (`lab01b_summary.json`).
