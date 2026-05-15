# FastEdit+

**Edición localizada de imágenes guiada por texto con máscaras de atención cruzada**

> Extensión de [FastEdit](https://github.com/JasonCodeMaker/FastEdit) desarrollada como tesis de grado en la Universidad Católica San Pablo (UCSP).

---

## ¿Qué es FastEdit+?

FastEdit+ extiende FastEdit —un editor eficiente de imágenes sobre modelos de difusión latente con LoRA— incorporando un módulo de **máscaras derivadas de los mapas de atención cruzada del U-Net**. Estas máscaras reponderan espacialmente el proceso de fine-tuning, concentrando los cambios en las regiones objetivo sin alterar el resto de la imagen y sin modificar la arquitectura original.

```
Imagen original  +  Texto de edición
        ↓
   FastEdit (LoRA sobre U-Net)
        +
   Módulo de máscara de atención cruzada  ← contribución de FastEdit+
        ↓
   Imagen editada (más localizada, menor distorsión de fondo)
```

---

## Contribución principal

| Aspecto | FastEdit (base) | FastEdit+ (propuesta) |
|---|---|---|
| Control espacial | Global | Localizado (máscara automática) |
| Parámetros extra | — | Ninguno |
| Máscara de usuario | No requerida | No requerida |
| Arquitectura U-Net | Sin cambios | Sin cambios |
| Overhead de cómputo | — | Bajo (~15% en fine-tuning) |

La máscara se construye combinando mapas de atención cruzada de capas medias–altas del U-Net, normalizando por percentil, aplicando suavizado gaussiano y usando un calendario progresivo αₜ para estabilizar el control a medida que avanza el denoising.

---

## Estructura del repositorio

```
FastEdit+/
├── FastEdit.ipynb          # Implementación base de FastEdit (referencia)
├── FastEdit_1.ipynb        # Variante con ajustes experimentales
├── FastEdit_plus.ipynb     # ← FastEdit+ (propuesta principal)
├── Benchmark.ipynb         # Evaluación cuantitativa: CLIP-T, CLIP-I, LPIPS
├── config/
│   └── config.py           # Parámetros de configuración
├── models/
│   ├── lora_model.py       # Adaptador LoRA sobre el U-Net
│   └── svd_model.py        # Modelo base con SVD
├── utils/
│   ├── image_utils.py      # Pre/post-procesado de imágenes
│   └── model_utils.py      # Utilidades del pipeline de difusión
└── assets/
    ├── FastEdit.json        # Config de ejemplo
    ├── teaser.png           # Imagen ilustrativa
    └── images/             # Imágenes de referencia para demos
```

---

## Resultados

Evaluado en dos escenarios con imágenes de **COCO 2014**:

### Escenario 1 — Cambio de fondo
`"A teddy bear"` → `"A teddy bear on the beach"`

| Método | CLIP-T ↑ | CLIP-I ↑ | LPIPS ↓ |
|---|---|---|---|
| FastEdit base | 0.275 ± 0.035 | 0.817 ± 0.094 | 0.702 ± 0.035 |
| **FastEdit+** | **0.281 ± 0.031** | **0.823 ± 0.091** | **0.699 ± 0.036** |

### Escenario 2 — Cambio de apariencia local (gato)
`"A tabby cat wearing a tie on a couch"` → `"A fluffy white cat wearing a tie on a couch"`

| Método | CLIP-T ↑ | CLIP (texto orig.) ↑ | LPIPS ↓ |
|---|---|---|---|
| FastEdit base | 0.2959 | 0.3567 | 0.466 |
| **FastEdit+** | **0.2971** | **0.3691** | **0.463** |

> FastEdit+ muestra mayor ventaja en ediciones **localizadas**, donde la máscara puede concentrar el cambio en el sujeto objetivo.

---

## Instalación

### Requisitos
- Python 3.10
- CUDA (GPU NVIDIA)
- ~8 GB VRAM mínimo recomendado

### Setup

```bash
# Crear entorno virtual
python -m venv fastedit_env
fastedit_env\Scripts\activate   # Windows

# Instalar dependencias
pip install torch torchvision --index-url https://download.pytorch.org/whl/cu118
pip install diffusers transformers accelerate peft
pip install open-clip-torch lpips jupyter
```

### Dataset

Los experimentos usan imágenes de [COCO 2014](https://cocodataset.org/#download) (conjunto de test).
Descarga el zip manualmente y colócalo en `test2014/` (no incluido en el repositorio).

---

## Uso

### FastEdit+ (propuesta principal)

Abre y ejecuta `FastEdit_plus.ipynb`. Los parámetros configurables principales son:

```python
# En FastEdit_plus.ipynb
orig_prompt  = "A tabby cat wearing a tie sitting on a brown couch"
edit_prompt  = "A fluffy white cat wearing a tie sitting on a brown couch"
image_path   = "assets/images/cat.jpeg"

# Parámetros del módulo de máscara
attention_layers = [4, 5, 6]   # Capas del U-Net a hookear (medias–altas)
alpha_max        = 0.5          # Intensidad máxima de reponderación
beta             = 0.9          # Factor de suavizado temporal de la máscara
n_steps          = 50           # Pasos de fine-tuning
```

### Evaluación cuantitativa

Abre `Benchmark.ipynb` para calcular CLIP-T, CLIP-I y LPIPS sobre los resultados generados.

---

## Métricas implementadas

| Métrica | Descripción |
|---|---|
| **CLIP-T** | Similitud coseno entre la imagen editada y el texto objetivo |
| **CLIP-I** | Similitud coseno entre la imagen original y la editada (preservación) |
| **LPIPS** | Distancia perceptual (menor = más fiel a la original) |
| Directional CLIP | *(pendiente)* Alineación del cambio semántico texto–imagen |

---

## Trabajo relacionado

- **FastEdit** — [Chen et al., 2024] — Base de este trabajo
- **SwiftEdit** — [Nguyen et al., 2023] — Edición instantánea con inversión de un paso
- **LOCATEdit** — [Soni et al., 2025] — Control espacial vía grafos de parches
- **PnP-Diffusion** — [Tumanyan et al., 2023] — Inyección de características para preservar estructura

---

## Autor

**Sebastián Tinajeros Estrada**  
Escuela Profesional de Ciencia de la Computación  
Universidad Católica San Pablo — Arequipa, Perú  
Asesor: Mg. José Eduardo Ochoa Luna

---

## Licencia

Este repositorio es parte de un proyecto de tesis académica. El código base de FastEdit pertenece a sus autores originales ([JasonCodeMaker/FastEdit](https://github.com/JasonCodeMaker/FastEdit)).
