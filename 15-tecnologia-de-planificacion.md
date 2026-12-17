---
titulo: "Tecnología de la planificación: hojas de cálculo, plataformas y datos públicos"
curso: "Planificación estratégica en América Latina"
posicion: "Capítulo 15 de 16"
url: https://aaramirez.github.io/planificacion-estrategica/15-tecnologia-de-planificacion.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Tecnología de la planificación: hojas de cálculo, plataformas y datos públicos

*En diciembre de 2026, Daniela Ortiz abre la carpeta del presupuesto y encuentra siete versiones del mismo archivo, ninguna igual a las otras. Antes de empezar el plan 2027-2031 tiene que decidir con qué se va a hacer y de dónde van a salir los datos del entorno. Este capítulo recorre la caja de herramientas (hoja de cálculo, plataformas de planificación y de gestión de la estrategia), las fuentes públicas de datos de la región y cómo automatizar su actualización. Harás dos laboratorios y una práctica con la API del Banco Mundial.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/planificacion-estrategica/15-tecnologia-de-planificacion.html.

Es diciembre de 2026 y **Daniela Ortiz**, jefa de planificación estratégica de **Alimentos Ejemplo**, un fabricante ficticio de alimentos envasados, abre la carpeta del presupuesto de este año. Hay siete archivos: «presupuesto_final», «presupuesto_final_v2», «presupuesto_final_OK»… y uno llamado «ahora_sí». **Valeria Saavedra**, la directora financiera, le explica que el **tipo de cambio** (*exchange rate*) de 1.050 pesos por dólar aparece escrito a mano en varias hojas y que en una de las copias quedó el del año pasado. En enero Daniela empieza a coordinar el plan 2027-2031 y quiere llegar a la junta de marzo con otra cosa. Le pregunta a **Gabriela Ferreyra**, jefa de datos y gobierno del dato, y a **Tomás Quintero**, analista de inteligencia de negocios: «¿Con qué hacemos el plan, y de dónde sacamos los datos del entorno?».

Este capítulo responde esa pregunta sin vender nada. Las marcas que aparecen son ejemplos públicos del mercado, a diciembre de 2026, y nadie tiene que comprar nada para planificar bien. Todos los datos de la empresa son **sintéticos**.

## La caja de herramientas: de la libreta al taller con máquinas

Un carpintero empieza con lápiz, libreta y serrucho. Después compra un banco de trabajo con herramientas eléctricas. Más adelante, si el negocio crece, monta un taller con máquinas que cortan la misma pieza cien veces igual. Ninguna de esas etapas diseña el mueble: el diseño sigue siendo del carpintero. La máquina solo hace que la pieza 100 salga como la pieza 1, y que alguien más pueda repetir el trabajo.

> **Imagínalo así.** Del serrucho al taller con máquinas. La **hoja de cálculo** (*spreadsheet*) es la libreta y el serrucho: barata, a mano y sin límites. Un **tablero con datos conectados** es el banco de trabajo. Una **plataforma de planificación** es el taller con máquinas. Y una **plataforma de gestión de la estrategia** es el tablero de pedidos del taller: no corta madera, pero dice quién hace qué y para cuándo. Ninguna elige el mueble que se va a fabricar.

Para planificar hay cuatro familias de herramientas. No compiten entre sí: casi siempre conviven.

