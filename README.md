# Reducción de ruido en imágenes científicas: métodos clásicos e inteligencia artificial

Máximo García Lomas · Instituto de Estructura de la Materia (IEM), CSIC  
Material de la charla del taller MATER-IA.

## Cuaderno de la demostración

[Abrir o descargar el cuaderno de Jupyter](./demostracion_limpieza_imagenes_IA_dos_SEM.ipynb)

Las figuras y las métricas ya están guardadas. Si no se muestra la vista previa en GitHub, abre la página del archivo y pulsa **Download raw file** para descargarlo y abrirlo en Jupyter. Las imágenes y los pesos de las redes están incluidos en el propio cuaderno.

| Imágenes | Métodos comparados | Evaluación |
| --- | --- | --- |
| Dos fotografías con ruido gaussiano añadido (`σ = 25/255`). | Filtro gaussiano, medias no locales (NLM) y DnCNN-25. | Comparación visual y métricas PSNR y SSIM respecto a las fotografías antes de añadir ruido. |
| Dos imágenes de microscopía electrónica de barrido (SEM) con su ruido de adquisición. | Filtro gaussiano, NLM y N2V2. | Inspección de las imágenes procesadas y sus residuos, sin una referencia limpia emparejada. |

Ambas redes se aplican con pesos preentrenados. El cuaderno no entrena ningún modelo.

## Ejecutar en local

Descarga el archivo `.ipynb`. Abre una terminal en la carpeta que lo contiene y ejecuta:

```bash
mamba create -n demo-limpieza -c conda-forge python=3.12 numpy scipy matplotlib pandas scikit-image h5py pywavelets jupyterlab ipykernel pip -y
mamba activate demo-limpieza
python -m pip install torch --index-url https://download.pytorch.org/whl/cpu
python -m ipykernel install --user --name demo-limpieza --display-name "Python (demo-limpieza)"
jupyter lab
```

Abre el cuaderno, selecciona el kernel **Python (demo-limpieza)** y ejecuta las celdas de arriba abajo. Tras instalar el entorno, el cuaderno puede ejecutarse en CPU sin descargar los datos ni los pesos.

## Fuentes de las imágenes y los modelos

- **Camera:** fotografía de Lav Varshney (CC0), distribuida por [scikit-image](https://scikit-image.org/docs/stable/api/skimage.data.html#skimage.data.camera).
- **Astronauta:** fotografía de Eileen Collins, NASA (dominio público), distribuida por [scikit-image](https://scikit-image.org/docs/stable/api/skimage.data.html#skimage.data.astronaut). Se convierte a escala de grises.
- **SEM 1 y N2V2:** entrada y pesos del paquete [N2V2 SEM demo, Joran Deschamps (2022)](https://doi.org/10.5281/zenodo.7386107), depositado bajo BSD 3-Clause.
- **SEM 2:** recorte central de 256 × 256 píxeles de `validation.tif`, de [Buchholz, Krull, Shahidi, Pigino, Jékely y Jug (2026)](https://doi.org/10.5281/zenodo.21028053), bajo [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). El estudio de origen es [Buchholz et al. (2019)](https://doi.org/10.1016/bs.mcb.2019.05.001). Adquisición SEM: Réza Shahidi y Gáspár Jékely, Universidad de Exeter.
- **DnCNN-25:** `dncnn_25.pth` de [KAIR v1.0](https://github.com/cszn/KAIR/releases/tag/v1.0). [Licencia MIT de KAIR](https://github.com/cszn/KAIR/blob/master/LICENSE).

Referencias de los métodos y la evaluación: [NLM](https://doi.org/10.5201/ipol.2011.bcm_nlm), [DnCNN](https://doi.org/10.1109/TIP.2017.2662206), [Noise2Void](https://doi.org/10.1109/CVPR.2019.00223), [N2V2](https://doi.org/10.1007/978-3-031-25069-9_33) y [SSIM](https://doi.org/10.1109/TIP.2003.819861).
