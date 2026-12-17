---
titulo: "La inteligencia artificial en la planificación: escanear el entorno y armar escenarios"
curso: "Planificación estratégica en América Latina"
posicion: "Capítulo 16 de 16"
url: https://aaramirez.github.io/planificacion-estrategica/16-ia-para-planificar.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# La inteligencia artificial en la planificación: escanear el entorno y armar escenarios

*Ricardo Benavides le hace a Daniela Ortiz una pregunta que el presupuesto no contesta: «¿qué probabilidad hay de que el año que viene no lleguemos a los 20 millones de EBITDA?». Daniela, a su vez, quiere que un asistente de IA lea todos los días las noticias del país y de la región. Este capítulo muestra qué puede hacer hoy la IA para vigilar el entorno, resumir documentos, proponer escenarios y simular el plan, qué riesgos trae y cómo se trabaja con ella sin darle la decisión. Harás tres laboratorios (un escáner de titulares, una simulación de Monte Carlo y una verificación de afirmaciones) y una práctica con el plan nacional de desarrollo de tu país.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/planificacion-estrategica/16-ia-para-planificar.html.

**Ricardo Benavides**, director general de **Alimentos Ejemplo**, un fabricante ficticio de alimentos envasados, le hace a **Daniela Ortiz** una pregunta en la última reunión del año: «El presupuesto de 2027 dice 21,78 millones de EBITDA (*Earnings Before Interest, Taxes, Depreciation and Amortization*, la utilidad antes de intereses, impuestos, depreciación y amortización). ¿Qué probabilidad hay de que no lleguemos ni a los 20?». Daniela sabe que el presupuesto da un solo número y que la pregunta pide una distribución. Esa tarde le pide a **Tomás Quintero**, analista de inteligencia de negocios, que la responda con una simulación. Y de paso le plantea otra idea: que un asistente de inteligencia artificial (IA, *artificial intelligence*, AI) lea cada mañana las noticias de la región y le avise de lo que mueve el plan. Tomás pone una condición: «Puedo hacer las dos cosas, pero la IA no firma nada».

Todos los datos de la empresa son **sintéticos**. En este capítulo nunca se pega información de una empresa real en un asistente, y la práctica final también lo pide.

## El asistente que lee todo el periódico: qué puede delegarse y qué no

Imagina a un practicante brillante que leyó todos los periódicos, todos los informes y todas las leyes, y que contesta en segundos. Tiene dos defectos. A veces dice con total seguridad algo que no existe, y no se acuerda de dónde lo sacó. Además, no conoce tu empresa ni lo que está en juego. Lo mandarías a leer, a resumir y a proponer ideas. No le dejarías firmar el plan.

> **Imagínalo así.** El practicante que lo leyó todo. Un **modelo de lenguaje** (*language model*) es un programa entrenado con una enorme cantidad de texto que escribe respuestas plausibles. Eso lo hace muy útil para leer, resumir y proponer, y por eso mismo puede equivocarse con soltura: su trabajo es producir texto que suene bien, no garantizar que sea cierto. Delegas la lectura y la primera idea; te quedas con la verificación y la decisión.

