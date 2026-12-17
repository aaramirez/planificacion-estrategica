---
titulo: "Informalidad, financiamiento y costo de capital en la región"
curso: "Planificación estratégica en América Latina"
posicion: "Capítulo 04 de 16"
url: https://aaramirez.github.io/planificacion-estrategica/04-financiamiento-e-informalidad.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Informalidad, financiamiento y costo de capital en la región

*Valeria Saavedra, directora financiera de Alimentos Ejemplo, tiene sobre la mesa dos caminos para crecer: una planta nueva de US$15 millones a crédito, o vender más a través de distribuidores del canal tradicional, donde parte de la venta es informal. Para elegir necesita saber cuánto pesa la informalidad, cuánto cuesta aquí el dinero y cuánto aguanta la caja. Este capítulo enseña a leer la informalidad como competencia y como canal, a armar el costo promedio ponderado de capital (WACC) con la prima de riesgo país, a decidir una planta con el valor presente neto, a conocer las fuentes de financiamiento y a ver cuándo la caja manda sobre la ambición. Harás dos laboratorios y una práctica con datos públicos.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/planificacion-estrategica/04-financiamiento-e-informalidad.html.

**Valeria Saavedra**, directora financiera (CFO, *Chief Financial Officer*) de **Alimentos Ejemplo**, un fabricante ficticio de alimentos envasados de un país latinoamericano que el curso no nombra, abre dos carpetas el mismo lunes. En la primera está el proyecto de una **planta nueva**: inversión de US$15 millones y un flujo de US$3,0 millones al año durante diez años. En la segunda, la propuesta de **Marcela Bustos**, gerenta comercial: crecer sin invertir, vendiendo más a través de distribuidores del canal tradicional, donde una parte del comercio es informal y deja un margen menor. **Ricardo Benavides** quiere saber cuál de las dos entra en el plan a cinco años. Valeria sabe que no puede contestar con una cifra suelta: necesita entender cuánto cuesta el dinero en su país, cuánto pesa la economía informal en su mercado y cuánta caja tiene la empresa para aguantar el camino que elija.

