# Modelo de emisión de llama: manganeso y potasio cerca de 403 a 405 nm

Modelo exploratorio. Da órdenes de magnitud para diseñar las pruebas de banco del [protocolo](../PROTOCOLO.md); no reemplaza ninguna medición.

Estima cuánto se lee el potasio como manganeso a través de un filtro, cuánto cuesta separarlos ajustando un espectro de red de difracción y cuánto sesga ese ajuste un error en la escala de longitudes de onda.

- **Datos.** Líneas de NIST, Handbook of Basic Atomic Spectroscopic Data (manganeso y potasio). Energías de ionización y masas atómicas de Wolfram ElementData.
- **Supuestos.** Emisión ópticamente delgada, poblaciones de Boltzmann e ionización de Saha. Llama de 1.900 a 2.300 K, densidad de electrones de 10⁹ a 10¹¹ por cm³, atomización del manganeso de 0,3 o 1. Filtros y perfil del instrumento gaussianos. No incluye el fondo de la llama, la autoabsorción a concentraciones altas ni la respuesta espectral de la cámara.
- **Archivos.** El cuaderno Jupyter `modelo_llama_mn_k.ipynb` genera las tres tablas y la figura: `k_crosstalk_scenarios.csv` (potasio leído como manganeso según filtro y escenario), `grating_separability.csv` (costo en ruido de separar manganeso y potasio según resolución), `grating_calibration_bias.csv` (sesgo del manganeso por error de calibración) y `mn_k_flame_model.png`.
- **Uso.** Abrir el cuaderno en Jupyter y ejecutar todas las celdas desde esta carpeta; necesita numpy, pandas y matplotlib. GitHub lo muestra con sus resultados ya calculados.

---

# Flame-emission model: manganese and potassium near 403 to 405 nm

Exploratory model. It gives orders of magnitude for designing the bench tests in the [protocol](../PROTOCOLO.md#en); it replaces no measurement.

It estimates how strongly potassium reads as manganese through a filter, the cost of separating them by fitting a diffraction-grating spectrum, and how much a wavelength-scale error biases that fit.

- **Data.** Lines from NIST, Handbook of Basic Atomic Spectroscopic Data (manganese and potassium). Ionisation energies and atomic masses from Wolfram ElementData.
- **Assumptions.** Optically thin emission, Boltzmann populations and Saha ionisation. Flame at 1,900 to 2,300 K, electron density 10⁹ to 10¹¹ per cm³, manganese atomisation 0.3 or 1. Gaussian filters and instrument profile. Flame background, self-absorption at high concentration and the camera's spectral response are not included.
- **Files.** The Jupyter notebook `modelo_llama_mn_k.ipynb` produces the three tables and the figure: `k_crosstalk_scenarios.csv` (potassium read as manganese by filter and scenario), `grating_separability.csv` (noise cost of separating manganese and potassium by resolution), `grating_calibration_bias.csv` (manganese bias from calibration error) and `mn_k_flame_model.png`.
- **Use.** Open the notebook in Jupyter and run all cells from this folder; it needs numpy, pandas and matplotlib. GitHub shows it with its results already computed.