*Diagrama: **Qué se delega y qué no.** A la izquierda, en verde, lo que puede delegarse con verificación: leer y resumir documentos largos, clasificar noticias por factor, proponer incertidumbres, escribir borradores de historias, buscar lo que se pasó por alto y correr simulaciones. A la derecha, en naranja, lo que no se delega: elegir la apuesta estratégica, aceptar el riesgo, verificar las cifras clave, decidir qué se publica y compartir datos confidenciales de la empresa.* ([ver el diagrama](https://aaramirez.github.io/planificacion-estrategica/16-ia-para-planificar.html#16-diagrama-1))

La regla que sale de la figura es sencilla: **la IA acelera el trabajo de entender; la responsabilidad de decidir y de verificar sigue siendo de una persona con nombre**. Eso no es desconfianza hacia la tecnología. Una cifra que va a la junta tiene que tener alguien que responda por ella.

El curso trata dos usos del mundo de la planificación: la IA para leer y proponer (secciones 2 a 4) y la IA como parte de una simulación o pronóstico (sección 5). Para el uso de la IA como analista de datos en general, mira el capítulo [15 de «Analítica de datos para el negocio»](https://aaramirez.github.io/analitica-de-negocio/15-herramientas-e-ia-como-analista.html).

## Escanear el entorno (*horizon scanning*): noticias, normas, informes y redes, con fuentes citadas

En el capítulo [6](https://aaramirez.github.io/planificacion-estrategica/06-entorno-pestel-y-porter.html) se miró el entorno con el PESTEL (*Political, Economic, Social, Technological, Environmental and Legal*: político, económico, social, tecnológico, ecológico y legal) en un taller. El problema es que el entorno no se detiene después del taller: la ley que cambia en mayo o el arancel que baja en agosto aparecen cuando el plan ya está impreso. El **escaneo del entorno** (*horizon scanning*) es la práctica de buscar de forma sistemática las señales de cambio antes de que se conviertan en noticia grande, y de decidir cuáles importan para el plan. Una **señal débil** (*weak signal*) es un indicio pequeño, todavía sin mucho peso, de algo que podría crecer: un proyecto de ley en comisión, una startup que abre una línea nueva, una disminución en un precio que casi nadie mira.

Hacerlo a mano consume horas. Con ayuda de un asistente, el trabajo se divide en pasos, y en cada uno se sabe quién hace qué:

*Diagrama: **Escaneo del entorno con IA en seis pasos.** De arriba abajo: definir el foco y las fuentes (persona); recolectar noticias, normas e informes, siempre con enlace (la IA ayuda); clasificar por factor del PESTEL (la IA ayuda); valorar si importa y si es seguro (persona con apoyo de la IA); verificar la fuente original (persona); y registrar y llevar a la revisión trimestral (persona). La columna de la derecha dice quién hace cada paso.* ([ver el diagrama](https://aaramirez.github.io/planificacion-estrategica/16-ia-para-planificar.html#16-diagrama-2))

1. **Definir el foco y las fuentes.** Qué se vigila (el **tipo de cambio**, *exchange rate*, la regulación de alimentos, los precios del trigo) y dónde: el banco central, el diario oficial, los boletines de los gremios. Esta elección es de la persona, y es la que más cambia el resultado.
2. **Recolectar con enlace.** La IA junta los textos y devuelve cada hallazgo con su enlace. Sin enlace, la noticia no entra.
3. **Clasificar.** Cada hallazgo se asigna a un factor del PESTEL, a veces a dos. El laboratorio 1 te deja ver el mecanismo en pequeño.
4. **Valorar.** ¿Importa para Alimentos Ejemplo? ¿Qué tan seguro es? Aquí entra el conocimiento del negocio.
5. **Verificar** en la fuente original.
6. **Registrar y llevar a la revisión trimestral** del capítulo [14](https://aaramirez.github.io/planificacion-estrategica/14-planificacion-adaptativa.html), donde las señales confirmadas se vuelven disparadores de planes de contingencia.

El laboratorio siguiente tiene un clasificador sencillo, de diccionario de palabras, para que veas el mecanismo y también sus límites.

> **Laboratorio interactivo: Escáner de entorno: clasifica titulares por factor del PESTEL**
>
> Hay diez titulares inventados de la región, pensados para Alimentos Ejemplo. El laboratorio los asigna a los factores del PESTEL según las palabras que reconoce (aparecen resaltadas) y cuenta cuántos titulares caen en cada factor. Mueve el umbral para decidir cuándo una noticia cuenta como perteneciente a dos factores. También puedes borrar los diez y pegar los tuyos, uno por línea. Fíjate en las noticias sin factor y en las que caen en dos: ahí está la diferencia entre ordenar y entender.
>
> Se usa en la página: https://aaramirez.github.io/planificacion-estrategica/16-ia-para-planificar.html#16-lab-1

Un modelo de lenguaje real hace algo más fino que buscar palabras, porque lee la frase completa. Pero comparte el defecto de fondo: puede asignar mal una noticia con total seguridad. Por eso el paso 5 existe.

## Resumir y comparar: leer planes nacionales, informes anuales y regulaciones con ayuda de un modelo de lenguaje

Un plan nacional de desarrollo tiene cientos de páginas. Un informe anual, decenas. Una regulación nueva, a veces, un texto largo y técnico. Para un equipo de planificación, resumir y comparar documentos es probablemente el uso más provechoso de la IA, y el que mejor se puede controlar, porque el documento original existe y se puede abrir.

Un buen pedido de resumen tiene cinco partes:

- **El documento completo** (o el tramo que se quiere), pegado o adjuntado: la IA no debe «recordar» el texto, debe leerlo.
- **La pregunta concreta**: «¿Qué dice este plan sobre alimentos y agricultura?» rinde más que «resume».
- **La forma**: diez puntos, con la página de cada uno.
- **La orden de citar**: «cada punto con la página y una cita textual de una línea».
- **La salida honesta**: «si el documento no dice algo, escribe "no lo dice"; no completes con lo que sepas».

Comparar es igual. Para ver qué cambió entre dos versiones de una regulación, se piden las diferencias en una tabla: tema, versión anterior, versión nueva, página de cada una. Después, una persona comprueba tres o cuatro filas contra los documentos. Si las tres o cuatro son correctas, la tabla es útil; si una falla, se revisa toda.

Hay límites que conviene conocer. Los documentos muy largos pueden no caber de una vez en la **ventana de contexto** (*context window*) del modelo, que es la cantidad máxima de texto que puede leer a la vez, y entonces la IA resume por tramos y pierde el hilo. Las tablas, los gráficos y los anexos escaneados se leen peor que el texto corrido. Y las cifras son lo primero que se altera: un 8,4 % se vuelve un 4,8 % sin que se note. El laboratorio 3 es justamente ese ejercicio.

> **En la práctica.** Un equipo de planificación de una empresa de consumo masivo usa un asistente para sacar, cada semestre, qué dice el plan nacional de desarrollo, el presupuesto público y las normas del sector sobre su industria. El asistente produce una ficha por documento con puntos, páginas y citas textuales. **Una persona abre cada cita** de las cinco decisiones más importantes antes de que la ficha entre al archivo del plan. El ahorro no es no leer: es que la lectura se concentra en lo que se va a usar.

## Armar escenarios con IA: proponer incertidumbres, escribir historias y buscar lo que se pasó por alto

Los **escenarios** (*scenarios*) del capítulo [8](https://aaramirez.github.io/planificacion-estrategica/08-escenarios-shell.html) se construyen con un taller y un método: elegir las **incertidumbres críticas** (*critical uncertainties*), las que más importan y menos se pueden predecir; cruzar dos de ellas en una matriz y escribir una historia para cada cuadrante. Alimentos Ejemplo cruzó tipo de cambio (estable o con devaluación fuerte) con apertura comercial (abierta o cerrada) y obtuvo cuatro historias: «Mercado abierto», «Casa protegida», «Exportar para vivir» y «Tormenta».

La IA puede ayudar en tres momentos, y en los tres es una colaboradora, no la dueña:

*Diagrama: **Quién hace qué al armar escenarios.** Seis pasos alternados. Las personas eligen el tema y las incertidumbres críticas; la IA propone otras que faltan; las personas eligen los dos ejes y los nombres; la IA escribe un borrador de cada historia; las personas corrigen con lo que saben del negocio; la IA busca lo que se pasó por alto. Lo que decide y corrige siempre es de las personas.* ([ver el diagrama](https://aaramirez.github.io/planificacion-estrategica/16-ia-para-planificar.html#16-diagrama-3))

- **Proponer incertidumbres.** Después del taller, se le pasa la lista y se le pide: «¿qué incertidumbres importantes para un fabricante de alimentos en un país latinoamericano no están en esta lista?». Sirve para detectar puntos ciegos, por ejemplo cambios de hábitos de compra o una norma sanitaria. Pero lo que propone es una lista de candidatas, no la verdad.
- **Escribir las historias.** Con los ejes y la descripción de cada cuadrante, la IA redacta un borrador de la historia de 2031 de «Tormenta». Es un ahorro real: pasar de la hoja en blanco a un texto que se corrige. Ese texto tiene que pasar por quienes conocen el negocio, que descubrirán lo que es inverosímil.
- **Buscar lo que se pasó por alto.** Se le pide que critique: «¿qué supuesto de esta historia es más débil?», «¿qué señal nos avisaría con anticipación de que estamos en este escenario?». Funciona como el abogado del diablo.

Hay un riesgo propio de este uso. Los modelos tienden a producir historias genéricas y simétricas, con cuatro escenarios parecidos entre sí y un desenlace conveniente. Un escenario útil incomoda: obliga a una decisión que sin él no se tomaría. Si las cuatro historias suenan razonables y ninguna asusta, el trabajo no está terminado. Y la IA no sabe lo que tú sabes de tus clientes, tu planta y tu familia propietaria.

## Simulación y pronóstico: modelos de series de tiempo, simulación de Monte Carlo y sus límites con pocos datos

Hay dos herramientas numéricas que se suelen asociar con la IA. La primera es el **pronóstico con series de tiempo** (*time series forecasting*): una **serie de tiempo** (*time series*) es una lista de valores ordenados en el tiempo, como las ventas mensuales, y los modelos buscan patrones (tendencia, estacionalidad) para proyectarlos. Los clásicos son la **suavización exponencial** (*exponential smoothing*) y los modelos **ARIMA** (*AutoRegressive Integrated Moving Average*, autorregresivos integrados de media móvil), que explica el libro abierto de Hyndman y Athanasopoulos ([Forecasting: Principles and Practice](https://otexts.com/fpp3/)). Desde 2024 también hay **modelos fundacionales** (*foundation models*, modelos grandes entrenados con muchísimos datos y reutilizables sin volver a entrenarlos) para series de tiempo que se aplican sin entrenarlos de nuevo, como Chronos ([artículo](https://arxiv.org/abs/2403.07815)). El capítulo [13 de «Analítica de datos para el negocio»](https://aaramirez.github.io/analitica-de-negocio/13-prediccion-sencilla.html) enseña la predicción sencilla.

Hay un límite que el pronóstico de series no resuelve en América Latina. El tipo de cambio es el supuesto que más duele y el que peor se predice. En 1983, Richard Meese y Kenneth Rogoff mostraron que un modelo ingenuo, que supone que el tipo de cambio de mañana es el de hoy, predecía los tipos de cambio de las grandes monedas tan bien como los modelos económicos de la época, a horizontes de uno a doce meses ([Meese y Rogoff, 1983](https://users.ssc.wisc.edu/~behansen/390/MeeseRogoff.pdf)). Es un resultado muy discutido y revisado desde entonces, pero la lección práctica sigue en pie: **no se predice el tipo de cambio; se prepara el plan para un rango de valores**.

Para eso sirve la segunda herramienta: la **simulación de Monte Carlo** (*Monte Carlo simulation*). Su idea es la de ensayar un partido 5.000 veces antes de jugarlo. En lugar de calcular el presupuesto con un solo valor de cada supuesto, se hace así:

1. Para cada incertidumbre se describe un rango de valores posibles y qué tan probable es cada uno (por ejemplo, que el tipo de cambio ronde los 1.050 pesos con una variación típica de 10 %).
2. Se sortea un valor de cada una, se calcula el EBITDA con la fórmula del presupuesto y se anota el resultado. Esto es un «año posible».
3. Se repite 5.000 veces y se mira cómo quedan distribuidos los resultados.

El método nació en los años cuarenta entre los científicos de Los Alamos; el primer artículo que lleva su nombre, de Metropolis y Ulam, es de 1949: Metropolis y Ulam, «The Monte Carlo Method», *Journal of the American Statistical Association* 44(247), 1949 (DOI, *Digital Object Identifier*, `10.1080/01621459.1949.10483310`; la [página de Wikipedia sobre el método de Montecarlo](https://es.wikipedia.org/wiki/M%C3%A9todo_de_Montecarlo) cuenta su historia).

*Diagrama: **El Monte Carlo del presupuesto 2027.** A la izquierda, tres incertidumbres de entrada: tipo de cambio, inflación y ventas, cada una con su campana de valores posibles. En el centro, los 5.000 sorteos: cada uno es un año posible y se calcula su EBITDA. A la derecha, el histograma de los resultados con la meta de 20 millones marcada: los años en naranja, a la izquierda de la línea, son los que no la cumplen.* ([ver el diagrama](https://aaramirez.github.io/planificacion-estrategica/16-ia-para-planificar.html#16-diagrama-4))

Alimentos Ejemplo parte del caso base de los capítulos 13 y 14: precio y costos en pesos suben con la inflación, los costos variables siguen al volumen y los costos en dólares suben 2,5 % (el capítulo [13](https://aaramirez.github.io/planificacion-estrategica/13-del-plan-al-presupuesto.html) detalla el modelo). Con la inflación de 7 %, el tipo de cambio de 1.050 y el volumen en +3 %, el EBITDA da 21,78 millones. La simulación mueve esos tres supuestos.

> **Laboratorio interactivo: Monte Carlo del plan: ¿qué probabilidad hay de no llegar a la meta?**
>
> Tres deslizadores fijan cuánto puede variar el tipo de cambio, la inflación y el volumen de ventas; un cuarto dice cuánto se mueven juntas la devaluación y la inflación, y el último fija la meta de EBITDA. El laboratorio sortea 5.000 años posibles y dibuja la distribución del EBITDA, con la mediana, el rango del 80 % de los años y la probabilidad de no cumplir la meta. Abajo, una barra por incertidumbre muestra cuál pesa más. Prueba el botón «caso base» y compara con el presupuesto de un solo número, y mira el aviso de falsa precisión.
>
> Se usa en la página: https://aaramirez.github.io/planificacion-estrategica/16-ia-para-planificar.html#16-lab-2

Con los valores de partida del laboratorio (variación típica de 10 % en el tipo de cambio, 2,5 puntos en la inflación y 3 puntos en el volumen), el resultado es este: una mediana cercana a 21,6 millones, un rango del 80 % de los años entre 17,2 y 26,9 millones, y una probabilidad de **32 %** de quedar por debajo de 20 millones. Casi toda la dispersión viene del tipo de cambio. Ese es el mensaje para Ricardo: el caso base de 21,78 es un año posible entre muchos, y uno de cada tres años posibles queda debajo de los 20 millones.

Cuatro límites que siempre hay que decir en voz alta:

- **Con pocos datos no se conoce la dispersión.** El número «10 %» es un juicio apoyado en unos años de historia. El laboratorio lo muestra: con una incertidumbre 30 % menor o mayor, la probabilidad se mueve varios puntos. Importa más el orden de magnitud que el decimal.
- **Los saltos no entran bien.** Una devaluación de 20 % de un día para otro, como la del capítulo [2](https://aaramirez.github.io/planificacion-estrategica/02-inflacion-y-tipo-de-cambio.html), es más frecuente en la región de lo que una campana suave sugiere. Para eso están los casos de estrés y los disparadores.
- **El modelo es el que escribiste.** Si olvidaste que los precios no siempre suben con la inflación completa (el **traspaso**, *pass-through*), la simulación lo ignora con la misma convicción.
- **Que sean 5.000 sorteos no vuelve precisa la respuesta.** Los sorteos reducen el ruido del cálculo, no la ignorancia sobre el mundo.

Para otras técnicas de decisión bajo incertidumbre y simulación, el curso [«Investigación de operaciones»](https://aaramirez.github.io/investigacion-de-operaciones/12-decisiones-bajo-incertidumbre.html) las desarrolla; si quieres armar una calculadora como esta, el curso [«Artefactos interactivos en Claude»](https://aaramirez.github.io/artefactos-en-claude/) enseña a construir simuladores.

## Riesgos: alucinaciones, sesgos de datos del norte global, confidencialidad de la información de la empresa y falsa precisión

Los riesgos de usar IA para planificar son cuatro, y cada uno tiene un control concreto:

*Diagrama: **Cuatro riesgos y su control.** Alucinación: el asistente inventa cifras o citas; el control es pedir la cita con página y abrirla. Sesgo del norte global: sabe más del norte que de la región; el control es darle fuentes regionales. Confidencialidad: lo que pegas sale de la empresa; el control es no pegar datos internos. Falsa precisión: un número con decimales parece exacto; el control es mostrar rangos y supuestos.* ([ver el diagrama](https://aaramirez.github.io/planificacion-estrategica/16-ia-para-planificar.html#16-diagrama-6))

**Alucinaciones** (*hallucinations*): el modelo produce texto fluido pero falso o sin respaldo en la fuente. Es un fenómeno estudiado y se describe en la literatura técnica ([Ji y otros, 2023, «Survey of Hallucination in Natural Language Generation»](https://arxiv.org/abs/2202.03629)). En planificación aparece como una cifra cambiada, una cita que no existe o un «según el informe» que el informe no dice. El control es pedir cita con página y abrirla.

**Sesgo de los datos**: los modelos aprenden de un texto que viene sobre todo de ciertos países y lenguas. Lo que saben de la región, de su informalidad, de sus tipos de cambio y de sus regulaciones suele ser menos detallado y más propenso a copiar la lógica de economías del norte global, donde la informalidad pesa poco y el crédito es barato. Una respuesta que suena a manual de un país rico puede no aplicarse al tuyo. El control es dar fuentes regionales (la CEPAL, Comisión Económica para América Latina y el Caribe, o el banco central de tu país) y preguntar qué falta.

**Confidencialidad**: todo lo que se pega en un asistente se envía a un servicio externo, con las condiciones de uso de cada proveedor, que cambian. El plan a cinco años, los márgenes por producto y las listas de clientes son información que la empresa no debe pegar en una cuenta personal. El control es una política escrita: qué se puede pegar (documentos públicos), qué no (datos internos) y con qué cuenta. La regla de este curso: las prácticas usan documentos públicos y nunca datos de tu empresa.

**Falsa precisión**: una respuesta con «32,4 %» parece más sólida que «alrededor de un tercio». Pasa con la simulación y con el pronóstico. El control es mostrar siempre un rango, el supuesto más débil y lo que no se sabe. Para ordenar los riesgos de la IA en una organización existe además un marco voluntario del Instituto Nacional de Estándares y Tecnología de EE. UU. ([NIST, marco de gestión de riesgos de IA](https://www.nist.gov/itl/ai-risk-management-framework)).

El laboratorio 3 pone en práctica el control más importante: leer un resumen generado con IA y comprobar, afirmación por afirmación, si la fuente la respalda.

> **Laboratorio interactivo: Verifica la afirmación: ¿qué tan confiable es este resumen?**
>
> A la izquierda hay un informe económico ficticio de seis párrafos y, debajo, el resumen que escribió un asistente con nueve afirmaciones; el asistente dice tener un 94 % de confianza. Para cada afirmación, toca «Ver el párrafo» para resaltar la fuente que cita y marca si está «Respaldada» o «Sin fuente». Cuando termines, «Revisar mis marcas» te dice qué acertaste, el tipo de defecto de cada afirmación y el puntaje real de confianza del resumen, que compararás con el que decía el asistente.
>
> Se usa en la página: https://aaramirez.github.io/planificacion-estrategica/16-ia-para-planificar.html#16-lab-3

## Un flujo de trabajo con control humano: cómo pedir, cómo verificar y qué registrar («Plataforma agéntica empresarial» a fondo)

Con las secciones anteriores se arma un flujo de trabajo que se puede repetir. Tiene cinco pasos y cada uno tiene un responsable:

*Diagrama: **Flujo con control humano.** De arriba abajo: la persona pregunta con contexto y fuentes dadas; el asistente responde con citas y dice lo que no sabe; la persona verifica cifras y citas en la fuente original; la persona registra el pedido, el modelo, la fecha, las fuentes y quién verificó; y la persona decide y firma. Una flecha punteada vuelve del paso 3 al 1 cuando la verificación no cuadra.* ([ver el diagrama](https://aaramirez.github.io/planificacion-estrategica/16-ia-para-planificar.html#16-diagrama-5))

1. **Pedir bien.** Con contexto («soy el equipo de planificación de un fabricante de alimentos»), el documento o la fuente, el formato y la orden de citar y de decir «no lo dice».
2. **Recibir con citas.** Una respuesta sin cita no es una respuesta utilizable para el plan.
3. **Verificar.** Se abren las citas de lo que se va a usar: las cifras, las fechas, los nombres, y lo que mueve una decisión. No hace falta verificar todo con la misma intensidad, sino en proporción a lo que está en juego.
4. **Registrar.** Una ficha corta con el pedido, el nombre y la versión del modelo, la fecha, las fuentes, lo que se verificó y quién lo hizo. Si dentro de un año alguien pregunta de dónde salió un supuesto, la respuesta existe.
5. **Decidir.** Una persona, con nombre, que responde por la decisión.

Cuando el trabajo se repite todos los meses, este flujo se puede automatizar: un **agente de IA** (un programa que ejecuta pasos por su cuenta, apoyado en un modelo de lenguaje) que ejecuta los pasos 1 y 2, con las mismas fuentes y los mismos controles. Ahí aparece una pregunta nueva, la de cuánta autonomía darle y cómo auditar lo que hizo, que el curso [«Plataforma agéntica empresarial»](https://aaramirez.github.io/plataforma-agentica-empresarial/) desarrolla a fondo (por ejemplo, en [autonomía y AgentOps](https://aaramirez.github.io/plataforma-agentica-empresarial/15-autonomia-y-agentops.html); **AgentOps** es la práctica de operar, vigilar y auditar a los agentes, como el DevOps lo hace con el software). Para este curso basta con la regla: **cuanta más autonomía, más registro y más verificación**.

Los datos que se le dan al asistente también son un asunto de gobierno: el curso [«Ciclo de vida y gobierno del dato»](https://aaramirez.github.io/ciclo-de-vida-del-dato/) explica qué datos se pueden usar con IA y bajo qué reglas. En Alimentos Ejemplo, **Gabriela Ferreyra** fijó una lista corta: solo documentos públicos y datos ya publicados; nada de clientes, márgenes ni el borrador del plan; y la ficha de registro como condición para que un resultado entre al plan.

### Práctica (en el navegador): Resume el plan nacional de desarrollo de tu país y verifica tres puntos

Usa el asistente de IA gratuito que ya tengas (el que sea) y **solo documentos públicos**: no pegues nada de tu empresa. Busca el plan nacional de desarrollo de tu país, o su documento de estrategia más reciente, en el sitio de planeación del gobierno o en el [Observatorio Regional de Planificación para el Desarrollo de la CEPAL](https://observatorioplanificacion.cepal.org/es).

1. Adjunta el documento o pega el capítulo que te interese, y envía este pedido, adaptando lo que va entre paréntesis:

```
Resume este plan nacional de desarrollo (nombre del documento) en diez puntos sobre economía, comercio y alimentos. Para cada punto escribe la página y una cita textual de una línea. Si el documento no dice algo, escribe "no lo dice". No agregues información que no esté en el texto.
```

2. Elige tres de los diez puntos, uno con una cifra, uno con una meta y uno con una fecha. Ábrelos en el documento original, en la página que el asistente indicó.
3. Marca cada punto como «correcto», «alterado» (cambió la cifra, la meta o la fecha), «suavizado» (se perdió un matiz) o «inventado» (el documento no lo dice).
4. Vuelve a escribir el pedido para corregir lo que falló y compara el resultado.

**Qué observar:** cuáles cifras o metas el resumen inventó, omitió o suavizó, y si la página que citó era la correcta. Es normal que alguna página no coincida o que una meta salga redondeada. Fíjate también en qué cambió cuando pediste la cita textual y la respuesta «no lo dice»: suelen disminuir las invenciones, pero no desaparecen. El resultado depende del asistente y de la versión, así que el tuyo puede ser distinto al de otra persona.

### Pruébate

- **¿Qué se delega en un asistente de IA y qué no?**
  Respuesta: Se delega con verificación la lectura, el resumen, la clasificación y los borradores. No se delega la apuesta estratégica, aceptar el riesgo, verificar las cifras clave ni compartir datos confidenciales.
- **¿Qué es el escaneo del entorno (*horizon scanning*)?**
  Respuesta: Buscar de forma sistemática señales de cambio antes de que sean noticia grande y decidir cuáles importan para el plan.
- **¿Por qué un buen pedido de resumen pide página y cita textual?**
  Respuesta: Porque obliga a que cada punto tenga respaldo que una persona pueda abrir y comprobar, y reduce las invenciones.
- **¿Qué muestra una simulación de Monte Carlo que no muestra un presupuesto de un solo número?**
  Respuesta: La distribución de los resultados posibles: un rango de EBITDA y la probabilidad de no llegar a una meta, en lugar de un único año posible.
- **¿Por qué 5.000 sorteos no garantizan una respuesta precisa?**
  Respuesta: Porque reducen el ruido del cálculo, pero la respuesta depende de los supuestos y de qué tan bien se conoce la dispersión, y con pocos datos eso se conoce mal.
- **¿Qué debe tener el registro de un uso de IA en el plan?**
  Respuesta: El pedido, el modelo y la fecha, las fuentes, lo que se verificó y quién lo verificó.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la **temperatura** de un modelo de lenguaje y por qué dos respuestas a la misma pregunta pueden ser distintas?
   Pista: busca «temperatura modelo de lenguaje qué es».
2. ¿Qué es la **generación aumentada por recuperación** (RAG, *retrieval-augmented generation*) y cómo ayuda a que un asistente cite documentos de la empresa?
   Pista: busca «RAG retrieval augmented generation qué es».
3. ¿Qué es una **distribución normal** y qué significa decir que una variable tiene una «desviación típica» de 10 %?
   Pista: busca «desviación estándar explicada».
4. ¿Qué es una **cola gruesa** (*fat tail*) y por qué importa para las devaluaciones?
   Pista: busca «fat tails eventos extremos».
5. ¿Qué es la **correlación** entre dos variables y por qué en la simulación se mueven juntas la devaluación y la inflación?
   Pista: busca «correlación qué es ejemplo».

### Para saber más

- [Hyndman y Athanasopoulos, Forecasting: Principles and Practice (libro abierto)](https://otexts.com/fpp3/) · libro (inglés)
- [Ansari y otros, «Chronos: Learning the Language of Time Series»](https://arxiv.org/abs/2403.07815) · artículo (inglés)
- [Meese y Rogoff, «Empirical Exchange Rate Models of the Seventies» (1983)](https://users.ssc.wisc.edu/~behansen/390/MeeseRogoff.pdf) · artículo (inglés)
- [Metropolis y Ulam, «The Monte Carlo Method» (1949): historia del método en Wikipedia](https://es.wikipedia.org/wiki/M%C3%A9todo_de_Montecarlo) · lectura
- [Ji y otros, «Survey of Hallucination in Natural Language Generation»](https://arxiv.org/abs/2202.03629) · artículo (inglés)
- [NIST, marco de gestión de riesgos de la IA](https://www.nist.gov/itl/ai-risk-management-framework) · referencia (inglés)
- [Observatorio Regional de Planificación para el Desarrollo, CEPAL](https://observatorioplanificacion.cepal.org/es) · datos
- [Futures toolkit for policy-makers and analysts (Oficina de Ciencia del gobierno del Reino Unido)](https://www.gov.uk/government/publications/futures-toolkit-for-policy-makers-and-analysts) · guía (inglés)

La idea clave: **La IA acelera la lectura del entorno y la imaginación de escenarios, pero la decisión de qué apostar y la responsabilidad de verificar siguen siendo de las personas.**