Los datos de Alimentos Ejemplo son **sintéticos**; las cifras de la región que verás citadas son públicas y llevan su fuente. Este capítulo parte de [cómo la inflación y el tipo de cambio mueven un plan](https://aaramirez.github.io/planificacion-estrategica/02-inflacion-y-tipo-de-cambio.html), porque la tasa de descuento del proyecto se calcula en dólares, y se apoya en el [capítulo 3](https://aaramirez.github.io/planificacion-estrategica/03-politica-y-regulacion.html), donde el riesgo político y regulatorio aparece como una prima de riesgo. Las bases de la valoración (el valor del dinero en el tiempo y el valor presente neto a fondo) están en el curso [«Finanzas»](https://aaramirez.github.io/finanzas/temario.html); aquí se usan con un solo ejemplo y con las cuentas a la vista.

## Qué es la informalidad y cuánto pesa: empleo informal, empresas informales y el peso en cada industria

Piensa en una ciudad con dos rutas para llegar al mismo sitio: una autopista con peaje y un camino de tierra paralelo. La autopista da seguridad, mapas y servicios, pero cobra. El camino de tierra es gratis, pero no tiene señales ni ayuda si algo falla. Mucha gente toma uno u otro según su situación. La economía de la región tiene también dos rutas, y una parte importante del tráfico va por la de tierra.

> **Imagínalo así.** La autopista y el camino de tierra. La economía **formal** paga impuestos, registra a sus trabajadores y factura; a cambio, tiene acceso a crédito, contratos exigibles y protección legal. La **informal** (*informality*) opera sin parte de ese registro: no emite factura, no paga o paga menos impuestos, no inscribe a sus empleados en la seguridad social. No es lo mismo que ilegal: la mayoría de los negocios informales vende cosas lícitas, pero fuera del registro.

Hay dos maneras de medirla. El **empleo informal** (*informal employment*) cuenta a las personas que trabajan sin la protección de las reglas laborales, por ejemplo sin cotización a la seguridad social. Las **empresas informales** cuentan a los negocios sin registro, sin factura o sin las licencias que corresponden. Las dos medidas cuentan cosas distintas: una persona puede tener un empleo informal en una empresa formal, y un negocio puede ser informal aunque su dueño lo viva como un oficio estable.

El dato regional más reciente que se puede citar: según la Organización Internacional del Trabajo (OIT), la informalidad laboral en América Latina y el Caribe bajó ligeramente a **46,7 % de los ocupados** en el primer semestre de 2025, casi uno de cada dos trabajadores ([OIT, 11 de diciembre de 2025](https://www.ilo.org/resource/news/employment-holds-steady-latin-america-and-caribbean-informality-and)). Es un promedio regional: entre países, y entre sectores dentro de cada país, la cifra cambia mucho. Las fuentes oficiales de cada país (el instituto de estadística, el ministerio de trabajo) y las bases de datos de la CEPAL y de la OIT permiten ver la de **tu** país y la de **tu** industria, que es la que importa para el plan. La práctica de este capítulo es justo esa búsqueda: no uses el promedio de la región como si fuera el de tu mercado.

*Diagrama: **Las dos caras de la informalidad.** Arriba, como competencia: Alimentos Ejemplo paga impuestos y factura; un competidor informal no, y la tienda de barrio compra a quien le da mejor precio. En medio, como canal: la fábrica factura a un distribuidor del sur, que abastece a tiendas de barrio que compran en efectivo y sin factura, y estas venden al consumidor. Al pie, cuatro preguntas que el plan se hace de cada lado: precio, cobro, trazabilidad y riesgo. Los precios son ilustrativos.* ([ver el diagrama](https://aaramirez.github.io/planificacion-estrategica/04-financiamiento-e-informalidad.html#04-diagrama-1))

## La informalidad como competencia y como canal: precios que no pagan impuestos y tiendas de barrio que no emiten factura

Para Alimentos Ejemplo la informalidad llega por dos puertas, y conviene tratarlas por separado porque piden respuestas opuestas.

**Como competencia.** Un productor pequeño que no factura, o que importa o produce sin registro sanitario, puede ofrecer un producto parecido a menor precio. Parte de esa diferencia es **eficiencia** (un costo menor porque no tiene una estructura grande) y parte es **impuesto que no paga**. Para el plan importa separar las dos: la parte de eficiencia se compite mejorando costos; la parte de impuesto no se compite bajando el precio, porque la fábrica no puede dejar de pagar lo que paga. El análisis de las cinco fuerzas del [capítulo 6](https://aaramirez.github.io/planificacion-estrategica/06-entorno-pestel-y-porter.html) trata este rival, que Porter no puso en su esquema.

**Como canal.** El otro lado es que mucho del comercio de alimentos en la región pasa por tiendas de barrio, mercados y pequeños distribuidores. Una parte de ellos opera sin factura y en efectivo. Para el fabricante son clientes legítimos, con compras frecuentes y de poco monto, que llegan donde las cadenas no llegan. Pero venderles tiene consecuencias de planificación:

- **Cobro**: el efectivo y el plazo corto reducen el riesgo, pero un distribuidor que financia a sus tiendas puede pagar tarde y exigir plazo.
- **Información**: sin factura de punta a punta, la empresa no ve cuánto se vende al consumidor final ni a qué precio. Esa falta de datos afecta al pronóstico y a las promociones.
- **Riesgo regulatorio**: si el Estado fiscaliza o formaliza ese canal (con facturación electrónica obligatoria, por ejemplo, o controles de aduana), el comportamiento del canal cambia de un día a otro. El [capítulo 3](https://aaramirez.github.io/planificacion-estrategica/03-politica-y-regulacion.html) trata esa vigilancia.
- **Reputación**: un distribuidor que vende producto vencido o mal almacenado daña a la marca, aunque lo haya comprado de buena fe.

**Marcela** lo resume para el comité: «No es un canal bueno o malo: es un canal con un precio escondido». La decisión de crecer por ahí se mide con los mismos criterios que cualquier inversión: cuánto margen deja, cuánto capital de trabajo consume y qué riesgo agrega. Más abajo, el laboratorio 2 lo pone en números.

Una advertencia sobre los datos: en economías con mucho comercio informal, algunos mercados se **miden mal**. Las ventas «de la categoría» o la participación de mercado pueden estar subestimadas porque lo informal no entra en la estadística. Una participación de mercado calculada sobre el mercado formal es mayor que la que resulta sobre el total. El plan debe decir sobre cuál base habla. Hoy hay herramientas que ayudan: paneles de consumidores, encuestas de hogares de los institutos de estadística y los datos de facturación electrónica, donde existen, pero ninguna reemplaza la visita a una tienda de barrio.

## Costo del dinero: tasa de interés, prima de riesgo país y por qué el mismo proyecto vale menos aquí

Un proyecto en dinero tiene dos mitades: los flujos que promete y la tasa con la que se los descuenta. La tasa de descuento mide **cuánto cuesta esperar** y **cuánto riesgo se corre**. Cuanto más caro es el dinero, menos vale hoy un flujo futuro. Por eso un mismo proyecto vale menos en un país de dinero caro que en uno de dinero barato.

Conviene distinguir tres tasas que se confunden:

- La **tasa de política monetaria** (*policy rate*) es la que fija el banco central para sus operaciones con los bancos. Es la referencia del sistema, no lo que paga una empresa.
- La **tasa activa** (*lending rate*) es la que cobran los bancos por prestar a clientes. Suele estar por encima de la de política, y la diferencia (el **margen**) cambia mucho entre países. Es lo que pagas por un crédito.
- La **tasa pasiva** es la que pagan por los depósitos.

Los bancos centrales publican sus series, y el Banco de Pagos Internacionales (BIS) reúne las tasas de política de muchos de ellos ([BIS, tasas de política](https://www.bis.org/statistics/cbpol.htm)). El Banco Mundial publica la tasa de interés de préstamo por país, que permite comparar ([Banco Mundial, datos](https://datos.bancomundial.org/indicador/FR.INR.LEND)). Un punto de cuidado: las tasas se publican en **moneda local y nominales**. Un crédito en pesos al 14 % con inflación de 8 % cuesta 5,6 % real (1,14 ÷ 1,08 − 1; restar daría 6 %), como se vio en el [capítulo 2](https://aaramirez.github.io/planificacion-estrategica/02-inflacion-y-tipo-de-cambio.html). Y un crédito en dólares al 10 % tiene otro riesgo: si el peso se devalúa, la cuota crece en pesos.

La **prima de riesgo país** (*country risk premium*) es el extra que se le pide a una inversión por estar en un país con más riesgo (de deuda, de política, de reglas). Se estima a partir de las calificaciones de la deuda del país y del diferencial que paga su deuda frente a la de un país sin ese riesgo. Una fuente pública y muy usada es la tabla del profesor Aswath Damodaran, de la Universidad de Nueva York, que la actualiza cada año; la de enero de 2026 trae, por ejemplo, **1,10 % para Chile, 3,24 % para Brasil y 9,71 % para Argentina**, y hay países con primas todavía mayores ([Damodaran, enero de 2026](https://pages.stern.nyu.edu/~adamodar/New_Home_Page/datafile/ctryprem.html)). Es una estimación, con su método y sus supuestos, y otros proveedores dan cifras distintas; sirve como orden de magnitud. En el caso de Alimentos Ejemplo se usa **3,5 %**, un valor intermedio entre los de esa tabla.

> **En la práctica.** La prima de riesgo país es una de las cifras que más discuten los equipos de finanzas, porque mueve la tasa de descuento de todo el plan. Las empresas suelen **fijarla una vez por año**, la documentan con su fuente (una tabla pública, un diferencial de bonos) y la aplican igual a todos los proyectos, para que los proyectos se comparen entre sí con la misma vara. La cifra se anota en la hoja de supuestos del plan, junto a la inflación y al tipo de cambio.

## El costo promedio ponderado de capital (WACC) en una economía emergente y la tasa de descuento de un proyecto

El **costo promedio ponderado de capital** (WACC, *Weighted Average Cost of Capital*) es la tasa media que cuesta financiar la empresa: una mezcla de lo que piden los dueños por poner capital y lo que cobran los acreedores por prestar. Se llama «ponderado» porque cada fuente pesa según la parte del financiamiento que aporta. Es la **tasa de descuento** natural de un proyecto de riesgo parecido al de la empresa: si el proyecto rinde más que esa tasa, crea valor; si rinde menos, lo destruye.

Una analogía: si pides prestado la mitad de una casa al banco al 10 % y pones tú la otra mitad, que de otro modo estaría en un negocio que te rinde 14 %, no pagas 10 % ni 14 %: «pagas» 12 %, la media de las dos. El WACC es esa media, con una vuelta más: los intereses de la deuda restan impuestos, así que la deuda cuesta menos de lo que dice su tasa.

**Las piezas, con las cifras de Alimentos Ejemplo (en dólares)**:

1. **Tasa libre de riesgo** (*risk-free rate*): lo que paga un bono seguro en dólares: **4,25 %**.
2. **Prima de mercado** (*equity risk premium*): lo extra que piden los inversionistas por poner dinero en acciones en lugar de en el bono seguro: **5,5 %**.
3. **Beta**: cuánto se mueve el negocio con el mercado. Una beta de 1,0 es un negocio tan riesgoso como el promedio: **1,0**.
4. **Prima de riesgo país**: lo extra por operar en la región: **3,5 %**.
5. **Costo del capital propio** (*cost of equity*) = 4,25 % + 1,0 × 5,5 % + 3,5 % = **13,25 %**. Es el modelo de valoración de activos de capital (CAPM, *Capital Asset Pricing Model*), al que se le suma la prima país.
6. **Costo de la deuda**: **10 %** antes de impuestos y **7,0 %** después: 10 % × (1 − 0,30), con 30 % de impuesto.
7. **Mezcla**: deuda **20 %** del financiamiento y capital propio **80 %**.

**WACC = 0,8 × 13,25 % + 0,2 × 7,0 % = 10,6 % + 1,4 % = 12,0 %.**

*Diagrama: **Cómo se arma el 12,0 %.** Primero, el capital propio (80 %): tasa libre de riesgo de 4,25 %, más beta 1,0 por la prima de mercado de 5,5 %, más la prima país de 3,5 %, igual a 13,25 %. Después, la deuda (20 %): 10 % antes de impuestos y 7,0 % después del escudo fiscal de 30 %. Abajo, la mezcla: 0,8 × 13,25 % + 0,2 × 7,0 % = 12,0 %. Es la tasa con que Valeria descuenta los flujos de un proyecto en dólares.* ([ver el diagrama](https://aaramirez.github.io/planificacion-estrategica/04-financiamiento-e-informalidad.html#04-diagrama-2))

En una economía emergente, tres cosas hacen distinto este cálculo:

- **La prima país** agrega puntos que una empresa de un país de bajo riesgo no tiene. Con las mismas cifras y sin ella, el costo del capital propio sería de 9,75 % y el WACC, de 9,2 %.
- **La moneda tiene que coincidir.** Los flujos del proyecto y la tasa deben estar en la **misma moneda**: flujos en dólares con tasa en dólares, o flujos en pesos con tasa en pesos (una tasa en pesos suma la inflación). Mezclarlas es un error clásico. El [capítulo 2](https://aaramirez.github.io/planificacion-estrategica/02-inflacion-y-tipo-de-cambio.html) explica por qué.
- **Los datos son menos firmes.** La beta de una empresa familiar que no cotiza en bolsa no se observa: se toma de empresas parecidas que sí cotizan. Es una aproximación, y por eso conviene probar el proyecto con tasas por encima y por debajo, no con una sola.

Con el WACC en la mano se decide la planta. El **valor presente neto** (VPN, *net present value*, NPV) suma todos los flujos del proyecto descontados a la tasa y resta la inversión: si es positivo, el proyecto vale más de lo que cuesta. La **tasa interna de retorno** (TIR, *internal rate of return*, IRR) es la tasa de descuento a la que el VPN es cero: es el rendimiento propio del proyecto.

Con la planta de Alimentos Ejemplo (inversión de US$15 M, flujo de US$3,0 M durante diez años):

- A **12 %**, el VPN es **+US$1,95 millones**: vale la pena.
- La **TIR es 15,10 %**: a esa tasa el VPN es cero.
- A **16 %**, el VPN es **−US$0,50 millones**: ya no vale la pena. A 18 %, −US$1,52 millones.
- En términos de prima país, con el resto igual, la planta deja de valer la pena cuando la prima pasa de **7,4 %**.

*Diagrama: **El valor de la planta según la tasa.** Una curva descendente: a 12 % el valor presente neto es +1,95 millones de dólares, a 15,1 % (la tasa interna de retorno) es cero y a 18 % es −1,52 millones. A la izquierda de la línea punteada de la TIR el proyecto crea valor; a la derecha, lo destruye. La misma planta vale menos a medida que el dinero cuesta más.* ([ver el diagrama](https://aaramirez.github.io/planificacion-estrategica/04-financiamiento-e-informalidad.html#04-diagrama-3))

Dos precisiones para no equivocarse. Primera: la TIR sola no basta; un proyecto pequeño con TIR alta puede crear menos valor que uno grande con TIR menor, y por eso se mira el VPN. Segunda: los flujos de US$3,0 M son una **proyección**, y el margen entre el WACC (12,0 %) y la TIR (15,1 %) es el colchón del proyecto: 3,1 puntos porcentuales. Si los flujos reales resultan 15 % menores, la TIR baja y el colchón se reduce. Esa sensibilidad es la que el laboratorio te deja explorar.

> **Laboratorio interactivo: Tasa de descuento**
>
> Mueve la tasa libre de riesgo, la prima de riesgo país, el costo de la deuda, el peso de la deuda y la beta. El laboratorio recalcula el costo del capital propio, el costo de la deuda después de impuestos, el WACC y el valor presente neto de la planta nueva, y mueve un punto sobre la curva del valor según la tasa. La lectura dice cuándo la planta deja de valer la pena y, con las otras cifras fijas, a partir de qué prima país. Prueba subir la prima país de 3,5 % a 6 %, y después a 9 %: ¿qué pasa con la planta? ¿Y si bajas el peso de la deuda a 0?
>
> Se usa en la página: https://aaramirez.github.io/planificacion-estrategica/04-financiamiento-e-informalidad.html#04-lab-1

En la hoja de cálculo, esto se hace con las funciones de valor presente y de tasa interna de retorno (en español, `VNA` y `TIR`; atención a que `VNA` descuenta desde el primer periodo, así que la inversión inicial se resta aparte). Las plataformas de planificación financiera (Anaplan, Pigment, SAP Analytics Cloud, Oracle EPM [*Enterprise Performance Management*, gestión del desempeño empresarial], entre otras) llevan la tasa como un **supuesto central** que todos los modelos leen; así, cuando cambia la prima país, se actualizan todos los proyectos. La misma lógica de tasa de 12 % la usa la línea de envasado del curso [«Artefactos interactivos en Claude»](https://aaramirez.github.io/artefactos-en-claude/), con un VPN de US$0,569 M y una TIR de 22,5 %.

## Fuentes de financiamiento: banca local, banca de desarrollo, mercado de valores, bonos, capital privado y proveedores

La tasa es el precio; las **fuentes** son de dónde viene el dinero. No son intercambiables: cada una tiene su costo, su plazo, su exigencia y su velocidad.

*Diagrama: **Seis fuentes, de la más lenta y barata a la más rápida y cara.** Seis tarjetas de arriba abajo: utilidades reinvertidas, banca de desarrollo, banca local, bonos en el mercado de valores, capital privado y proveedores con factoring. Cada una responde tres filas: qué da, cuánto cuesta y qué pide. Una flecha a la izquierda marca el sentido de más lenta y barata a más rápida y cara. La ordenación es general y depende del país y de la empresa.* ([ver el diagrama](https://aaramirez.github.io/planificacion-estrategica/04-financiamiento-e-informalidad.html#04-diagrama-4))

- **Utilidades reinvertidas**: la caja que la propia empresa genera. No tiene trámite, pero está limitada a lo que sobra después de pagar costos, impuestos, inversiones de mantenimiento y dividendos. Es la fuente favorita de las empresas familiares.
- **Banca de desarrollo** (*development bank*): bancos públicos o multilaterales que financian inversión productiva a plazos largos y a tasas menores. Ejemplos públicos son [CAF, el banco de desarrollo de América Latina](https://www.caf.com/es/) y, a escala nacional, instituciones como el [Banco Nacional de Desarrollo Económico y Social (BNDES) de Brasil](https://www.bndes.gov.br/). Piden un proyecto bien armado, garantías y paciencia con el trámite.
- **Banca local**: crédito de capital de trabajo y de inversión. Es rápido, pero a tasas altas y plazos cortos, y el crédito en dólares puede estar limitado o ser caro. Suele pedir garantías y balances auditados.
- **Mercado de valores y bonos**: emitir bonos o acciones. Da plazos largos y montos grandes, pero exige tamaño, transparencia, calificación y costos de emisión; para una empresa mediana y familiar es difícil.
- **Capital privado** (*private equity*): un socio que pone capital a cambio de propiedad. Es la fuente más cara en términos de control, y choca con la lógica de una empresa familiar que quiere seguir siendo mayoría. Se ve en el [capítulo 5](https://aaramirez.github.io/planificacion-estrategica/05-proposito-mision-vision.html).
- **Proveedores y factoring**: el plazo de pago a proveedores y el adelanto de facturas por cobrar (*factoring*). Son rápidos y no piden grandes trámites, pero su costo es **implícito** y puede ser muy alto: adelantar un pago 20 días a cambio de un descuento de 2 % equivale a una tasa anual de cerca de 45 %.

Una última regla de oro: **calzar plazo y moneda**. Una planta que se paga en diez años no debe financiarse con crédito a seis meses que hay que renovar cada vez; y activos que dan pesos no deben financiarse con deuda en dólares sin protección, porque el riesgo cambiario del [capítulo 2](https://aaramirez.github.io/planificacion-estrategica/02-inflacion-y-tipo-de-cambio.html) pasa a la caja.

## El financiamiento como restricción del plan: qué se puede crecer sin deuda y cuándo la caja manda sobre la ambición

Un plan puede estar bien en el EBITDA y mal en la caja. El EBITDA (utilidad antes de intereses, impuestos, depreciación y amortización) mide cuánto genera la operación, pero la caja mide **cuánto dinero queda en el bolsillo** después de pagar todo lo demás. Una receta con costos lo muestra mejor: una receta ambiciosa que no cabe en la cocina no se cocina.

Al crecer, la empresa necesita **capital de trabajo** (*working capital*), el dinero atado en inventarios y cuentas por cobrar, menos lo que debe a proveedores. Cuando las ventas suben, el capital de trabajo sube con ellas: hay que fabricar y financiar más cajas antes de cobrarlas. En un entorno de inflación y de plazos de cobro largos, ese consumo de caja sorprende a muchos planes.

*Diagrama: **Una cascada de caja en 2028.** Barras horizontales de arriba abajo. Con la planta nueva financiada con caja propia, el año empieza con 4,1 millones de dólares, suma 22,9 de EBITDA y resta capital de trabajo (1,9), mantenimiento (3,4), planta nueva (7,5), intereses (2,0), impuestos (5,2) y dividendos (6,0), para terminar en 0,9: a la izquierda de la línea punteada de la caja mínima de 4,0. El modelo es sintético y el laboratorio 2 reproduce las cifras.* ([ver el diagrama](https://aaramirez.github.io/planificacion-estrategica/04-financiamiento-e-informalidad.html#04-diagrama-5))

Para decidir, Valeria arma un modelo sencillo, el del laboratorio. Parte de unos supuestos declarados: ventas de 100 millones, margen EBITDA de 20 %, caja de 8, deuda de 20, dividendos de 6 al año a la familia, caja mínima de 4, impuesto de 30 % y mantenimiento de 3 % de las ventas. Con una venta que crece 7 % al año en dólares (para llegar cerca de los US$140 M de la ambición de Ricardo en 2031) y un capital de trabajo de 25 % de las ventas, los resultados por camino son. Ojo: los cuatro caminos parten de la **misma meta de crecimiento**, 7 % al año en dólares. No es la «inercia» del [capítulo 2](https://aaramirez.github.io/planificacion-estrategica/02-inflacion-y-tipo-de-cambio.html), donde, sin plan, el volumen crece 3 % y los ingresos de 2031 son US$124,4 M con un EBITDA de US$28,8 M. Aquí la pregunta es otra: dada esa meta, con qué se paga el crecimiento.

| Camino | Caja mínima | Ventas 2031 | EBITDA 2031 |
|---|---|---|---|
| Crecer 7 % con la planta actual | 11,6 (2027) | 140,3 | 28,1 |
| Planta nueva con caja propia | **0,9 (2028)** | 140,3 | 31,1 |
| Planta nueva a crédito | 11,6 (2027) | 140,3 | 31,1 |
| Crecer con distribuidores informales | 9,4 (2027) | 153,9 | 27,7 |

(Cifras en millones de dólares, redondeadas, del modelo del laboratorio; con la tasa del crédito en 10 %.)

Se leen así. La planta con **caja propia** llega a la meta de EBITDA (la ambición de Ricardo era 30,8 M), pero en 2028 la caja baja a 0,9 M, por debajo del mínimo: hay que frenar dividendos, pedir un crédito o retrasar la obra. A **crédito**, la empresa conserva la caja, llega al mismo EBITDA y cierra 2031 con una deuda de unos US$30,5 M (frente a US$20 M al comienzo), que son unas 1,0 veces el EBITDA de ese año; el costo es la cuota, el riesgo de moneda si el crédito es en dólares y el que se atrase la planta. Con **distribuidores informales** hay más ventas (153,9 M) pero un EBITDA menor (27,7 M), porque el margen es menor y el capital de trabajo mayor. El crecimiento rápido por un canal de bajo margen mejora el volumen y no mejora el resultado.

> **Laboratorio interactivo: Crecer con la caja**
>
> Elige uno de los cuatro caminos y mueve el crecimiento de las ventas, el capital de trabajo y la tasa del crédito. La figura muestra la caja al cierre de cada año frente a la caja mínima de 4 millones; la tabla muestra el flujo de caja año por año. La lectura dice en qué año el plan se queda sin colchón, o sin caja. Prueba la planta con caja propia con un crecimiento de 12 %: ¿qué le pasa a la caja de 2028? Después cambia a crédito y sube la tasa a 20 %: ¿alcanza la caja?
>
> Se usa en la página: https://aaramirez.github.io/planificacion-estrategica/04-financiamiento-e-informalidad.html#04-lab-2

Esto es lo que quiere decir que **la caja manda sobre la ambición**: una meta de crecimiento o de EBITDA solo vale si la caja la sostiene en cada año del camino, no solo al final. Hay cuatro palancas para recuperarla: reducir el capital de trabajo (cobrar antes, tener menos inventario), frenar o escalonar los dividendos, conseguir financiamiento a un plazo que calce con la inversión, o **retrasar** el proyecto. Cuál es la mejor depende del plan, y es la decisión que Valeria lleva a la junta. En el [capítulo 13](https://aaramirez.github.io/planificacion-estrategica/13-del-plan-al-presupuesto.html) la caja entra al presupuesto con tres casos (base, bajo y estrés), y en el [capítulo 14](https://aaramirez.github.io/planificacion-estrategica/14-planificacion-adaptativa.html) se define el umbral de caja que activa un plan de contingencia.

## El caso de Alimentos Ejemplo: Valeria Saavedra y la decisión entre una planta nueva a crédito y crecer con distribuidores informales

Valeria resume su recomendación en tres hojas.

**Hoja 1: el valor.** La planta nueva, descontada a 12,0 %, tiene un VPN de +US$1,95 M y una TIR de 15,10 %. Crea valor, pero con un colchón de 3,1 puntos porcentuales: si la prima país o la tasa libre de riesgo suben lo suficiente, desaparece. Los distribuidores informales no requieren inversión, y su VPN no se calcula de la misma forma: el margen menor (cerca de 2 puntos porcentuales menos de margen EBITDA en el modelo del laboratorio) y el mayor capital de trabajo hacen que cada dólar de venta nueva deje menos.

**Hoja 2: la caja.** Con caja propia, la planta deja la caja de 2028 por debajo del mínimo. A crédito, la caja se sostiene pero la deuda sube. Con distribuidores, la caja aguanta mejor, a costa de EBITDA.

**Hoja 3: lo que no está en los números.** Un crédito en dólares agrega riesgo cambiario: ventas en pesos y cuotas en dólares, cuando el [peso se devalúa 20 %](https://aaramirez.github.io/planificacion-estrategica/02-inflacion-y-tipo-de-cambio.html), las cuotas crecen 20 % en pesos. La planta también depende de que la ley de etiquetado, del [capítulo 3](https://aaramirez.github.io/planificacion-estrategica/03-politica-y-regulacion.html), no cambie las reglas de lo que se fabrica. Y los distribuidores informales dan más volumen pero menos información sobre el consumidor y más riesgo de cobro y de reputación.

La recomendación de Valeria no es «la planta» ni «los distribuidores»: es **ponerlos como dos opciones del portafolio** y decidir con las [opciones de crecimiento del capítulo 10](https://aaramirez.github.io/planificacion-estrategica/10-oceano-azul-y-donde-jugar.html) y los [escenarios del capítulo 8](https://aaramirez.github.io/planificacion-estrategica/08-escenarios-shell.html). En un escenario de devaluación fuerte y cierre comercial, la planta con crédito en dólares es la más frágil; en uno de estabilidad y apertura, es la más rentable. Una decisión que se toma con una sola tasa y un solo escenario es una apuesta. Una que se prueba con varios es un plan.

Un recordatorio de método para cerrar el caso: los números del modelo (caja inicial, dividendos, margen de los distribuidores, capital de trabajo) son **supuestos del ejercicio**. En una empresa real se sacan del balance, del flujo de caja histórico y de la conversación con el banco, y cada uno se anota con su fuente en la hoja de supuestos.

La inteligencia artificial puede ayudar en esta parte, con una condición. Un asistente puede explicar qué es la prima de riesgo país, proponer qué variables mover en un análisis de sensibilidad o revisar si una hoja de cálculo mezcla monedas. No debe recibir las cifras reales de la empresa (balances, deuda, dividendos) si la política de la empresa no lo permite, y sus cifras de mercado se verifican en la fuente. El [capítulo 16](https://aaramirez.github.io/planificacion-estrategica/16-ia-para-planificar.html) trata esos controles, y el [15](https://aaramirez.github.io/planificacion-estrategica/15-tecnologia-de-planificacion.html), cómo traer datos públicos de tasas con una interfaz de programación de aplicaciones (API, *Application Programming Interface*), por ejemplo la del Banco Mundial.

### Práctica (en el navegador): Tasa de interés e informalidad de tu país

Necesitas dos fuentes públicas, gratuitas y sin registro. Para la tasa, abre el sitio de tu banco central (por ejemplo, el [Banco Central do Brasil](https://www.bcb.gov.br/), [Banxico](https://www.banxico.org.mx/), el [Banco Central de Reserva del Perú](https://www.bcrp.gob.pe/), el [Banco Central de Chile](https://www.bcentral.cl/), el [Banco de la República de Colombia](https://www.banrep.gov.co/) o el [BCRA de Argentina](https://www.bcra.gob.ar/)) y, para una comparación entre países, la [página de tasas de política del BIS](https://www.bis.org/statistics/cbpol.htm). Para la informalidad, abre [CEPALSTAT](https://statistics.cepal.org/portal/cepalstat/index.html?lang=es) y busca el empleo informal de tu país, o la [nota de la OIT](https://www.ilo.org/resource/news/employment-holds-steady-latin-america-and-caribbean-informality-and) sobre el panorama regional.

1. Anota la **tasa de política monetaria** vigente y su fecha.
2. Busca la **tasa activa** (la que cobran los bancos por préstamos a empresas o comerciales) en las estadísticas del banco central o del regulador bancario.
3. Resta: **tasa activa − tasa de política**.
4. Busca el porcentaje de **empleo informal** de tu país y compáralo con el 46,7 % del promedio regional del primer semestre de 2025.

**Qué observar:** la diferencia entre la tasa activa y la tasa de política monetaria (cuánto «extra» cobra el sistema financiero por prestar a empresas) y qué porcentaje del empleo es informal. Fíjate en la fecha de cada dato, porque las dos fuentes no se actualizan al mismo ritmo, y en si la tasa es nominal o real. Si tu país está por encima o por debajo del promedio regional, anota en una línea qué implicaría para el plan de una empresa de alimentos.

La idea clave: **El dinero caro y el mercado informal no son excusas: son datos del plan, y entran como restricciones y como oportunidades desde la primera página.**

### Pruébate

- **¿Qué diferencia hay entre empleo informal y empresa informal?**
  Respuesta: El empleo informal cuenta personas que trabajan sin la protección de las reglas laborales (por ejemplo, sin seguridad social); la empresa informal es un negocio sin registro o sin factura. Una persona puede tener un empleo informal en una empresa formal.
- **¿Por qué se separa la informalidad como competencia de la informalidad como canal?**
  Respuesta: Porque piden respuestas opuestas: la competencia se enfrenta con costos y diferenciación; el canal se aprovecha con condiciones de cobro, información y control de riesgos.
- **¿Qué es la prima de riesgo país y de dónde viene el 3,5 % del ejemplo?**
  Respuesta: Es el extra que se pide por invertir en un país de mayor riesgo. Se estima con calificaciones y diferenciales de deuda; el 3,5 % del ejemplo es un valor intermedio entre los que publicaba una tabla pública en enero de 2026 para países de la región.
- **Calcula el costo del capital propio y el WACC de Alimentos Ejemplo.**
  Respuesta: Capital propio: 4,25 % + 1,0 × 5,5 % + 3,5 % = 13,25 %. Deuda: 10 % × (1 − 0,30) = 7,0 %. WACC: 0,8 × 13,25 % + 0,2 × 7,0 % = 12,0 %.
- **¿Por qué la planta deja de valer la pena cuando el WACC pasa de 15,1 %?**
  Respuesta: Porque esa es su tasa interna de retorno: la tasa a la que el valor presente neto es cero. A tasas mayores, el VPN es negativo.
- **Si una meta de EBITDA se cumple en 2031 pero la caja baja a cero en 2028, ¿el plan es viable?**
  Respuesta: No como está. La caja tiene que sostener cada año del camino; hace falta financiar, frenar dividendos, mejorar el capital de trabajo o retrasar el proyecto.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el **CAPM** (*Capital Asset Pricing Model*) y qué supuestos hace?
   Pista: busca «CAPM modelo de valoración de activos de capital Sharpe».
2. ¿Qué diferencia hay entre una beta **apalancada** y una **desapalancada**, y cómo se pasa de una a otra?
   Pista: busca «beta apalancada desapalancada fórmula Hamada».
3. ¿Qué es el **EMBI** y cómo se relaciona con la prima de riesgo país?
   Pista: busca «EMBI spread riesgo país» y «diferencial de bonos soberanos».
4. ¿Qué límites legales tiene deducir los intereses de la deuda en tu país?
   Pista: busca «limitación deducción de intereses subcapitalización» y el nombre de tu país.
5. ¿Qué es la **banca de segundo piso** y cómo llega el crédito de una banca de desarrollo a una empresa mediana?
   Pista: busca «banca de segundo piso qué es» y el nombre de tu país.
6. ¿Qué es la **tasa interna de retorno modificada** (MIRR) y qué problema de la TIR corrige?
   Pista: busca «MIRR vs IRR tasa de reinversión».

### Para saber más

- [OIT: el empleo se mantiene estable en América Latina y el Caribe; la informalidad baja a 46,7 % (11 de diciembre de 2025, inglés)](https://www.ilo.org/resource/news/employment-holds-steady-latin-america-and-caribbean-informality-and) · noticia
- [Damodaran: primas de riesgo país por país (inglés)](https://pages.stern.nyu.edu/~adamodar/New_Home_Page/datafile/ctryprem.html) · datos
- [BIS: tasas de política de los bancos centrales (inglés)](https://www.bis.org/statistics/cbpol.htm) · datos
- [CEPALSTAT, estadísticas de América Latina y el Caribe](https://statistics.cepal.org/portal/cepalstat/index.html?lang=es) · datos
- [Banco Mundial: tasa de interés de préstamo (datos abiertos)](https://datos.bancomundial.org/indicador/FR.INR.LEND) · datos
- [CAF, banco de desarrollo de América Latina](https://www.caf.com/es/) · referencia
- [«Finanzas»: valor del dinero en el tiempo, VPN y valoración (temario)](https://aaramirez.github.io/finanzas/temario.html) · curso
