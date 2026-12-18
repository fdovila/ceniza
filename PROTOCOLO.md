<a id="es"></a>

**🇨🇱 Español** · [🇬🇧 English](#en)

# Ceniza: protocolo completo

*El derecho a saber qué hay en nuestra agua y nuestros alimentos. Versión científica y operativa; la versión para todo público está en [README.md](README.md). Ver también el [aviso legal](AVISO_LEGAL.md).*

17 dic 2026 · @favilar

> **En breve.** Cuando un río trae contaminantes, quienes comen lo que se riega con él no deberían esperar semanas para saber qué hay en su plato. Ceniza propone una red abierta de voluntarios, centros entrenados y laboratorios independientes que, tras una alerta, publica en pocos días un mapa verificable de metales en agua y verduras. Se mide con una llama pequeña y la cámara de un teléfono, con tiras de piscina, controles ciegos y confirmación en dos laboratorios independientes. Todo dato crudo es público y cada hipótesis dice de antemano cómo podría refutarse. El plomo, el cadmio y el mercurio van a laboratorio. Parte por el Mapocho bajo, y busca críticas y manos, sobre todo en química analítica, inorgánica, productos naturales, ciencias ambientales y minería: [Cómo sumarse](#cómo-sumarse).

## Resumen

Ceniza es una propuesta para que, ante una alerta de contaminación, cualquiera pueda saber en pocos días qué hay en el agua y en las verduras de su zona. Una red de voluntarios recoge muestras y lee el agua en su casa: manganeso en una llama pequeña filmada con el teléfono, cobre con una tira de piscina, además de pH y conductividad. Centros entrenados calcinan los alimentos y leen el panel completo en una llama. Laboratorios independientes confirman una submuestra aleatoria y cada muestra marcada. El primer mapa abierto se fija como meta en 72 horas; el primer simulacro debe demostrar que es posible.

Tres decisiones de diseño la definen:

- **Ningún resultado descansa en la confianza.** Cada lectura se puede recalcular a partir de imágenes crudas públicas. La exactitud se mide de forma continua con controles ciegos y con muestras divididas enviadas a dos laboratorios independientes.
- **El alimento se mide directamente**, no se infiere desde el agua. El rango típico de cada cultivo sale de los datos de la propia red, anclado a material de referencia certificado y a los niveles máximos del Codex.
- **Cada objetivo se asigna a la ruta que físicamente puede leerlo**, como muestra la tabla. A la llama no se le pide lo que no puede hacer.

| Objetivo | Ruta | Estado |
| --- | --- | --- |
| Manganeso en agua | Lectura en casa con llama a 403 nm, sin reactivos | Lectura directa. Hipótesis H-MN; la seguridad en casa es H-SAFE |
| Cobre en agua y en lixiviado de ceniza de hoja | Tira de cobre de piscina leída con foto del teléfono | Lectura directa. Hipótesis H-CU |
| Conductividad y pH | Lápiz de conductividad y tira de pH | Lectura directa |
| Sodio, calcio, estroncio, litio | Llama y cámara del teléfono, bandas visibles | Lectura directa |
| Potasio, boro, manganeso en ceniza de alimentos | Llama tras calcinar, con separación o conversión química; solo nivel centro | Lectura directa |
| Arsénico | Kit comercial de tiras sellado, leído con el teléfono en los centros, más cobre, litio y boro como indicadores indirectos | El modelo de indicadores es la hipótesis H-PROXY |
| Plomo, cadmio, mercurio | Confirmación de laboratorio | Sin ruta de llama visible por ahora. Una ruta de nivel ciudadano es un subproblema abierto |

Cada hipótesis se anota antes de medir, con lo que la refutaría y qué se haría entonces. Las decisiones abiertas antes del piloto están en Fases, necesidades y decisiones abiertas.

## Por qué ahora: los vertidos de Los Bronces al Mapocho

Entre fines de noviembre y comienzos de diciembre de 2026, según las fuentes de la tabla, el río de Santiago recibió descargas mineras. Ceniza no informa el estado del río en tiempo real. Lo que importa para los alimentos es que el agua del río, sin tratar, se usó para regar: los metales que traía pueden haberse acumulado en los cultivos, y esa acumulación no tiene ninguna medición pública. El 4 de diciembre de 2026 se midió manganeso hasta 94 veces sobre el límite de riego de la norma chilena NCh 1333. Según El Desconcierto, una señal de contaminación en el mismo río en junio de 2025 no llevó a la SMA a abrir un procedimiento.

| Fecha | Hecho |
| --- | --- |
| 14 dic 2026 | El gerente general de Los Bronces dijo al Senado que las descargas siguieron a un evento climático sin precedente en 46 años de registros del sitio ([Emol](https://www.emol.com/noticias/Economia/2026/12/14/1219956/anglo-american-bronces-sma-senado.html)). La Superintendencia del Medio Ambiente (SMA) esperaba informar sus conclusiones la semana siguiente |
| 13–14 dic 2026 | Monitoreo oficial de la Dirección General de Aguas (DGA) en Los Almendros, Lo Barnechea: el manganeso subió de 4,07 a 10,86 mg/L. El manganeso y el cobre superaron los límites de riego en unas 54 y 34 veces, y el cadmio (0,011 mg/L) en un 10 % ([Escuela de Salud Pública, U. de Chile](https://saludpublica.uchile.cl/noticias/248580/contaminacion-en-el-mapocho-riesgos-sanitarios-y-agricolas-por-metales)) |
| 8 dic 2026 | La SMA verificó que la descarga al río San Francisco se había detenido ([The Clinic](https://www.theclinic.cl/2026/12/08/superintendencia-del-medio-ambiente-asegura-que-los-bronces-detuvo-su-descarga-de-aguas-contaminadas-al-rio-mapocho/)) |
| 4 dic 2026 | Un estudio encargado por el gobierno regional de Santiago midió manganeso de 18,8 mg/L en El Arrayán y 14,4 mg/L en el Parque de la Familia, frente a un límite de riego de 0,2 mg/L. Advirtió daño a cultivos sensibles ([T13](https://www.t13.cl/noticia/nacional/informe-del-gobierno-santiago-concluye-agua-del-rio-mapocho-no-era-apta-para-ri-15-12-2026)) |
| 27 nov–6 dic 2026 | Según G5 Noticias, vecinos estiman que se descargaron al río San Francisco unos 240 millones de litros de solución, a partir de las cifras de la propia empresa. Familias de Camino a Farellones dependen de pozos privados cuya contaminación no se ha descartado ([G5 Noticias](https://g5noticias.cl/2026/12/12/contaminacion-del-rio-mapocho-vecinos-de-la-cuenca-denuncian-a-anglo-american-ante-la-sma-y-solicitan-suspender-instalaciones-de-los-bronces/)) |
| 1–2 dic 2026 | Seis de ocho plantas de agua potable que abastecen a Lo Barnechea, Vitacura y Las Condes dejaron de captar del río. La SMA ordenó medidas urgentes ([Emol](https://www.emol.com/noticias/Economia/2026/12/14/1219956/anglo-american-bronces-sma-senado.html)) |
| 25 nov 2026 | Un corte de energía detuvo las bombas que contenían solución ácida de proceso, que rebasó hacia el río San Francisco, afluente del Mapocho ([Emol](https://www.emol.com/noticias/Economia/2026/12/02/1218896/sma-anglo-american-aguas.html)) |
| Jun 2025 | Según El Desconcierto, la Dirección General de Aguas (DGA) halló cobre, manganeso, arsénico, hierro, aluminio y sulfato sobre la norma en el Mapocho y el San Francisco. Cerró su proceso sin nombrar a un responsable y envió los antecedentes a la SMA, que no abrió ningún procedimiento ([El Desconcierto](https://eldesconcierto.cl/medio-ambiente/contaminacion-del-mapocho-metales-2025-quedo-investigar-informe-dga-apuntaba-los-bronces-n5464777)) |

La académica de epidemiología María Teresa Muñoz Quezada, de la Escuela de Salud Pública de la Universidad de Chile, recuerda que esas cifras corresponden a agua sin tratar y que por sí solas no demuestran que la población haya estado expuesta por el agua potable o por los alimentos. Agrega que «esta incertidumbre no justifica postergar las medidas de prevención». Sobre los efectos, indica que el manganeso y el cadmio durante la gestación y la niñez alteran el neurodesarrollo; que el manganeso, con exposición prolongada en adultos, puede causar trastornos motores similares a los del Parkinson; y que el cadmio se asocia con daño renal, hipertensión, enfermedad cardiovascular y ciertos cánceres. Como los metales no se degradan y persisten décadas, el riego favorece su absorción en hortalizas y frutas. «Un alimento de apariencia saludable no garantiza que esté libre de contaminación», dice, y por eso pide evaluar los suelos y los cultivos de las zonas regadas con agua de la cuenca ([Escuela de Salud Pública, U. de Chile, 16 dic 2026](https://saludpublica.uchile.cl/noticias/248580/contaminacion-en-el-mapocho-riesgos-sanitarios-y-agricolas-por-metales)). Esa incertidumbre es la que Ceniza propone reducir con mediciones.

Aguas Andinas declara que el agua potable que distribuye cumple las normas sanitarias, porque el manganeso elevado se midió en el río y no en el agua tratada. Los vecinos han pedido monitoreo ambiental independiente con resultados públicos diarios y una investigación de las aguas subterráneas ([The Clinic](https://theclinic.cl/2026/12/11/contaminacion-del-rio-mapocho-vecinos-denuncian-a-anglo-american-ante-la-sma-y-solicitan-suspender-instalaciones-de-los-bronces)).

La ventana de reacción de 72 horas para este evento ya pasó. Hay una segunda ventana abierta: los cultivos regados con agua del Mapocho desde fines de noviembre están acumulando manganeso, y diciembre es la temporada alta de riego.

## Principio de diseño: la verificación reemplaza a la confianza

La red no toma ninguna medición por confianza, la propia incluida. Los datos oficiales, el automonitoreo de las empresas y las lecturas de Ceniza se tratan por igual como afirmaciones que deben contrastarse con evidencia cruda y replicación independiente.

- **La evidencia cruda es pública.** Cada lectura enlaza a su video de llama sin procesar, a la foto de su muestra y a los controles de su lote, sin metadatos ni datos de ubicación.
- **La exactitud se mide, no se afirma.** En cada lote de cada centro se corren controles ciegos y material de referencia certificado. Una submuestra aleatoria va a dos laboratorios independientes.
- **El análisis se fija de antemano.** Las hipótesis, los umbrales y el código se publican antes de leer los datos.
- **Los conjuntos de datos oficiales se grafican junto a los de la red, como una fuente más.** Se publican tanto el acuerdo como el desacuerdo; ningún lado zanja una discrepancia por autoridad.

Los mismos controles se aplican a la propia red, porque un grupo de voluntarios también puede equivocarse o ser capturado.

El modelo tiene un precedente. Safecast fue creada por voluntarios tras el accidente de Fukushima en 2011 y construyó un conjunto abierto de datos de radiación. Una comparación posterior con el levantamiento aéreo de los gobiernos de Estados Unidos y Japón encontró patrones espaciales similares y correlaciones estadísticamente significativas donde ambos se solapaban ([Hultquist y Cervone 2018](https://pure.psu.edu/en/publications/citizen-monitoring-during-hazards-validation-of-fukushima-radiati/)). Ceniza aplica ese modelo a una medición más difícil: química húmeda y emisión de llama en lugar de un contador de radiación.

## Ethos y telos

Ceniza existe para que cualquier persona pueda saber, en días, qué hay en el agua y los alimentos que la rodean. Mide, publica y explica lo que mide. Lo que se haga con esa información lo deciden las personas y las instituciones.

**Telos, por horizonte**

| Horizonte | Meta | Se mide por |
| --- | --- | --- |
| Piloto, Mapocho bajo | Un mapa abierto y verificado de manganeso y cobre en agua de riego, pozos y cultivos de hoja río abajo de Los Bronces | Muestras por celda del mapa; días desde el llamado hasta los datos públicos; concordancia con los laboratorios |
| Red permanente | Una red entrenada y de guardia en cada cuenca con una fuente conocida, con rangos de referencia por cultivo | Días desde el detonante hasta el primer mapa; cuencas cubiertas; simulacros aprobados |
| Científico | Datos ciudadanos lo bastante sólidos para que cualquier institución pueda usarlos | Concordancia sostenida con laboratorios acreditados; datos citados o reanalizados por terceros; métodos publicados y revisados por pares |

**Ethos**

1. **Derecho a saber.** Los datos sobre lo que la gente bebe y come les pertenecen. Tres científicos que escribieron sobre el Mapocho pidieron un «Protocolo del Derecho a Saber» para cualquier emergencia química, con datos públicos en 24 horas ([El Ciudadano](https://www.elciudadano.com/?p=1185484)). Ceniza se aplica esa regla a sí misma: lecturas crudas en 24 horas, cada una con su nivel y su intervalo de error. Una celda del mapa pasa a «fuera del rango típico» cuando reúne el número de muestras independientes concordantes, de voluntarios no relacionados, que fija el registro previo; mientras no lo reúne, muestra las lecturas con su error, sin rótulo. La confirmación de laboratorio se agrega cuando llega.
2. **Verificar, no confiar.** La regla rige para empresas, agencias y la propia red, mediante controles ciegos, muestras divididas y evidencia cruda pública.
3. **Atacar cada hipótesis.** Cada afirmación tiene una prueba que podría fallar. Un mapa limpio es un resultado y se publica con la misma prominencia que una alarma.
4. **Las mismas reglas para todos.** Toda empresa, agencia, municipio y partido recibe el mismo trato. Ceniza no apoya a ningún candidato ni partido, y entrega los mismos datos a la misma hora a todos.
5. **No hacer daño.** Sin nombres de productores, puestos ni hogares. Palabras de tamizaje, no veredictos. Las correcciones se publican con tanta fuerza como el original.
6. **Los participantes son coautores.** Los voluntarios reciben primero y en privado su propio resultado, se les reconoce en cada conjunto de datos con el nombre o seudónimo que elijan, o solo con su código si lo prefieren, y pueden retirar sus muestras.
7. **Independencia antes que dinero.** Las reglas de financiamiento están en Aliados y conflictos de interés.
8. **Abierto por defecto.** Los datos, el código y el método de medición son abiertos.
9. **La exposición es el evento.** El daño de los neurotóxicos y los carcinógenos se acumula antes de manifestarse, por lo que Ceniza registra la exposición como el evento que importa y nunca trata la ausencia de síntomas como ausencia de daño.

## Método de medición

Un mismo lector sirve a dos rutas de muestra: el residuo seco del agua y la ceniza de alimentos. Ambas terminan como unos pocos mililitros de solución ácida rociada en una llama de gas y filmada con un teléfono a través de filtros pasabanda o una red de difracción.

Las piezas existen por separado. Un fotómetro de llama construido por estudiantes leyó litio a partir de fotografías de teléfono con menos de 8 % de error relativo ([Kulkarni et al. 2023](https://doi.org/10.1021/acs.jchemed.3c00720)). La fotometría de llama con instrumentos armados por docentes ya se enseña en laboratorios de pregrado ([Smith y Myers 2026](https://doi.org/10.1021/acs.jchemed.5c01550)), y hay una reseña de la medición química con imágenes de teléfono, cámara y escáner ([García Ramos et al. 2025](https://doi.org/10.1021/acsomega.5c05125)). Una llama más liviana alimentada por un nebulizador ultrasónico cosmético midió potasio hasta 0,61 µM, usando la razón respecto de un estándar de cesio agregado para cancelar la variación del rocío y de la llama. Necesitó una cámara infrarroja externa, porque las líneas principales del potasio quedan fuera del visible ([Dou et al. 2026](https://pubs.rsc.org/en/content/articlepdf/2026/nj/d6nj01549b)). Ceniza agrega la química que lleva la señal a bandas que un teléfono sin modificar puede ver, y la ruta directa de alimentos.

La ruta es la rama F6 de la lluvia de ideas de métodos: pretratamiento químico para que la señal caiga en el rango visible. La rama F4, arsénico convertido en gas arsina, se usa solo dentro de un kit comercial de tiras sellado. Las ramas F2 (rampa térmica filmada con cámara espectral) y F3 (chispa láser sobre una gota seca) son vías de mejora para los elementos que una llama no puede excitar.

**Kit casero para agua**

En las concentraciones halladas en el Mapocho, el nivel casa lee el agua directamente, sin ácidos ni solventes.

| Ítem | Lee | Fuente ciudadana |
| --- | --- | --- |
| Llama de butano alimentada por un nebulizador ultrasónico o de malla vibrante, filmada con teléfono a través de un filtro centrado cerca de 403 nm, o de uno ancho, de 5 a 10 nm | Manganeso a 403 nm | Ferreterías y tiendas de belleza; filtro por internet. Ejemplo de categoría: nebulizador portátil recargable de malla vibrante, aún sin probar con la llama. Ceniza no tiene relación comercial con fabricantes ni tiendas. |
| Tira de cobre para piscina, fotografiada junto a una carta de colores dentro de una caja con luz fija | Cobre, de 0 a 0,5 mg/L en pasos | Tiendas de piscinas. Las tiras leen cobre de 0 a 0,5 mg/L en cuatro pasos de color ([Water TechniX](https://mrpoolman.com.au/pages/pool-water-copper-and-metal-testing)) |
| Lápiz de conductividad | Sales disueltas totales | Ferreterías y tiendas de acuarismo |
| Tira de pH | Acidez de la descarga | Farmacias y tiendas de piscinas |
| Fertilizante micronutriente de sulfato de manganeso, pesado en una pesa de joyero de 0,01 g | Patrones de calibración de manganeso | Proveedores agrícolas |

Un multímetro de laboratorio estándar no es un medidor de conductividad. Su rango de resistencia en corriente continua polariza los electrodos en el agua y deriva, por lo que el kit usa un lápiz de conductividad, que mide con corriente alterna.

El manganeso y el potasio comparten la banda de 403 a 405 nm. Por eso cada lectura casera se toma como una diferencia respecto de agua de un afluente no afectado de la misma cuenca, más patrones de manganeso preparados en esa misma agua. Esa diferencia cancela el potasio solo si el afluente y el río traen cantidades parecidas. En el banco se comprueba agregando potasio a un blanco y midiendo cuánto sube la señal a 405 nm.

El nebulizador es la pieza menos probada del kit. Los de malla vibrante, como el del ejemplo, se tapan con partículas y cambian el tamaño de gota cuando el agua trae sedimento. Por eso el agua se cuela con un filtro de café antes de la llama, y la lectura casera mide el manganeso disuelto, no el total. El laboratorio recibe esa misma agua colada, para compararla con la lectura de llama, y una porción sin colar y acidificada, para el total. Como el disuelto nunca supera al total, una lectura casera sobre el límite también lo es para el total; una lectura bajo el límite no lo descarta. En el banco se mide el caudal del nebulizador en mL/min y se le pasa agua colada del río: si la señal de un patrón varía más de 20 % a lo largo de 10 muestras, o si el nebulizador se tapa antes de 5, se reemplaza por uno ultrasónico de disco piezoeléctrico.

**Pruebas de banco de la lectura de manganeso**

El manganeso emite a 403,08, 403,31 y 403,45 nm, con una línea más débil a 404,14 nm, y el potasio a 404,41 y 404,72 nm ([NIST, manganeso](https://physics.nist.gov/PhysRefData/Handbook/Tables/manganesetable2_a.htm); [NIST, potasio](https://physics.nist.gov/PhysRefData/Handbook/Tables/potassiumtable2_a.htm)). El par más cercano queda a menos de 1 nm, y un filtro de este rango deja pasar todas estas líneas sumadas. Un [modelo de emisión de llama](modelo/) hecho para esta propuesta, con estas líneas, ionización de Saha y poblaciones de Boltzmann entre 1.900 y 2.300 K, da los órdenes de magnitud que el banco debe confirmar. Un filtro de línea láser de 405 nm y 1 nm de ancho es la peor elección: deja el manganeso en su borde y el potasio en su centro, y 1 mg/L de K se lee como unos 100 mg/L de Mn (mediana del modelo). Con un filtro de 10 nm de ancho, 1 mg/L de K se lee como unos 0,085 mg/L de Mn (mediana; entre 0,0013 y 0,37 según temperatura, ionización y atomización). Un filtro centrado cerca de 403 nm y de 2 nm de ancho baja esa cifra a unos 0,017 mg/L. El filtro se compra con su curva de transmisión, y el banco la mide. Antes de cualquier llamado, el banco mide cuatro cosas:

- **Cruce con potasio.** Se leen patrones de cloruro de potasio (0, 1, 5 y 20 mg/L de K, de fertilizante potásico o sal baja en sodio) y patrones de manganeso por el mismo filtro, lo que da la señal de cada uno por mg/L. Las opciones se prueban en orden, y se pasa a la siguiente solo si la anterior falla:
  - K-1. Basta la diferencia respecto del afluente, nivel por nivel: para el nivel de 2 mg/L, si el aporte del potasio, a la mayor diferencia de K medida entre el río y el afluente, queda bajo 0,2 mg/L de manganeso; para el nivel de 0,2 mg/L, si queda bajo 0,02 mg/L. Con el filtro de 10 nm, el modelo pone esos límites en diferencias de K de unos 2,4 y 0,24 mg/L, así que K-1 serviría para 2 mg/L y difícilmente para 0,2. Un nivel que falla pasa a K-2 o K-3 sin arrastrar al otro.
  - K-2. Corrección de dos elementos: el potasio se mide aparte, con kit o en laboratorio, y se resta su aporte, porque las señales se suman ([Kulkarni et al. 2024](https://doi.org/10.1021/acs.jchemed.4c00386)). El potasio también puede medirse en la misma llama por sus líneas de 766 y 770 nm, que el modelo pone unas 100.000 veces más brillantes que las de 404 nm, con una cámara sin filtro infrarrojo ([Dou et al. 2026](https://pubs.rsc.org/en/content/articlepdf/2026/nj/d6nj01549b)).
  - K-3. Espectro con red de difracción, ajustando a la vez las formas del manganeso y del potasio. El ajuste las separa aunque las líneas se superpongan: según el modelo, separar el potasio sube el ruido del manganeso solo 1,07 veces a 1 nm de resolución y 1,15 veces a 1,5 nm. Lo que limita es la calibración de la escala de longitudes de onda: a 1 nm de resolución, un error de 0,1 nm sesga el manganeso en 5,9 %, y uno de 0,05 nm en 3,1 %. La escala y la forma del instrumento se calibran en cada sesión con el doblete del sodio, a 588,99 y 589,59 nm, que da la sal de mesa en la llama ([NIST, sodio](https://physics.nist.gov/PhysRefData/Handbook/Tables/sodiumtable2_a.htm)), y con las propias líneas del potasio. La red sirve si recupera el manganeso con un error menor de 10 % en patrones mezclados de manganeso y potasio. La línea de manganeso de 404,14 nm aporta menos de 0,01 % de su emisión a estas temperaturas y no entra en el ajuste.
  - K-4. Separación con flóculo de hierro en el centro: el manganeso va al flóculo y el potasio queda en el líquido (paso F6a).
  - K-5. Solo laboratorio.
- **Montaje de la red.** Lámina de red de difracción de 1.000 líneas/mm, una lente condensadora que forma la imagen de la llama sobre una rendija alta, y opcionalmente una hilera de fibras ópticas delgadas que hace de rendija lejos del calor. Basta una resolución de 1 a 1,5 nm, con una rendija de unos 110 a 160 µm a 100 mm de la red, o el doble a 200 mm. Un trozo de DVD sirve, pero sus pistas son curvas, y un Blu-ray no da primer orden a 404 nm con luz de frente. La altura de la rendija no empeora la resolución, y sumar sus filas de píxeles sube la señal.
- **Esfera integradora contra el parpadeo.** La llama queda afuera y su luz entra por un puerto. Una esfera casera de 50 mm deja la salida unas 5 a 10 veces más tenue que la imagen directa de la llama, así que se mantiene solo si, en la misma grabación de 5 minutos de un patrón que se usa para la desviación de Allan, la dispersión entre cuadros baja más que la señal.
- **Largo de la grabación.** Promediar N cuadros baja el ruido aleatorio en raíz de N, pero no la deriva ni los errores sistemáticos. Se graba un patrón durante 5 minutos y se calcula la desviación de Allan: el largo de grabación es su mínimo, sin otro tope que el volumen de muestra disponible, y H-SAFE se prueba con la sesión más larga que ese largo implique. Si el mínimo cae antes de 10 s, domina la deriva, y lo que se corrige es el quemador o el nebulizador.

La ruta de alimentos y todo el trabajo con ácidos quedan en los centros.

**Ruta del agua**

- **WATER-1.** Recoger 1 L del río, de un canal o de un pozo privado. Registrar el pH con una tira y la conductividad con un lápiz.
- **WATER-2.** En casa: colar el agua con un filtro de café y leer el manganeso en la llama y el cobre con una tira de piscina, cada uno contra un blanco y patrones. La llama se usa en casa recién cuando H-SAFE pasa su etapa en los centros. Detenerse aquí para el primer mapa.
- **WATER-3.** En el centro, para niveles traza: dividir la muestra con reactivos de tienda (paso F6a). El fertilizante de sulfato de hierro(II) y el peróxido de hidrógeno forman un flóculo de hidróxido de hierro; el amoníaco doméstico sube el pH sin agregar sodio. El flóculo arrastra arsénico, plomo, manganeso y molibdeno de un litro a unos pocos mililitros. El sodio, potasio, calcio, estroncio, boro, litio y cobre quedan en el líquido.
- **WATER-4.** En el centro: redisolver el flóculo en ácido clorhídrico diluido. Leer ambas fracciones en la llama y correr la tira de arsénico sobre la fracción del flóculo.

**Ruta de alimentos**

- **FOOD-1.** Tomar 400 g de hoja fresca y dividirla en una mitad sin lavar y otra lavada con agua limpia. La diferencia entre ambas separa el polvo depositado sobre la hoja del metal absorbido por las raíces.
- **FOOD-2.** Secar cada mitad y pesarla. 200 g de lechuga fresca dan unos 10 g secos, suponiendo 95 % de agua.
- **FOOD-3.** Calcinar en el centro con un coadyuvante de magnesio, que retiene el arsénico en la ceniza. El estándar de laboratorio es nitrato de magnesio en una mufla a 500 °C, que recuperó 91–98 % del arsénico agregado a material de referencia de hojas de huerto ([Leblanc y Jackson 1973](https://scilit.com/publications/de92f8d40b3770251ac1d5030cae1447)). Una versión de tienda, leche de magnesia y un quemador de gas, es la hipótesis H-ASH.
- **FOOD-4.** Lixiviar la ceniza en 5 mL de ácido clorhídrico diluido y filtrar.
- **FOOD-5.** Leer el lixiviado en la llama y correr la tira de arsénico sobre él. Aplicar la separación F6a solo cuando se quiera manganeso.

**Qué lee el teléfono**

| Banda (nm) | Lee | Nota |
| --- | --- | --- |
| 589 | Sodio | Se suprime con un filtro de muesca o azul cobalto al leer sus vecinos |
| 554 y 622 | Calcio, como bandas de hidróxido | Referencia interna para lecturas por razón en alimentos |
| 461, y 606 a 682 | Estroncio | Línea atómica y bandas de hidróxido |
| 671 | Litio | Indicador de agua volcánica o geotermal |
| 518 a 548 | Boro, tras conversión a borato de metilo | Solo nivel centro, porque usa metanol |
| 428 a 452 | Cobre, como cloruro de cobre | Canal metálico directo principal |
| 404 | Potasio en muestras sin separar, manganeso en la fracción del flóculo | Un filtro centrado cerca de 403 nm, o uno ancho, cubre ambos |
| Color de la tira | Arsénico | Kit sellado, fotografiado con luz fija |

En ceniza vegetal sin separar se espera que la banda de 404 nm lea potasio. Su línea de 404,4 nm requiere la misma energía de excitación que el manganeso a 403,1 nm, y la hoja de referencia contiene 382 veces más potasio que manganeso en masa. Eso da una lectura de potasio en el visible sin modificar el teléfono.

La captura es video RAW con exposición, sensibilidad y balance de blancos fijos. Cada lote abre y cierra con un blanco y un patrón. Las lecturas se informan como razones respecto de una referencia interna, lo que cancela la variación del rocío y de la llama.

**Balance de masa de una muestra de alimento**

La tabla toma hoja de espinaca certificada (NIST SRM 1570a) como sustituto de hoja limpia, con 10 g de masa seca, 5 mL de lixiviado y una reacción de tira de 50 mL.

| Elemento | En la muestra | En el lector | Lector |
| --- | --- | --- | --- |
| Cobre | 122 µg | 24 mg/L | Llama, bandas de cloruro de cobre. Límite por medir en banco (H-CU) |
| Manganeso | 760 µg | 152 mg/L | Llama a 403 nm tras la separación |
| Estroncio | 555 µg | 111 mg/L | Llama |
| Boro | 377 µg | 75 mg/L | Llama tras la conversión |
| Potasio, sodio, calcio | 290, 182 y 153 mg | 58,0, 36,4 y 30,5 g/L | Llama, tras dilución |
| Arsénico, hoja limpia | 0,68 µg | 13,6 µg/L | Tira y teléfono. Límite de 9,2 µg/L en laboratorio, 21,9 µg/L en terreno |
| Arsénico, 2,7 veces la hoja limpia | 1,84 µg | 36,7 µg/L | Tira y teléfono. Sobre ambos límites |
| Arsénico, 8,2 veces la hoja limpia | 5,58 µg | 111,5 µg/L | Tira y teléfono. Sobre ambos límites |
| Plomo en el límite del Codex para hortalizas de hoja | 60 µg | 12 mg/L | Sin lector de llama visible |

Los valores certificados provienen del [certificado del NIST](https://tsapps.nist.gov/srmext/certificates/1570A.pdf). Los límites de la tira son los de un kit comercial fotografiado con teléfono y comparado con ICP-MS ([Haque et al. 2017](https://pmc.ncbi.nlm.nih.gov/articles/PMC5773362)). Los múltiplos de 2,7 y 8,2 son los aumentos de arsénico informados para lechuga cultivada cerca de fundiciones chilenas de cobre, respecto de lechuga de control ([Agronomy 2022, 12, 221](https://www.mdpi.com/2073-4395/12/1/221/htm)).

Una muestra de 10 g secos ubica a la hoja limpia entre el límite de laboratorio y el de terreno, y a los casos contaminados publicados por sobre ambos. Alcanzar el límite de terreno con hoja limpia requiere 16,1 g secos.

El plomo no tiene lector de llama visible. Su línea visible utilizable, a 405,8 nm, parte de un nivel 4,4 eV sobre el basal. A una temperatura de llama supuesta de 2.200 K, su factor de excitación es cerca de una milésima del del manganeso a 403 nm. El manganeso queda a unos 2,5 nm y pesa unas 13 veces más que el plomo incluso cuando este está en el límite del Codex. El cadmio y el mercurio no tienen línea visible que una llama de gas pueda excitar, y el mercurio se pierde al calcinar. Estos tres van a confirmación de laboratorio.

## Rangos de referencia: la señal típica de cada cultivo

Una lectura se juzga contra el rango de lecturas de muestras de referencia del mismo cultivo y estado de lavado, no contra un solo número. Es el método de intervalos de referencia de la medicina de laboratorio aplicado a las verduras.

- **Definición.** Para cada cultivo y canal, el intervalo de referencia es el 95 % central de las lecturas de referencia, delimitado por los percentiles 2,5 y 97,5.
- **Tamaño de muestra.** La práctica de los laboratorios clínicos pide al menos 120 individuos de referencia por partición, el número necesario para poner intervalos de confianza de 90 % a esos límites. Por debajo de 120 sirven los métodos robustos o de remuestreo ([Schnabl, Chan y Adeli 2008, sobre la práctica CLSI](https://pmc.ncbi.nlm.nih.gov/articles/PMC4975206)).
- **Particiones.** Cultivo, lavado o sin lavar, y cuenca. Cada partición necesita su propio conjunto de referencia.
- **Puntuación.** Cada lectura se expresa como su distancia a la mediana de la partición en desviaciones estándar robustas. El mapa muestra ese puntaje y su nivel, no una concentración.
- **Provisorio, luego directo.** Mientras no lleguen resultados de laboratorio, el rango sale de todas las muestras de la multitud, recortando los valores atípicos. Pasa a ser un intervalo de referencia directo cuando existen 120 muestras de referencia confirmadas por laboratorio para la partición.

Un rango construido con los datos de la propia multitud describe lo que es típico, que no es lo mismo que lo que es seguro. Si toda un área de abastecimiento está contaminada, su rango se mueve con ella. Tres anclas lo impiden.

| Ancla | Qué fija | Valores |
| --- | --- | --- |
| Hoja de referencia certificada en cada lote de cada centro | La escala del lector, de modo que los rangos de distintos centros y fechas sean comparables | NIST SRM 1570a, masa seca: cobre 12,22, manganeso 76,0, arsénico 0,068, cadmio 2,876 mg/kg |
| Niveles máximos del Codex | Un techo externo donde existe | Peso fresco. Plomo: hoja 0,3 (no espinaca), raíces y tubérculos 0,1, frutos 0,05 mg/kg. Cadmio: hoja 0,2, raíces y tubérculos 0,1, frutos 0,05 mg/kg (no tomate) |
| Conjunto de referencia confirmado por laboratorio | Qué muestras de la multitud cuentan como referencia | Solo entran al conjunto de referencia las muestras cuyo resultado de laboratorio está bajo los techos |

Los valores del Codex provienen de la [Norma general para los contaminantes y las toxinas presentes en los alimentos y piensos, CXS 193-1995](https://www.mhlw.go.jp/content/11121000/001177115.pdf). Esa norma no fija nivel máximo de arsénico para ninguna verdura ni fruta. Para el arsénico, el techo es entonces el límite superior de referencia de las muestras confirmadas por laboratorio de cuencas sin aporte de fundiciones ni volcánico, y el mapa declara esa elección.

## Red de reacción rápida

Una reacción va de la alerta al mapa público a través de tres niveles de participantes, cada uno limitado a lo que puede hacer de forma segura y verificable.

*Diagrama: De la alarma a un mapa público verificado en 28 días (flujo de reacción · 6 etapas, 3 niveles)*

Los controles ciegos entran en los niveles de centro y de laboratorio. El mapa rotula cada lectura según el nivel que la produjo.

| Nivel | Quién | Hace | No hace |
| --- | --- | --- | --- |
| Casa | Adultos con teléfono | Recoge y rotula muestras; lee pH, conductividad, cobre con tira de piscina y, tras capacitación, manganeso en una llama pequeña bajo las reglas de llama casera | Usar ácidos, solventes o metanol; calcinar alimentos; trabajar con niños en la pieza |
| Centro | Adultos y estudiantes entrenados, en colegios, grupos universitarios y espacios makers. Los estudiantes trabajan siempre capacitados y supervisados por una persona con competencia técnica, que responde por la sesión, y con el equipo y los elementos de protección personal que pide cada paso. | Calcina alimentos, divide muestras, lee el panel completo de llama y la tira de arsénico en un equipo estándar; corre los controles del lote | Ver de dónde viene una muestra; publicar resultados |
| Laboratorio | Dos laboratorios acreditados independientes en Chile, con laboratorios universitarios como candidatos; uno en otro país hace más robusto el diseño | ICP-MS sobre una submuestra aleatoria y sobre cada muestra marcada | Saber qué muestras están marcadas o duplicadas |

**Etapas y metas**

Los tiempos son metas de diseño, puestas a prueba por la hipótesis H-SPEED.

- **En espera.** Los centros corren controles cada mes. El muestreo de rutina construye los rangos de referencia, porque una reacción es tan buena como la línea de base con que se compara.
- **Alerta.** Un reporte de incidente (un derrame, una falla de fundición, una inundación) o un conjunto de reportes ciudadanos independientes. Quien organice la reacción la activa solo si al menos dos de tres personas que la coordinan coinciden, y publica el motivo junto con su nombre o el de su organización.
- **Llamado, dentro de 6 horas.** Una publicación por plataforma con el área, los cultivos o fuentes de agua buscados, el número de muestras por celda del mapa y los puntos de acopio. La misma tarjeta de protocolo fijada cada vez.
- **Recolección, dentro de 72 horas.** Cada muestra recibe un código desde un formulario web. El código, no un nombre, la acompaña.
- **Primer mapa, a las 72 horas.** Cobertura de muestras, más pH y conductividad del agua.
- **Lecturas de centro, al día 7.** Canales de llama y tiras de arsénico, puntuados contra el rango de referencia.
- **Confirmación de laboratorio, al día 28.** Dos laboratorios, ciegos respecto de qué muestras están marcadas.
- **Cierre.** Un informe público breve, que incluye lo que la reacción no logró medir.

**Reglas de redes sociales**

- Quien difunda una reacción lo hace desde sus propias cuentas. El mapa y los datos viven en una página web abierta, no en las plataformas.
- Ninguna publicación lleva un resultado que no esté en el mapa con su evidencia cruda.
- Los grupos de mensajería coordinan solo centros y puntos de acopio.
- Las correcciones se publican con la misma prominencia que el original.

## Arquitectura de confianza

Cada forma en que el resultado podría ser erróneo o torcido tiene un control que un tercero puede verificar.

| Falla | Control | Qué puede verificar cualquiera |
| --- | --- | --- |
| Un lector deriva o está mal construido | Cada lote de centro contiene un blanco, un control fortificado y hoja de referencia certificada. Un lote fuera de tolerancia se rechaza completo | Los valores de control de cada lote |
| Un voluntario rotula mal o inventa una muestra | Muestras codificadas, una foto con el código en la recolección y muestreo duplicado de cada celda del mapa por voluntarios no relacionados | Las fotos y la concordancia de duplicados por celda |
| Un centro favorece un resultado | Los centros ven solo códigos. Una parte de cada lote son duplicados ciegos y hoja de referencia ciega | La concordancia de duplicados ciegos por centro |
| Quienes coordinan una reacción orientan el análisis | Las hipótesis, los umbrales y el código se publican antes de leer los datos | El registro previo fechado y el código |
| Un laboratorio se equivoca o es presionado | Las muestras divididas van a dos laboratorios independientes, con duplicados ciegos y hoja de referencia entre ellas | La concordancia entre los laboratorios |
| Los datos se alteran después | Registro público de solo agregado con un hash criptográfico de cada archivo. El registro guarda huellas, no imágenes ni ubicaciones; si un participante retira su muestra, se borran sus archivos y su huella queda marcada como retirada | Los hashes |
| Un financista da forma al trabajo | Las reglas de financiamiento de Aliados y conflictos de interés. La lista completa de financistas es pública | La lista |
| Los datos oficiales discrepan | Ambos se grafican lado a lado, y la discrepancia se marca para remuestreo independiente | Ambos conjuntos de datos |

Los datos, las imágenes crudas y el código de análisis son públicos.

## Uso institucional de los datos

Ceniza mide y comunica lo que mide. Su objetivo no sale del marco técnico: no presenta denuncias, demandas ni propuestas de ley, no hace campañas y no representa a nadie. Es el derecho a saber puesto en práctica, ciencia hecha por la gente y para la gente. Los datos se publican a la misma hora para todos: el público, los reguladores, los municipios, las organizaciones y la empresa. Cada cual decide qué hacer con ellos.

*Diagrama: Todos reciben el mismo registro público a la misma hora (una sola publicación, ningún acceso previo)*

**Reglas**

- Ninguna persona ni organización, colaboradora o no, recibe datos antes de su publicación.
- La medición nunca elige sitios ni adelanta o retrasa una publicación por razones legales, políticas o comerciales.
- Las organizaciones asociadas o colaboradoras pueden usar los datos públicos en sus propias acciones, bajo su propia responsabilidad. No hablan en nombre de Ceniza, y Ceniza no habla en nombre de ellas.
- Los integrantes de Ceniza pueden explicar el método a cualquier parte que lo pida, incluida la empresa, y declarar sobre él cuando un tribunal o una fiscalía lo requiera.

**Cómo pueden usar los datos otras instituciones**

| Quién | Para qué pueden servir los datos |
| --- | --- |
| Regulador ambiental (SMA) y servicios públicos | Orientar dónde fiscalizar y monitorear. El monitoreo de cumplimiento sigue a cargo de entidades técnicas autorizadas por la SMA (ETFA) ([SMA](https://entidadestecnicas.sma.gob.cl/Files/documentos/Preguntas%20frecuentes%20ETFA-IA.%20v.08docx.pdf)) |
| Autoridades de salud y municipios | Priorizar su propio muestreo oficial e informar a los vecinos |
| Tribunales y fiscalías | Muestras de prueba con cadena de custodia, si las solicitan |
| Investigadores | Datos e imágenes crudas para reanalizar |
| ONG, organizaciones vecinales y regantes | Información pública para sus propias decisiones |
| Legisladores | Evidencia técnica para discutir normas de monitoreo |

El acceso a la información ambiental tiene respaldo en la ley chilena, con la Ley 20.285 y el Acuerdo de Escazú, del que Chile es parte desde el 11 de septiembre de 2022 ([Ministerio del Medio Ambiente](https://mma.gob.cl/wp-content/uploads/2024/01/Escazu_Cuadernillo.pdf)). Ceniza publica sus datos con ese mismo criterio.

**Estándar de evidencia y cadena de custodia**

- Dos clases de muestra. Las de tamizaje las recoge cualquier voluntario, sirven para el mapa y no se usan como prueba. Las de prueba las recoge una persona capacitada de un centro, con un testigo, y el formulario de cadena de custodia se llena en el lugar y en el momento, no después: código, hora, coordenadas, foto del punto, número de sello y firma de ambos. Cada traspaso hasta el laboratorio queda firmado y fotografiado.
- Antes del piloto, un abogado o abogada con experiencia ante tribunales ambientales revisa el formulario. Si concluye que esas muestras no serían admitidas o tendrían poco valor probatorio, las muestras de prueba se toman solo con laboratorios ETFA.
- Cada muestra de prueba dividida en tres: un laboratorio de la red, un laboratorio autorizado como ETFA o con ISO 17025, y una contramuestra sellada ofrecida a la empresa. Si una fiscalía o un tribunal pide una muestra, se le entrega con su registro de cadena de custodia, y desde ese momento la custodia es suya.
- Métodos, lecturas crudas y código fijados y fechados antes del análisis.
- Un archivo fechado de muestras conservado al menos 40 años, la latencia más larga documentada en Chile para un contaminante del agua: alícuotas de agua acidificada, hoja seca y sedimento, cada una con su registro de cadena de custodia. La persona o institución que custodia el archivo se define antes del piloto y antes de tomar la primera muestra de prueba; la opción preferida es un laboratorio universitario o un biobanco, con un convenio escrito. El archivo es el registro de la exposición: documenta qué había en el agua, los alimentos y el sedimento de cada zona, y cuándo, antes de que aparezca cualquier enfermedad. Permite que estudios posteriores, con su propia revisión ética y el consentimiento de las personas, comparen diagnósticos con este evento y su línea de base.

**Por qué registrar la exposición**

El daño neurotóxico y carcinogénico se acumula en silencio. En los neurotóxicos suele hacerse clínicamente evidente solo después de ser irreversible, y en los carcinógenos décadas más tarde. Para este mismo evento, la académica Muñoz Quezada, de la Escuela de Salud Pública de la Universidad de Chile, sostiene que «esta incertidumbre no justifica postergar las medidas de prevención» ([ESP U. de Chile](https://saludpublica.uchile.cl/noticias/248580/contaminacion-en-el-mapocho-riesgos-sanitarios-y-agricolas-por-metales)). En Quebec, el manganeso en niveles comunes en aguas subterráneas se asoció con deterioro intelectual en niños en edad escolar ([Bouchard y otros, 2011](https://pmc.ncbi.nlm.nih.gov/articles/PMC3018493)). En el manganismo, los síntomas neurológicos pueden empeorar años después de que cesa la exposición ([revisión, PMC4613768](https://pmc.ncbi.nlm.nih.gov/articles/PMC4613768)). En Antofagasta, la mortalidad por cáncer de pulmón, vejiga y riñón seguía elevada 40 años después de que bajó la exposición al arsénico ([Smith y otros, 2018](https://pmc.ncbi.nlm.nih.gov/articles/PMC6059241)).

Por eso el archivo de muestras registra la exposición cuando ocurre, y no cuando aparece la enfermedad. Sirve a la salud pública, a la investigación y a cualquier institución que necesite estudiar después sus efectos.

**Contexto legal y de política pública**

Esta parte describe, por su interés público, las vías legales que existen hoy en Chile y las preguntas de política pública a las que datos como los de Ceniza pueden aportar evidencia. No es asesoría legal. Ceniza no ejerce ninguna de estas vías ni promueve proyectos de ley: quien quiera usarlas lo hace por su cuenta y con un abogado.

**Vías legales existentes en Chile**

| Vía | Qué permite | Quién puede usarla | Datos o antecedentes pertinentes |
| --- | --- | --- | --- |
| Denuncia ante el regulador ambiental (SMA) | Fiscalización, medidas urgentes y sanciones | Cualquier persona | Mapas de tamizaje y confirmaciones de laboratorio. Para el monitoreo de cumplimiento, los titulares deben contratar una entidad técnica autorizada por la SMA (ETFA) ([SMA](https://entidadestecnicas.sma.gob.cl/Files/documentos/Preguntas%20frecuentes%20ETFA-IA.%20v.08docx.pdf)), por lo que las muestras de prueba se dividen con un laboratorio ETFA |
| Acceso a la información pública (Ley 20.285) y el Acuerdo de Escazú | Entrega de datos oficiales de monitoreo, informes de empresas y registros de fiscalización | Cualquier persona. Chile es parte del Acuerdo de Escazú, sobre acceso a la información, participación y justicia ambiental, desde el 11 de septiembre de 2022 ([Ministerio del Medio Ambiente](https://mma.gob.cl/wp-content/uploads/2024/01/Escazu_Cuadernillo.pdf)) | Datos oficiales que pueden compararse con los de la red |
| Acción de reparación por daño ambiental (Ley 19.300, arts. 53 y 54), ante el Tribunal Ambiental (Ley 20.600, art. 17) | Orden judicial de reparar materialmente el daño | Personas y organizaciones que sufrieron el daño, municipios por hechos ocurridos en sus comunas, y el Estado a través del Consejo de Defensa del Estado (CDE) (Ley 19.300, art. 54, [BCN](https://www.bcn.cl/leychile/navegar?idNorma=30667); [texto publicado por el CDE](https://www.cde.cl/transparencia/docs/LEY_19300_art54.pdf)). El mismo artículo permite a cualquier persona pedir al municipio que interponga la acción. El plazo de cinco años del art. 63 corre desde la manifestación evidente del daño ([Ley 19.300, art. 63, BCN](https://www.bcn.cl/leychile/navegar?idNorma=30667)), no desde la descarga, como lo aplicó un Tribunal Ambiental ([Diario Constitucional](https://www.diarioconstitucional.cl/ambiental/tercer-tribunal-ambiental-declara-inadmisible-demanda-por-dano-ambiental-deducida-contra-el-serviu-de-la-region-de-los-rios)). En el daño neurotóxico y carcinogénico, la manifestación evidente suele llegar después de que el daño es irreversible o décadas después de la exposición, por lo que esta vía se abre después de que el daño ya ocurrió; las preguntas de política pública de más abajo tratan este punto | Evidencia pericial sobre extensión y duración: datos de agua, sedimento y cultivos con cadena de custodia |
| Recurso de protección | Órdenes urgentes a organismos del Estado y empresas | Personas afectadas | En Quintero–Puchuncaví la Corte Suprema usó esta vía en 2019 para ordenar al Estado actuar frente a los episodios de intoxicación ([El Mercurio de Valparaíso](https://mercuriovalpo.cl/impresa/2019/05/29/full/cuerpo-principal/2)) |
| Denuncia penal | Persecución de delitos ambientales | Cualquier persona, ante el Ministerio Público o la policía | La Ley de Delitos Económicos (Ley 21.595, 2023) agregó al Código Penal los artículos 305 y siguientes, que sancionan, entre otras conductas, verter sustancias contaminantes en aguas continentales en los casos que esos artículos describen ([Código Penal, art. 305, BCN](https://www.bcn.cl/leychile/navegar?idNorma=1984); [Ley 21.595, BCN](https://www.bcn.cl/leychile/navegar?idLey=21595); [El Mostrador](https://www.elmostrador.cl/cultura/2023/10/18/chile-es-el-primer-pais-en-convertir-el-ecocidio-en-ley/)) |

**Preguntas de política pública que estos datos pueden informar**

Estas preguntas están abiertas en Chile. Ceniza no toma posición sobre ellas; sus datos pueden servir de evidencia a quienes las discutan.

1. **Derecho a saber.** ¿Deben publicarse crudos, dentro de 24 horas, los datos oficiales y los del operador tras cualquier emergencia química? Tres científicos que escribieron sobre el Mapocho lo propusieron como «Protocolo del Derecho a Saber» ([El Ciudadano](https://www.elciudadano.com/?p=1185484)).
2. **Alimentos en el monitoreo.** ¿Deben agregarse sedimentos, cultivos regados y pozos privados al monitoreo tras descargas mineras? La norma secundaria de calidad de la cuenca del Maipo (DS 53/2013) ya define áreas de vigilancia y estaciones en el Mapocho ([informe del Ministerio del Medio Ambiente](https://humedaleschile.mma.gob.cl/wp-content/uploads/2019/02/1Informe-de-Calidad-2015_20190702.pdf)).
3. **Automonitoreo en tiempo real.** ¿Deben los operadores publicar en tiempo real su automonitoreo, incluidos los volúmenes de descarga?
4. **Datos ciudadanos validados.** ¿Deben los datos ciudadanos validados obligar al regulador a revisarlos y responder en un plazo fijo?
5. **Exposición y daño latente.** Si el daño neurotóxico y carcinogénico se hace evidente cuando ya es irreversible (ver *Por qué registrar la exposición*), ¿debe la ley contar desde la exposición documentada y no desde la aparición de síntomas? El debate abarca cuatro preguntas:
   - ¿Debe la exposición medida sobre un nivel basado en salud, en agua, alimentos, suelo o un biomarcador, dar derecho a vigilancia médica y atención preventiva pagadas por la parte responsable, sin esperar la enfermedad?
   - ¿Debe impedirse que un plazo corra contra el daño a la salud antes del diagnóstico y del conocimiento de la causa, o que sea más corto que la latencia documentada del contaminante?
   - ¿Debe existir una presunción refutable de causalidad para las personas inscritas en un registro de exposición que desarrollen una enfermedad conocida como consecuencia de ese contaminante? La ley chilena ya presume la causalidad en el daño por investigación clínica una vez probado el perjuicio (Código Sanitario, art. 111 E, [BCN](https://www.bcn.cl/leychile/navegar?idNorma=5595); [iura.cl](https://iura.cl/csan/111-e)).
   - ¿Debe crearse un registro de exposición y una línea de base de salud de la población afectada tras cualquier gran liberación, financiados por la parte responsable? Los científicos del Mapocho lo propusieron para niños y embarazadas.

**Cómo lo han tratado otros países**

Estados Unidos y el Reino Unido han cambiado su derecho para que las personas dañadas por exposición tóxica no queden excluidas por el tiempo ni por los límites de la prueba. Ninguno eliminó del todo los plazos. Cada uno trasladó el inicio del plazo al momento en que el daño y su causa se vuelven conocibles, y algunos fueron más lejos en materia de causalidad.

| Jurisdicción | Instrumento | Qué hace | Tema para el debate en Chile |
| --- | --- | --- | --- |
| Estados Unidos | Ley Superfund, CERCLA §309 (42 U.S.C. §9658), agregada en 1986 | Anula las fechas de inicio estatales anteriores: el plazo de prescripción comienza cuando el demandante supo o razonablemente debió saber que la lesión fue causada por la sustancia peligrosa ([42 U.S.C. §9658](https://law.justia.com/codes/us/2010/title42/chap103/subchapiii/sec9658/)). El grupo de estudio del Congreso halló que, con latencia larga, un plazo que parte en la exposición derrota la mayoría de los reclamos antes de que la persona lesionada conozca la lesión ([escrito del Solicitor General de EE. UU.](https://www.justice.gov/osg/brief/westinghouse-v-freier-petition)). La Corte Suprema resolvió en CTS v. Waldburger (2014) que no anula los estatutos estatales de caducidad absoluta ([Arnold & Porter](https://www.arnoldporter.com/en/perspectives/advisories/2014/06/us-supreme-court-holds-that-cercla-does-not-pree__)) | Un inicio del plazo atado al conocimiento de la causa, y ninguna caducidad absoluta para el daño a la salud por contaminación |
| Reino Unido | Limitation Act 1980, ss. 11, 14 y 33 | Los reclamos por lesiones personales corren tres años desde la fecha de conocimiento: saber que la lesión es significativa y atribuible al demandado. El tribunal puede dejar sin efecto el plazo cuando sea equitativo ([CMS](https://cms.law/en/gbr/legal-updates/industrial-disease-claims-limitation-and-claimant-s-date-of-knowledge)) | Discrecionalidad judicial para admitir reclamos tardíos por enfermedad latente |
| Reino Unido | Fairchild v Glenhaven (Cámara de los Lores, 2002) | En el mesotelioma, los demandados cuyos incumplimientos aumentan materialmente el riesgo responden solidariamente si la enfermedad se desarrolla ([resumen de la Corte Suprema del Reino Unido](https://caselaw.nationalarchives.gov.uk/uksc/2011/10/press-summary)) | Causalidad por aumento material del riesgo cuando la ciencia no puede repartir una causa única |
| Reino Unido | Corby Group Litigation v Corby District Council (Tribunal Superior, 2009) | El consejo fue declarado responsable por molestia pública, negligencia e incumplimiento de deber legal por malformaciones congénitas vinculadas a la recuperación de una acería entre 1985 y 1997, más de una década después de las exposiciones ([portal jurídico del PNUMA](https://leap.unep.org/en/countries/gb/national-case-law/corby-group-litigation-v-corby-district-council)) | Responsabilidad de los organismos públicos que administran sitios contaminados, y litigio grupal para conglomerados de casos |

El análogo jurídico más cercano a la primera de esas preguntas es la vigilancia médica. En Ayers v. Township of Jackson (Nueva Jersey, 1987), residentes cuyos pozos fueron contaminados por un vertedero recuperaron el costo de la vigilancia médica sin una lesión física manifiesta ([nota de la Harvard Law Review](https://harvardlawreview.org/wp-content/uploads/2010/05/donovan_v_philip_morris.pdf)). Cerca de quince jurisdicciones de EE. UU. permiten esos reclamos para personas asintomáticas expuestas de forma accidental; la mayoría de las demás que los han considerado los han rechazado. El art. 63 chileno cuenta desde la manifestación evidente del daño. Medido contra la biología, ese inicio llega después de que el daño neurotóxico o carcinogénico ya ocurrió. El archivo de muestras de Ceniza documenta la exposición cuando ocurre, se resuelva como se resuelva esa pregunta.

## Recomendaciones de comunicación

Ceniza no hace comunicaciones propias. Esta sección reúne recomendaciones para quienes difundan resultados obtenidos con este protocolo; cada cual comunica por su cuenta y con su nombre.

La estrategia de medios tiene una tarea por audiencia: reclutar muestreadores rápido, mantener al público tranquilo e informado, y entregar la evidencia completa a quien deba actuar sobre ella. El mapa abierto es la fuente de verdad, y cada publicación remite a él.

Hay espacio por llenar. Una ex autoridad de salud comentó públicamente la poca aparición del tema en matinales, portadas y televisión ([El Desconcierto, 11 dic 2026](https://eldesconcierto.cl/medio-ambiente/es-curioso-la-critica-manalich-poca-cobertura-matinales-y-la-tv-contaminacion-del-rio-mapocho-n5464836)).

El tema ya llegó a los centros de estudio. CLAPES UC difundió una entrevista a su coordinador de salud sobre los «graves riesgos» de la contaminación del Mapocho, incluidos el racionamiento de agua y el riego ([CLAPES UC, 17 dic 2026](https://clapesuc.cl/en-los-medios/entrevista-a-jaime-manalich-coordinador-de-salud-de-clapes-uc-sobre-riesgos-de-la-contaminacion-en-el-rio-mapocho)).


**Audiencias**

| Audiencia | Qué necesita | Canal | Voz |
| --- | --- | --- | --- |
| Vecinos, regantes y dueños de pozos de la cuenca | Dónde recoger, qué significa su propio resultado, qué hacer | Canales de WhatsApp por punto de acopio, radio comunitaria, paneles vecinales | Coordinadores de centro y vecinos |
| Consumidores en Santiago | Si sus alimentos y su agua están afectados, en palabras simples | Video corto (Instagram Reels, TikTok, YouTube Shorts), el mapa | Comunicadores STEM y médicos |
| Periodistas | Datos, método y una persona a quien llamar, a la misma hora | Lista de prensa, X y Bluesky, una página de prensa con datos descargables | Vocero científico |
| Reguladores y legisladores | Los mismos datos y métodos, a la misma hora que todos | Informes técnicos públicos | Vocero científico |
| Científicos | Métodos y datos crudos para verificar o reutilizar | Servidor de preprints, repositorio de código, conjunto de datos abierto | Responsables de método |
| Compradores y distribuidores de alimentos | Evidencia a nivel de cuenca que respalde sus propios análisis | Reuniones técnicas tras el piloto | Vocero científico |

**Cadencia**

| Fase | Ritmo |
| --- | --- |
| Reacción (primeros 28 días) | Llamado dentro de 6 horas; datos crudos a diario dentro de 24 horas de la recolección; un video diario de una lectura real; un informe semanal con resultados de laboratorio |
| En espera | Una publicación mensual con controles de centros y mapas de línea de base; simulacros trimestrales, anunciados con anticipación |
| Cierre | Un informe público, que incluye lo que la reacción no logró medir |

**Tácticas**

- **Mostrar la llama.** El contenido es la medición misma: un teléfono filmando una muestra real en la llama, la tira junto a su carta de colores y el resultado de laboratorio que llega después. Nada se escenifica ni se recrea.
- **Jornadas de kit abierto.** Los centros invitan a la prensa y al público a ver correr un lote, controles ciegos incluidos.
- **Contramuestra disponible.** Cada muestra de prueba tiene una contramuestra sellada a disposición de la empresa y del regulador.
- **Kits para influencers y comunicadores.** Un paquete informativo, un kit casero y la tarjeta de protocolo. Los socios muestran solo lecturas reales y declaran cualquier patrocinio. Sin contenido pagado de partes con conflicto de interés.
- **Errores a la vista.** Cada corrección se publica en los mismos canales y con el mismo alcance que el original.

**Reglas**

- Ningún mensaje señala un lugar como afectado antes de la confirmación de laboratorio. El mapa sigue sus propias reglas de rótulo, y los mensajes remiten a él.
- Sin contenido que genere miedo, sin consejos de salud individuales, sin enfoque partidista y sin políticos como voceros.
- Los voceros van de a tres: un científico, un médico y un participante, para que ningún rostro cargue con la red.
- Publicaciones en español de Chile; ediciones en inglés para la prensa y la ciencia internacionales.

## Aliados y conflictos de interés

Muchos grupos ya quieren lo que Ceniza mide. Cada uno recibe un papel acorde a su interés, y un aliado con interés en el resultado nunca toca los datos antes de que sean públicos.

| Aliado | Señal de alineamiento | Papel | Conflicto y regla |
| --- | --- | --- | --- |
| Academia | Las universidades son la institución con más confianza en la última encuesta CEP ([Emol](https://emol.com/noticias/Nacional/2026/12/01/1218691/encuesta-cep-instituciones-y-figuras.html)). Científicos de Heidelberg, la Universidad de Chile y la Universidad de Tarapacá pidieron a las universidades sumarse a la medición del evento del Mapocho ([El Ciudadano](https://www.elciudadano.com/?p=1185484)) | Nivel laboratorio, revisión del método, coautoría | Bajo. Los mismos controles ciegos que cualquier laboratorio |
| ONG ambientales y organizaciones vecinales | Ya presentaron denuncias ante la SMA y la PDI por el evento del Mapocho ([El Desconcierto](https://eldesconcierto.cl/medio-ambiente/contaminacion-del-rio-mapocho-greenpeace-denuncia-anglo-american-la-sma-n5464918), [The Clinic](https://theclinic.cl/2026/12/11/contaminacion-del-rio-mapocho-vecinos-denuncian-a-anglo-american-ante-la-sma-y-solicitan-suspender-instalaciones-de-los-bronces)) | Difusión y puntos de acopio; usan los datos públicos en sus propias acciones, sin hablar en nombre de Ceniza | Activismo percibido. No participan en la medición ni reciben datos antes que el resto |
| Comunicadores STEM e influencers | Demanda pública de explicación, con entrevistas de salud ya en curso sobre el manganeso | Alcance y reclutamiento, con lecturas reales | Contenido pagado. Patrocinio declarado; sin contenido pagado de partes en conflicto |
| Profesiones de la salud | El Colegio Médico tiene un departamento de medio ambiente con un historial de informes de exposición locales ([Emol, 2017](https://www.emol.com/noticias/Nacional/2017/07/27/868516/Colegio-Medico-revela-lapidario-informe-sobre-los-efectos-de-la-construccion-del-relleno-sanitario-en-Til-Til.html)). Las sociedades de pediatría y de enfermería son candidatas naturales, dado el efecto del manganeso en el desarrollo infantil | Interpretación de salud, médicos como voceros, un protocolo de línea de base de salud | Bajo. Ningún consejo clínico individual a través de Ceniza |
| Regantes y productores orgánicos | Los regantes se organizan en la Junta de Vigilancia de la tercera sección del Mapocho y en la asociación de canalistas de Mallarauco; los productores orgánicos certificados venden por su pureza | Acceso a canales y muestras | Pueden tener interés en el resultado. Sus muestras son ciegas como todas las demás, y no tienen veto sobre la publicación |
| Municipios | La alcaldía de Lo Barnechea informó el 8 de diciembre que monitorea a diario el San Francisco ([Emol, 8 dic 2026](https://www.emol.com/noticias/Nacional/2026/12/08/1219396/sma-barnechea-agua-mapocho-francisco.html)), y el 12 de diciembre las municipalidades de Vitacura, Las Condes y Lo Barnechea anunciaron que evalúan acciones legales conjuntas ([T13, 12 dic 2026](https://www.t13.cl/noticia/nacional/politica/contaminacion-del-mapocho-vitacura-las-condes-lo-barnechea-evaluan-acciones-leg-12-12-2026)) | Puntos de acopio; usan los datos públicos en sus propias decisiones | Uso partidista. Cada municipio recibe los mismos datos a la misma hora, sea cual sea su política |
| Empresas de agua embotellada y bebidas | Tienen interés comercial en cómo se percibe el agua de la llave | Como máximo, apoyo en especie, como análisis de laboratorio | **Alto**, por ese interés comercial. Sin marcas junto a los resultados, sin influencia sobre los plazos ni la redacción, y dinero solo a través del fondo común descrito abajo |
| Compradores y distribuidores de alimentos | Los compradores nacionales no enfrentan una presión de análisis de residuos comparable a la de los mercados de exportación | Acceso a los mismos datos públicos que todos. Cualquier servicio pagado se define después del piloto, a través de una entidad jurídica, y nunca cambia lo que se publica ni cuándo. | Medio. Los servicios pagados nunca cambian lo que se publica |

**Reglas de financiamiento**

- Ningún dinero de operadores cuyas descargas o emisiones mide Ceniza, ni de los organismos que los regulan.
- Las demás empresas aportan solo a través de un fondo común, con tope de 10 % de los ingresos anuales por donante (un valor borrador que debe fijar quien administre los fondos), con cada donante listado públicamente.
- Ningún donante ve datos antes de que sean públicos, y el producto de ningún donante aparece junto a un resultado.
- Las donaciones individuales y los fondos públicos de investigación no tienen tope.
- Mientras Ceniza no tenga forma jurídica, el dinero y los equipos se reciben solo a través de una universidad u organización sin fines de lucro que aloje el proyecto, con un convenio que no le da control sobre qué se publica ni cuándo.

## Hipótesis y registro previo

Cada hipótesis se escribe antes de medir: qué predice, con qué se compara, qué se mide, cuánto efecto y cuántas muestras hacen falta, qué resultado la refutaría y qué se hace si eso pasa. Se publican ambos resultados. Los umbrales son borradores; se fijan en la sesión de evaluación, antes de leer cualquier dato.

**H-CU. Cobre con tira de piscina.** Una tira de cobre de piscina leída con foto del teléfono clasifica el cobre en agua y en lixiviado diluido de ceniza de hoja.

- Se compara con: ICP-MS sobre una división de la misma agua o lixiviado de ceniza.
- Métrica: concordancia con ICP-MS en los cuatro pasos de la tira (0, 0,1, 0,25 y 0,5 mg/L tras la dilución) en al menos 90 % de 40 muestras pareadas que cubran un rango de diez veces.
- Refutada si: concordancia bajo 75 %, o si dos fotos seguidas de la misma tira se leen en pasos distintos en más de 10 % de los casos.
- Si falla: las bandas de cloruro de cobre de la llama en el centro.

**H-ASH. El arsénico sobrevive a la calcinación de tienda.** Calcinar con leche de magnesia sobre un quemador de gas retiene el arsénico.

- Se compara con: nitrato de magnesio en mufla, recuperación de 91–98 %.
- Métrica: recuperación de arsénico agregado a hoja de referencia de al menos 80 %, en 10 réplicas.
- Refutada si: recuperación bajo 60 %.
- Si falla: toda la calcinación pasa a centros con mufla y nitrato de magnesio de grado de laboratorio.

**H-WASH. La diferencia sin lavar menos lavada marca el depósito atmosférico.** La diferencia de cobre entre las mitades sin lavar y lavada es mayor cerca de una fundición que lejos de ella.

- Se compara con: mitades pareadas de parcelas a 25 km o más de la fundición.
- Métrica: razón de medianas de las diferencias, cerca (a menos de 5 km a favor del viento) sobre lejos, de al menos 2, con 30 pares por zona.
- Refutada si: razón bajo 1,3.
- Si falla: informar solo muestras lavadas y abandonar la afirmación de depósito versus absorción.

**H-PROXY. Los canales visibles predicen el arsénico.** Un modelo por cuenca construido con las lecturas visibles clasifica las muestras sobre el techo de arsénico (10 µg/L en agua, el límite superior de referencia en alimentos).

- Se compara con: arsénico por ICP-MS en las mismas muestras, y un modelo comparador que usa solo la distancia a la fuente.
- Métrica: sensibilidad de al menos 0,9 en sitios excluidos del ajuste, con 30 muestras pareadas por cuenca.
- Refutada si: sensibilidad bajo 0,8, o ninguna ganancia sobre el modelo de solo distancia.
- Si falla: tira de arsénico en cada muestra, sin indicador indirecto.

**H-REF. Los rangos derivados de la multitud son estables.** Los límites de referencia calculados a partir de dos mitades aleatorias de una partición concuerdan, y contienen las muestras limpias confirmadas por laboratorio.

- Se compara con: el intervalo de referencia directo de las muestras confirmadas por laboratorio.
- Métrica: los límites de cada mitad caen dentro del intervalo de confianza de 90 % de la otra, y al menos 90 % de las muestras limpias confirmadas por laboratorio caen dentro del rango derivado de la multitud, con 240 muestras por partición: dos mitades de 120, el mínimo que pide la práctica clínica para cada intervalo.
- Refutada si: menos de 80 % dentro.
- Si falla: particiones más finas por cuenca y estación, o rangos solo de muestras confirmadas por laboratorio.

**H-SPEED. La red reacciona a tiempo.** Un simulacro anunciado produce un primer mapa público dentro de 72 horas.

- Se compara con: ninguna; es la primera medición.
- Muestra válida: código y foto legibles; fecha, hora y lugar registrados al recogerla; y, si hay lectura de llama, un blanco y un patrón en el mismo video. El formulario aplica estas reglas automáticamente al recibir la muestra; en las primeras 72 horas nadie revisa a mano.
- Métrica: al menos 100 muestras válidas y un primer mapa dentro de 72 horas del llamado.
- Refutada si: más de 7 días en dos simulacros consecutivos, o más de 30 % de las muestras rechazadas al recibirlas.
- Si falla: paneles permanentes de hogares reclutados de antemano en lugar de llamados abiertos. Si lo que falla es el rechazo, las reglas se relajan para el mapa y se mantienen para las muestras que van a laboratorio.

**H-MN. Manganeso con llama casera.** Una lectura casera de llama a 403 nm, tomada como diferencia respecto de agua de un afluente no afectado, clasifica el agua colada del Mapocho en dos niveles: frente al límite de riego de 0,2 mg/L, y frente a 2 mg/L, diez veces ese límite, que basta para reconocer la descarga medida en diciembre (de 4 a casi 19 mg/L).

- Se compara con: manganeso disuelto por ICP-MS en la misma agua colada.
- Métrica: a 0,2 mg/L, sensibilidad de al menos 0,9 y especificidad de al menos 0,8; a 2 mg/L, sensibilidad y especificidad de al menos 0,9. Ambas sobre 60 muestras pareadas que cubran los dos niveles, con lectores ciegos al origen de la muestra.
- Refutada si: sensibilidad bajo 0,8 a 2 mg/L. Si solo falla el nivel de 0,2 mg/L, la lectura casera informa únicamente si el agua está sobre o bajo 2 mg/L.
- Si falla: el nivel casa solo recolecta, y el centro lee el manganeso tras el paso de concentración con flóculo de hierro.

**H-SAFE. La lectura con llama no ensucia el aire de la pieza más que un cigarrillo, y no causa quemaduras ni incendios.** Se prueba en dos etapas: primero 200 sesiones supervisadas en los centros y, solo si esa etapa pasa, 20 hogares hasta completar 500 sesiones. Mientras tanto, en casa solo se recolecta y se miden pH, conductividad y cobre.

- Se compara con: la misma pieza con un cigarrillo de referencia fumado, y con 10 minutos de un quemador de cocina a gas, cada uno medido con los mismos instrumentos. El cigarrillo es una referencia solo para el aire; el riesgo de fuego se mide contando incidentes.
- Métrica: PM2,5 medio, monóxido de carbono máximo y manganeso en el aire por sesión, medidos con monitores de bajo costo de PM2,5 y CO y muestreo con filtro. Incidentes de fuego y quemaduras contados en todas las sesiones de ambas etapas.
- Refutada si: cualquier métrica de aire sobre la del cigarrillo, o cualquier quemadura o incendio en cualquiera de las dos etapas.
- Si falla: el nivel casa solo recolecta, y la llama queda en los centros y en sesiones comunitarias supervisadas.

Cero incidentes no prueban que el riesgo sea cero. Tras 200 sesiones sin incidentes, el riesgo por sesión todavía puede llegar a 1,5 %, y tras 500, a 0,6 % (límite superior de confianza de 95 %). Para bajarlo a 0,1 % hacen falta unas 3.000 sesiones sin incidentes. Por eso cada sesión se registra, y ese límite se publica junto con el número de sesiones.

Una estimación de escritorio para H-SAFE fija su escala esperada. Diez minutos de nebulización a 0,8 mL/min, un caudal supuesto que el banco mide, del agua más contaminada medida (18,8 mg/L de manganeso) aerosolizan unos 150 µg de manganeso. Si todo permaneciera en el aire en una pieza cerrada de 30 m³, la concentración sería de unos 5 µg/m³. Es la cuarta parte del límite laboral para manganeso respirable en una jornada de 8 horas, 20 µg/m³ ([OSHA, valor ACGIH](https://www.osha.gov/chemicaldata/501)). Los valores guía residenciales de largo plazo son más bajos que los límites laborales, por lo que las reglas exigen una ventana abierta. Los sólidos disueltos llegarían a unos 133 µg/m³ con 500 mg/L de sales totales. Un cigarrillo en una pieza cerrada promedió unos 1.050 µg/m³ de PM2,5 ([estudio de tabaquismo residencial, Journal of Occupational Medicine and Toxicology 2012](https://occup-med.biomedcentral.com/track/pdf/10.1186/1745-6673-7-14)). La salida del nebulizador, la duración de la sesión y el tamaño de la pieza son supuestos; H-SAFE los reemplaza con mediciones. Antes de habilitar la llama en casa, el manganeso en el aire medido en H-SAFE se compara también con valores de referencia por inhalación para población general, y especialistas en higiene industrial revisan esa comparación.

**Regla para rotular una celda.** Una celda del mapa pasa a «fuera del rango típico» cuando al menos k de n lecturas independientes, de al menos dos voluntarios no relacionados y de al menos dos puntos de venta o de recolección, quedan fuera del rango típico. Los valores de k y n no se fijan todavía, porque dependen de cosas que solo se conocen midiendo: la sensibilidad y la especificidad de cada nivel, que dan las pruebas de banco, y cuánto se parecen entre sí las lecturas de una misma celda (ρ), que se estima en el piloto. Con esas mediciones, quienes colaboran deciden en conjunto qué probabilidad de un rótulo falso (α) y de no detectar una celda con niveles altos (β) aceptan, toman k y n de la [tabla de tamaño de muestra](modelo/celda_tamano_muestra.csv) y los registran aquí con fecha, antes de leer los datos de la reacción. Mientras no estén registrados, ninguna celda lleva rótulo y el mapa muestra cada lectura con su error.

Como referencia, el [modelo de tamaño de muestra](modelo/modelo_tamano_muestra_celda.ipynb), con los umbrales borrador de H-MN y H-CU, α = 0,05 para toda la reacción, β = 0,20 y diez celdas, pide 6 lecturas por celda con especificidad 0,9 y 11 con la especificidad 0,8 del nivel casa a 0,2 mg/L si ρ = 0,1, y no encuentra regla con hasta 60 lecturas si ρ = 0,3. Con esas cifras, un simulacro de 100 muestras basta para rotular diez celdas con lecturas de centro, pero no con lecturas caseras a 0,2 mg/L. Antes de rotular, la regla se recalcula con los valores que midan el banco y el piloto.

## Reglas de seguridad, ética y publicación

- **Reglas de la llama casera.** Rigen recién cuando H-SAFE pasa su etapa en los centros; antes de eso, la llama se usa solo en los centros. Solo adultos, tras una capacitación breve. Sin niños en la pieza. Una llama pequeña de butano sobre una bandeja incombustible, nunca sin supervisión, apagada entre muestras. Ventana abierta, protección ocular puesta, una manta ignífuga o un extintor al alcance, y ninguna sesión tras beber alcohol o con somnolencia. Solo muestras de agua.
- **Referencia de seguridad casera.** El límite superior para el aire es un cigarrillo fumado en la misma pieza, y la meta es acercarse al riesgo de cocinar en una cocina a gas. El riesgo de incendio no se compara con el tabaco: se mide contando incidentes. Es una referencia para medir, no un mensaje: los llamados y las publicaciones hechos con este protocolo no la usan.
- **Sin ácidos, solventes ni metanol en casa.** La calcinación, la separación, la conversión del boro y todo el trabajo con ácidos ocurren en los centros, con protección ocular, guantes y ventilación.
- **Dos peligros de los centros tienen reglas propias.** El metanol arde con una llama casi invisible, por lo que la conversión del boro se hace solo en un centro ventilado y con una manta ignífuga a mano. La arsina es un gas letal, por lo que el arsénico se mide solo con kits comerciales sellados usados según sus instrucciones. Nadie improvisa esa reacción.
- **Palabras de tamizaje, no veredictos.** Los resultados se publican como «dentro del rango típico», «fuera del rango típico» o «confirmado por laboratorio». Las palabras «seguro» y «contaminado» no se usan para resultados de tamizaje.
- **Sin nombres.** Ningún productor, puesto de feria, tienda u hogar se nombra ni es ubicable. El mapa público usa celdas de 1 km o más y muestra una celda solo cuando contiene tres o más muestras. Una falsa alarma puede arruinar a un productor pequeño, y un falso «todo bien» puede dañar a quienes comen el alimento. Cada donante recibe en privado su propio resultado.
- **Datos personales mínimos.** Una muestra necesita un código, una ubicación gruesa, una fecha y una foto. No se recogen nombres reales.
- **Solo fuentes públicas.** Las verduras se compran en puntos de venta abiertos al público y el agua se toma de cauces, canales o llaves de acceso público. Se registra el punto de venta o de recolección, en celdas de 1 km o más. Nadie entra a un predio ni toma una muestra que no esté a la venta o a disposición del público.
- **Fuentes privadas, solo con consentimiento.** Las verduras de una huerta o un predio propio y el agua de un pozo privado se aceptan solo con la autorización escrita de su dueño. El dueño recibe su resultado en privado, y en el mapa esas muestras aparecen solo agregadas, en celdas que no permitan identificar el predio ni el pozo.
- **Imágenes limpias.** Antes de publicar una foto o un video se eliminan sus metadatos, incluida la ubicación GPS, y se recorta a la muestra, el código, la tira o la llama. No se publican rostros, voces, interiores reconocibles ni patentes. La ubicación pública de cada muestra es la de su celda del mapa.
- **Sin consejos de salud individuales.** Las lecturas describen alimentos y agua, no personas.

## Fases, necesidades y decisiones abiertas

| Fase | Propósito | Pruebas | Necesidades en esta etapa |
| --- | --- | --- | --- |
| Banco | Construir el equipo y medir sus límites en hoja de referencia y soluciones fortificadas | H-CU, H-ASH, pruebas de banco de la lectura de manganeso | Teléfonos, filtros y una red de difracción, quemador y nebulizador, agua del río para la prueba del nebulizador, acceso a una mufla, una unidad de 60 g de NIST SRM 1570a, kits de tiras de arsénico, ICP-MS para 50 muestras pareadas |
| Piloto | Una cuenca con un gradiente conocido | H-WASH, H-PROXY, H-REF | Mapocho bajo: dos o tres centros, 60 pares de agua para H-MN, 480 muestras de lechuga para H-REF (dos particiones, sin lavar y lavada, de 240 cada una; acelga y espinaca se suman cuando H-REF pasa), 200 sesiones en centros y luego 20 hogares para H-SAFE, dos laboratorios. Aconcagua: 60 pares de gradiente desde la fundición |
| Simulacro | Ejercicio de reacción anunciado a través de redes sociales | H-SPEED | Cuentas, formulario web, página del mapa, puntos de acopio, 100 muestras |
| En espera | Red de guardia, con más cuencas agregadas | Ninguna | Controles mensuales de centros y muestreo de línea de base de rutina |

**Compuerta de banco.** No se hace ningún llamado público, ni se lee agua en casa, hasta que pasen H-CU, H-ASH y la prueba del nebulizador. El canal que falle pasa a los centros o al laboratorio, y el resto sigue.

El Mapocho bajo es la cuenca piloto. Va desde la confluencia con el San Francisco, atraviesa Santiago hasta Padre Hurtado, Peñaflor, Talagante y El Monte, donde se une al Maipo. Sus regantes están organizados, entre otras, en la Junta de Vigilancia de la tercera sección del Mapocho y en la asociación de canalistas de Mallarauco ([registro de la SMA](https://snifa.sma.gob.cl/General/Descargar/20612091330)). El trazador es el manganeso, con cobre, pH y sulfato como las otras firmas de una descarga minera ácida. El agua de referencia viene de afluentes sin la descarga, y los pozos privados de Camino a Farellones se muestrean a solicitud de sus dueños.

El valle del Aconcagua entre Catemu y Llay Llay es la segunda cuenca. Un trabajo publicado halló cobre a 9,0 veces y arsénico a 2,2 veces el fondo en suelo a 2,5 km de la fundición de Chagres, con una parcela de comparación limpia a 25 km ([Agronomy 2022, 12, 221](https://www.mdpi.com/2073-4395/12/1/221/htm)). El cobre, el arsénico y el antimonio están correlacionados en los suelos del valle de Catemu ([De Gregori et al. 2003](https://pubs.rsc.org/en/content/articlelanding/2003/em/b211469k)), que es la condición que necesita la hipótesis H-PROXY.

**Quién aplica el protocolo.** Ceniza es una propuesta abierta, no una organización. Quien convoque un llamado, reciba datos de voluntarios u organice una sesión con llama o en un centro lo hace por su cuenta y responde por esa actividad, sus permisos, sus seguros y los datos que reciba. Antes de un simulacro con voluntarios, quien lo organice publica los documentos de consentimiento y privacidad que usará.

**Decisiones abiertas antes del piloto**

- [ ] Nombre. Ceniza es un título de trabajo.
- [ ] Fecha de inicio del piloto en el Mapocho bajo, mientras la ventana de riego de diciembre está abierta.
- [ ] Los dos laboratorios en Chile, y si se suma un tercero en otro país.
- [ ] Institución que aloje el proyecto (una universidad u organización sin fines de lucro), con un convenio que no le da control sobre qué se publica. Cada reacción la coordina y la firma quien la convoca, hasta que se sume una institución colaboradora, por ejemplo una universidad.
- [ ] Tope de financiamiento por donante, y si se acepta del todo apoyo en especie de empresas de bebidas y de agua embotellada.
- [ ] A qué aliados acercarse primero para el piloto del Mapocho: los científicos detrás de la carta del derecho a saber, las asociaciones de regantes y un organismo de médicos son los candidatos.
- [ ] Si el manganeso está entre los parámetros normados de la norma secundaria de calidad de la cuenca del Maipo (DS 53/2013) ([informe del Ministerio del Medio Ambiente](https://humedaleschile.mma.gob.cl/wp-content/uploads/2019/02/1Informe-de-Calidad-2015_20190702.pdf)). La respuesta indica si el monitoreo oficial ya cubre el manganeso.

## Cómo sumarse

Llamado a la comunidad científica, y en especial a becarios y becarias de Chile que trabajan dentro o fuera del país en química analítica, inorgánica, productos naturales, ciencias ambientales y minería. La contribución puede hacerse a distancia.

- **Revisión crítica del método.** Las hipótesis H-MN, H-CU, H-ASH y H-PROXY dependen de supuestos que un especialista puede refutar: límite de detección de la llama para manganeso, interferencias en la banda de 403 a 405 nm, recuperación de arsénico al calcinar, correlaciones entre elementos en suelos y aguas.
- **Laboratorios.** ICP-MS sobre submuestras ciegas y muestras marcadas. Se necesitan dos laboratorios independientes, de instituciones distintas, en Chile. Un diseño más robusto suma un laboratorio en otro país, o le envía solo agua acidificada o extractos digeridos, si los permisos de exportación de muestras lo permiten.
- **Banco.** Tiempo de laboratorio, material de referencia certificado y acceso a una mufla para la fase de banco (H-CU, H-ASH).
- **Seguridad.** Revisión de las reglas de la llama casera y del diseño de H-SAFE por especialistas en higiene industrial y salud ocupacional.
- **Comunicación.** Divulgadores científicos y periodistas que expliquen los resultados sin alarmismo, con las palabras de tamizaje de este documento.

Cada crítica es un aporte, también si concluye que el método no funciona: ambos resultados se publican. Contacto: @favilar.

## Anexo: llamado y tarjeta de protocolo en español de Chile

Ambos textos son plantillas para el nivel casa. Quien publique un llamado lo firma con su nombre o el de su organización y un contacto, y responde por esa reacción y por los datos que reciba. Ceniza es la propuesta: no convoca ni recibe muestras por sí misma. Los campos entre corchetes se completan en cada reacción.

**Publicación del llamado**

```markdown
**LLAMADO · Protocolo Ceniza · [zona] · [fecha]**
Convoca: [nombre de la persona u organización] · [contacto]

¿Riegas, cultivas o compras verduras regadas con agua del [río o canal] en [zona]? ¿Tienes pozo? Necesitamos 100 muestras de agua y de lechuga, acelga o espinaca en 72 horas para medir metales de forma independiente y con datos abiertos.

1. Pide tu código en [enlace del formulario de quien convoca].
2. Guarda 400 g de la verdura sin lavar (una lechuga entera o un atado grande) en una bolsa limpia, o 1,5 L de agua como indica la tarjeta de protocolo.
3. Sácale una foto con el código a la vista y anota dónde y cuándo la compraste o cosechaste. Si es de tu huerta, tu predio o tu pozo, firma la autorización en [enlace].
4. Déjala en el punto de acopio más cercano: [lista].

No necesitas químicos ni equipos. No publicamos nombres de personas, ferias ni predios. Los datos y las fotos quedan abiertos en [enlace].
```

**Tarjeta de protocolo**

```markdown
**TARJETA DE PROTOCOLO · NIVEL CASA**

**Verduras y frutas**

- Manos limpias. No laves la muestra.
- 400 g por muestra, en una bolsa de papel o plástica nueva.
- Pega el código en la bolsa y saca una foto de la muestra con el código.
- Anota qué es, dónde la obtuviste (comuna y sector, sin dirección exacta) y la fecha.
- Guárdala en el refrigerador y entrégala dentro de 48 horas.

**Agua (río, canal o pozo)**

- Usa una botella plástica nueva de 1,5 L o más. Enjuágala tres veces con la misma agua que vas a muestrear.
- Llénala hasta arriba, ciérrala y pega el código.
- Anota la fuente (río, canal, pozo o llave), la comuna y el sector, la fecha y la hora.
- Mide el pH con una tira y la conductividad con un lápiz medidor. Saca una foto de cada lectura.
- Mide el cobre con una tira de piscina: mójala, espera lo que indica el envase y fotografíala junto a la carta de colores dentro de una caja de zapatos forrada en blanco, con el flash del teléfono como única luz. Saca dos fotos seguidas.
- Entrega el resto de la botella dentro de 48 horas.

**Lectura de manganeso con llama (solo adultos capacitados según este protocolo, y solo cuando quien convoca publique que la lectura en casa está habilitada según H-SAFE)**

- Solo agua. Nunca verduras, cenizas ni químicos.
- Sin niños en la pieza. Ventana abierta. Lentes de seguridad puestos.
- Una llama chica de butano sobre una bandeja que no arda, lejos de cortinas y papeles.
- Manta o extintor a mano. Nunca dejes la llama sola y apágala entre muestras.
- Cuela el agua con un filtro de café antes de ponerla en el nebulizador.
- Primero el blanco (agua de referencia), después los patrones y al final las muestras. Graba cada lectura con el teléfono en modo fijo.
- No lo hagas si tomaste alcohol o si tienes sueño.
- Si algo se quema o alguien se lastima, avisa el mismo día a quien convoca ([contacto]), aunque haya sido menor.

**Nunca**

- No uses ácidos, solventes ni metanol en casa. Eso se hace solo en los centros.
- No saques muestras de un predio o de un pozo sin permiso de su dueño.
- No publiques resultados por tu cuenta. Todos salen juntos en el mapa, con sus controles.
```

**Formato propuesto del registro de banco**

Es una propuesta de campos, no un sistema. Los registros reales se llevarían en una plataforma pública de ciencia ciudadana o en formularios REDCap, que guardan la fecha y el autor de cada cambio. Un registro guardado solo en el navegador de un teléfono o computador no sirve como registro: se pierde al borrar los datos y no deja historial. Los nombres de campo van en inglés en ambas ediciones, para que los archivos sean los mismos en cualquier idioma.

| Campo | Contenido | Ejemplo |
| --- | --- | --- |
| `run_id` | Código único de la corrida | RUN-20261218-003 |
| `datetime` | Fecha y hora ISO 8601, con zona horaria | 2026-12-18T10:15-03:00 |
| `operator` | Código del operador, nunca un nombre | OP-01 |
| `tier` | Banco, centro o casa | bench |
| `hypothesis` | H-CU, H-ASH, H-MN, H-SAFE o prueba del nebulizador | H-CU |
| `protocol_version` | Versión del protocolo usada | v0.3 |
| `sample_code` | Código de la muestra | CZ-MAP-042 |
| `sample_class` | Tamizaje o prueba | screening |
| `matrix` | Agua colada, agua sin colar, lixiviado de ceniza, SRM 1570a, blanco o fortificada | water_strained |
| `element` | Elemento medido | Cu |
| `dilution_factor` | Factor de dilución | 1 |
| `reading_value`, `reading_unit` | Lectura y su unidad, por separado | 0,25 · mg/L |
| `icpms_value`, `icpms_unit`, `icpms_lab` | Referencia de laboratorio y cuál de los dos laboratorios la midió | 0,23 · mg/L · LAB-A |
| `photo_1_step`, `photo_2_step` | Paso leído en cada una de las dos fotos de la tira | 0,25 · 0,25 |
| `nebuliser_flow_ml_min`, `clogged` | Caudal medido del nebulizador y si se tapó | 0,78 · no |
| `raw_sha256` | Huella SHA-256 del archivo crudo, foto o video | e3b0c442… |
| `custody_seal` | Número de sello, solo en muestras de prueba | — |
| `notes` | Temperatura, luz, lote del filtro | |

## Fuentes

- Hultquist C, Cervone G (2018). [Citizen monitoring during hazards: validation of Fukushima radiation measurements](https://pure.psu.edu/en/publications/citizen-monitoring-during-hazards-validation-of-fukushima-radiati/). GeoJournal 83(2), 189–206.
- Kulkarni PS y otros (2023). [A Smart Phone Based Low-Cost Flame Photometer Constructed from a Scrap Oil Tin Container for Lithium Detection from Psychotropic Drugs for Undergraduate Students](https://doi.org/10.1021/acs.jchemed.3c00720). Journal of Chemical Education 100(12), 4811–4821.
- Smith ET, Myers DL (2026). [Teaching Flame Photometry with an Affordable, Durable, Instructor-Built Instrument Suitable for Large Chemistry Lab Sections](https://doi.org/10.1021/acs.jchemed.5c01550). Journal of Chemical Education 103(4), 2250–2255.
- García Ramos J, de Souza Júnior RS, Borges EM (2025). [How Digital Images Are Transforming Chemical Education: A Review of Laboratory-Based Applications](https://doi.org/10.1021/acsomega.5c05125). ACS Omega 10(30), 32651–32672.
- Kulkarni PS y otros (2024). [Simultaneous Determination of Ni(II) and Co(II) in Aqueous Solution Using an Image-Based Do-It-Yourself Photometer](https://doi.org/10.1021/acs.jchemed.4c00386). Journal of Chemical Education 101(8), 3451–3458.
- NIST. Handbook of Basic Atomic Spectroscopic Data: líneas fuertes de [manganeso](https://physics.nist.gov/PhysRefData/Handbook/Tables/manganesetable2_a.htm), [potasio](https://physics.nist.gov/PhysRefData/Handbook/Tables/potassiumtable2_a.htm) y [sodio](https://physics.nist.gov/PhysRefData/Handbook/Tables/sodiumtable2_a.htm).
- Dou J y otros (2026). [A smartphone-based dual-channel flame photometric platform and its application in ratiometric determination of potassium ions](https://pubs.rsc.org/en/content/articlepdf/2026/nj/d6nj01549b). New Journal of Chemistry.
- Leblanc PJ, Jackson AL (1973). [Dry ashing technique for the determination of arsenic in marine fish](https://scilit.com/publications/de92f8d40b3770251ac1d5030cae1447). Journal of AOAC International 56(2), 383–386.
- NIST (2023). [Certificate of analysis, SRM 1570a, Trace Elements in Spinach Leaves](https://tsapps.nist.gov/srmext/certificates/1570A.pdf).
- Haque E y otros (2017). [Arsenic test strips read by phone camera, compared with ICP-MS](https://pmc.ncbi.nlm.nih.gov/articles/PMC5773362). Science of the Total Environment 618, 579–585.
- [Remediation of agricultural soils with long-term contamination of arsenic and copper in two Chilean Mediterranean areas](https://www.mdpi.com/2073-4395/12/1/221/htm). Agronomy 2022, 12(1), 221.
- Codex Alimentarius. [General Standard for Contaminants and Toxins in Food and Feed, CXS 193-1995](https://www.mhlw.go.jp/content/11121000/001177115.pdf), con las enmiendas de 2022. Copia alojada por el Ministerio de Salud, Trabajo y Bienestar de Japón.
- Schnabl K, Chan MK, Adeli K (2008). [Pediatric reference intervals: critical gap analysis and establishment of a national initiative](https://pmc.ncbi.nlm.nih.gov/articles/PMC4975206). EJIFCC 19(2), 115–122.
- De Gregori I y otros (2003). [Monitoring of copper, arsenic and antimony levels in agricultural soils impacted and non-impacted by mining activities, from three regions in Chile](https://pubs.rsc.org/en/content/articlelanding/2003/em/b211469k). Journal of Environmental Monitoring 5, 287–295.

**Los Bronces y el Mapocho, 2025–2026**

- El Desconcierto (10 dic 2026). [Contaminación del Mapocho con metales en 2025 quedó sin investigar: Informe de DGA apuntaba a Los Bronces](https://eldesconcierto.cl/medio-ambiente/contaminacion-del-mapocho-metales-2025-quedo-investigar-informe-dga-apuntaba-los-bronces-n5464777).
- Emol (2 dic 2026). [Riesgo para el agua potable: SMA ordena medidas «urgentes» a Anglo American por descargas que llegan al Mapocho](https://www.emol.com/noticias/Economia/2026/12/02/1218896/sma-anglo-american-aguas.html).
- Emol (14 dic 2026). [Gerente de Los Bronces vincula contaminación del Mapocho a evento «sin precedente en los 46 años de operación»](https://www.emol.com/noticias/Economia/2026/12/14/1219956/anglo-american-bronces-sma-senado.html).
- T13 (15 dic 2026). [Informe del Gobierno de Santiago dice que el agua del Río Mapocho no era apta para riego: «manganeso alcanzó casi 94 veces el límite»](https://www.t13.cl/noticia/nacional/informe-del-gobierno-santiago-concluye-agua-del-rio-mapocho-no-era-apta-para-ri-15-12-2026).
- Instituto Nacional de Normalización. NCh 1333.Of78, modificada en 1987, *Requisitos de calidad del agua para diferentes usos*, tabla 1, concentraciones máximas en agua para riego; declarada norma oficial por el Decreto N° 867 de 1978 del Ministerio de Obras Públicas ([copia publicada por CIPER](https://ciperchile.cl/pdfs/11-2013/norovirus/NCh1333-1978_Mod-1987.pdf)).
- The Clinic (8 dic 2026). [Superintendencia del Medio Ambiente asegura que Los Bronces detuvo su descarga de aguas contaminadas al río Mapocho](https://www.theclinic.cl/2026/12/08/superintendencia-del-medio-ambiente-asegura-que-los-bronces-detuvo-su-descarga-de-aguas-contaminadas-al-rio-mapocho/).
- The Clinic (11 dic 2026). [Contaminación del río Mapocho: vecinos denuncian a Anglo American ante la SMA y solicitan suspender instalaciones de Los Bronces](https://theclinic.cl/2026/12/11/contaminacion-del-rio-mapocho-vecinos-denuncian-a-anglo-american-ante-la-sma-y-solicitan-suspender-instalaciones-de-los-bronces).
- G5 Noticias (12 dic 2026). [Contaminación del río Mapocho: vecinos de la cuenca denuncian a Anglo American ante la SMA y solicitan suspender instalaciones de Los Bronces](https://g5noticias.cl/2026/12/12/contaminacion-del-rio-mapocho-vecinos-de-la-cuenca-denuncian-a-anglo-american-ante-la-sma-y-solicitan-suspender-instalaciones-de-los-bronces/).
- SMA. [Registro que nombra a la Junta de Vigilancia de la tercera sección del Mapocho y a la asociación de canalistas de Mallarauco](https://snifa.sma.gob.cl/General/Descargar/20612091330).
- Escuela de Salud Pública, Universidad de Chile (16 dic 2026). [Contaminación en el río Mapocho: alertan graves riesgos para la salud infantil y la seguridad alimentaria tras derrames mineros](https://saludpublica.uchile.cl/noticias/248580/contaminacion-en-el-mapocho-riesgos-sanitarios-y-agricolas-por-metales).

**Kit casero y seguridad**

- Water TechniX. [Copper and metal test strips, 0–0.5 ppm](https://mrpoolman.com.au/pages/pool-water-copper-and-metal-testing).
- OSHA. [Manganese compounds and fume: exposure limits, including the ACGIH TLV](https://www.osha.gov/chemicaldata/501).
- NFPA. [Home fires started by smoking materials](https://www.maine.gov/dps/fmo/sites/maine.gov.dps.fmo/files/inline-files/nfpa_home_fires_started_by_smoking.pdf).
- Journal of Occupational Medicine and Toxicology (2012). [Residential cigarette smoking and indoor PM2.5 with and without ventilation](https://occup-med.biomedcentral.com/track/pdf/10.1186/1745-6673-7-14).

**Ethos, derecho, medios y aliados**

- El Ciudadano (9 dic 2026). [Manganeso en el Mapocho: científicos advierten que no hay datos públicos sobre cuánto pudo llegar a los hogares](https://www.elciudadano.com/?p=1185484).
- SMA. [Preguntas frecuentes sobre Entidades Técnicas de Fiscalización Ambiental (ETFA)](https://entidadestecnicas.sma.gob.cl/Files/documentos/Preguntas%20frecuentes%20ETFA-IA.%20v.08docx.pdf).
- Ministerio del Medio Ambiente. [Escazú nos reúne, Chile participa](https://mma.gob.cl/wp-content/uploads/2024/01/Escazu_Cuadernillo.pdf).
- Smith AH, Marshall G, Roh T, Ferreccio C, Liaw J, Steinmaus C (2018). [Lung, bladder, and kidney cancer mortality 40 years after arsenic exposure reduction](https://pmc.ncbi.nlm.nih.gov/articles/PMC6059241). Journal of the National Cancer Institute.
- Bouchard MF y otros (2011). [Intellectual impairment in school-age children exposed to manganese from drinking water](https://pmc.ncbi.nlm.nih.gov/articles/PMC3018493). Environmental Health Perspectives 119(1), 138–143.
- [Review of manganese neurotoxicity and manganism](https://pmc.ncbi.nlm.nih.gov/articles/PMC4613768), PubMed Central PMC4613768.
- Ministerio del Medio Ambiente. [Informe de calidad 2015, NSCA cuenca del río Maipo](https://humedaleschile.mma.gob.cl/wp-content/uploads/2019/02/1Informe-de-Calidad-2015_20190702.pdf).
- El Desconcierto (11 dic 2026). Nota sobre la crítica a la poca cobertura en televisión de la contaminación del Mapocho ([enlace](https://eldesconcierto.cl/medio-ambiente/es-curioso-la-critica-manalich-poca-cobertura-matinales-y-la-tv-contaminacion-del-rio-mapocho-n5464836)).
- CLAPES UC (17 dic 2026). Entrevista a su coordinador de salud sobre riesgos de la contaminación en el río Mapocho ([enlace](https://clapesuc.cl/en-los-medios/entrevista-a-jaime-manalich-coordinador-de-salud-de-clapes-uc-sobre-riesgos-de-la-contaminacion-en-el-rio-mapocho)). Radio Universidad de Chile.
- El Desconcierto (15 dic 2026). [Contaminación del río Mapocho: Greenpeace denuncia a Anglo American ante la SMA](https://eldesconcierto.cl/medio-ambiente/contaminacion-del-rio-mapocho-greenpeace-denuncia-anglo-american-la-sma-n5464918).
- Ley 19.300, [texto en BCN](https://www.bcn.cl/leychile/navegar?idNorma=30667); art. 54, [texto publicado por el Consejo de Defensa del Estado](https://www.cde.cl/transparencia/docs/LEY_19300_art54.pdf); art. 63 según lo aplicó el Tercer Tribunal Ambiental ([Diario Constitucional](https://www.diarioconstitucional.cl/ambiental/tercer-tribunal-ambiental-declara-inadmisible-demanda-por-dano-ambiental-deducida-contra-el-serviu-de-la-region-de-los-rios)); Quezada Fuentes R. (2023), [La prescripción en las acciones de reparación de daño ambiental y civil indemnizatoria de la Ley N° 19.300 a la luz del artículo 63](https://repositorio.uchile.cl/handle/2250/197190), Universidad de Chile.
- Harvard Law Review (2010). [Note on Donovan v. Philip Morris and medical monitoring, citing Ayers v. Township of Jackson](https://harvardlawreview.org/wp-content/uploads/2010/05/donovan_v_philip_morris.pdf).
- US Code, [42 U.S.C. §9658](https://law.justia.com/codes/us/2010/title42/chap103/subchapiii/sec9658/); Solicitor General de EE. UU., [escrito en Westinghouse v. Freier](https://www.justice.gov/osg/brief/westinghouse-v-freier-petition).
- Corte Suprema del Reino Unido (2011). [Resumen de prensa que cita Fairchild v Glenhaven](https://caselaw.nationalarchives.gov.uk/uksc/2011/10/press-summary); portal jurídico del PNUMA, [Corby Group Litigation v Corby District Council](https://leap.unep.org/en/countries/gb/national-case-law/corby-group-litigation-v-corby-district-council); CMS, [Limitation Act 1980 and date of knowledge](https://cms.law/en/gbr/legal-updates/industrial-disease-claims-limitation-and-claimant-s-date-of-knowledge).
- Código Sanitario, art. 111 E. [Texto en BCN](https://www.bcn.cl/leychile/navegar?idNorma=5595); [iura.cl](https://iura.cl/csan/111-e).
- El Mercurio de Valparaíso (29 may 2019). [Suprema acusa omisión del Estado en caso de intoxicaciones y exige medidas](https://mercuriovalpo.cl/impresa/2019/05/29/full/cuerpo-principal/2).
- El Mostrador (18 oct 2023). [Chile es el primer país en convertir el ecocidio en ley](https://www.elmostrador.cl/cultura/2023/10/18/chile-es-el-primer-pais-en-convertir-el-ecocidio-en-ley/). Texto de la [Ley 21.595 en BCN](https://www.bcn.cl/leychile/navegar?idLey=21595) y del [Código Penal, art. 305, en BCN](https://www.bcn.cl/leychile/navegar?idNorma=1984).
- Emol (1 dic 2026). [Universidades son las instituciones con más confianza y alcalde Vodanovic el personaje mejor evaluado](https://emol.com/noticias/Nacional/2026/12/01/1218691/encuesta-cep-instituciones-y-figuras.html).
- Emol (27 jul 2017). Nota sobre el informe del Colegio Médico acerca del relleno sanitario en Til Til ([enlace](https://www.emol.com/noticias/Nacional/2017/07/27/868516/Colegio-Medico-revela-lapidario-informe-sobre-los-efectos-de-la-construccion-del-relleno-sanitario-en-Til-Til.html)).
- La Tercera. [Manganeso: alcaldes evalúan acciones legales](https://www.latercera.com/etiqueta/manganeso/).

El balance de masa y los factores de excitación se calcularon para esta propuesta a partir de los insumos citados. Los supuestos son 95 % de agua en la lechuga, 5 mL de lixiviado, una reacción de tira de 50 mL y una llama a 2.200 K. La estimación de escritorio de H-SAFE supone una salida del nebulizador de 0,8 mL/min, una sesión de 10 minutos y una pieza cerrada de 30 m³.

---

<a id="en"></a>

[🇨🇱 Español](#es) · **🇬🇧 English**

# Ceniza: full protocol

*The right to know what is in our water and food. Scientific and operational version; the general-public version is in [README.md](README.md#en). See also the [legal notice](AVISO_LEGAL.md#en).*

Dec 17, 2026 · @favilar

> **In brief.** When a river carries contaminants, the people who eat what it irrigates should not wait weeks to learn what is on their plate. Ceniza proposes an open network of volunteers, trained hubs and independent laboratories that, after an alarm, publishes within days a verifiable map of metals in water and vegetables. It measures with a small flame and a phone camera, with swimming-pool strips, blind controls and confirmation at two independent laboratories. Every raw datum is public, and every hypothesis states in advance how it could be refuted. Lead, cadmium and mercury go to the laboratory. It starts on the lower Mapocho and seeks critique and hands, above all in analytical, inorganic, natural-products, environmental and mining sciences: [How to join](#how-to-join).

## Summary

Ceniza is a proposal so that, after a contamination alarm, anyone can learn within days what is in the water and vegetables of their area. A volunteer network collects samples and reads water at home: manganese in a small flame filmed by phone, copper with a swimming-pool strip, plus pH and conductivity. Trained hubs ash food and read the full panel in a flame. Independent laboratories confirm a random subsample and every flagged sample. The first open map is a target of 72 hours; the first drill must show that it is possible.

Three design choices define it:

- **No result rests on trust.** Every reading can be recomputed from public raw images. Accuracy is measured continuously with blind controls and with split samples sent to two independent laboratories.
- **Food is measured directly**, not inferred from water. The typical range for each crop comes from the network’s own data, anchored to certified reference material and to Codex maximum levels.
- **Each target is assigned to the route that can physically read it**, as the table shows. The flame is not asked to do what it cannot.

| Target | Route | Standing |
| --- | --- | --- |
| Manganese in water | Home flame read at 403 nm, no reagents | Direct reading. Hypothesis H-MN; home safety is H-SAFE |
| Copper in water and leaf-ash leachate | Swimming-pool copper strip read by phone photo | Direct reading. Hypothesis H-CU |
| Conductivity and pH | Conductivity pen and pH strip | Direct reading |
| Sodium, calcium, strontium, lithium | Flame and phone camera, visible bands | Direct reading |
| Potassium, boron, manganese in food ash | Flame after ashing, a chemical split or conversion; hub tier only | Direct reading |
| Arsenic | Sealed commercial strip kit read by phone at hubs, plus copper, lithium and boron as proxies | The proxy model is hypothesis H-PROXY |
| Lead, cadmium, mercury | Laboratory confirmation | No visible-flame route yet. A citizen-grade route is an open sub-problem |

Each hypothesis is written down before measuring, with what would refute it and what would be done then. The decisions open before the pilot are under Phases, needs and open decisions.

## Why now: the Los Bronces discharges into the Mapocho

Between late November and early December 2026, according to the sources in the table, Santiago’s own river received mining discharge. Ceniza does not report the river’s status in real time. What matters for food is that untreated river water was used for irrigation: the metals it carried may have built up in crops, and that build-up has no public measurement. Manganese was measured at up to 94 times the irrigation limit of the Chilean standard NCh 1333 on 4 December 2026. According to El Desconcierto, a contamination signal on the same river in June 2025 did not lead the SMA to open a procedure.

| Date | Event |
| --- | --- |
| 14 Dec 2026 | The Los Bronces general manager told the Senate the discharges followed a weather event without precedent in 46 years of site records ([Emol](https://www.emol.com/noticias/Economia/2026/12/14/1219956/anglo-american-bronces-sma-senado.html)). The environmental regulator (SMA) expected to report its findings the following week |
| 13–14 Dec 2026 | Official monitoring by the water authority (DGA) at Los Almendros, Lo Barnechea: manganese rose from 4.07 to 10.86 mg/L. Manganese and copper exceeded irrigation limits by about 54 and 34 times, and cadmium (0.011 mg/L) by 10% ([School of Public Health, University of Chile](https://saludpublica.uchile.cl/noticias/248580/contaminacion-en-el-mapocho-riesgos-sanitarios-y-agricolas-por-metales)) |
| 8 Dec 2026 | The SMA verified that the discharge to the San Francisco river had stopped ([The Clinic](https://www.theclinic.cl/2026/12/08/superintendencia-del-medio-ambiente-asegura-que-los-bronces-detuvo-su-descarga-de-aguas-contaminadas-al-rio-mapocho/)) |
| 4 Dec 2026 | A study commissioned by the Santiago regional government measured manganese at 18.8 mg/L at El Arrayán and 14.4 mg/L at Parque de la Familia, against an irrigation limit of 0.2 mg/L. It warned of damage to sensitive crops ([T13](https://www.t13.cl/noticia/nacional/informe-del-gobierno-santiago-concluye-agua-del-rio-mapocho-no-era-apta-para-ri-15-12-2026)) |
| 27 Nov–6 Dec 2026 | According to G5 Noticias, residents estimate about 240 million litres of solution were discharged to the San Francisco river, from the company’s own figures. Families on Camino a Farellones rely on private wells whose contamination has not been ruled out ([G5 Noticias](https://g5noticias.cl/2026/12/12/contaminacion-del-rio-mapocho-vecinos-de-la-cuenca-denuncian-a-anglo-american-ante-la-sma-y-solicitan-suspender-instalaciones-de-los-bronces/)) |
| 1–2 Dec 2026 | Six of eight drinking-water plants serving Lo Barnechea, Vitacura and Las Condes stopped drawing from the river. The SMA ordered urgent measures ([Emol](https://www.emol.com/noticias/Economia/2026/12/14/1219956/anglo-american-bronces-sma-senado.html)) |
| 25 Nov 2026 | A power failure stopped the pumps holding acid process solution, which overflowed into the San Francisco river, a tributary of the Mapocho ([Emol](https://www.emol.com/noticias/Economia/2026/12/02/1218896/sma-anglo-american-aguas.html)) |
| June 2025 | According to El Desconcierto, the water authority (DGA) found copper, manganese, arsenic, iron, aluminium and sulphate above the norm in the Mapocho and the San Francisco. It closed its process without naming a responsible party and sent the records to the SMA, which opened no procedure ([El Desconcierto](https://eldesconcierto.cl/medio-ambiente/contaminacion-del-mapocho-metales-2025-quedo-investigar-informe-dga-apuntaba-los-bronces-n5464777)) |

María Teresa Muñoz Quezada, an epidemiology academic at the University of Chile’s School of Public Health, notes that these figures are for untreated water and do not by themselves show that the population was exposed through drinking water or food. She adds that «esta incertidumbre no justifica postergar las medidas de prevención» (this uncertainty does not justify postponing preventive measures). On effects, she says manganese and cadmium during pregnancy and childhood alter neurodevelopment; that prolonged manganese exposure in adults can cause Parkinson-like movement disorders; and that cadmium is associated with kidney damage, hypertension, cardiovascular disease and certain cancers. Because metals do not degrade and persist for decades, irrigation favours their uptake into vegetables and fruit. «Un alimento de apariencia saludable no garantiza que esté libre de contaminación» (a healthy-looking food does not guarantee it is free of contamination), she says, and calls for assessing soils and crops in areas irrigated from the basin ([School of Public Health, University of Chile, 16 Dec 2026](https://saludpublica.uchile.cl/noticias/248580/contaminacion-en-el-mapocho-riesgos-sanitarios-y-agricolas-por-metales)). Ceniza proposes to reduce that uncertainty with measurements.

Aguas Andinas states that the drinking water it distributes meets health standards, because the high manganese was measured in the river and not in treated water. Residents have asked for independent environmental monitoring with daily public results and an investigation of groundwater ([The Clinic](https://theclinic.cl/2026/12/11/contaminacion-del-rio-mapocho-vecinos-denuncian-a-anglo-american-ante-la-sma-y-solicitan-suspender-instalaciones-de-los-bronces)).

The 72-hour reaction window for this event has passed. A second window is open: crops irrigated from the Mapocho since late November are accumulating manganese, and December is peak irrigation.

## Design principle: verification replaces trust

The network takes no measurement on trust, its own included. Official data, company self-monitoring and Ceniza readings are all treated as claims to be checked against raw evidence and independent replication.

- **Raw evidence is public.** Every reading links to its unprocessed flame video, its sample photo and the controls of its batch, stripped of metadata and location data.
- **Accuracy is measured, not asserted.** Blind controls and certified reference material run in every hub batch. A random subsample goes to two independent laboratories.
- **Analysis is fixed in advance.** Hypotheses, thresholds and code are published before data are read.
- **Official datasets are plotted beside the network’s data as one more source.** Agreement and disagreement are both published; neither side settles a discrepancy by authority.

The same controls apply to the network itself, because a volunteer group can also be wrong or captured.

The model has a precedent. Safecast was set up by volunteers after the Fukushima accident in 2011 and built an open radiation dataset. A later comparison with the aerial survey of the US and Japanese governments found similar spatial patterns and statistically significant correlations where the two overlapped ([Hultquist and Cervone 2018](https://pure.psu.edu/en/publications/citizen-monitoring-during-hazards-validation-of-fukushima-radiati/)). Ceniza applies that model to a harder measurement: wet chemistry and flame emission instead of a radiation counter.

## Ethos and telos

Ceniza exists so that anyone can know, within days, what is in the water and food around them. It measures, publishes and explains what it measures. What is done with that information is for people and institutions to decide.

**Telos, by horizon**

| Horizon | Aim | Measured by |
| --- | --- | --- |
| Pilot, the lower Mapocho | An open, checked map of manganese and copper in irrigation water, wells and leafy crops downstream of Los Bronces | Samples per map cell; days from call to public data; agreement with the laboratories |
| Standing network | A trained network on call in every basin with a known source, with reference ranges per crop | Days from trigger to first map; basins covered; drills passed |
| Scientific | Citizen data robust enough for any institution to use | Sustained agreement with accredited laboratories; data cited or reanalysed by others; methods published and peer reviewed |

**Ethos**

1. **Right to know.** Data about what people drink and eat belongs to them. Three scientists writing about the Mapocho asked for a right-to-know protocol ("Protocolo del Derecho a Saber") for any chemical emergency, with public data within 24 hours ([El Ciudadano](https://www.elciudadano.com/?p=1185484)). Ceniza applies that rule to itself: raw readings within 24 hours, each with its tier and its error interval. A map cell turns to “outside the typical range” once it holds the number of concordant independent samples, from unrelated volunteers, set by the pre-registration; until then it shows the readings with their error and no label. Laboratory confirmation is added when it arrives.
2. **Verify, don’t trust.** The rule applies to companies, agencies and the network itself, through blind controls, split samples and public raw evidence.
3. **Attack every hypothesis.** Each claim has a test that could fail. A clean map is a result and is published with the same prominence as an alarm.
4. **Same rules for everyone.** Every company, agency, municipality and party is treated the same way. Ceniza endorses no candidate and no party, and gives the same data at the same hour to all of them.
5. **Do no harm.** No names of growers, stalls or households. Screening words, not verdicts. Corrections are as loud as the original.
6. **Participants are co-authors.** Volunteers get their own result first and privately, are credited in every dataset under the name or pseudonym they choose, or by their code only if they prefer, and can withdraw their samples.
7. **Independence before money.** Funding rules sit under Allies and conflicts of interest.
8. **Open by default.** Data, code and the measurement method are open.
9. **Exposure is the event.** Harm from neurotoxicants and carcinogens accumulates before it shows, so Ceniza records exposure as the event that matters and never treats the absence of symptoms as the absence of damage.

## Measurement method

One reader serves two sample routes, dried water residue and food ash. Both end as a few millilitres of acid solution sprayed into a gas flame and filmed by a phone through band-pass filters or a diffraction grating.

The building blocks exist separately. A student-built flame photometer read lithium from phone photographs with under 8% relative error ([Kulkarni et al. 2023](https://doi.org/10.1021/acs.jchemed.3c00720)). Flame photometry on instructor-built instruments is already taught in undergraduate laboratories ([Smith and Myers 2026](https://doi.org/10.1021/acs.jchemed.5c01550)), and a review covers chemical measurement from phone, webcam and scanner images ([García Ramos et al. 2025](https://doi.org/10.1021/acsomega.5c05125)). A lighter flame fed by a cosmetic ultrasonic nebuliser measured potassium down to 0.61 µM, using the ratio to an added caesium standard to cancel spray and flame variation. It needed an external infrared camera, because potassium’s main lines lie beyond the visible ([Dou et al. 2026](https://pubs.rsc.org/en/content/articlepdf/2026/nj/d6nj01549b)). Ceniza adds the chemistry that moves the signal into bands an unmodified phone can see, and the direct food route.

The route is branch F6 of the method brainstorm: chemical pre-treatment so that the signal lands in the visible range. Branch F4, arsenic converted to arsine gas, is used only inside a sealed commercial strip kit. Branches F2 (thermal ramp filmed with a spectral camera) and F3 (laser spark on a dried droplet) are upgrade paths for the elements a flame cannot excite.

**Home water kit**

At the concentrations found in the Mapocho, the home tier reads water directly, with no acids or solvents.

| Item | Reads | Citizen source |
| --- | --- | --- |
| Butane flame fed by an ultrasonic or vibrating-mesh nebuliser, filmed by phone through a filter centred near 403 nm, or a wide one of 5 to 10 nm | Manganese at 403 nm | Hardware and beauty shops; filter online. Example of the category: a rechargeable portable vibrating-mesh nebuliser, not yet tested with the flame. Ceniza has no commercial relationship with manufacturers or shops. |
| Swimming-pool copper strip, photographed beside a colour card inside a box with fixed light | Copper, 0 to 0.5 mg/L in steps | Pool shops. Strips read copper from 0 to 0.5 mg/L in four colour steps ([Water TechniX](https://mrpoolman.com.au/pages/pool-water-copper-and-metal-testing)) |
| Conductivity pen | Total dissolved salts | Hardware and aquarium shops |
| pH strip | Acidity of the discharge | Pharmacies and pool shops |
| Manganese sulphate micronutrient fertiliser, weighed on a 0.01 g jeweller’s scale | Calibration standards for manganese | Agricultural suppliers |

A standard laboratory multimeter is not a conductivity meter. Its DC resistance range polarises electrodes in water and drifts, so the kit uses a conductivity pen, which measures with alternating current.

Manganese and potassium share the 403 to 405 nm band. Each home reading is therefore taken as a difference against water from an unaffected tributary of the same basin, plus manganese standards made up in that same water. That difference cancels potassium only if the tributary and the river carry similar amounts. The bench checks this by adding potassium to a blank and measuring how much the 405 nm signal rises.

The nebuliser is the least tested part of the kit. Vibrating-mesh units, like the example, clog with particles and shift droplet size when the water carries sediment. The water is therefore strained through a coffee filter before the flame, and the home reading measures dissolved manganese, not total. The laboratory receives the same strained water, to compare with the flame reading, and an unstrained acidified portion, for the total. Because dissolved manganese never exceeds total, a home reading above the limit is also above it for the total; a reading below the limit does not rule the total out. The bench measures the nebuliser’s flow in mL/min and runs strained river water through it: if a standard’s signal varies by more than 20% over 10 samples, or the nebuliser clogs within 5, it is replaced by a piezo-disc ultrasonic unit.

**Bench tests of the manganese reading**

Manganese emits at 403.08, 403.31 and 403.45 nm, with a weaker line at 404.14 nm, and potassium at 404.41 and 404.72 nm ([NIST, manganese](https://physics.nist.gov/PhysRefData/Handbook/Tables/manganesetable2_a.htm); [NIST, potassium](https://physics.nist.gov/PhysRefData/Handbook/Tables/potassiumtable2_a.htm)). The closest pair is less than 1 nm apart, and a filter in this range passes all of these lines summed. A [flame-emission model](modelo/) built for this proposal, with these lines, Saha ionisation and Boltzmann populations between 1,900 and 2,300 K, gives the orders of magnitude that the bench must confirm. A 405 nm laser-line filter 1 nm wide is the worst choice: it puts manganese at its edge and potassium at its centre, and 1 mg/L of K reads as about 100 mg/L of Mn (model median). Through a filter 10 nm wide, 1 mg/L of K reads as about 0.085 mg/L of Mn (median; 0.0013 to 0.37 depending on temperature, ionisation and atomisation). A filter centred near 403 nm and 2 nm wide brings that down to about 0.017 mg/L. The filter is bought with its transmission curve, and the bench measures it. Before any call, the bench measures four things:

- **Potassium cross-talk.** Potassium chloride standards (0, 1, 5 and 20 mg/L K, from potash fertiliser or low-sodium salt) and manganese standards are read through the same filter, which gives each element’s signal per mg/L. The options are tried in order, moving to the next only if the one before fails:
  - K-1. The difference against the tributary is enough, level by level: for the 2 mg/L level, if potassium’s contribution, at the largest K difference measured between river and tributary, stays below 0.2 mg/L of manganese; for the 0.2 mg/L level, if it stays below 0.02 mg/L. With the 10 nm filter, the model puts those limits at K differences of about 2.4 and 0.24 mg/L, so K-1 would serve the 2 mg/L level and hardly the 0.2 level. A level that fails moves to K-2 or K-3 without taking the other with it.
  - K-2. Two-element correction: potassium is measured separately, by kit or in the laboratory, and its contribution subtracted, because the signals add ([Kulkarni et al. 2024](https://doi.org/10.1021/acs.jchemed.4c00386)). Potassium can also be measured in the same flame by its 766 and 770 nm lines, which the model puts at about 100,000 times brighter than the 404 nm lines, with a camera that has no infrared filter ([Dou et al. 2026](https://pubs.rsc.org/en/content/articlepdf/2026/nj/d6nj01549b)).
  - K-3. Spectrum from a diffraction grating, fitting the manganese and potassium shapes together. The fit separates them even where the lines overlap: in the model, separating potassium raises the noise on manganese only 1.07-fold at 1 nm resolution and 1.15-fold at 1.5 nm. What limits it is the calibration of the wavelength scale: at 1 nm resolution, a 0.1 nm error biases manganese by 5.9%, and a 0.05 nm error by 3.1%. The scale and the instrument’s line shape are calibrated in every session with the sodium doublet at 588.99 and 589.59 nm, from table salt in the flame ([NIST, sodium](https://physics.nist.gov/PhysRefData/Handbook/Tables/sodiumtable2_a.htm)), and with the potassium lines themselves. The grating qualifies if it recovers manganese within 10% in mixed manganese and potassium standards. The 404.14 nm manganese line carries under 0.01% of its emission at these temperatures and is left out of the fit.
  - K-4. Iron-floc split at the hub: manganese goes to the floc and potassium stays in the liquid (step F6a).
  - K-5. Laboratory only.
- **Grating set-up.** A 1,000 lines/mm diffraction-grating film, a condenser lens that images the flame onto a tall slit, and optionally a row of thin optical fibres that acts as the slit away from the heat. A resolution of 1 to 1.5 nm is enough, with a slit of about 110 to 160 µm at 100 mm from the grating, or twice that at 200 mm. A piece of DVD works, but its tracks are curved, and a Blu-ray gives no first order at 404 nm with light at normal incidence. Slit height does not worsen resolution, and summing its pixel rows raises the signal.
- **Integrating sphere against flicker.** The flame stays outside and its light enters through a port. A home-made 50 mm sphere leaves the exit about 5 to 10 times dimmer than the direct image of the flame, so it is kept only if, over the same 5-minute recording of a standard used for the Allan deviation, the frame-to-frame spread falls by more than the signal does.
- **Recording length.** Averaging N frames lowers random noise by the square root of N, but not drift or systematic error. A standard is recorded for 5 minutes and its Allan deviation computed: the recording length is its minimum, with no cap other than the sample volume available, and H-SAFE is tested at the longest session that length implies. If the minimum falls before 10 s, drift dominates, and what gets fixed is the burner or the nebuliser.

The food route and all acid work stay at hubs.

**Water route**

- **WATER-1.** Collect 1 L from the river, a canal or a private well. Record pH with a strip and conductivity with a pen.
- **WATER-2.** At home: strain the water through a coffee filter and read manganese in the flame and copper with a pool strip, each against blank and standards. The flame is used at home only once H-SAFE passes its hub stage. Stop here for the first map.
- **WATER-3.** At the hub, for trace levels: split the sample with shop reagents (step F6a). Iron(II) sulphate fertiliser and hydrogen peroxide form an iron hydroxide floc; household ammonia raises the pH without adding sodium. The floc carries arsenic, lead, manganese and molybdenum out of a litre into a few millilitres. Sodium, potassium, calcium, strontium, boron, lithium and copper stay in the liquid.
- **WATER-4.** At the hub: redissolve the floc in dilute hydrochloric acid. Read both fractions in the flame and run the arsenic strip on the floc fraction.

**Food route**

- **FOOD-1.** Take 400 g of fresh leaf and divide it into an unwashed half and a half washed in clean water. The difference between the two separates dust settled on the leaf from metal taken up through the roots.
- **FOOD-2.** Dry each half and weigh it. 200 g of fresh lettuce gives about 10 g dry, assuming 95% water.
- **FOOD-3.** Ash at the hub with a magnesium ashing aid, which holds arsenic in the ash. The laboratory standard is magnesium nitrate in a 500 °C muffle furnace, which recovered 91–98% of added arsenic from orchard-leaf reference material ([Leblanc and Jackson 1973](https://scilit.com/publications/de92f8d40b3770251ac1d5030cae1447)). A shop-grade version, milk of magnesia and a gas burner, is hypothesis H-ASH.
- **FOOD-4.** Leach the ash in 5 mL of dilute hydrochloric acid and filter.
- **FOOD-5.** Read the leachate in the flame and run the arsenic strip on it. Apply the F6a split only when manganese is wanted.

**What the phone reads**

| Band (nm) | Reads | Note |
| --- | --- | --- |
| 589 | Sodium | Suppressed with a notch or cobalt-blue filter when reading its neighbours |
| 554 and 622 | Calcium, as hydroxide bands | Internal reference for ratio readings in food |
| 461, and 606 to 682 | Strontium | Atomic line and hydroxide bands |
| 671 | Lithium | Flag for volcanic or geothermal water |
| 518 to 548 | Boron, after conversion to methyl borate | Hub tier only, because it uses methanol |
| 428 to 452 | Copper, as copper chloride | Main direct metal channel |
| 404 | Potassium in unsplit samples, manganese in the floc fraction | One filter centred near 403 nm, or a wide one, covers both |
| Strip colour | Arsenic | Sealed kit, photographed under fixed light |

In unsplit plant ash the 404 nm band is expected to read potassium. Its 404.4 nm line needs the same excitation energy as manganese at 403.1 nm, and the reference leaf holds 382 times more potassium than manganese by mass. That gives a potassium reading in the visible without modifying the phone.

Capture is RAW video with exposure, sensitivity and white balance locked. Each batch opens and closes with a blank and a standard. Readings are reported as ratios to an internal reference, which cancels spray and flame variation.

**Mass budget for one food sample**

The table takes certified spinach leaf (NIST SRM 1570a) as a stand-in for clean leaf, with 10 g dry mass, 5 mL of leachate and a 50 mL strip reaction.

| Element | In the sample | At the reader | Reader |
| --- | --- | --- | --- |
| Copper | 122 µg | 24 mg/L | Flame, copper chloride bands. Limit to be measured at bench (H-CU) |
| Manganese | 760 µg | 152 mg/L | Flame at 403 nm after the split |
| Strontium | 555 µg | 111 mg/L | Flame |
| Boron | 377 µg | 75 mg/L | Flame after conversion |
| Potassium, sodium, calcium | 290, 182 and 153 mg | 58.0, 36.4 and 30.5 g/L | Flame, after dilution |
| Arsenic, clean leaf | 0.68 µg | 13.6 µg/L | Strip and phone. Limit 9.2 µg/L in the laboratory, 21.9 µg/L in the field |
| Arsenic, 2.7 times clean | 1.84 µg | 36.7 µg/L | Strip and phone. Above both limits |
| Arsenic, 8.2 times clean | 5.58 µg | 111.5 µg/L | Strip and phone. Above both limits |
| Lead at the Codex limit for leafy vegetables | 60 µg | 12 mg/L | No visible-flame reader |

The certified values are from the [NIST certificate](https://tsapps.nist.gov/srmext/certificates/1570A.pdf). The strip limits are those of a commercial kit photographed by phone and compared with ICP-MS ([Haque et al. 2017](https://pmc.ncbi.nlm.nih.gov/articles/PMC5773362)). The 2.7 and 8.2 multiples are the arsenic increases reported for lettuce grown near Chilean copper smelters, relative to control lettuce ([Agronomy 2022, 12, 221](https://www.mdpi.com/2073-4395/12/1/221/htm)).

A 10 g dry sample places clean leaf between the laboratory and field limits, and the published contaminated cases above both. Reaching the field limit with clean leaf takes 16.1 g dry.

Lead has no visible-flame reader. Its usable visible line, at 405.8 nm, starts from a level 4.4 eV above ground. At an assumed flame temperature of 2,200 K its excitation factor is about a thousandth of that of manganese at 403 nm. Manganese sits about 2.5 nm away and outweighs lead about 13 to 1 even when lead is at the Codex limit. Cadmium and mercury have no visible line that a gas flame can excite, and mercury is lost on ashing. These three go to laboratory confirmation.

## Reference ranges: the typical signal for each crop

A reading is judged against the range of readings from reference samples of the same crop and wash state, not against a single number. This is the reference-interval method of laboratory medicine applied to vegetables.

- **Definition.** For each crop and channel, the reference interval is the central 95% of reference readings, bounded by the 2.5th and 97.5th percentiles.
- **Sample size.** Clinical laboratory practice asks for at least 120 reference individuals per partition, the number needed to put 90% confidence intervals on those limits. Robust or bootstrap methods serve below 120 ([Schnabl, Chan and Adeli 2008, on CLSI practice](https://pmc.ncbi.nlm.nih.gov/articles/PMC4975206)).
- **Partitions.** Crop, washed or unwashed, and basin. Each partition needs its own reference set.
- **Scoring.** Each reading is expressed as its distance from the partition median in robust standard deviations. The map shows that score and its tier, not a concentration.
- **Provisional, then direct.** Until laboratory results arrive, the range comes from all crowd samples with outliers trimmed. It becomes a direct reference interval once 120 laboratory-confirmed reference samples exist for the partition.

A range built from the crowd’s own data describes what is typical, which is not the same as what is safe. If a whole supply area is contaminated, its range moves with it. Three anchors prevent that.

| Anchor | What it fixes | Values |
| --- | --- | --- |
| Certified reference leaf in every hub batch | The reader’s scale, so that ranges from different hubs and dates are comparable | NIST SRM 1570a, dry mass: copper 12.22, manganese 76.0, arsenic 0.068, cadmium 2.876 mg/kg |
| Codex maximum levels | An external ceiling where one exists | Fresh weight. Lead: leafy 0.3 (not spinach), root and tuber 0.1, fruiting 0.05 mg/kg. Cadmium: leafy 0.2, root and tuber 0.1, fruiting 0.05 mg/kg (not tomato) |
| Laboratory-confirmed reference set | Which crowd samples count as reference | Only samples whose laboratory result is below the ceilings enter the reference set |

The Codex values are from the [General Standard for Contaminants and Toxins in Food and Feed, CXS 193-1995](https://www.mhlw.go.jp/content/11121000/001177115.pdf). That standard sets no maximum level for arsenic in any vegetable or fruit. For arsenic the ceiling is therefore the upper reference limit of laboratory-confirmed samples from basins without smelter or volcanic input, and the map states that choice.

## Quick-reaction network

A reaction runs from trigger to public map through three participant tiers, each limited to what it can do safely and checkably.

*Diagram: From alarm to a checked public map in 28 days (reaction flow · 6 stages, 3 tiers)*

Blind controls enter at the hub and laboratory tiers. The map labels every reading by the tier that produced it.

| Tier | Who | Does | Does not |
| --- | --- | --- | --- |
| Home | Adults with a phone | Collects and labels samples; reads pH, conductivity, copper by pool strip and, after training, manganese in a small flame under the home flame rules | Use acids, solvents or methanol; ash food; work with children in the room |
| Hub | Trained adults and students at schools, university groups and makerspaces. Students always work trained and supervised by a technically competent person, who is responsible for the session, and with the equipment and personal protective equipment each step requires. | Ashes food, splits samples, reads the full flame panel and the arsenic strip on a standard rig; runs the batch controls | See where a sample came from; publish results |
| Laboratory | Two independent accredited laboratories in Chile, with university laboratories as candidates; one in another country makes the design more robust | ICP-MS on a random subsample and on every flagged sample | Know which samples are flagged or duplicated |

**Stages and targets**

The times are design targets, tested by hypothesis H-SPEED.

- **Standby.** Hubs run controls monthly. Routine sampling builds the reference ranges, because a reaction is only as good as the baseline it is compared with.
- **Trigger.** An incident report (a spill, a smelter upset, a flood) or a cluster of independent citizen reports. Whoever organises the reaction activates it only if at least two of three people coordinating it agree, and publishes the reason together with their own name or that of their organisation.
- **Call, within 6 hours.** One post per platform with the area, the crops or water sources wanted, the number of samples per map cell and the collection points. The same pinned protocol card every time.
- **Collection, within 72 hours.** Each sample gets a code from a web form. The code, not a name, follows it.
- **First map, at 72 hours.** Sample coverage, plus pH and conductivity of water.
- **Hub readings, by day 7.** Flame channels and arsenic strips, scored against the reference range.
- **Laboratory confirmation, by day 28.** Two laboratories, blind to which samples are flagged.
- **Close-out.** A short public report, including what the reaction failed to measure.

**Social media rules**

- Whoever shares a reaction does so from their own accounts. The map and data live on an open web page, not on the platforms.
- No post carries a result that is not on the map with its raw evidence.
- Messaging groups coordinate hubs and collection points only.
- Corrections are posted with the same prominence as the original.

## Trust architecture

Each way the result could be wrong or bent has a control that an outsider can check.

| Failure | Control | What anyone can verify |
| --- | --- | --- |
| A reader drifts or is badly built | Every hub batch holds a blank, a spiked control and certified reference leaf. A batch outside tolerance is rejected whole | The control values of each batch |
| A volunteer mislabels or invents a sample | Coded samples, a photo with the code at collection, and duplicate sampling of each map cell by unrelated volunteers | Photos, and duplicate agreement per cell |
| A hub favours an outcome | Hubs see codes only. A share of each batch is blind duplicates and blind reference leaf | Blind-duplicate agreement per hub |
| Those coordinating a reaction steer the analysis | Hypotheses, thresholds and code are published before data are read | The dated pre-registration and the code |
| A laboratory errs or is leaned on | Split samples go to two independent laboratories, with blind duplicates and reference leaf among them | Agreement between the laboratories |
| Data are altered afterwards | Append-only public log with a cryptographic hash of every file. The log holds hashes, not images or locations; if a participant withdraws a sample, its files are deleted and its hash is marked as withdrawn | The hashes |
| A funder shapes the work | The funding rules under Allies and conflicts of interest. The full funding list is public | The list |
| Official data disagree | Both are plotted side by side, and the discrepancy is flagged for independent re-sampling | Both datasets |

Data, raw images and analysis code are public.

## Institutional use of the data

Ceniza measures and communicates what it measures. Its aim stays inside the technical frame: it files no complaints, lawsuits or bills, runs no campaigns and represents no one. It is the right to know put into practice, science by the people and for the people. Data are released at the same hour to everyone: the public, regulators, municipalities, organisations and the company. Each decides what to do with them.

*Diagram: Everyone receives the same public record at the same hour (one release, no early access)*

**Rules**

- No person or organisation, collaborator or not, receives data before release.
- Measurement never chooses sites, and never advances or delays a release, for legal, political or commercial reasons.
- Associated or collaborating organisations may use the public data in their own actions, on their own responsibility. They do not speak for Ceniza, and Ceniza does not speak for them.
- Ceniza members may explain the method to any party that asks, the company included, and testify on it when a court or prosecutor requires.

**How other institutions may use the data**

| Who | What the data can serve for |
| --- | --- |
| Environmental regulator (SMA) and public services | Guiding where to inspect and monitor. Compliance monitoring remains with technical entities authorised by the SMA (ETFA) ([SMA](https://entidadestecnicas.sma.gob.cl/Files/documentos/Preguntas%20frecuentes%20ETFA-IA.%20v.08docx.pdf)) |
| Health authorities and municipalities | Prioritising their own official sampling and informing residents |
| Courts and prosecutors | Evidentiary samples with chain of custody, if they request them |
| Researchers | Raw data and images for reanalysis |
| NGOs, resident groups and irrigators | Public information for their own decisions |
| Legislators | Technical evidence for discussing monitoring standards |

Access to environmental information is backed by Chilean law, through Ley 20.285 and the Escazú Agreement, to which Chile has been party since 11 September 2022 ([Ministry of the Environment](https://mma.gob.cl/wp-content/uploads/2024/01/Escazu_Cuadernillo.pdf)). Ceniza releases its data on the same principle.

**Evidence standard and chain of custody**

- Two classes of sample. Screening samples are collected by any volunteer, feed the map and are not used as evidence. Evidentiary samples are collected by a trained hub member with a witness, and the chain-of-custody form is filled in on the spot at the moment of collection, not afterwards: code, time, coordinates, photo of the site, seal number and both signatures. Each handover up to the laboratory is signed and photographed.
- Before the pilot, a lawyer with experience before the environmental courts reviews the form. If they conclude those samples would not be admitted or would carry little evidential weight, evidentiary samples are taken only through ETFA laboratories.
- Each evidentiary sample split three ways: a network laboratory, an ETFA-authorised or ISO 17025 laboratory, and a sealed counterpart offered to the company. If a prosecutor or court requests a sample, it is handed over with its chain-of-custody record, and from then on custody is theirs.
- Methods, raw readings and code fixed and dated before analysis.
- A dated sample archive kept for at least 40 years, the longest latency documented in Chile for a water contaminant: acidified water splits, dried leaf and sediment, each with its chain-of-custody record. The person or institution keeping the archive is named before the pilot and before the first evidentiary sample is taken; the preferred option is a university laboratory or a biobank, under a written agreement. The archive is the record of exposure: it documents what was in the water, food and sediment of each area, and when, before any disease appears. It allows later studies, with their own ethics review and the consent of the people involved, to compare diagnoses with this event and its baseline.

**Why record exposure**

Neurotoxic and carcinogenic damage accumulates silently. For neurotoxicants it often becomes clinically evident only after it is irreversible, and for carcinogens decades later. On this same event, Muñoz Quezada of the University of Chile’s School of Public Health holds that «esta incertidumbre no justifica postergar las medidas de prevención» (this uncertainty does not justify postponing preventive measures) ([ESP U. de Chile](https://saludpublica.uchile.cl/noticias/248580/contaminacion-en-el-mapocho-riesgos-sanitarios-y-agricolas-por-metales)). In Quebec, manganese at levels common in groundwater was associated with intellectual impairment in school-age children ([Bouchard and others, 2011](https://pmc.ncbi.nlm.nih.gov/articles/PMC3018493)). In manganism, neurological symptoms may worsen years after exposure stops ([review, PMC4613768](https://pmc.ncbi.nlm.nih.gov/articles/PMC4613768)). In Antofagasta, lung, bladder and kidney cancer mortality was still raised 40 years after arsenic exposure fell ([Smith and others, 2018](https://pmc.ncbi.nlm.nih.gov/articles/PMC6059241)).

The sample archive therefore records exposure when it happens, not when disease appears. It serves public health, research and any institution that later needs to study its effects.

**Legal and public-policy context**

This part describes, for its public interest, the legal routes that exist in Chile today and the public-policy questions to which data like Ceniza’s can contribute evidence. It is not legal advice. Ceniza uses none of these routes and promotes no bills: whoever wishes to use them does so on their own account and with counsel.

**Legal routes that exist in Chile**

| Route | What it allows | Who can use it | Relevant data or background |
| --- | --- | --- | --- |
| Complaint to the environmental regulator (SMA) | Inspection, urgent measures and sanctions | Anyone | Screening maps and laboratory confirmations. For compliance monitoring, operators must hire an SMA-authorised technical entity (ETFA) ([SMA](https://entidadestecnicas.sma.gob.cl/Files/documentos/Preguntas%20frecuentes%20ETFA-IA.%20v.08docx.pdf)), so evidentiary samples are split with an ETFA laboratory |
| Access to public information (Ley 20.285) and the Escazú Agreement | Release of official monitoring data, company reports and inspection records | Anyone. Chile has been party to the Escazú Agreement, on access to environmental information, participation and justice, since 11 September 2022 ([Ministry of the Environment](https://mma.gob.cl/wp-content/uploads/2024/01/Escazu_Cuadernillo.pdf)) | Official data that can be compared with the network’s |
| Action for repair of environmental damage (Ley 19.300, arts. 53 and 54), before the Environmental Court (Ley 20.600, art. 17) | Court order to repair the damage materially | People and organisations that suffered the damage, municipalities for events in their communes, and the State through its Defence Council (CDE) (Ley 19.300, art. 54, [BCN](https://www.bcn.cl/leychile/navegar?idNorma=30667); [text published by the CDE](https://www.cde.cl/transparencia/docs/LEY_19300_art54.pdf)). The same article lets any person ask the municipality to bring the action. The five-year limit in art. 63 runs from the evident manifestation of the damage ([Ley 19.300, art. 63, BCN](https://www.bcn.cl/leychile/navegar?idNorma=30667)), not from the discharge, as an Environmental Court applied it ([Diario Constitucional](https://www.diarioconstitucional.cl/ambiental/tercer-tribunal-ambiental-declara-inadmisible-demanda-por-dano-ambiental-deducida-contra-el-serviu-de-la-region-de-los-rios)). For neurotoxic and carcinogenic damage, evident manifestation usually comes after the damage is irreversible or decades after exposure, so this route opens only after the damage has occurred; the public-policy questions below address this point | Expert evidence on extent and duration: water, sediment and crop data with chain of custody |
| Protection action (recurso de protección) | Urgent orders to state bodies and companies | Affected people | In Quintero–Puchuncaví the Supreme Court used this route in 2019 to order the State to act on the intoxication episodes ([El Mercurio de Valparaíso](https://mercuriovalpo.cl/impresa/2019/05/29/full/cuerpo-principal/2)) |
| Criminal complaint | Prosecution of environmental crimes | Anyone, to the Public Prosecutor or the police | The Economic Crimes Law (Ley 21.595, 2023) added articles 305 and following to the Penal Code, which punish, among other conduct, discharging pollutants into inland waters in the cases those articles describe ([Penal Code, art. 305, BCN](https://www.bcn.cl/leychile/navegar?idNorma=1984); [Ley 21.595, BCN](https://www.bcn.cl/leychile/navegar?idLey=21595); [El Mostrador](https://www.elmostrador.cl/cultura/2023/10/18/chile-es-el-primer-pais-en-convertir-el-ecocidio-en-ley/)) |

**Public-policy questions these data can inform**

These questions are open in Chile. Ceniza takes no position on them; its data can serve as evidence for those who debate them.

1. **Right to know.** Should official and operator data be published raw within 24 hours after any chemical emergency? Three scientists writing on the Mapocho proposed this as a «Protocolo del Derecho a Saber» (right-to-know protocol) ([El Ciudadano](https://www.elciudadano.com/?p=1185484)).
2. **Food in monitoring.** Should sediments, irrigated crops and private wells be added to monitoring after mining discharges? The Maipo basin secondary quality standard (DS 53/2013) already defines surveillance areas and stations on the Mapocho ([Ministry of the Environment report](https://humedaleschile.mma.gob.cl/wp-content/uploads/2019/02/1Informe-de-Calidad-2015_20190702.pdf)).
3. **Real-time self-monitoring.** Should operators publish their self-monitoring in real time, discharge volumes included?
4. **Validated citizen data.** Should validated citizen data oblige the regulator to review them and respond within a fixed time?
5. **Exposure and latent harm.** If neurotoxic and carcinogenic damage becomes evident only once it is irreversible (see *Why record exposure*), should the law count from documented exposure rather than from the onset of symptoms? The debate spans four questions:
   - Should measured exposure above a health-based level, in water, food, soil or a biomarker, give a right to medical monitoring and preventive care paid by the party responsible, without waiting for disease?
   - Should no time limit run against health damage before diagnosis and knowledge of the cause, or be shorter than the documented latency of the pollutant?
   - Should there be a rebuttable presumption of causation for people on an exposure registry who develop a disease known to follow that pollutant? Chilean law already presumes causation for clinical-research harm once the damage is proven (Código Sanitario, art. 111 E, [BCN](https://www.bcn.cl/leychile/navegar?idNorma=5595); [iura.cl](https://iura.cl/csan/111-e)).
   - Should an exposure registry and health baseline be created for the affected population after any major release, funded by the party responsible? The Mapocho scientists proposed this for children and pregnant women.

**How other countries have handled it**

The United States and the United Kingdom have changed their law so that people harmed by toxic exposure are not shut out by time or by the limits of proof. Neither removed time limits altogether. Each moved the start of the clock to the moment the harm and its cause become knowable, and some went further on causation.

| Jurisdiction | Instrument | What it does | Topic for the Chilean debate |
| --- | --- | --- | --- |
| United States | Superfund law, CERCLA §309 (42 U.S.C. §9658), added in 1986 | Overrides earlier state start dates: the limitation period begins when the plaintiff knew or reasonably should have known that the injury was caused by the hazardous substance ([42 U.S.C. §9658](https://law.justia.com/codes/us/2010/title42/chap103/subchapiii/sec9658/)). Congress’s study group found that, with long latency, a clock that starts at exposure defeats most claims before the injured person knows of the injury ([US Solicitor General brief](https://www.justice.gov/osg/brief/westinghouse-v-freier-petition)). The Supreme Court held in CTS v. Waldburger (2014) that it does not override state statutes of repose ([Arnold & Porter](https://www.arnoldporter.com/en/perspectives/advisories/2014/06/us-supreme-court-holds-that-cercla-does-not-pree__)) | A start date tied to knowledge of the cause, and no absolute cut-off for health damage from pollution |
| United Kingdom | Limitation Act 1980, ss. 11, 14 and 33 | Personal injury claims run three years from the date of knowledge: knowing the injury is significant and attributable to the defendant. The court may disapply the limit where that is equitable ([CMS](https://cms.law/en/gbr/legal-updates/industrial-disease-claims-limitation-and-claimant-s-date-of-knowledge)) | Judicial discretion to admit late claims for latent disease |
| United Kingdom | Fairchild v Glenhaven (House of Lords, 2002) | For mesothelioma, defendants whose breaches materially increase the risk are jointly and severally liable if the disease develops ([UK Supreme Court summary](https://caselaw.nationalarchives.gov.uk/uksc/2011/10/press-summary)) | Causation by material increase in risk where science cannot apportion a single cause |
| United Kingdom | Corby Group Litigation v Corby District Council (High Court, 2009) | The council was held liable in public nuisance, negligence and breach of statutory duty for birth defects linked to reclamation of a steelworks from 1985 to 1997, more than a decade after the exposures ([UNEP law portal](https://leap.unep.org/en/countries/gb/national-case-law/corby-group-litigation-v-corby-district-council)) | Liability of public bodies that manage contaminated sites, and group litigation for clusters |

The closest legal analogue to the first of those questions is medical monitoring. In Ayers v. Township of Jackson (New Jersey, 1987), residents whose wells were contaminated by a landfill recovered the cost of medical surveillance without a manifest physical injury ([Harvard Law Review note](https://harvardlawreview.org/wp-content/uploads/2010/05/donovan_v_philip_morris.pdf)). About fifteen US jurisdictions allow such claims for asymptomatic people exposed accidentally; most others that have considered them have refused. Chile’s art. 63 counts from the evident manifestation of damage. Measured against the biology, that start comes after neurotoxic or carcinogenic damage has already occurred. Ceniza’s sample archive documents exposure when it happens, however that question is settled.

## Communication recommendations

Ceniza does not communicate on its own behalf. This section gathers recommendations for those who share results obtained with this protocol; each does so on their own account and under their own name.

The media strategy has one job per audience: recruit samplers fast, keep the public calm and informed, and give the full evidence to whoever must act on it. The open map is the source of truth, and every post points back to it.

There is room to fill. A former health authority publicly remarked on how little the subject appeared on morning shows, front pages and television ([El Desconcierto, 11 Dec 2026](https://eldesconcierto.cl/medio-ambiente/es-curioso-la-critica-manalich-poca-cobertura-matinales-y-la-tv-contaminacion-del-rio-mapocho-n5464836)).

The subject has reached policy research centres. CLAPES UC circulated an interview with its health coordinator on the “serious risks” of the Mapocho contamination, including water rationing and irrigation ([CLAPES UC, 17 Dec 2026](https://clapesuc.cl/en-los-medios/entrevista-a-jaime-manalich-coordinador-de-salud-de-clapes-uc-sobre-riesgos-de-la-contaminacion-en-el-rio-mapocho)).


**Audiences**

| Audience | What they need | Channel | Voice |
| --- | --- | --- | --- |
| Residents, irrigators and well owners in the basin | Where to collect, what their own result means, what to do | WhatsApp channels per collection point, community radio, local notice boards | Hub coordinators and neighbours |
| Consumers in Santiago | Whether their food and water are affected, in plain words | Short video (Instagram Reels, TikTok, YouTube Shorts), the map | STEM communicators and physicians |
| Journalists | Data, method and a person to call, the same hour | Press list, X and Bluesky, a press page with downloadable data | Scientific spokesperson |
| Regulators and legislators | The same data and methods, at the same hour as everyone | Public technical reports | Scientific spokesperson |
| Scientists | Methods and raw data to check or reuse | Preprint server, code repository, open dataset | Method leads |
| Food buyers and distributors | Basin-level evidence that can support their own testing | Technical briefings after the pilot | Scientific spokesperson |

**Cadence**

| Phase | Rhythm |
| --- | --- |
| Reaction (first 28 days) | Call within 6 hours; raw data daily within 24 hours of collection; one video a day of a real reading; a weekly briefing with laboratory results |
| Standby | A monthly post of hub controls and baseline maps; quarterly drills, announced in advance |
| Close-out | A public report, including what the reaction failed to measure |

**Tactics**

- **Show the flame.** The content is the measurement itself: a phone filming a real sample in the flame, the strip beside its colour card, and the laboratory result arriving later. Nothing is staged or reenacted.
- **Open kit days.** Hubs invite the press and the public to watch a batch run, blind controls included.
- **Counter-sample available.** Every evidentiary sample has a sealed counter-sample available to the company and the regulator.
- **Influencer and communicator kits.** A briefing pack, a home kit and the protocol card. Partners show real readings only and disclose any sponsorship. No paid content from parties with a conflict of interest.
- **Errors in public.** Every correction is posted on the same channels and with the same reach as the original.

**Rules**

- No message flags a place as affected before laboratory confirmation. The map follows its own labelling rules, and messages point to it.
- No fear content, no individual health advice, no partisan framing, and no politicians as spokespeople.
- Spokespeople come in threes: a scientist, a physician and a participant, so that no single face carries the network.
- Posts in Chilean Spanish; English editions for international press and science.

## Allies and conflicts of interest

Many groups already want what Ceniza measures. Each gets a role matched to its interest, and an ally with a stake in the result never touches the data before it is public.

| Ally | Signal of alignment | Role | Conflict and rule |
| --- | --- | --- | --- |
| Academia | Universities are the most trusted institution in the latest CEP survey ([Emol](https://emol.com/noticias/Nacional/2026/12/01/1218691/encuesta-cep-instituciones-y-figuras.html)). Scientists from Heidelberg, Universidad de Chile and Universidad de Tarapacá asked universities to join the measurement of the Mapocho event ([El Ciudadano](https://www.elciudadano.com/?p=1185484)) | Laboratory tier, method review, co-authorship | Low. Same blind controls as any laboratory |
| Environmental NGOs and resident groups | They have already filed complaints with the SMA and the PDI over the Mapocho event ([El Desconcierto](https://eldesconcierto.cl/medio-ambiente/contaminacion-del-rio-mapocho-greenpeace-denuncia-anglo-american-la-sma-n5464918), [The Clinic](https://theclinic.cl/2026/12/11/contaminacion-del-rio-mapocho-vecinos-denuncian-a-anglo-american-ante-la-sma-y-solicitan-suspender-instalaciones-de-los-bronces)) | Outreach and collection points; they use the public data in their own actions, without speaking for Ceniza | Perceived activism. They take no part in measurement and get no data before anyone else |
| STEM communicators and influencers | Public demand for explanation, with health interviews already running on manganese | Reach and recruitment, using real readings | Paid content. Sponsorship disclosed; no paid content from conflicted parties |
| Health professions | The Colegio Médico has an environment department with a record of local exposure reports ([Emol, 2017](https://www.emol.com/noticias/Nacional/2017/07/27/868516/Colegio-Medico-revela-lapidario-informe-sobre-los-efectos-de-la-construccion-del-relleno-sanitario-en-Til-Til.html)). Pediatric and nursing societies are natural candidates, given manganese’s effect on child development | Health interpretation, physician spokespeople, a health baseline protocol | Low. No individual clinical advice through Ceniza |
| Irrigators and organic growers | Irrigators are organised in the Mapocho third-section Junta de Vigilancia and the Mallarauco canal association; certified organic growers sell on purity | Canal access and samples | They may have a stake in the result. Their samples are blind like all others, and they hold no veto over publication |
| Municipalities | The Lo Barnechea mayor’s office said on 8 December that it monitors the San Francisco daily ([Emol, 8 Dec 2026](https://www.emol.com/noticias/Nacional/2026/12/08/1219396/sma-barnechea-agua-mapocho-francisco.html)), and on 12 December the municipalities of Vitacura, Las Condes and Lo Barnechea announced that they are weighing joint legal action ([T13, 12 Dec 2026](https://www.t13.cl/noticia/nacional/politica/contaminacion-del-mapocho-vitacura-las-condes-lo-barnechea-evaluan-acciones-leg-12-12-2026)) | Collection points; they use the public data in their own decisions | Partisan use. Every municipality receives the same data at the same hour, whatever its politics |
| Bottled-water and beverage companies | They have a commercial interest in how tap water is perceived | In-kind support, such as laboratory analyses, at most | **High**, because of that commercial interest. No branding near results, no influence over timing or wording, and money only through the pooled fund below |
| Food buyers and distributors | Domestic buyers have no residue testing pressure comparable to export markets | Access to the same public data as everyone. Any paid service is defined after the pilot, through a legal entity, and never changes what is published or when. | Medium. Paid services never change what is published |

**Funding rules**

- No money from operators whose discharges or emissions Ceniza measures, or from the agencies that regulate them.
- Other companies give only through a pooled fund, capped at 10% of annual income per donor (a draft value to be set by whoever manages the funds), with every donor listed publicly.
- No donor sees data before it is public, and no donor’s product appears beside a result.
- Individual donations and public research grants have no cap.
- While Ceniza has no legal form, money and equipment are received only through a university or non-profit organisation hosting the project, under an agreement that gives it no control over what is published or when.

## Hypotheses and pre-registration

Each hypothesis is written down before measuring: what it predicts, what it is compared with, what is measured, how large an effect and how many samples are needed, which result would refute it and what is done if that happens. Both outcomes are published. The thresholds are drafts; they are fixed at the evaluation session, before any data are read.

**H-CU. Copper by pool strip.** A swimming-pool copper strip read by phone photo classifies copper in water and in diluted leaf-ash leachate.

- Compared with: ICP-MS on a split of the same water or ash leachate.
- Metric: agreement with ICP-MS on the four strip steps (0, 0.1, 0.25, 0.5 mg/L after dilution) in at least 90% of 40 paired samples spanning a tenfold range.
- Refuted if: agreement below 75%, or two consecutive photos of the same strip read at different steps in more than 10% of cases.
- If it fails: the flame’s copper chloride bands at the hub.

**H-ASH. Arsenic survives shop-grade ashing.** Ashing with milk of magnesia over a gas burner retains arsenic.

- Compared with: magnesium nitrate in a muffle furnace, 91–98% recovery.
- Metric: recovery of arsenic added to reference leaf of at least 80%, in 10 replicates.
- Refuted if: recovery below 60%.
- If it fails: all ashing moves to hubs with a muffle furnace and laboratory-grade magnesium nitrate.

**H-WASH. The unwashed-minus-washed difference marks fallout.** The copper difference between the unwashed and washed halves is larger near a smelter than far from it.

- Compared with: paired halves from plots 25 km or more from the smelter.
- Metric: ratio of median differences, near (within 5 km downwind) over far, of at least 2, with 30 pairs per zone.
- Refuted if: ratio below 1.3.
- If it fails: report washed samples only and drop the fallout-versus-uptake claim.

**H-PROXY. Visible channels predict arsenic.** A per-basin model built from the visible readings classifies samples above the arsenic ceiling (10 µg/L in water, the upper reference limit in food).

- Compared with: ICP-MS arsenic on the same samples, and a comparator model that uses distance to the source only.
- Metric: sensitivity of at least 0.9 on sites held out from fitting, with 30 paired samples per basin.
- Refuted if: sensitivity below 0.8, or no gain over the distance-only model.
- If it fails: arsenic strip on every sample, with no proxy.

**H-REF. Crowd-derived ranges are stable.** Reference limits computed from two random halves of a partition agree, and they contain the laboratory-confirmed clean samples.

- Compared with: the direct reference interval from laboratory-confirmed samples.
- Metric: each half’s limits fall inside the other’s 90% confidence interval, and at least 90% of laboratory-confirmed clean samples fall inside the crowd-derived range, with 240 samples per partition: two halves of 120, the minimum clinical practice asks for each interval.
- Refuted if: fewer than 80% inside.
- If it fails: finer partitions by basin and season, or ranges from laboratory-confirmed samples only.

**H-SPEED. The network reacts in time.** An announced drill yields a first public map within 72 hours.

- Compared with: none; this is the first measurement.
- Valid sample: legible code and photo; date, time and place recorded at collection; and, where there is a flame reading, a blank and a standard in the same video. The form applies these rules automatically on receipt; nobody checks by hand in the first 72 hours.
- Metric: at least 100 valid samples and a first map within 72 hours of the call.
- Refuted if: more than 7 days in two consecutive drills, or more than 30% of samples rejected on receipt.
- If it fails: standing panels of pre-recruited households instead of open calls. If rejection is what fails, the rules are relaxed for the map and kept for samples going to a laboratory.

**H-MN. Manganese by home flame.** A home flame read at 403 nm, taken as a difference against unaffected tributary water, classifies strained Mapocho water at two levels: against the irrigation limit of 0.2 mg/L, and against 2 mg/L, ten times that limit, which is enough to recognise the discharge measured in December (4 to almost 19 mg/L).

- Compared with: dissolved manganese by ICP-MS on the same strained water.
- Metric: at 0.2 mg/L, sensitivity of at least 0.9 and specificity of at least 0.8; at 2 mg/L, sensitivity and specificity of at least 0.9. Both over 60 paired samples spanning the two levels, with readers blind to sample origin.
- Refuted if: sensitivity below 0.8 at 2 mg/L. If only the 0.2 mg/L level fails, the home reading reports only whether the water is above or below 2 mg/L.
- If it fails: home tier collects only, and the hub reads manganese after the iron-floc concentration step.

**H-SAFE. The flame reading dirties the room air no more than one cigarette, and causes no burns or fires.** It is tested in two stages: first 200 supervised sessions at hubs and, only if that stage passes, 20 homes up to 500 sessions. Until then the home tier only collects and reads pH, conductivity and copper.

- Compared with: the same room with one reference cigarette smoked, and with 10 minutes of a gas hob burner, each measured with the same instruments. The cigarette is a reference for air only; fire risk is measured by counting incidents.
- Metric: mean PM2.5, peak carbon monoxide and airborne manganese per session, measured with low-cost PM2.5 and CO monitors and filter sampling. Fire and burn incidents counted over all sessions of both stages.
- Refuted if: any air metric above the cigarette’s, or any burn or fire in either stage.
- If it fails: the home tier collects only, and the flame stays at hubs and in supervised community sessions.

Zero incidents do not prove zero risk. After 200 sessions without incidents, the per-session risk can still be as high as 1.5%, and after 500, 0.6% (95% upper confidence limit). Bringing it down to 0.1% takes about 3,000 sessions without incidents. Every session is therefore logged, and that limit is published with the number of sessions.

A desk estimate for H-SAFE sets its expected scale. Ten minutes of nebulising at 0.8 mL/min, an assumed flow that the bench measures, the most contaminated water measured (18.8 mg/L manganese) aerosolises about 150 µg of manganese. If all of it stayed airborne in a closed 30 m³ room, the concentration would be about 5 µg/m³. That is a quarter of the workplace limit for respirable manganese over an 8-hour shift, 20 µg/m³ ([OSHA, ACGIH value](https://www.osha.gov/chemicaldata/501)). Long-term residential guidance values are lower than workplace limits, which is why the rules require an open window. The dissolved solids would reach about 133 µg/m³ at 500 mg/L total salts. One cigarette in a closed room averaged about 1,050 µg/m³ PM2.5 ([residential smoking study, Journal of Occupational Medicine and Toxicology 2012](https://occup-med.biomedcentral.com/track/pdf/10.1186/1745-6673-7-14)). Nebuliser output, session length and room size are assumptions; H-SAFE replaces them with measurements. Before the home flame is allowed, the airborne manganese measured in H-SAFE is also compared with general-population inhalation reference values, and industrial hygiene specialists review that comparison.

**Rule for labelling a cell.** A map cell turns to “outside the typical range” when at least k of n independent readings, from at least two unrelated volunteers and at least two points of sale or collection, fall outside the typical range. The values of k and n are not set yet, because they depend on things known only by measuring: each tier’s sensitivity and specificity, from the bench tests, and how alike the readings within one cell are (ρ), estimated in the pilot. With those measurements, the collaborators decide together which probability of a false label (α) and of missing a cell with high levels (β) they accept, take k and n from the [sample-size table](modelo/celda_tamano_muestra.csv) and record them here with a date, before the reaction’s data are read. Until they are recorded, no cell carries a label and the map shows each reading with its error.

For reference, the [sample-size model](modelo/modelo_tamano_muestra_celda.ipynb), with the draft thresholds of H-MN and H-CU, α = 0.05 for the whole reaction, β = 0.20 and ten cells, needs 6 readings per cell at specificity 0.9 and 11 at the home tier’s specificity of 0.8 at 0.2 mg/L if ρ = 0.1, and finds no rule with up to 60 readings if ρ = 0.3. On those figures, a 100-sample drill is enough to label ten cells with hub readings, but not with home readings at 0.2 mg/L. Before any labelling, the rule is recalculated with the values the bench and the pilot measure.

## Safety, ethics and publication rules

- **Home flame rules.** They apply only once H-SAFE passes its hub stage; before that, the flame is used only at hubs. Adults only, after a short training. No children in the room. One small butane flame on a non-combustible tray, never left unattended, extinguished between samples. Window open, eye protection on, a fire blanket or extinguisher within reach, and no session after drinking alcohol or when drowsy. Water samples only.
- **Home safety benchmark.** The upper bound for air is one cigarette smoked in the same room, and the target is to approach the risk of cooking on a gas hob. Fire risk is not compared with tobacco: it is measured by counting incidents. It is a reference for measuring, not a message: calls and posts made with this protocol do not use it.
- **No acids, solvents or methanol at home.** Ashing, splitting, boron conversion and all acid work happen at hubs, with eye protection, gloves and ventilation.
- **Two hub hazards have their own rules.** Methanol burns with a nearly invisible flame, so the boron conversion is done only in a ventilated hub with a fire blanket at hand. Arsine is a lethal gas, so arsenic is measured only with sealed commercial kits used as their instructions say. Nobody improvises that reaction.
- **Screening words, not verdicts.** Results are published as “within the typical range”, “outside the typical range” or “confirmed by laboratory”. The words “safe” and “contaminated” are not used for screening results.
- **No names.** No grower, market stall, shop or household is named or locatable. The public map uses cells of 1 km or larger and shows a cell only when it holds three or more samples. A false alarm can ruin a small grower, and a false all-clear can harm the people who eat the food. Each donor receives their own result privately.
- **Minimal personal data.** A sample needs a code, a coarse location, a date and a photo. Real names are not collected.
- **Public sources only.** Vegetables are bought at points of sale open to the public, and water is taken from rivers, canals or taps with public access. The point of sale or collection is recorded, in cells of 1 km or larger. Nobody enters a farm or takes a sample that is not on sale or publicly available.
- **Private sources, with consent only.** Vegetables from one’s own garden or farm and water from a private well are accepted only with their owner’s written consent. The owner receives the result privately, and on the map those samples appear only in aggregate, in cells that cannot identify the farm or the well.
- **Clean images.** Before a photo or video is published, its metadata, GPS location included, are removed and it is cropped to the sample, the code, the strip or the flame. No faces, voices, recognisable interiors or number plates are published. Each sample’s public location is that of its map cell.
- **No individual health advice.** Readings describe food and water, not people.

## Phases, needs and open decisions

| Phase | Purpose | Tests | Needs at this stage |
| --- | --- | --- | --- |
| Bench | Build the rig and measure its limits on reference leaf and spiked solutions | H-CU, H-ASH, bench tests of the manganese reading | Phones, filters and a diffraction grating, burner and nebuliser, river water for the nebuliser test, muffle furnace access, one 60 g unit of NIST SRM 1570a, arsenic strip kits, ICP-MS for 50 paired samples |
| Pilot | One basin with a known gradient | H-WASH, H-PROXY, H-REF | Lower Mapocho: two or three hubs, 60 water pairs for H-MN, 480 lettuce samples for H-REF (two partitions, unwashed and washed, of 240 each; chard and spinach are added once H-REF passes), 200 hub sessions and then 20 homes for H-SAFE, two laboratories. Aconcagua: 60 smelter-gradient pairs |
| Drill | Announced reaction exercise through social media | H-SPEED | Accounts, web form, map page, collection points, 100 samples |
| Standby | Network on call, with more basins added | None | Monthly hub controls and routine baseline sampling |

**Bench gate.** No public call is made, and no water is read at home, until H-CU, H-ASH and the nebuliser test pass. A channel that fails moves to hubs or the laboratory, and the rest goes ahead.

The lower Mapocho is the pilot basin. It runs from the San Francisco confluence through Santiago to Padre Hurtado, Peñaflor, Talagante and El Monte, where it joins the Maipo. Its irrigators are organised, through the Junta de Vigilancia of the Mapocho’s third section and the Mallarauco canal association, among others ([SMA record](https://snifa.sma.gob.cl/General/Descargar/20612091330)). The tracer is manganese, with copper, pH and sulphate as the other signatures of an acid mining discharge. Reference water comes from tributaries without the discharge, and private wells on Camino a Farellones are sampled at their owners’ request.

The Aconcagua valley between Catemu and Llay Llay is the second basin. Published work found copper at 9.0 times and arsenic at 2.2 times background in soil 2.5 km from the Chagres smelter, with a clean comparison plot 25 km away ([Agronomy 2022, 12, 221](https://www.mdpi.com/2073-4395/12/1/221/htm)). Copper, arsenic and antimony are correlated in Catemu valley soils ([De Gregori et al. 2003](https://pubs.rsc.org/en/content/articlelanding/2003/em/b211469k)), which is the condition hypothesis H-PROXY needs.

**Who applies the protocol.** Ceniza is an open proposal, not an organisation. Whoever issues a call, receives volunteers’ data or runs a flame or hub session does so on their own account and is responsible for that activity, its permits, its insurance and the data they receive. Before a drill with volunteers, whoever organises it publishes the consent and privacy documents they will use.

**Decisions open before the pilot**

- [ ] Name. Ceniza is a working title.
- [ ] Pilot start date on the lower Mapocho, while the December irrigation window is open.
- [ ] The two laboratories in Chile, and whether a third abroad joins.
- [ ] Institution to host the project (a university or non-profit organisation), under an agreement that gives it no control over what is published. Each reaction is coordinated and signed by whoever convenes it, until a collaborating institution, for example a university, joins.
- [ ] Funding cap per donor, and whether to accept in-kind support from beverage and bottled-water companies at all.
- [ ] Which allies to approach first for the Mapocho pilot: the scientists behind the right-to-know letter, the irrigators’ associations and a physicians’ body are the candidates.
- [ ] Whether manganese is among the normed parameters of the Maipo basin secondary quality standard (DS 53/2013) ([Ministry of the Environment report](https://humedaleschile.mma.gob.cl/wp-content/uploads/2019/02/1Informe-de-Calidad-2015_20190702.pdf)). The answer shows whether official monitoring already covers manganese.

## How to join

A call to the scientific community, and above all to Chilean scholarship holders (becarios and becarias) working in or outside Chile in analytical, inorganic, natural-products, environmental and mining sciences. The contribution can be made remotely.

- **Critical review of the method.** Hypotheses H-MN, H-CU, H-ASH and H-PROXY rest on assumptions that a specialist can refute: the flame's detection limit for manganese, interference in the 403 to 405 nm band, arsenic recovery on ashing, and element correlations in soils and waters.
- **Laboratories.** ICP-MS on blind subsamples and flagged samples. Two independent laboratories, at different institutions in Chile, are needed. A more robust design adds a laboratory in another country, or sends it only acidified water or digested extracts, if sample export permits allow it.
- **Bench.** Laboratory time, certified reference material and access to a muffle furnace for the bench phase (H-CU, H-ASH).
- **Safety.** Review of the home flame rules and of the H-SAFE design by industrial hygiene and occupational health specialists.
- **Communication.** Science communicators and journalists who explain the results without alarm, using the screening words of this document.

Every critique is a contribution, including one that concludes the method does not work: both outcomes are published. Contact: @favilar.

## Annex: call and protocol card in Chilean Spanish

Both texts are templates for the home tier. Whoever publishes a call signs it with their own name or that of their organisation and a contact, and is responsible for that reaction and the data they receive. Ceniza is the proposal: it does not issue calls or receive samples itself. Fields in square brackets are filled in for each reaction.

**Call post**

```markdown
**LLAMADO · Protocolo Ceniza · [zona] · [fecha]**
Convoca: [nombre de la persona u organización] · [contacto]

¿Riegas, cultivas o compras verduras regadas con agua del [río o canal] en [zona]? ¿Tienes pozo? Necesitamos 100 muestras de agua y de lechuga, acelga o espinaca en 72 horas para medir metales de forma independiente y con datos abiertos.

1. Pide tu código en [enlace del formulario de quien convoca].
2. Guarda 400 g de la verdura sin lavar (una lechuga entera o un atado grande) en una bolsa limpia, o 1,5 L de agua como indica la tarjeta de protocolo.
3. Sácale una foto con el código a la vista y anota dónde y cuándo la compraste o cosechaste. Si es de tu huerta, tu predio o tu pozo, firma la autorización en [enlace].
4. Déjala en el punto de acopio más cercano: [lista].

No necesitas químicos ni equipos. No publicamos nombres de personas, ferias ni predios. Los datos y las fotos quedan abiertos en [enlace].
```

**Protocol card**

```markdown
**TARJETA DE PROTOCOLO · NIVEL CASA**

**Verduras y frutas**

- Manos limpias. No laves la muestra.
- 400 g por muestra, en una bolsa de papel o plástica nueva.
- Pega el código en la bolsa y saca una foto de la muestra con el código.
- Anota qué es, dónde la obtuviste (comuna y sector, sin dirección exacta) y la fecha.
- Guárdala en el refrigerador y entrégala dentro de 48 horas.

**Agua (río, canal o pozo)**

- Usa una botella plástica nueva de 1,5 L o más. Enjuágala tres veces con la misma agua que vas a muestrear.
- Llénala hasta arriba, ciérrala y pega el código.
- Anota la fuente (río, canal, pozo o llave), la comuna y el sector, la fecha y la hora.
- Mide el pH con una tira y la conductividad con un lápiz medidor. Saca una foto de cada lectura.
- Mide el cobre con una tira de piscina: mójala, espera lo que indica el envase y fotografíala junto a la carta de colores dentro de una caja de zapatos forrada en blanco, con el flash del teléfono como única luz. Saca dos fotos seguidas.
- Entrega el resto de la botella dentro de 48 horas.

**Lectura de manganeso con llama (solo adultos capacitados según este protocolo, y solo cuando quien convoca publique que la lectura en casa está habilitada según H-SAFE)**

- Solo agua. Nunca verduras, cenizas ni químicos.
- Sin niños en la pieza. Ventana abierta. Lentes de seguridad puestos.
- Una llama chica de butano sobre una bandeja que no arda, lejos de cortinas y papeles.
- Manta o extintor a mano. Nunca dejes la llama sola y apágala entre muestras.
- Cuela el agua con un filtro de café antes de ponerla en el nebulizador.
- Primero el blanco (agua de referencia), después los patrones y al final las muestras. Graba cada lectura con el teléfono en modo fijo.
- No lo hagas si tomaste alcohol o si tienes sueño.
- Si algo se quema o alguien se lastima, avisa el mismo día a quien convoca ([contacto]), aunque haya sido menor.

**Nunca**

- No uses ácidos, solventes ni metanol en casa. Eso se hace solo en los centros.
- No saques muestras de un predio o de un pozo sin permiso de su dueño.
- No publiques resultados por tu cuenta. Todos salen juntos en el mapa, con sus controles.
```

**Proposed bench log format**

This is a proposed set of fields, not a system. Real records would be kept on a public citizen-science platform or in REDCap forms, which store the date and author of every change. A log kept only in a phone or computer browser does not work as a record: it is lost when the data are cleared and it keeps no history. Field names are in English in both editions, so the files are the same in any language.

| Field | Content | Example |
| --- | --- | --- |
| `run_id` | Unique code for the run | RUN-20261218-003 |
| `datetime` | ISO 8601 date and time, with time zone | 2026-12-18T10:15-03:00 |
| `operator` | Operator code, never a name | OP-01 |
| `tier` | Bench, hub or home | bench |
| `hypothesis` | H-CU, H-ASH, H-MN, H-SAFE or nebuliser test | H-CU |
| `protocol_version` | Protocol version used | v0.3 |
| `sample_code` | Sample code | CZ-MAP-042 |
| `sample_class` | Screening or evidentiary | screening |
| `matrix` | Strained water, unstrained water, ash leachate, SRM 1570a, blank or fortified | water_strained |
| `element` | Element measured | Cu |
| `dilution_factor` | Dilution factor | 1 |
| `reading_value`, `reading_unit` | Reading and its unit, kept apart | 0.25 · mg/L |
| `icpms_value`, `icpms_unit`, `icpms_lab` | Laboratory reference and which of the two laboratories measured it | 0.23 · mg/L · LAB-A |
| `photo_1_step`, `photo_2_step` | Step read in each of the two strip photos | 0.25 · 0.25 |
| `nebuliser_flow_ml_min`, `clogged` | Measured nebuliser flow and whether it clogged | 0.78 · no |
| `raw_sha256` | SHA-256 fingerprint of the raw file, photo or video | e3b0c442… |
| `custody_seal` | Seal number, evidentiary samples only | — |
| `notes` | Temperature, light, filter lot | |

## Sources

- Hultquist C, Cervone G (2018). [Citizen monitoring during hazards: validation of Fukushima radiation measurements](https://pure.psu.edu/en/publications/citizen-monitoring-during-hazards-validation-of-fukushima-radiati/). GeoJournal 83(2), 189–206.
- Kulkarni PS and others (2023). [A Smart Phone Based Low-Cost Flame Photometer Constructed from a Scrap Oil Tin Container for Lithium Detection from Psychotropic Drugs for Undergraduate Students](https://doi.org/10.1021/acs.jchemed.3c00720). Journal of Chemical Education 100(12), 4811–4821.
- Smith ET, Myers DL (2026). [Teaching Flame Photometry with an Affordable, Durable, Instructor-Built Instrument Suitable for Large Chemistry Lab Sections](https://doi.org/10.1021/acs.jchemed.5c01550). Journal of Chemical Education 103(4), 2250–2255.
- García Ramos J, de Souza Júnior RS, Borges EM (2025). [How Digital Images Are Transforming Chemical Education: A Review of Laboratory-Based Applications](https://doi.org/10.1021/acsomega.5c05125). ACS Omega 10(30), 32651–32672.
- Kulkarni PS and others (2024). [Simultaneous Determination of Ni(II) and Co(II) in Aqueous Solution Using an Image-Based Do-It-Yourself Photometer](https://doi.org/10.1021/acs.jchemed.4c00386). Journal of Chemical Education 101(8), 3451–3458.
- NIST. Handbook of Basic Atomic Spectroscopic Data: strong lines of [manganese](https://physics.nist.gov/PhysRefData/Handbook/Tables/manganesetable2_a.htm), [potassium](https://physics.nist.gov/PhysRefData/Handbook/Tables/potassiumtable2_a.htm) and [sodium](https://physics.nist.gov/PhysRefData/Handbook/Tables/sodiumtable2_a.htm).
- Dou J and others (2026). [A smartphone-based dual-channel flame photometric platform and its application in ratiometric determination of potassium ions](https://pubs.rsc.org/en/content/articlepdf/2026/nj/d6nj01549b). New Journal of Chemistry.
- Leblanc PJ, Jackson AL (1973). [Dry ashing technique for the determination of arsenic in marine fish](https://scilit.com/publications/de92f8d40b3770251ac1d5030cae1447). Journal of AOAC International 56(2), 383–386.
- NIST (2023). [Certificate of analysis, SRM 1570a, Trace Elements in Spinach Leaves](https://tsapps.nist.gov/srmext/certificates/1570A.pdf).
- Haque E and others (2017). [Arsenic test strips read by phone camera, compared with ICP-MS](https://pmc.ncbi.nlm.nih.gov/articles/PMC5773362). Science of the Total Environment 618, 579–585.
- [Remediation of agricultural soils with long-term contamination of arsenic and copper in two Chilean Mediterranean areas](https://www.mdpi.com/2073-4395/12/1/221/htm). Agronomy 2022, 12(1), 221.
- Codex Alimentarius. [General Standard for Contaminants and Toxins in Food and Feed, CXS 193-1995](https://www.mhlw.go.jp/content/11121000/001177115.pdf), as amended in 2022. Copy hosted by Japan’s Ministry of Health, Labour and Welfare.
- Schnabl K, Chan MK, Adeli K (2008). [Pediatric reference intervals: critical gap analysis and establishment of a national initiative](https://pmc.ncbi.nlm.nih.gov/articles/PMC4975206). EJIFCC 19(2), 115–122.
- De Gregori I and others (2003). [Monitoring of copper, arsenic and antimony levels in agricultural soils impacted and non-impacted by mining activities, from three regions in Chile](https://pubs.rsc.org/en/content/articlelanding/2003/em/b211469k). Journal of Environmental Monitoring 5, 287–295.

**Los Bronces and the Mapocho, 2025–2026**

- El Desconcierto (10 Dec 2026). [Contaminación del Mapocho con metales en 2025 quedó sin investigar: Informe de DGA apuntaba a Los Bronces](https://eldesconcierto.cl/medio-ambiente/contaminacion-del-mapocho-metales-2025-quedo-investigar-informe-dga-apuntaba-los-bronces-n5464777).
- Emol (2 Dec 2026). [Riesgo para el agua potable: SMA ordena medidas “urgentes” a Anglo American por descargas que llegan al Mapocho](https://www.emol.com/noticias/Economia/2026/12/02/1218896/sma-anglo-american-aguas.html).
- Emol (14 Dec 2026). [Gerente de Los Bronces vincula contaminación del Mapocho a evento “sin precedente en los 46 años de operación”](https://www.emol.com/noticias/Economia/2026/12/14/1219956/anglo-american-bronces-sma-senado.html).
- T13 (15 Dec 2026). [Informe del Gobierno de Santiago dice que el agua del Río Mapocho no era apta para riego: “manganeso alcanzó casi 94 veces el límite”](https://www.t13.cl/noticia/nacional/informe-del-gobierno-santiago-concluye-agua-del-rio-mapocho-no-era-apta-para-ri-15-12-2026).
- Instituto Nacional de Normalización. NCh 1333.Of78, amended 1987, *Requisitos de calidad del agua para diferentes usos* (water quality requirements for different uses), table 1, maximum concentrations in irrigation water; declared an official standard by Decree No. 867 of 1978 of the Ministry of Public Works ([copy published by CIPER](https://ciperchile.cl/pdfs/11-2013/norovirus/NCh1333-1978_Mod-1987.pdf)).
- The Clinic (8 Dec 2026). [Superintendencia del Medio Ambiente asegura que Los Bronces detuvo su descarga de aguas contaminadas al río Mapocho](https://www.theclinic.cl/2026/12/08/superintendencia-del-medio-ambiente-asegura-que-los-bronces-detuvo-su-descarga-de-aguas-contaminadas-al-rio-mapocho/).
- The Clinic (11 Dec 2026). [Contaminación del río Mapocho: vecinos denuncian a Anglo American ante la SMA y solicitan suspender instalaciones de Los Bronces](https://theclinic.cl/2026/12/11/contaminacion-del-rio-mapocho-vecinos-denuncian-a-anglo-american-ante-la-sma-y-solicitan-suspender-instalaciones-de-los-bronces).
- G5 Noticias (12 Dec 2026). [Contaminación del río Mapocho: vecinos de la cuenca denuncian a Anglo American ante la SMA y solicitan suspender instalaciones de Los Bronces](https://g5noticias.cl/2026/12/12/contaminacion-del-rio-mapocho-vecinos-de-la-cuenca-denuncian-a-anglo-american-ante-la-sma-y-solicitan-suspender-instalaciones-de-los-bronces/).
- SMA. [Record naming the Junta de Vigilancia of the Mapocho’s third section and the Mallarauco canal association](https://snifa.sma.gob.cl/General/Descargar/20612091330).
- School of Public Health, University of Chile (16 Dec 2026). [Contaminación en el río Mapocho: alertan graves riesgos para la salud infantil y la seguridad alimentaria tras derrames mineros](https://saludpublica.uchile.cl/noticias/248580/contaminacion-en-el-mapocho-riesgos-sanitarios-y-agricolas-por-metales).

**Home kit and safety**

- Water TechniX. [Copper and metal test strips, 0–0.5 ppm](https://mrpoolman.com.au/pages/pool-water-copper-and-metal-testing).
- OSHA. [Manganese compounds and fume: exposure limits, including the ACGIH TLV](https://www.osha.gov/chemicaldata/501).
- NFPA. [Home fires started by smoking materials](https://www.maine.gov/dps/fmo/sites/maine.gov.dps.fmo/files/inline-files/nfpa_home_fires_started_by_smoking.pdf).
- Journal of Occupational Medicine and Toxicology (2012). [Residential cigarette smoking and indoor PM2.5 with and without ventilation](https://occup-med.biomedcentral.com/track/pdf/10.1186/1745-6673-7-14).

**Ethos, law, media and allies**

- El Ciudadano (9 Dec 2026). [Manganeso en el Mapocho: científicos advierten que no hay datos públicos sobre cuánto pudo llegar a los hogares](https://www.elciudadano.com/?p=1185484).
- SMA. [Preguntas frecuentes sobre Entidades Técnicas de Fiscalización Ambiental (ETFA)](https://entidadestecnicas.sma.gob.cl/Files/documentos/Preguntas%20frecuentes%20ETFA-IA.%20v.08docx.pdf).
- Ministerio del Medio Ambiente. [Escazú nos reúne, Chile participa](https://mma.gob.cl/wp-content/uploads/2024/01/Escazu_Cuadernillo.pdf).
- Smith AH, Marshall G, Roh T, Ferreccio C, Liaw J, Steinmaus C (2018). [Lung, bladder, and kidney cancer mortality 40 years after arsenic exposure reduction](https://pmc.ncbi.nlm.nih.gov/articles/PMC6059241). Journal of the National Cancer Institute.
- Bouchard MF and others (2011). [Intellectual impairment in school-age children exposed to manganese from drinking water](https://pmc.ncbi.nlm.nih.gov/articles/PMC3018493). Environmental Health Perspectives 119(1), 138–143.
- [Review of manganese neurotoxicity and manganism](https://pmc.ncbi.nlm.nih.gov/articles/PMC4613768), PubMed Central PMC4613768.
- Ministerio del Medio Ambiente. [Informe de calidad 2015, NSCA cuenca del río Maipo](https://humedaleschile.mma.gob.cl/wp-content/uploads/2019/02/1Informe-de-Calidad-2015_20190702.pdf).
- El Desconcierto (11 Dec 2026). Report on criticism of the scant television coverage of the Mapocho contamination ([link](https://eldesconcierto.cl/medio-ambiente/es-curioso-la-critica-manalich-poca-cobertura-matinales-y-la-tv-contaminacion-del-rio-mapocho-n5464836)).
- CLAPES UC (17 Dec 2026). Interview with its health coordinator on the risks of the Mapocho contamination ([link](https://clapesuc.cl/en-los-medios/entrevista-a-jaime-manalich-coordinador-de-salud-de-clapes-uc-sobre-riesgos-de-la-contaminacion-en-el-rio-mapocho)). Radio Universidad de Chile.
- El Desconcierto (15 Dec 2026). [Contaminación del río Mapocho: Greenpeace denuncia a Anglo American ante la SMA](https://eldesconcierto.cl/medio-ambiente/contaminacion-del-rio-mapocho-greenpeace-denuncia-anglo-american-la-sma-n5464918).
- Harvard Law Review (2010). [Note on Donovan v. Philip Morris and medical monitoring, citing Ayers v. Township of Jackson](https://harvardlawreview.org/wp-content/uploads/2010/05/donovan_v_philip_morris.pdf).
- Ley 19.300, [text in BCN](https://www.bcn.cl/leychile/navegar?idNorma=30667); art. 54, [text published by the Consejo de Defensa del Estado](https://www.cde.cl/transparencia/docs/LEY_19300_art54.pdf); art. 63 as applied by the Third Environmental Court ([Diario Constitucional](https://www.diarioconstitucional.cl/ambiental/tercer-tribunal-ambiental-declara-inadmisible-demanda-por-dano-ambiental-deducida-contra-el-serviu-de-la-region-de-los-rios)); Quezada Fuentes R. (2023), [La prescripción en las acciones de reparación de daño ambiental y civil indemnizatoria de la Ley N° 19.300 a la luz del artículo 63](https://repositorio.uchile.cl/handle/2250/197190), Universidad de Chile.
- US Code, [42 U.S.C. §9658](https://law.justia.com/codes/us/2010/title42/chap103/subchapiii/sec9658/); US Solicitor General, [brief in Westinghouse v. Freier](https://www.justice.gov/osg/brief/westinghouse-v-freier-petition).
- UK Supreme Court (2011). [Press summary citing Fairchild v Glenhaven](https://caselaw.nationalarchives.gov.uk/uksc/2011/10/press-summary); UNEP law portal, [Corby Group Litigation v Corby District Council](https://leap.unep.org/en/countries/gb/national-case-law/corby-group-litigation-v-corby-district-council); CMS, [Limitation Act 1980 and date of knowledge](https://cms.law/en/gbr/legal-updates/industrial-disease-claims-limitation-and-claimant-s-date-of-knowledge).
- Código Sanitario, art. 111 E. [Text in BCN](https://www.bcn.cl/leychile/navegar?idNorma=5595); [iura.cl](https://iura.cl/csan/111-e).
- El Mercurio de Valparaíso (29 May 2019). [Suprema acusa omisión del Estado en caso de intoxicaciones y exige medidas](https://mercuriovalpo.cl/impresa/2019/05/29/full/cuerpo-principal/2).
- El Mostrador (18 Oct 2023). [Chile es el primer país en convertir el ecocidio en ley](https://www.elmostrador.cl/cultura/2023/10/18/chile-es-el-primer-pais-en-convertir-el-ecocidio-en-ley/). Text of [Ley 21.595 in BCN](https://www.bcn.cl/leychile/navegar?idLey=21595) and of [Penal Code, art. 305, in BCN](https://www.bcn.cl/leychile/navegar?idNorma=1984).
- Emol (1 Dec 2026). [Universidades son las instituciones con más confianza y alcalde Vodanovic el personaje mejor evaluado](https://emol.com/noticias/Nacional/2026/12/01/1218691/encuesta-cep-instituciones-y-figuras.html).
- Emol (27 Jul 2017). Report on the Colegio Médico’s findings on the Til Til landfill ([link](https://www.emol.com/noticias/Nacional/2017/07/27/868516/Colegio-Medico-revela-lapidario-informe-sobre-los-efectos-de-la-construccion-del-relleno-sanitario-en-Til-Til.html)).
- La Tercera. [Manganeso: alcaldes evalúan acciones legales](https://www.latercera.com/etiqueta/manganeso/).

The mass budget and the excitation factors were computed for this proposal from the cited inputs. The assumptions are 95% water in lettuce, 5 mL of leachate, a 50 mL strip reaction and a flame at 2,200 K. The H-SAFE desk estimate assumes a nebuliser output of 0.8 mL/min, a 10-minute session and a closed 30 m³ room.
