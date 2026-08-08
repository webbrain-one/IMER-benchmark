

# Benchmark de Aprendizaje Incremental para el Reconocimiento de Microexpresiones

## Descripción General

Este proyecto proporciona un marco de trabajo para evaluar diferentes algoritmos de aprendizaje incremental específicamente adaptados para tareas de reconocimiento de microexpresiones. Incluye implementaciones de varios métodos principales de aprendizaje incremental y soporta diferentes arquitecturas backbone como Transformers de Visión (ViT), ResNet y Swin Transformer. El conjunto de datos principal utilizado es una combinación de conjuntos de datos de microexpresiones, referidos dentro del proyecto como **iMER** (CASME II, SAMM, MMEW, CAS(ME)^3 y DFME como el 5.º conjunto de datos/sesión).

## Estructura de Directorios

```
.
├── backbone/         # Contiene implementaciones de diferentes arquitecturas backbone (ViT, ResNet, Swin) y mecanismos de prompting (L2P, DualPrompt, VPT, etc.)
├── dataset/          # Directorio de datos, se espera que contenga el conjunto de datos iMER (por ejemplo, mix_me_all/)
|   ├── data_process.py   # Contiene el código de preprocesamiento del conjunto de datos
|   └── landmarks.zip     # Landmarks del conjunto de datos
├── exps/             # Archivos de configuración de experimentos (.yaml) para diferentes modelos y configuraciones
├── log/              # Directorio para almacenar archivos de registro
├── models/           # Implementaciones de varios algoritmos de aprendizaje incremental (DER, Foster, L2P, DualPrompt, RanPAC, Finetune)
├── utils/            # Scripts de utilidad para el manejo de datos, fábricas de modelos, definiciones de red y herramientas generales
├── main.py           # Script principal para ejecutar experimentos
├── trainer.py        # Contiene la lógica de entrenamiento y evaluación
├── .env              # Variables de entorno (por ejemplo, rutas de conjuntos de datos, rutas de pesos de modelos)
└── README.md         # Este archivo
```

## Modelos Implementados

El proyecto implementa las siguientes estrategias de aprendizaje incremental:

*   Finetune
*   DER
*   Foster
*   L2P
*   DualPrompt
*   RanPAC

## Backbones Soportados

*   Vision Transformer (ViT-B/16)
*   ResNet (ResNet-152)
*   Swin Transformer (Swin-T)

## Conjunto de Datos

### Conjuntos de Datos Utilizados

Este proyecto utiliza una combinación de varios conjuntos de datos comunes de microexpresiones para entrenamiento y evaluación, específicamente:

*   CASME II
*   SAMM
*   MMEW
*   CAS(ME)^3
*   DFME (conjunto de datos/sesión 5 opcional)

Estos conjuntos de datos se utilizan comúnmente en la investigación sobre Reconocimiento de Microexpresiones (MER). Para obtener información detallada sobre cada conjunto de datos, incluyendo su metodología de recopilación, anotaciones y políticas de acceso, consulte los artículos de investigación originales asociados a ellos. Por lo general, deberá seguir las pautas proporcionadas por los creadores de los conjuntos de datos para solicitar acceso.

El script de preprocesamiento (`data_process.py`) está diseñado para trabajar con estos conjuntos de datos para generar imágenes de flujo óptico utilizadas como entrada para los modelos.

### Preprocesamiento del Conjunto de Datos (`data_process.py`)

El script `data_process.py` es crucial para preparar el conjunto de datos. Realiza los siguientes pasos:

1.  Lee archivos de codificación (por ejemplo, `coding.csv`, y `coding.xlsx` para DFME) para obtener información sobre sujetos, nombres de archivo, fotogramas onset/apex y etiquetas.
2.  Carga las imágenes de los fotogramas onset y apex para cada secuencia de microexpresión.
3.  Opcionalmente, recorta las imágenes en función de los landmarks faciales (requiere archivos de landmarks correspondientes). El script asume que los landmarks se almacenan en archivos `.npy`. El recorte se habilita/deshabilita mediante la bandera `needs_crop` en el diccionario `DATASETS_CONFIG` dentro del script.
4.  Calcula el flujo óptico de Farneback entre los fotogramas onset y apex (potencialmente recortados).
5.  Guarda la imagen de flujo óptico resultante (como un archivo PNG BGR) en un directorio de salida estructurado (`mix_me_all` por defecto). El directorio de salida contiene subcarpetas nombradas `{dataset_name}_{label_foldername}`.

