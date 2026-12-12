# 📈 PhysioSim — Modelado, simulación e identificación de sistemas fisiológicos

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white) ![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat&logo=jupyter&logoColor=white) ![SciPy](https://img.shields.io/badge/SciPy-8CAAE6?style=flat&logo=scipy&logoColor=white)

Trabajos del curso **Teoría de Modelos y Simulación** (Bioingeniería UdeA): modelado de sistemas dinámicos fisiológicos e **identificación de sistemas** a partir de datos experimentales.

| Carpeta | Contenido |
|---|---|
| `identificacion_parametrica` | Identificación **paramétrica** (ARX/OE con `pysid`) e identificación de la **mecánica de un ventilador** (`identificacion_mecanica_Vent.ipynb`), con informe. |
| `identificacion_no_parametrica` | Respuesta al impulso por **mínimos cuadrados (LSE)** y **desconvolución**. |
| `talleres/01_python_cientifico` | NumPy, matrices, gráficas y análisis de datos. |
| `talleres/02_sistemas_dinamicos` | Sistemas de 1.º y 2.º orden con `solve_ivp`, incluyendo la **simulación del volumen pulmonar** en un sujeto sano y en uno con CPAP. |
| `talleres/03_identificacion` | Técnicas no paramétricas sobre datos reales. |

## 🚀 Uso
```bash
pip install numpy scipy pandas matplotlib scikit-learn pysid
```

---

Hecho por [Juan Esteban Artunduaga](https://github.com/JuanEstebanAG) · Bioingeniería, Universidad de Antioquia.