*Diagrama: **La caja de herramientas de la planificación.** Cuatro familias de arriba abajo, de la más simple a la más controlada: la hoja de cálculo; la hoja con datos conectados y tablero; la plataforma de planificación (**EPM**, *Enterprise Performance Management*, gestión del desempeño empresarial); y la plataforma de gestión de la estrategia, que lleva los **OKR** (*Objectives and Key Results*, objetivos y resultados clave). Cada recuadro dice para qué sirve y da ejemplos del mercado. La flecha de la derecha recuerda que más control cuesta más dinero y más tiempo de montaje.* ([ver el diagrama](https://aaramirez.github.io/planificacion-estrategica/15-tecnologia-de-planificacion.html#15-diagrama-1))

- La hoja de cálculo sirve para el primer modelo y para las cuentas rápidas.
- La **hoja con datos conectados y tablero** suma una conexión que baja los datos sola y un tablero para mostrarlos. Ejemplos: Power Query (la conexión que trae datos a Excel) con Power BI (el tablero de Microsoft), Looker Studio (el de Google) o Metabase (uno de código abierto). Un **tablero de BI** (*Business Intelligence*, inteligencia de negocios) es una pantalla con gráficos y semáforos que se alimenta de las fuentes.
- La **plataforma de planificación** guarda los supuestos en un solo lugar, calcula varios escenarios a la vez y lleva el historial de versiones.
- La **plataforma de gestión de la estrategia** lleva los objetivos, los OKR y las iniciativas, con dueños y fechas. No hace el presupuesto.

Para elegir hay una pregunta más útil que «cuál es la mejor»: **¿qué problema tenemos hoy?** Si el problema son siete versiones del mismo archivo, la solución es disciplina antes que software. Si el problema es que el plan de cinco años y el presupuesto de cada área se calculan en archivos que nunca se hablan, entonces ya se justifica mirar una plataforma. El laboratorio 2 de este capítulo te deja probar esa elección con tus propios pesos.

## La hoja de cálculo: rápida, flexible y frágil, con buenas prácticas para que un modelo de planificación no se rompa

La hoja de cálculo ganó por buenas razones: todos la saben usar, se arma en una tarde y deja probar una idea sin pedirle permiso a nadie. Su defecto es el mismo que su virtud. Como no obliga a nada, nada impide que un número quede pegado donde debía haber una fórmula.

No es un temor teórico. El investigador Raymond Panko, de la Universidad de Hawái, reunió las auditorías que se han hecho de hojas de cálculo reales. En las cinco con mejor método, que revisaron 55 hojas, encontraron errores importantes en el 91 % de ellas; en un conjunto más amplio de nueve estudios, con 163 hojas, en el 84 % (fuente: [Panko, «Audits of Operational Spreadsheets»](https://panko.com/ssr/Audits.html)). Además, en experimentos las personas que buscaban errores en una hoja encontraban solo cerca del 60 %. Revisar a ojo no alcanza.

Hay un caso famoso. En 2013, tres investigadores de la Universidad de Massachusetts Amherst mostraron que un cálculo de dos economistas muy citados sobre deuda pública y crecimiento tenía un error de hoja de cálculo. Los autores reconocieron que un error de codificación en Excel dejó fuera los datos de cinco países (fuente: [Foreign Policy, «Reinhart and Rogoff issue correction»](https://foreignpolicy.com/2013/05/09/reinhart-and-rogoff-issue-correction/)). La lección no es burlarse de nadie: es que un rango que se queda corto puede mover una conclusión que se cita en discusiones de política.

Los errores de los modelos de planificación son casi siempre de los mismos cinco tipos, y el laboratorio 1 los esconde en una hoja del plan de Alimentos Ejemplo:

1. **Un supuesto escondido en el medio**: la inflación está escrita dentro de una fórmula en vez de venir de la celda de supuestos.
2. **Un número pegado**: alguien copió el valor de una celda donde debía ir la fórmula.
3. **Un rango mal copiado**: el total suma de la columna B a la E y deja fuera la F.
4. **Monedas mezcladas**: se restan pesos y dólares sin pasar por el tipo de cambio.
5. **Una referencia corrida**: al copiar la fórmula hacia la derecha, una referencia quedó apuntando a la columna de al lado.

> **Laboratorio interactivo: Hoja de cálculo frágil: encuentra los cinco errores**
>
> Tienes el modelo del plan 2027-2031 de Alimentos Ejemplo en una hoja (supuestos arriba, cálculos en el medio, EBITDA abajo) y cinco errores escondidos. Toca una celda para ver su fórmula en la barra, y si crees que tiene un error, pulsa «Esta celda tiene un error». Mueve los dos deslizadores (inflación y tipo de cambio) y mira qué celdas de cálculo cambian de color y cuáles no. Al corregir cada error, el laboratorio te dice cuánto movía el total de EBITDA acumulado. Los errores se compensan entre sí en parte: por eso nadie los ve mirando solo el total.
>
> Se usa en la página: https://aaramirez.github.io/planificacion-estrategica/15-tecnologia-de-planificacion.html#15-lab-1

Con el laboratorio hecho, el patrón se resume en un método para encontrarlos y en reglas para no cometerlos. Para encontrarlos: mover un supuesto y mirar qué no se mueve; comparar cada fórmula con la de su vecina; y revisar que el total coincida con la suma de las partes. Para no cometerlos:

- **Separa en tres hojas**: supuestos, cálculos y resultados. Cada número que se puede discutir vive una sola vez en la hoja de supuestos.
- **Ningún número escrito dentro de una fórmula** (salvo el 1 y el 100). Si hay un 6 %, tiene que ser una celda con nombre.
- **La misma fórmula en toda la fila**, para que una distinta salte a la vista.
- **Colores con significado**: azul para lo que se escribe, negro para lo que se calcula.
- **Una pestaña de control** con versión, fecha, quién cambió qué y por qué, y el archivo con la fecha en el nombre, en lugar de «final_v7».
- **Verificaciones**: celdas que comparan el total con la suma de las partes y avisan si no coinciden.

*Diagrama: **Anatomía de un modelo de planificación en hoja de cálculo.** Tres hojas encadenadas de arriba abajo: Supuestos (celdas de entrada, cada número una sola vez), Cálculos (solo fórmulas, la misma en toda la fila) y Resultados (ingresos, costos y EBITDA, *Earnings Before Interest, Taxes, Depreciation and Amortization*, el resultado antes de intereses, impuestos, depreciación y amortización, por año y por escenario). A la derecha, la regla de cada hoja. Abajo, la pestaña de control con la versión, la fecha y los cambios.* ([ver el diagrama](https://aaramirez.github.io/planificacion-estrategica/15-tecnologia-de-planificacion.html#15-diagrama-2))

Una hoja bien armada es una herramienta de planificación respetable. El capítulo [13](https://aaramirez.github.io/planificacion-estrategica/13-del-plan-al-presupuesto.html) arma el presupuesto 2027 con tres casos en una hoja así: el caso base da un EBITDA de US$21,78 millones. Un modelo así, con cuatro o cinco supuestos, no necesita una plataforma. El problema empieza cuando los supuestos son cientos, los usuarios son decenas y todos tocan el mismo archivo.

## Plataformas de planificación (EPM y planificación por inductores): Anaplan, Pigment, SAP Analytics Cloud y Oracle EPM como ejemplos

Una **plataforma de planificación** reemplaza el archivo por una aplicación en la nube en la que los supuestos y las fórmulas viven una sola vez y todos trabajan sobre ellos. A este tipo de herramientas se las agrupa bajo la sigla EPM: planificar, presupuestar, pronosticar, consolidar los resultados y cerrar el periodo contable.

Lo característico de estas plataformas es la **planificación por inductores** (*driver-based planning*). Un **inductor** (*driver*) es una variable que mueve los resultados: el volumen, el precio, el tipo de cambio, la inflación. En lugar de escribir el resultado de cada área («ventas del año: 105 millones»), se escriben los inductores y se deja que las fórmulas calculen el resultado. Es lo que hace el modelo del capítulo [13](https://aaramirez.github.io/planificacion-estrategica/13-del-plan-al-presupuesto.html): cambias la inflación o el tipo de cambio y se recalcula todo el presupuesto.

*Diagrama: **Planificación por inductores.** A la izquierda, los inductores que se mueven: volumen, precio, tipo de cambio e inflación. En el centro, las fórmulas que los conectan, que viven una sola vez. A la derecha, lo que se calcula: ingresos, costos, EBITDA y caja. Abajo, la idea del escenario: se cambia un inductor, todo se recalcula y la versión queda guardada para compararla con las demás.* ([ver el diagrama](https://aaramirez.github.io/planificacion-estrategica/15-tecnologia-de-planificacion.html#15-diagrama-3))

Entre los ejemplos públicos del mercado, a diciembre de 2026, están **Anaplan**, que se presenta como una plataforma de planificación de escenarios con inteligencia artificial ([sitio de Anaplan](https://www.anaplan.com/platform/)); **Pigment**, que se describe como una plataforma de planificación empresarial integrada y de EPM ([sitio de Pigment](https://www.pigment.com/platform)); **SAP Analytics Cloud**, de SAP; y **Oracle Fusion Cloud EPM**, que Oracle ofrece para planificación, cierre financiero e informes ([sitio de Oracle](https://www.oracle.com/performance-management/)). Hay muchas más, y los nombres y paquetes cambian rápido. Todas prometen cosas parecidas, y vale la pena saber qué se gana de verdad:

- **Un solo modelo para todos**: dos áreas no pueden planificar con tipos de cambio distintos sin que se note.
- **Escenarios y versiones**: guardar «caso base», «bajo» y «estrés» y compararlos lado a lado, sin copiar archivos.
- **Permisos y trazabilidad**: quién puede cambiar qué y quién lo cambió.
- **Conexión con los sistemas** que llevan los datos reales (el **ERP**, *Enterprise Resource Planning*, planificación de recursos empresariales, y el **CRM**, *Customer Relationship Management*, gestión de la relación con clientes), para comparar plan contra real.

Y hay costos que no salen en el folleto: la licencia, el tiempo de montaje, la persona que mantiene el modelo y el riesgo de que quede en manos de una sola. Para una empresa de 1.000 empleados con un plan a cinco años y un presupuesto anual, la mejor primera pregunta no es «¿cuál compramos?», sino «¿qué parte del problema ya está resuelta con una hoja bien hecha y datos conectados?».

> **Laboratorio interactivo: Matriz de decisión: ¿qué familia de herramientas conviene?**
>
> Cuatro familias de herramientas y cinco criterios: costo, escenarios, integración, gobierno y facilidad de uso. Elige un perfil de empresa o mueve a mano el peso de cada criterio (de 0 a 10). Las barras muestran cómo se ordenan las familias y el texto te dice si la ventaja del primero es clara o es casi un empate. Los puntajes son una lectura de este curso, no una medición: cámbialos en tu cabeza y mira si el orden resiste.
>
> Se usa en la página: https://aaramirez.github.io/planificacion-estrategica/15-tecnologia-de-planificacion.html#15-lab-2

## Plataformas de gestión de la estrategia: mapas, OKR y seguimiento de iniciativas, con ejemplos como Cascade y Quantive

La otra familia no calcula el presupuesto: sigue la estrategia. Esta tecnología le da un dueño, una fecha y un estado a cada objetivo, cada OKR y cada iniciativa. Es lo que usa Camila Rojas, gerente de control de gestión, cuando quiere saber, sin pedir seis archivos, cuáles de las doce iniciativas del portafolio van atrasadas.

Lo que suelen ofrecer: dibujar el **mapa estratégico** (*strategy map*) y el **cuadro de mando integral** (*Balanced Scorecard*, BSC) que verás en el capítulo [11](https://aaramirez.github.io/planificacion-estrategica/11-balanced-scorecard-y-mapas.html); alinear los OKR de la empresa con los de las áreas (capítulo [12](https://aaramirez.github.io/planificacion-estrategica/12-hoshin-kanri-y-okr.html)); registrar el avance de las iniciativas; y armar el informe de la revisión trimestral (capítulo [14](https://aaramirez.github.io/planificacion-estrategica/14-planificacion-adaptativa.html)). Ejemplos del mercado: **Cascade**, que se presenta como una plataforma para llevar la estrategia, la transformación y el desempeño del negocio ([sitio de Cascade](https://www.cascade.app/)), y **WorkBoard**, que en mayo de 2025 compró a **Quantive** (antes Gtmhub), otro producto del mismo tipo.

Ese último dato importa más por lo que enseña que por la marca. Microsoft anunció que su producto Viva Goals, para OKR, dejó de estar disponible el 31 de diciembre de 2025 ([anuncio de Microsoft](https://learn.microsoft.com/en-us/viva/goals/goals-retirement-faq)). Quantive pasó a ser parte de otra empresa. En 2025, dos de los nombres más citados de esta familia cambiaron. **Una herramienta de estrategia puede desaparecer o fusionarse**, y por eso lo que importa es que tus objetivos y tus iniciativas se puedan **exportar**: si salen en una hoja de cálculo, el cambio de herramienta es una molestia y no una pérdida.

Dos advertencias más:

- **No sustituye a la conversación.** Una plataforma con 200 OKR cargados no dice si son los correctos. Qué objetivos poner es asunto de los capítulos 11 y 12 y del curso [«Definir objetivos»](https://aaramirez.github.io/definicion-de-objetivos/temario.html); aquí solo se ve dónde se guardan.
- **Software libre de la prospectiva.** El LIPSOR, el laboratorio de Michel Godet en el Conservatorio Nacional de Artes y Oficios de París, ofrece sus programas MICMAC y MACTOR, para el análisis estructural y de actores, de descarga gratuita (comprueba en su página vigente las condiciones de uso; el capítulo [9](https://aaramirez.github.io/planificacion-estrategica/09-prospectiva-latinoamericana.html) explica los métodos, y Godet los presenta en [*Prospectiva estratégica: problemas y métodos*](https://archivo.cepal.org/pdfs/GuiaProspectiva/Godet2007.pdf), Cuaderno n.º 20 del LIPSOR, 2007). Para un análisis puntual no hace falta comprar nada.

## Los datos del entorno: bancos centrales, CEPAL, Banco Mundial, FMI, la OIT, institutos de estadística y observatorios, y cómo citarlos

Un plan a cinco años necesita números del entorno: la inflación esperada, el crecimiento de la economía, el tipo de cambio, el desempleo, la informalidad. Son los supuestos del capítulo [2](https://aaramirez.github.io/planificacion-estrategica/02-inflacion-y-tipo-de-cambio.html), y hay que sacarlos de alguna parte. Casi todo lo que hace falta es público y gratuito.

Esta es una lista corta de dónde buscar, con lo que ofrece cada fuente:

| Fuente | Qué ofrece |
|---|---|
| **Banco central** de tu país | Tipo de cambio, tasa de política, inflación y proyecciones propias; casi todos tienen sección de estadísticas y calendario de publicaciones. |
| **Instituto nacional de estadística** | Inflación (índice de precios al consumidor), producto interno bruto (PIB), empleo y encuestas de hogares. |
| **CEPAL** (Comisión Económica para América Latina y el Caribe) | Base de datos CEPALSTAT con series comparables de la región, y el Observatorio Regional de Planificación para el Desarrollo, que reúne los planes nacionales. |
| **Banco Mundial** | Indicadores del desarrollo (*World Development Indicators*) de muchas economías, con una interfaz de programación de aplicaciones (**API**, *Application Programming Interface*) pública. |
| **FMI** (Fondo Monetario Internacional) | *World Economic Outlook* (WEO, Perspectivas de la economía mundial) con proyecciones por país. |
| **OIT** (Organización Internacional del Trabajo) | ILOSTAT, con estadísticas laborales: empleo, desempleo e informalidad. |

Los enlaces de las que se pueden abrir están en «Para saber más». Algunas de estas páginas bloquean a veces los accesos automáticos pero se abren sin problema en tu navegador.

**Cómo citar.** Un supuesto sin fuente es una opinión. La forma corta que sirve en un plan es: organismo, nombre de la serie, código del indicador si lo tiene, año, fecha en que lo bajaste y enlace. Por ejemplo: «Banco Mundial, *World Development Indicators*, crecimiento anual del PIB (NY.GDP.MKTP.KD.ZG), consultado el 17 de diciembre de 2026». La fecha de consulta importa más de lo que parece, como se ve en la sección siguiente.

> **Un caso real.** **Un operador de alimentos de la región** armó el supuesto de crecimiento del consumo con una cifra que alguien «recordaba» de una reunión. Cuando la junta pidió la fuente, nadie pudo mostrarla y hubo que rehacer tres hojas. Desde entonces, cada supuesto del plan lleva su fuente y su fecha de consulta en la hoja de supuestos, al lado del número. Cuesta cinco minutos por supuesto y evita una discusión sobre si el plan «sale de verdad» de algún lado.

## Calidad de las fuentes: revisiones de series, rezagos de publicación y comparabilidad entre países

Un número publicado no es un número definitivo. Tres problemas aparecen al usar datos públicos:

- **Revisiones.** Las cifras del PIB, por ejemplo, se publican primero con la información disponible y se corrigen cuando llegan datos más completos. Lo mismo hacen las proyecciones del FMI, que se publican dos veces al año, en abril y octubre, con actualizaciones intermedias en enero y julio (fuente: [FMI, Perspectivas de la economía mundial](https://www.imf.org/en/Publications/WEO)). La estimación del crecimiento de un mismo año cambia de una publicación a otra.
- **Rezagos.** El dato llega después del periodo: el trimestre termina y la cifra sale más tarde, con un retraso distinto según la serie y el país. Un plan que se arma con el último dato disponible usa, sin saberlo, una foto vieja. La práctica del [capítulo 14](https://aaramirez.github.io/planificacion-estrategica/14-planificacion-adaptativa.html) enseña a mirar el calendario de publicaciones para saber qué serie sirve de señal y cuál llega tarde.
- **Comparabilidad.** Dos países pueden llamar igual a cosas distintas: cada uno elige su año base para los precios constantes, define de manera propia qué es empleo informal (aunque hay criterios internacionales de la OIT) o mide el desempleo con encuestas de distinta cobertura. Comparar dos países con la tabla de un solo organismo, que armoniza las definiciones, es más seguro que juntar dos tablas nacionales. Siempre se lee la **nota metodológica** (los metadatos) del indicador.

*Diagrama: **Una misma cifra, tres publicaciones.** Con valores inventados para ilustrar, la estimación del crecimiento de un año aparece como 2,4 % en abril, 2,1 % en octubre y 1,6 % en la publicación del año siguiente. Abajo, el camino de una cifra: el periodo termina, sale la primera publicación con rezago y después llegan las revisiones. La regla práctica: guarda con cada dato la fecha en que lo bajaste.* ([ver el diagrama](https://aaramirez.github.io/planificacion-estrategica/15-tecnologia-de-planificacion.html#15-diagrama-5))

La regla práctica es una sola: **cada versión del plan guarda una foto fechada de los datos que usó**. Así, cuando en marzo de 2028 alguien pregunte por qué el plan de 2027 suponía un crecimiento de 2,5 %, se puede responder con el dato que existía ese día, en vez de con el de hoy, que ya cambió. Es una de las tareas de Gabriela Ferreyra como dueña del dato (el curso [«Ciclo de vida y gobierno del dato»](https://aaramirez.github.io/ciclo-de-vida-del-dato/) trata los roles y la calidad a fondo).

## Automatizar la actualización: de la descarga manual a las interfaces de programación (API) de datos abiertos

Hasta aquí, cada dato se baja a mano: se entra al sitio, se descarga un archivo y se pega en la hoja. Funciona para diez números. Para cuarenta supuestos que se actualizan cada trimestre, se vuelve un trabajo que nadie quiere hacer y que se hace mal.

Una API es una puerta por la que un programa pide datos a otro sin pasar por una página web. Imagina un restaurante: no entras a la cocina a buscar tu plato; le pides al mesero con una frase fija («una sopa del día») y te lo trae. La API es el mesero de los datos: pides un indicador, un país y unos años, con una dirección web que sigue un formato fijo, y vuelve la respuesta en un formato que una máquina entiende.

La respuesta suele venir en **JSON** (*JavaScript Object Notation*, notación de objetos de JavaScript), un texto con pares «nombre: valor»; o en **CSV** (*Comma-Separated Values*, valores separados por comas), que una hoja de cálculo abre directamente.

Varias fuentes de la región ofrecen una API pública. Entre las que se pueden consultar sin registro, a diciembre de 2026: la de **indicadores del Banco Mundial** ([documentación](https://datahelpdesk.worldbank.org/knowledgebase/articles/889392-about-the-indicators-api-documentation)), la de **CEPALSTAT** (por ejemplo, el indicador 2205, PIB por habitante, se pide en [esta dirección](https://api-cepalstat.cepal.org/cepalstat/api/v1/indicator/2205/data?lang=es&format=json)) y la de las series del **Banco Central de Reserva del Perú** ([guía de la API](https://estadisticas.bcrp.gob.pe/estadisticas/series/ayuda/api)). Varios bancos centrales y el FMI tienen las suyas; unas piden registro y claves, y las condiciones de uso cambian.

*Diagrama: **Arquitectura de datos de planificación.** Cinco capas de arriba abajo: fuentes públicas (banco central, instituto de estadística, CEPAL, Banco Mundial, FMI); captura, con descarga manual o API programada; zona de datos con foto fechada de lo que usó cada versión del plan; modelo de planificación, en hoja o plataforma; y tablero de revisión. A la derecha, quién se ocupa de cada capa en Alimentos Ejemplo.* ([ver el diagrama](https://aaramirez.github.io/planificacion-estrategica/15-tecnologia-de-planificacion.html#15-diagrama-4))

La arquitectura de la figura es el resultado práctico. Tomás arma un pequeño proceso que, cada trimestre, pide los indicadores a las APIs, los guarda con su fecha en la zona de datos de Gabriela y los deja disponibles para el modelo. En una hoja, esto se hace con la conexión a datos de la web (**Power Query** en Excel, o funciones de importación en las Hojas de cálculo de Google); con unas pocas líneas de Python, por ejemplo con la biblioteca [wbgapi](https://pypi.org/project/wbgapi/) para el Banco Mundial; o con la herramienta de integración que ya use la empresa.

Tres cuidados con lo automático:

1. **Una actualización automática que cambia el plan sin avisar es un riesgo.** Los datos nuevos se guardan como una versión nueva y alguien decide si el modelo los toma.
2. **Las APIs cambian.** Una serie se renombra, un indicador se retira. El proceso tiene que avisar cuando falla en lugar de dejar el dato viejo sin decirlo.
3. **Los límites de uso y los términos del servicio.** Pocas consultas por trimestre no son un problema; miles por minuto sí.

### Práctica (en el navegador): Pide una serie a la API del Banco Mundial

No necesitas registro ni instalar nada. Vas a pedir a la API del Banco Mundial el crecimiento anual del PIB de un país, directamente desde la barra de direcciones. Usa el código de tres letras de tu país (por ejemplo, BRA para Brasil; el listado de códigos está en la [documentación](https://datahelpdesk.worldbank.org/knowledgebase/articles/889392-about-the-indicators-api-documentation)).

1. Copia esta dirección en una pestaña nueva, cambia `BRA` por el código de tu país y abre el resultado: `https://api.worldbank.org/v2/country/BRA/indicator/NY.GDP.MKTP.KD.ZG?format=json&date=2020:2026`
2. En la respuesta, mira la primera parte (la «cabecera»: `page`, `pages`, `total`, `lastupdated`) y después la lista de años. Cada registro trae, entre otros, los campos `indicator`, `country`, `countryiso3code`, `date` y `value`.
3. Anota qué años aparecen y cuáles no (pediste hasta 2026), y qué dice `lastupdated`.
4. Copia los valores a una hoja de cálculo, un año por fila, con dos columnas (año y crecimiento). Haz un gráfico de línea. Anota debajo la fuente y la fecha de hoy, como en la regla de citar.

**Qué observar:** la respuesta tiene un orden fijo: una cabecera y una lista de registros, de más reciente a más antiguo. Pediste hasta 2026 y, a diciembre de 2026, el último año que vuelve es 2025: el año en curso todavía no tiene dato y ni siquiera aparece en la lista. En otros países o indicadores un año puede venir con `value` vacío (`null`), que también significa «todavía no hay dato». La fecha `lastupdated` te dice cuándo se actualizó la base; si la repites en seis meses, los últimos valores pueden haber cambiado. Observa también que el valor trae muchos decimales: para el plan basta uno, y mostrar más da una falsa sensación de precisión. Si tu país no devuelve datos, prueba otro código.

### Pruébate

- **¿Por qué la hoja de cálculo sigue siendo una herramienta de planificación respetable?**
  Respuesta: Porque es barata, todos la saben usar y permite probar ideas rápido. Se vuelve un problema cuando los supuestos son cientos, los usuarios son muchos y nada obliga a que el modelo esté ordenado.
- **Nombra tres de los cinco errores típicos de una hoja de cálculo de planificación.**
  Respuesta: Un supuesto escondido en una fórmula, un número pegado, un rango mal copiado, monedas mezcladas y una referencia corrida.
- **¿Qué significa «planificación por inductores»?**
  Respuesta: Que en lugar de escribir el resultado de cada área se escriben los inductores (volumen, precio, tipo de cambio, inflación) y las fórmulas calculan el resultado. Al cambiar un inductor se recalcula todo.
- **¿Qué hace una plataforma de gestión de la estrategia y qué no hace?**
  Respuesta: Lleva objetivos, OKR e iniciativas con dueño, fecha y estado. No hace el presupuesto ni decide qué objetivos son los correctos.
- **¿Por qué se guarda la fecha en que se bajó cada dato?**
  Respuesta: Porque las series se revisan: una cifra puede cambiar entre publicaciones, y la versión del plan debe poder explicarse con el dato que existía ese día.
- **¿Qué es una API, con una analogía?**
  Respuesta: Una puerta para que un programa pida datos a otro con un formato fijo, como el mesero que trae el plato que pides sin que entres a la cocina.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es una **clave de API** (*API key*) y por qué unas fuentes la piden y otras no?
   Pista: busca «qué es una API key y para qué sirve».
2. ¿Qué es **SDMX** y por qué lo usan los organismos estadísticos para compartir series?
   Pista: busca «SDMX estándar estadística».
3. ¿Qué es una **referencia absoluta** (con el signo `$`) en una hoja de cálculo y cuándo evita un error de «referencia corrida»?
   Pista: busca «referencia absoluta y relativa Excel».
4. ¿Qué es un **diccionario de datos** y qué debería decir sobre un indicador que bajas de una API?
   Pista: busca «metadatos de un indicador».
5. ¿Qué es el **PIB a precios constantes** y qué significa el «año base» en las series de cada país?
   Pista: busca «PIB nominal y real año base».

### Para saber más

- [Panko, «Audits of Operational Spreadsheets»](https://panko.com/ssr/Audits.html) · lectura (inglés)
- [Foreign Policy, «Reinhart and Rogoff issue correction» (2013)](https://foreignpolicy.com/2013/05/09/reinhart-and-rogoff-issue-correction/) · lectura (inglés)
- [Documentación de la API de indicadores del Banco Mundial](https://datahelpdesk.worldbank.org/knowledgebase/articles/889392-about-the-indicators-api-documentation) · referencia (inglés)
- [CEPALSTAT, base de datos y estadísticas de la CEPAL](https://statistics.cepal.org/portal/cepalstat/index.html) · datos
- [Observatorio Regional de Planificación para el Desarrollo (CEPAL)](https://observatorioplanificacion.cepal.org/es) · datos
- [Series estadísticas del Banco Central de Reserva del Perú, con API](https://estadisticas.bcrp.gob.pe/estadisticas/series/ayuda/api) · referencia
- [Perspectivas de la economía mundial del FMI](https://www.imf.org/en/Publications/WEO) · datos (inglés)
- [Cascade](https://www.cascade.app/) · ejemplo de plataforma de gestión de la estrategia
- [Anuncio del retiro de Viva Goals (Microsoft)](https://learn.microsoft.com/en-us/viva/goals/goals-retirement-faq) · referencia (inglés)

La idea clave: **La herramienta no hace la estrategia: hace que los supuestos queden a la vista, que las versiones se puedan comparar y que la revisión no dependa de una persona.**