**Flujos ópticos extra de DFME (opcional):**

Para DFME, `data_process.py` también puede guardar 6 imágenes de flujo auxiliares entre el fotograma onset y los fotogramas alrededor del apex:
`ApexFrame +/- {1,2,3}`. Estos se guardan junto al archivo de flujo principal usando el sufijo:
`_f<frame_index>.png` (por ejemplo, `..._onset10_apex50_f49.png`).
Puedes controlar esto mediante la variable de entorno `DFME_SAVE_EXTRA_FLOWS` (por defecto: habilitado).

### Detalles de Integración de DFME (5.º conjunto de datos/sesión)

Este repositorio trata DFME como la **5.ª sesión incremental** en iMER.

#### Distribución esperada de los datos en bruto de DFME

Por defecto, el script de preprocesamiento espera la siguiente distribución (puedes anularla con las variables de entorno a continuación):

```
<BASE_DATA_PATH>/
  dfme/
    train_data/
      coding.xlsx
      <SequenceName_1>/
        00000.png
        00001.png
        ...
      <SequenceName_2>/
        00000.png
        ...
```

Se esperan los landmarks (si el recorte está habilitado) en:

```
<BASE_LANDMARKS_PATH>/
  dfme/
    <SequenceName>.npy
```

#### Distribución y nomenclatura de la salida de DFME (flujo óptico)

Después de ejecutar el preprocesamiento, las imágenes de flujo óptico de DFME se guardan en:

```
<OUTPUT_BASE_DIR>/
  dfme_anger/
  dfme_contempt/
  ...
```

Cada muestra de DFME produce una imagen de flujo **principal**:

* `..._onset<OnsetFrame>_apex<ApexFrame>.png`  (onset -> apex)

Opcionalmente (por defecto: habilitado), el script también guarda **6 flujos auxiliares**:

* `..._f<t>.png` donde `t` es `ApexFrame +/- {1,2,3}` (onset -> fotograma `t`)

Durante el entrenamiento, el cargador del conjunto de datos:

* tratará la imagen de flujo principal como la muestra real, y
* **omitirá** los archivos `_f*.png` para que no se conviertan en muestras de entrenamiento adicionales.

Si habilitas la *carga multi-flujo* (ver a continuación), el cargador cargará el flujo principal junto con los flujos auxiliares como una pila.

#### Variables de entorno para DFME

`dataset/data_process.py` admite estas variables relacionadas con DFME:

* `DFME_BASE_DIR` (por defecto: `<BASE_DATA_PATH>/dfme`)
* `DFME_FRAMES_ROOT` (por defecto: `<DFME_BASE_DIR>/train_data`)
* `DFME_CODING_PATH` (por defecto: `<DFME_FRAMES_ROOT>/coding.xlsx`)
* `DFME_SAVE_EXTRA_FLOWS` (por defecto: `1`)

**Antes de ejecutar el script:**

