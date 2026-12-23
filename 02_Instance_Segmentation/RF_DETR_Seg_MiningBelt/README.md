# Lab 02 — Detección y Segmentación de Inchancables en Faja Transportadora (`SAM 2.1` + `RF-DETR-Seg` + `ByteTrack`)

Réplica práctica de un sistema industrial de **detección de inchancables en tiempo real** sobre una faja transportadora de mineral (rocas de gran tamaño, madera, metales/objetos extraños), usando:

- **Dataset público:** `MiningBelt-Data` — *In-lab Image Dataset of Foreign Objects and Anomalies in Iron Ore Conveyor Belts* (UFOP / Instituto Tecnológico Vale, [Mendeley Data](https://data.mendeley.com/datasets/s25x2bnshz/1)).
- **Auto-etiquetado de máscaras:** **SAM 2.1** (`sam2.1_b.pt`) convierte automáticamente las cajas (*bounding boxes*) de `Yolo-dataset-center` en polígonos/máscaras exactas en formato COCO.
- **Modelo de segmentación:** **RF-DETR-Seg** (`RFDETRSegSmall`, Apache 2.0) entrenado en formato COCO sobre el SSD local de Colab.
- **Tracking y Dashboard industrial:** **ByteTrack** (`supervision`) + OpenCV para calcular:
  - **% de ocupación real en faja** (píxeles de máscara dentro del ROI / píxeles totales del ROI).
  - **Semáforo de alertas:** `NORMAL`, `PRECAUCIÓN` y `ALERTA CRÍTICA` con cronómetro de duración.
  - **Conteo por clase:** `En faja` vs `Acumulado` sin duplicar IDs.
  - **Historial automático:** tira inferior con recortes (*crops*) de cada inchancable, timestamp y % de ocupación.

## GPU recomendada en Google Colab Pro
- **Recomendada:** **L4** con **RAM alta** (~15–25 min para 25 épocas).
- **Más rápida:** **A100** (~8–12 min).
- **Evitar:** T4 para el entrenamiento completo (el notebook te avisa automáticamente en la Etapa 2).

## Abrir en Google Colab
1. Abre el notebook: `RF_DETR_Seg_MiningBelt_Lab02.ipynb` en Google Colab.
2. En *Entorno de ejecución → Cambiar tipo de entorno*, selecciona **L4** (o **A100**).
3. Ejecuta las celdas en orden:
   - Por defecto viene con `SMOKE_TEST = True` (**2 épocas**, ~2 min) para verificar que todo corre rápido antes de lanzar el entrenamiento completo (`SMOKE_TEST = False`, **25 épocas**).
4. Los pesos entrenados y el video final con dashboard se guardan automáticamente en tu Google Drive (`Computer-Vision/RF_DETR_Seg_MiningBelt/`).
