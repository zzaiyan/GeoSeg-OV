<div align="center">

<p align="center">
  <img src="assets/banner.jpg" width="95%">
</p>

<h2 align="center">🛰️ GeoSeg: Puentes entre las brechas geoespaciales mediante antecedentes estructurales para la segmentación de teledetección de vocabulario abierto</h2>

Ruizhong Liu<sup>1</sup>, Tingzhang Luo<sup>2</sup>, Zaiyan Zhang<sup>3</sup>, Jundong Chen<sup>4</sup>, Hongruixuan Chen<sup>5</sup>, Shaoguang Huang<sup>1,*</sup>, Hongyan Zhang<sup>1</sup>

<sup>1</sup>Universidad de Geociencias de China &nbsp;
<sup>2</sup>Universidad de la Ciudad de Hong Kong &nbsp;
<sup>3</sup>Universidad de Wuhan &nbsp;
<sup>4</sup>Universidad de Shiga &nbsp;
<sup>5</sup>RIKEN AIP &nbsp;
<sup>*</sup>Autor de correspondencia

[![Artículo](https://img.shields.io/badge/Artículo-TODO-rojo.svg)](TODO_PAPER_LINK)
[![Proyecto](https://img.shields.io/badge/Página_del_Proyecto-TODO-azul.svg)](TODO_PROJECT_PAGE)
[![Dataset](https://img.shields.io/badge/Dataset-Hugging%20Face-verde.svg)](https://huggingface.co/datasets/rzliu1026/GHRLandCover)
[![Licencia](https://img.shields.io/badge/Licencia-Apache%202.0-gris-claro.svg)](LICENSE)

<p align="center">
  <a href="#overview">Visión general</a> &nbsp;|&nbsp;
  <a href="#hrlc-benchmark">Evaluación</a> &nbsp;|&nbsp;
  <a href="#quick-start">Inicio rápido</a> &nbsp;|&nbsp;
  <a href="#model-zoo">Modelo de ejemplo</a> &nbsp;|&nbsp;
  <a href="#results">Resultados</a> &nbsp;|&nbsp;
  <a href="#citation">Cita</a>
</p>

</div>

<p align="center">
  <img src="assets/example.jpg" width="95%">
</p>

> **GeoSeg** es un marco de agregación de costos guiado por la estructura para la segmentación semántica de teledetección de vocabulario abierto. En lugar de utilizar características de modelos básicos de visión auxiliares como evidencia adicional de coincidencia entre texto e imagen, GeoSeg mantiene intacto el espacio de coincidencia de CLIP y utiliza características VFM congeladas como antecedentes estructurales para guiar dónde intercambian información los tokens de costos.

## 📰 Noticias

- `[2026.06]` Se ha creado el repositorio.

<a id="overview"></a>
## 🌍 Visión general

GeoSeg aborda la segmentación semántica de vocabulario abierto en imágenes de teledetección, donde los modelos deben reconocer categorías de cobertura terrestre especificadas por el usuario en regiones geográficas, sensores y resoluciones espaciales heterogéneas. El proyecto proporciona el código de entrenamiento y evaluación de GeoSeg, junto con archivos de registro de datasets, vocabularios de clases y scripts para la evaluación cruzada entre datasets en el benchmark HRLC.

GeoSeg sigue el paradigma de agregación de costos e introduce antecedentes estructurales de modelos básicos de visión congelados para mejorar la generalización entre datasets, preservando al mismo tiempo el reconocimiento de vocabulario abierto basado en CLIP.

<p align="center">
  <img src="assets/framework.png" width="95%">
</p>

<a id="hrlc-benchmark"></a>
## 🗺️ Evaluación HRLC

El benchmark HRLC está diseñado para la segmentación de cobertura terrestre de vocabulario abierto entre datasets. Los modelos se entrenan en un dataset de origen y se evalúan en todos los datasets restantes sin necesidad de fine-tuning.

| Dataset | División en este repositorio | Función | Enlace |
| --- | --- | --- | --- |
| FLAIR | `FLAIR_train_sem_seg`, `FLAIR_val_sem_seg`, `FLAIR_all_sem_seg` | Entrenamiento / Evaluación | [División](https://huggingface.co/datasets/rzliu1026/GHRLandCover/resolve/main/FLAIR_split.zip?download=true) / [Todo](https://huggingface.co/datasets/rzliu1026/GHRLandCover/resolve/main/FLAIR.zip?download=true) |
| OpenEarthMap | `OEM_train_sem_seg`, `OEM_val_sem_seg`, `OEM_all_sem_seg` | Entrenamiento / Evaluación | [División](https://huggingface.co/datasets/rzliu1026/GHRLandCover/resolve/main/OEM_split.zip?download=true) / [Todo](https://huggingface.co/datasets/rzliu1026/GHRLandCover/resolve/main/OEM.zip?download=true) |
| LoveDA | `LoveDA_all_sem_seg` | Evaluación | [LoveDA.zip](https://huggingface.co/datasets/rzliu1026/GHRLandCover/resolve/main/LoveDA.zip?download=true) |
| EarthMiss | `EarthMiss_all_sem_seg` | Evaluación | [EarthMiss.zip](https://huggingface.co/datasets/rzliu1026/GHRLandCover/resolve/main/EarthMiss.zip?download=true) |
| DeepGlobe | `DeepGlobe_all_sem_seg` | Evaluación | [DeepGlobe.zip](https://huggingface.co/datasets/rzliu1026/GHRLandCover/resolve/main/DeepGlobe.zip?download=true) |
| Potsdam | `Potsdam_all_sem_seg` | Evaluación | [Potsdam.zip](https://huggingface.co/datasets/rzliu1026/GHRLandCover/resolve/main/Potsdam.zip?download=true) |
| Vaihingen | `Vaihingen_all_sem_seg` | Evaluación | [Vaihingen.zip](https://huggingface.co/datasets/rzliu1026/GHRLandCover/resolve/main/Vaihingen.zip?download=true) |

Los vocabularios de categorías se almacenan en [`datasets/`](datasets/). La evaluación utiliza los nombres de categorías originales de cada dataset como textos de prompts.

<a id="quick-start"></a>
## ⚡ Inicio rápido

### Entorno

Este proyecto está desarrollado con PyTorch, Detectron2, CLIP y Depth Anything V2.

```bash
conda create -n geoseg python=3.9.25 -y
conda activate geoseg

pip install torch==2.1.2 torchvision==0.16.2 torchaudio==2.1.2 --index-url https://download.pytorch.org/whl/cu121
pip install -r requirements.txt
```

> Nota: Las versiones de PyTorch, TorchVision y Detectron2 deben ser compatibles. Consulte [pytorch.org](https://pytorch.org) para obtener información sobre la compatibilidad entre PyTorch y CUDA y la [documentación de instalación de Detectron2](https://detectron2.readthedocs.io/tutorials/install.html) para obtener las combinaciones admitidas.

Entorno de referencia utilizado durante el desarrollo:

| Paquete | Versión |
| --- | --- |
| Python | 3.9 |
| PyTorch | 2.1.2 + CUDA 12.1 |
| TorchVision | 0.16.2 |
| Detectron2 | Instalado desde la fuente |
| GPU | NVIDIA RTX 4090 |

### Configuración de VFM

Este proyecto utiliza [Depth Anything V2](https://github.com/DepthAnything/Depth-Anything-V2) como decodificador VFM. Nuestro marco es flexible y puede funcionar con diferentes VFMs, como DINO o SAM; elegimos Depth Anything V2 porque logró un mejor rendimiento en nuestros experimentos. Descargar los pesos preentrenados:

- [depth_anything_v2_vitb.pth](https://huggingface.co/depth-anything/Depth-Anything-V2-Base/resolve/main/depth_anything_v2_vitb.pth)

Colóquelos en el directorio `./pretrained/` y modifique las siguientes rutas en `cat_seg/cat_seg_model.py`:

```python
# Línea 19: Ruta del código fuente de Depth Anything V2
sys.path.insert(0, '/data1/ruizhong_data/GeoSeg/Depth-Anything-V2')  # <-- modificar esto

# Línea 80: Ruta de los pesos de ViT-B para la profundidad
depth_path = '/data1/ruizhong_data/GeoSeg/pretrained/depth_anything_v2_vitb.pth'  # <-- modificar esto
```

Coloque los checkpoints del codificador de Depth Anything V2 en `pretrained/`.

| Codificador | Nombre del archivo | Enlace |
| --- | --- | --- |
| Depth Anything V2 ViT-B | `depth_anything_v2_vitb.pth` | [TODO](TODO_DEPTH_VITB_WEIGHT_LINK) |

Luego, actualice las rutas de los checkpoints en [`cat_seg/cat_seg_model.py`](cat_seg/cat_seg_model.py) si su diseño local es diferente.

### Configuración del dataset

Los archivos actuales de registro de datasets asumen una única directorio raíz que contiene todos los datasets:

```text
GHRLandCover/
+-- FLAIR_split/
|   +-- train/
|   |   +-- images/
|   |   +-- labels/
|   +-- val/
|       +-- images/
|       +-- labels/
+-- FLAIR/
|   +-- images/
|   +-- labels/
+-- OEM_split/
|   +-- train/
|   |   +-- images/
|   |   +-- labels/
|   +-- val/
|       +-- images/
|       +-- labels/
+-- OEM/
|   +-- images/
|   +-- labels/
+-- LoveDA/
|   +-- images/
|   +-- labels/
+-- EarthMiss/
|   +-- images/
|   +-- labels/
+-- DeepGlobe/
|   +-- images/
|   +-- labels/
+-- Potsdam/
|   +-- images/
|   +-- labels/
+-- Vaihingen/
    +-- images/
    +-- labels/
```

Actualice la variable `root` en los archivos de registro bajo [`cat_seg/data/datasets/`](cat_seg/data/datasets/) con su ruta local del dataset:

```python
root = "TODO_LOCAL_PATH_TO/GHRLandCover"
```

<a id="model-zoo"></a>
## 🏆 Modelo de ejemplo

Los checkpoints preentrenados de GeoSeg se proporcionarán aquí.

| Conjunto de entrenamiento | Modelo base | VFM auxiliar | mIoU promedio | Checkpoint | Log |
| --- | --- | --- | ---: | --- | --- |
| FLAIR | CLIP ViT-B/16 | Depth Anything V2 ViT-B | TODO | [TODO](TODO_FLAIR_VITB_CKPT) | [TODO](TODO_FLAIR_VITB_LOG) |
| OpenEarthMap | CLIP ViT-B/16 | Depth Anything V2 ViT-B | TODO | [TODO](TODO_OEM_VITB_CKPT) | [TODO](TODO_OEM_VITB_LOG) |

<a id="training"></a>
### Entrenamiento

Entrene GeoSeg en FLAIR con CLIP ViT-B/16:

```bash
sh run_flair.sh configs/vitb_384_flair.yaml 1 output_flair
```

Entrene GeoSeg en OpenEarthMap con CLIP ViT-B/16:

```bash
sh run_oem.sh configs/vitb_384_oem.yaml 1 output_oem
```

Los scripts de entrenamiento lanzan automáticamente el script correspondiente de evaluación cruzada entre datasets después de que finaliza el entrenamiento.

<a id="evaluation"></a>
### Evaluación

Evalúe un modelo entrenado en FLAIR:

```bash
sh eval_flair.sh configs/vitb_384_flair.yaml 1 output_flair
```

Evalúe un modelo entrenado en OpenEarthMap:

```bash
sh eval_oem.sh configs/vitb_384_oem.yaml 1 output_oem
```

Para una evaluación directa estilo Detectron2 en un único dataset de destino:

> Nota: El dataset FLAIR no utiliza ventana deslizante debido a su gran número de imágenes.

```bash
python train_net.py \
  --config configs/vitb_384_flair.yaml \
  --num-gpus 1 \
  --eval-only \
  OUTPUT_DIR output/eval_single \
  MODEL.WEIGHTS TODO_PATH_TO_CHECKPOINT \
  MODEL.SEM_SEG_HEAD.TEST_CLASS_JSON datasets/Potsdam.json \
  DATASETS.TEST '("Potsdam_all_sem_seg",)' \
  TEST.SLIDING_WINDOW True \
  MODEL.SEM_SEG_HEAD.POOLING_SIZES "[1,1]"
```

<a id="results"></a>
## 📈 Resultados

Los principales resultados de evaluación cruzada entre datasets y las comparaciones cualitativas se actualizarán después de la liberación.

<p align="center">
  <img src="assets/visualization.jpg" width="95%">
</p>

<p align="center">
  <img src="assets/table.png" width="95%">
</p>

## 📁 Estructura del repositorio

```text
GeoSeg/
+-- cat_seg/                 # Modelo GeoSeg, componentes CAT-Seg, registro de datasets
+-- configs/                 # Configuraciones de entrenamiento ViT-B
+-- datasets/                # Vocabularios de categorías para textos de prompts
+-- demo/                    # Scripts de visualización de imágenes y videos
+-- Depth-Anything-V2/       # Fuente del codificador estructural auxiliar
+-- paper/                   # Fuente del artículo LaTeX
+-- pretrained/              # Coloque aquí los checkpoints descargados de VFM
+-- train_net.py             # Punto de entrada de entrenamiento y evaluación de Detectron2
+-- run_flair.sh             # Entrenar en FLAIR, luego evaluar
+-- run_oem.sh               # Entrenar en OpenEarthMap, luego evaluar
+-- eval_flair.sh            # Evaluación cruzada entre datasets para modelos entrenados en FLAIR
+-- eval_oem.sh              # Evaluación cruzada entre datasets para modelos entrenados en OpenEarthMap
```

<a id="citation"></a>
## 📖 Cita

Si GeoSeg es útil para su investigación, por favor considere citar nuestro trabajo.

```bibtex
@article{liu2026geoseg,
  title={GeoSeg: Bridging Geospatial Gaps with Structural Priors for Open-Vocabulary Remote Sensing Segmentation},
  author={Liu, Ruizhong and Luo, Tingzhang and Zhang, Zaiyan and Chen, Jundong and Chen, Hongruixuan and Huang, Shaoguang and Zhang, Hongyan},
  journal={TODO},
  year={2026}
}
```

## 🙏 Agradecimientos

Este proyecto se basa en excelente trabajo de código abierto, incluyendo [CAT-Seg](https://github.com/cvlab-kaist/CAT-Seg), [Detectron2](https://github.com/facebookresearch/detectron2), [CLIP](https://github.com/openai/CLIP) y [Depth Anything V2](https://github.com/DepthAnything/Depth-Anything-V2). Agradecemos sinceramente a los autores y contribuyentes por hacer su código y modelos disponibles públicamente.

## 📬 Contacto

Para preguntas sobre el código, los datos o el artículo, por favor abra un issue o contacte a:

- Ruizhong Liu: rzliu1026@gmail.com
- TODO contacto adicional