1.  **Descargar Conjuntos de Datos:** Obtén los conjuntos de datos CASME II, SAMM, MMEW y CAS(ME)$^3$.
2.  **Organizar Conjuntos de Datos:** Coloca los conjuntos de datos según la estructura esperada. El script asume una ruta de datos base (`BASE_DATA_PATH`) que contiene carpetas para cada conjunto de datos (por ejemplo, `casme2`, `samm`, `mmew`, `casme3`). Cada carpeta de conjunto de datos debe contener sus secuencias de imágenes y un archivo `coding.csv` (o similar, ajusta `coding_file` en el script si es necesario).
3.  **Preparar Landmarks (Opcional pero Recomendado para Recorte):** Si tienes la intención de usar recorte (`needs_crop: True` para un conjunto de datos), asegúrate de tener los archivos de landmarks faciales correspondientes (`.npy`) organizados bajo una ruta base de landmarks (`BASE_LANDMARKS_PATH`). La estructura de ruta exacta esperada para landmarks varía por conjunto de datos y está definida por las funciones lambda `landmark_file_func` en el script.
4.  **Configurar Rutas:** **Crucial**, modifica las siguientes rutas al principio de `data_process.py` para que coincidan con tu entorno:
    *   `BASE_DATA_PATH`: Directorio raíz que contiene las carpetas de datos en bruto (casme2, samm, etc.).
    *   `BASE_LANDMARKS_PATH`: Directorio raíz que contiene los archivos de landmarks.
    *   `OUTPUT_BASE_DIR`: Directorio donde se guardarán las imágenes de flujo óptico procesadas (`mix_me_all`).
    *   (Solo DFME) Opcionalmente, establece:
        *   `DFME_BASE_DIR`, `DFME_FRAMES_ROOT`, `DFME_CODING_PATH` (mediante variables de entorno) si la distribución de tu DFME difiere de la predeterminada.
5.  **Verificar Configuración:** Verifica dos veces el diccionario `DATASETS_CONFIG` dentro de `data_process.py`. Asegúrate de que los nombres `coding_file`, `ftype` (extensiones de imagen), `label_col` y, especialmente, la lógica de construcción de rutas en las funciones lambda (`landmark_file_func`, `onset_path_func`, `apex_path_func`, `output_filename_func`) coincidan correctamente con la estructura y las convenciones de nomenclatura de tus conjuntos de datos y landmarks descargados. Los comentarios marcados con `!!!` resaltan las áreas que requieren una verificación cuidadosa.

**Ejecutar el script:**

```bash
python dataset/data_process.py
```

Recomendado (usar variables de entorno en lugar de editar el script):

```bash
export BASE_DATA_PATH=/ruta/a/raiz_de_datasets_raw
export BASE_LANDMARKS_PATH=/ruta/a/raiz_de_landmarks
export OUTPUT_BASE_DIR=/ruta/a/output/mix_me_all

# DFME (opcional)
export DFME_FRAMES_ROOT=/ruta/a/dfme/train_data
export DFME_CODING_PATH=/ruta/a/dfme/train_data/coding.xlsx
export DFME_SAVE_EXTRA_FLOWS=1

python dataset/data_process.py
```

El script procesará cada conjunto de datos configurado y guardará las imágenes de flujo óptico en el `OUTPUT_BASE_DIR` especificado. El directorio de conjunto de datos procesado final (por ejemplo, `dataset/mix_me_all`) deberá ser apuntado por la variable `DATASET_DIR` en tu archivo `.env` o utilizado como la ubicación predeterminada (`./dataset/mix_me_all`).

Ejemplo de `.env`:

```bash
# Ruta a la carpeta de flujo óptico procesado (la carpeta que contiene las subcarpetas casme2_*, samm_*, ..., dfme_*)
DATASET_DIR=/ruta/a/output/mix_me_all
```

### Uso de entradas multi-flujo de DFME (opcional)

Por defecto, el entrenamiento utiliza **imágenes de flujo único** (onset->apex) para todos los conjuntos de datos. Si generaste flujos auxiliares de DFME (los archivos `_f*.png`) y tu modelo admite entradas 5D `[B, T, C, H, W]`, puedes habilitar la carga apilada de DFME mediante:

*   añadir `use_dfme_multiflow: true` en tu YAML de experimento, o
*   pasar `--use_dfme_multiflow true` mediante la CLI (si amplías el analizador de argumentos).

Cuando está habilitado, las muestras de DFME se cargarán como una pila de imágenes de flujo:
`[onset->apex, onset->(apex-3), ..., onset->(apex+3)]` (los flujos auxiliares que faltan se recuperan usando la central).

### Número de clases de iMER después de habilitar DFME

Con el orden predeterminado del conjunto de datos iMER (CASME2, SAMM, MMEW, CASME3, DFME), el total
de clases **de nivel fino** es:

* `5 + 5 + 6 + 7 + 7 = 30`

Por lo tanto, la mayoría de las configuraciones establecen:

* `nb_classes: 30`

### Pesos Preentrenados

Los modelos (especialmente las redes backbone ViT, Swin y ResNet) dependen de pesos preentrenados para la inicialización. Necesitas descargar estos pesos y hacerlos accesibles para el proyecto.

1.  **Identificar los Pesos Necesarios:** El archivo `.env` especifica las rutas esperadas para los pesos:
    *   Swin Transformer: [`/mnt/model/I-MER/swinv2_tiny_patch4_window8_256.pth`](https://github.com/SwinTransformer/storage/releases/download/v2.0.0/swinv2_tiny_patch4_window8_256.pth)
    *   Vision Transformer (ViT): [`/mnt/model/I-MER/vit_base_patch16_224.bin`](https://huggingface.co/timm/vit_base_patch16_224.augreg_in21k_ft_in1k/blob/main/pytorch_model.bin)
    *   ResNet: [`/mnt/model/I-MER/resnet152.bin`](https://huggingface.co/timm/resnet152.a1_in1k/blob/main/pytorch_model.bin)

2.  **Configurar Rutas en `.env`:**
    *   Coloca los archivos de pesos descargados en una ubicación accesible por el proyecto.
    *   **Actualiza las rutas absolutas** (`SWIN_WEIGHTS_PATH`, `VIT_WEIGHTS_PATH`, `RESNET_WEIGHTS_PATH`) en el archivo `.env` para que apunten a las ubicaciones exactas donde guardaste los pesos descargados. Alternativamente, si usas la estructura de rutas relativas, asegúrate de que el directorio `weight/` exista y contenga los archivos necesarios en relación con la raíz del proyecto.

## Configuración

Los experimentos se configuran utilizando archivos YAML ubicados en el directorio `exps/`. Cada archivo define parámetros como:

*   Nombre del modelo (`model_name`)
*   Tipo de backbone (`backbone_type`)
*   Detalles del conjunto de datos (`dataset`, `nb_classes`, `img_size`)
*   Parámetros de entrenamiento (épocas, tasa de aprendizaje, tamaño de lote, decaimiento de peso)
*   Configuración de memoria para métodos basados en `replay` (`memory_size`, `memory_per_class`)
*   Parámetros de `prompting` para métodos basados en `prompting`
*   Configuración de validación cruzada (`K`, `split_mode`)

## Uso

Para ejecutar un experimento, utiliza el script `main.py` y especifica el archivo de configuración:

```bash
python main.py --config ./exps/tu_configuracion_experimento.yaml --device 0 --log_file nombre_de_tu_log --split_mode subject  # o k_fold
```

*   `--config`: Ruta al archivo de configuración YAML deseado.
*   `--device`: Especifica el/los ID(s) de la GPU a usar (por ejemplo, '0', '0,1').
*   `--log_file`: Un sufijo para el nombre del archivo de registro.
*   `--split_mode`: Estrategia de validación cruzada.
    *   `'subject'` (alias: `'SLCV'`) para división por sujeto dentro de cada sesión
    *   `'k_fold'` (alias: `'ILCV'`) para división k-fold dentro de cada sesión
    *   `'session'` para una división trivial (entrenamiento/prueba son los mismos índices de sesión)

Los resultados, incluidas las curvas de precisión, se registrarán y se guardarán potencialmente en archivos CSV (por ejemplo, `SLCVtune.csv`).

## 👍 Agradecimientos
Agradecemos a los siguientes repos que proporcionaron componentes/funciones útiles en nuestro trabajo.

[LAMDA-PILOT](https://github.com/sun-hailong/LAMDA-PILOT)

[l2p-pytorch](https://github.com/JH-LEE-KR/l2p-pytorch)

[RanPAC](https://github.com/RanPAC/RanPAC/)

## Cita

Si encuentras este benchmark útil en tu investigación, considera citar nuestro artículo:

```bibtex
@article{lai2025benchmark,
  title={A Benchmark for Incremental Micro-expression Recognition},
  author={Lai, Zhengqin and Hong, Xiaopeng and Wang, Yabin and Li, Xiaobai},
  journal={arXiv preprint arXiv:2501.19111},
  year={2025}
}
```
