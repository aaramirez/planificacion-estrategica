---
titulo: "Inflación y tipo de cambio: planificar en moneda dura o en moneda local"
curso: "Planificación estratégica en América Latina"
posicion: "Capítulo 02 de 16"
url: https://aaramirez.github.io/planificacion-estrategica/02-inflacion-y-tipo-de-cambio.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Inflación y tipo de cambio: planificar en moneda dura o en moneda local

*Sebastián Prieto, gerente de compras de Alimentos Ejemplo, recibe la cotización del trigo, el cacao y el empaque del año próximo, todas en dólares, mientras la empresa vende todo en pesos. Daniela Ortiz le hace la pregunta que decide la forma del plan: ¿en qué moneda escribimos las cifras de 2027 a 2031? Este capítulo enseña por qué una cifra en moneda local no se puede comparar entre años sin ajustar, cómo se pasa de lo nominal a lo real, cuándo planificar en dólares y cuándo en pesos, cuánto de una devaluación llega a los precios y cómo se protegen una empresa y un contrato. Harás tres laboratorios y una práctica de lectura de datos públicos.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/planificacion-estrategica/02-inflacion-y-tipo-de-cambio.html.

Un lunes de diciembre de 2026, **Sebastián Prieto**, gerente de compras de **Alimentos Ejemplo**, le muestra a **Daniela Ortiz** tres cotizaciones: trigo, cacao y empaque para 2027, las tres en dólares. La empresa compra así el 60 % de su material y vende todo en pesos. «¿Qué dólar pongo para el año que viene?», pregunta Sebastián. «Mil cincuenta, que es el cierre de este año, me parece lo más honesto», responde ella, y se detiene: el promedio de 2026 fue 1.000, el cierre es 1.050, y Ricardo quiere un plan a cinco años con la inflación en 8 %. Antes de escribir una sola cifra, Daniela necesita decidir en qué moneda piensa el plan. Este capítulo trata de esa decisión.

Todos los datos de Alimentos Ejemplo son **sintéticos**. Los datos de la región que se mencionan son públicos y llevan su fuente.

## La regla elástica: por qué una cifra en moneda local no se puede comparar entre años

Imagina que mides una mesa con una regla de goma que cada año se estira un poco. La mesa de 2026 mide «100 marcas». Si la mides en 2031 con la regla estirada, mide más marcas aunque sea la misma mesa. Nadie en su sano juicio diría que la mesa creció.

> **Imagínalo así.** La regla elástica. La moneda local es una regla que se estira con la **inflación** (*inflation*), el alza general de los precios: con el tiempo, cada peso compra menos. Comparar una cifra de 2031 con una de 2026 sin ajustar es medir dos mesas con reglas de distinto largo. Y el **tipo de cambio** (*exchange rate*), el precio del dólar en pesos, es otra regla elástica que se estira o se encoge sin avisar. Un plan en una región con inflación y devaluación tiene que decir con qué regla mide.

*Diagrama: **Dos reglas distintas.** Arriba, la regla de 2026: una compra cuesta 100 pesos. Abajo, la regla de 2031, más larga: la misma compra cuesta 128,8 pesos con la inflación del caso base del curso (7, 6, 5, 4 y 4 % de 2027 a 2031, que acumulan 1,07 × 1,06 × 1,05 × 1,04 × 1,04 = 1,288). Una línea punteada baja desde el final de la regla de 2026 para mostrar que sigue siendo la misma marca. Un recuadro explica que una cifra de 2031 no se puede poner junto a una de 2026 sin ajustar, y otro, abajo, que cada plan debe declarar con qué regla mide.* ([ver el diagrama](https://aaramirez.github.io/planificacion-estrategica/02-inflacion-y-tipo-de-cambio.html#02-diagrama-1))

El efecto no es teórico. Si las ventas de Alimentos Ejemplo pasan de 100.000 a 128.800 millones de pesos entre 2026 y 2031 con esa inflación, la empresa vende **exactamente lo mismo**: solo cobra más pesos por cada caja. Y si el plan dice «ventas de 160.000 millones en 2031», sin decir de qué pesos, nadie sabe si eso es mucho o poco. Esa es la primera regla del capítulo, y la idea clave del final: *una cifra sin moneda ni fecha de referencia no se puede planificar*.

## Términos reales y nominales: deflactar con un índice de precios

Una cifra **nominal** (*nominal*) está en los pesos del momento en que ocurrió: lo que dice la factura de ese año. Una cifra **real** (*real*) está en pesos de un año fijo, el «año base», de modo que dos años distintos se pueden comparar. El paso de nominal a real se llama **deflactar** (*to deflate*): se divide la cifra entre un **índice de precios** que mide cuánto subieron los precios desde el año base.

El índice más conocido es el **índice de precios al consumidor** (IPC, *Consumer Price Index*, CPI), que mide cuánto cambia el precio de una canasta de bienes y servicios que consumen los hogares y que publica el instituto de estadística o el banco central de cada país (fuente: [Wikipedia, «Índice de precios al consumidor»](https://es.wikipedia.org/wiki/%C3%8Dndice_de_precios_al_consumidor)). La cuenta es sencilla:

> Crecimiento real = (1 + crecimiento nominal) ÷ (1 + inflación) − 1

Con los números de Alimentos Ejemplo: si las ventas crecen 15 % en pesos y la inflación es 8 %, el crecimiento real es 1,15 ÷ 1,08 − 1 = **6,5 %**. Fíjate en que no es 15 − 8 = 7. Restar da una cuenta aproximada que se desvía más cuanto mayor es la inflación. Con una inflación de 18 %, un crecimiento nominal de 15 % da 1,15 ÷ 1,18 − 1 = **−2,5 %**: la empresa vende *menos* cajas aunque su cifra en pesos suba. Un gerente que ve «+15 %» y celebra puede estar mirando una caída.

*Diagrama: **Cómo se deflacta.** Tres pasos de arriba abajo. Primero, lo que se ve: ventas en pesos con un alza nominal de 15 %. Segundo, la operación: dividir entre 1,08, que es uno más la inflación de 8 %. Tercero, lo que pasó de verdad: un crecimiento real de 6,5 %. Debajo, cuatro recuadros con el índice que conviene para cada partida: las ventas, con un índice de precios de alimentos o la propia lista de precios; los salarios, con un índice de salarios o el ajuste pactado; los insumos importados, con su precio en dólares por el tipo de cambio; el alquiler y las tarifas, con lo que diga el contrato o la regulación. Un recuadro final da la regla práctica: el IPC general es el índice por defecto, pero una empresa no consume esa canasta.* ([ver el diagrama](https://aaramirez.github.io/planificacion-estrategica/02-inflacion-y-tipo-de-cambio.html#02-diagrama-2))

### Qué índice usar para cada partida

El IPC general es el índice por defecto, pero no siempre es el mejor. Una empresa no consume la canasta de un hogar, y cada partida de su plan sube por razones distintas. Una guía para empezar:

| Partida | Índice razonable | Por qué |
|---|---|---|
| Ventas (precios propios) | Índice de precios de alimentos del instituto de estadística, o la propia lista de precios | Lo que se vende es comida; su precio no sube como el de la canasta total |
| Salarios | Índice de salarios o el ajuste que fije el convenio o el salario mínimo | Es lo que realmente se paga, y a menudo se fija por ley o negociación |
| Insumos importados | Su precio en dólares multiplicado por el tipo de cambio | No dependen de la inflación local sino del mercado mundial y del dólar |
| Alquileres y tarifas | Lo que diga el contrato o la regulación | Suelen estar indexados por cláusula, no por el mercado |
| Metas de crecimiento | IPC general, para decir «real» de forma comparable | Es el índice que todos conocen y que publica la autoridad |

Lo importante no es acertar el índice perfecto sino **escribir cuál se usó**. Un plan que dice «crecimiento real de 6,5 % (deflactado con el IPC)» se puede revisar; uno que dice «crecimiento de 6,5 %» no.

> **Laboratorio interactivo: Nominal contra real**
>
> Mueve dos controles: el crecimiento anual de las ventas en pesos y la inflación. Un gráfico de cinco años muestra, con base 100, la línea nominal (los pesos de cada año) y la real (los pesos del año 0); la lectura te da el crecimiento real exacto y lo compara con la resta. Busca el punto en que la línea real cruza el nivel 100: ahí el crecimiento nominal deja de ser crecimiento y se vuelve una caída disfrazada. Hay tres botones que cargan casos: la inflación de 2026 de Alimentos Ejemplo (8 %), una inflación alta (18 %) y la meta de inflación del banco central (la cifra anual que el banco se compromete a lograr; aquí, 4 %).
>
> Se usa en la página: https://aaramirez.github.io/planificacion-estrategica/02-inflacion-y-tipo-de-cambio.html#02-lab-1

## Planificar en moneda local, en moneda dura o en las dos

**Moneda dura** (*hard currency*) es la moneda en la que mucha gente confía para guardar valor, que en la región es casi siempre el dólar. Planificar en dólares o en pesos no es cuestión de gusto: cada opción responde mejor a una pregunta.

- **En pesos de cada año (nominal):** es la moneda de la caja. Se paga la nómina, los impuestos y a los proveedores locales en pesos del día. Para el presupuesto y la tesorería, es la moneda natural. Su trampa: el crecimiento *parece* mayor del que es.
- **En pesos de un año fijo (real):** sirve para metas de crecimiento y de productividad, porque separa lo que sube el precio de lo que sube el volumen. Su trampa: exige elegir un índice y dejarlo escrito.
- **En dólares:** sirve para comparar con dueños, inversionistas y deuda en dólares, y con empresas de otros países. Su trampa: cuando el peso se devalúa, el crecimiento en pesos desaparece al convertir, y los costos locales no se mueven igual que el dólar.

*Diagrama: **Tres maneras de expresar un plan.** Tres tarjetas, una por moneda, con tres filas cada una: qué es, para qué sirve y cuál es su trampa. Pesos nominales (los pesos de cada año): sirven para caja, presupuesto, impuestos y nómina; la trampa es que el crecimiento parece mayor de lo que es. Pesos constantes o reales (los pesos de un año fijo): sirven para metas de crecimiento y productividad; la trampa es tener que elegir un índice y escribirlo. Dólares (pesos divididos entre el tipo de cambio): sirven para comparar con dueños, inversionistas y otros países; la trampa es que la devaluación esconde el crecimiento en pesos. Abajo, la conclusión: no hay una moneda correcta, hay una para cada pregunta, y un buen plan muestra las tres lecturas del mismo número.* ([ver el diagrama](https://aaramirez.github.io/planificacion-estrategica/02-inflacion-y-tipo-de-cambio.html#02-diagrama-3))

### El caso de los ingresos en pesos con insumos en dólares

Alimentos Ejemplo tiene exactamente el caso difícil: **vende todo en pesos y reporta en dólares**, y una parte de sus costos va en dólares. De cada 100 dólares de ventas (al tipo promedio de 2026), 16,2 son costos en dólares (el 60 % del material: trigo, cacao y empaque importados), 63,8 son costos en pesos (el resto del material, otros costos variables, y los costos fijos de fábrica y los gastos operativos) y 20 son el EBITDA (la ganancia de la operación antes de intereses, impuestos, depreciación y amortización, *Earnings Before Interest, Taxes, Depreciation and Amortization*). Comprobación: 100 − 16,2 − 63,8 = 20.

Esa mezcla se llama **descalce de monedas** (*currency mismatch*): una parte de los costos sube con el dólar y casi todos los ingresos no. Si el dólar sube 20 %, los 16,2 de costos en dólares se vuelven 19,44, y como los ingresos y los demás costos están en pesos y no se mueven, **toda la diferencia sale del EBITDA**: pasa de 20.000 a 16.760 millones de pesos, una caída de 16,2 %. El tamaño del golpe lo fija la proporción de costos en dólares sobre las ventas, no la proporción sobre los costos.

*Diagrama: **Antes y después de una devaluación de 20 %.** Dos barras apiladas, una junto a la otra, en millones de pesos, con ingresos de 100.000 en las dos. Con el dólar a 1.000: costos en pesos de 63.800, costos en dólares de 16.200 y EBITDA de 20.000. Con el dólar a 1.200 y nada más cambiado: costos en pesos de 63.800, costos en dólares de 19.440 y EBITDA de 16.760. Debajo, tres recuadros: qué pasó (el costo en dólares sube 3.240 millones de pesos y sale entero del EBITDA), el efecto (−16,2 % en pesos y US$13,97 millones) y el precio que lo compensa (3,24 % para el EBITDA en pesos, 7,24 % para el EBITDA en dólares).* ([ver el diagrama](https://aaramirez.github.io/planificacion-estrategica/02-inflacion-y-tipo-de-cambio.html#02-diagrama-4))

En dólares, el mismo golpe es mayor: el EBITDA se divide entre 1.200 y no entre 1.000, de modo que cae de 20 a **13,97 millones de dólares**. Para volver a 20 millones de dólares habría que subir el precio un 7,24 %. Estas cifras (3,24 % y 7,24 %) son consecuencia de un supuesto: mismo volumen y nada más cambia. En la práctica el volumen reacciona al precio, y eso es parte de lo que se estudia más adelante.

> **Laboratorio interactivo: Devaluación contra margen**
>
> Mueve el dólar, la parte del material que es importada y la subida del precio de venta, y mira cómo se reparten los ingresos de Alimentos Ejemplo entre costos en pesos, costos en dólares y EBITDA, antes y después. Una tabla te dice cuánto habría que subir el precio para recuperar el EBITDA en pesos, el EBITDA en dólares y el margen de 20 %. Prueba la referencia del curso (dólar a 1.200, 60 % importado): el EBITDA cae a 16.760 millones de pesos y el precio que lo compensa es 3,24 %. Después baja la parte importada a 20 % y mira cómo se protege el margen.
>
> Se usa en la página: https://aaramirez.github.io/planificacion-estrategica/02-inflacion-y-tipo-de-cambio.html#02-lab-3

Para elegir moneda, la regla práctica es **mostrar siempre las dos lecturas**: pesos para operar y dólares para comparar. El laboratorio siguiente toma los cinco años del plan de Alimentos Ejemplo con los supuestos macro del curso y los muestra en pesos de cada año, en pesos de 2026 y en dólares. Prueba qué cambia cuando eliges una moneda u otra.

> **Laboratorio interactivo: Elige tu moneda**
>
> Elige una de las tres lecturas del plan 2027 a 2031 (pesos de cada año, pesos de 2026 o dólares) y mueve tres controles: el crecimiento anual del volumen, qué parte de la inflación llega al precio y el dólar de 2031. Las barras muestran ingresos y EBITDA de 2026 a 2031 en la moneda elegida; la tabla, el cambio de 2026 a 2031 en las tres lecturas a la vez, y la lectura te dice si se cumple la ambición de Ricardo (US$140 millones de ingresos y margen de 22 % en 2031). Con los valores iniciales, el modelo reproduce para 2027 el caso base del presupuesto que se verá en el capítulo 13 (US$104,96 millones de ingresos y US$21,78 millones de EBITDA).
>
> Se usa en la página: https://aaramirez.github.io/planificacion-estrategica/02-inflacion-y-tipo-de-cambio.html#02-lab-2

## El tipo de cambio: oficial, paralelo y controles de capital

Hasta ahora hablamos del tipo de cambio como si fuera uno. En muchos países de la región es casi así: un precio de mercado que fluctúa. En otros, no. Conviene conocer tres variantes:

- **Tipo de cambio oficial** (*official exchange rate*): el que fija o reconoce la autoridad monetaria y se usa en operaciones formales.
- **Tipo de cambio paralelo** (*parallel exchange rate*): el que se negocia fuera del canal oficial. Existe donde hay restricciones para comprar dólares, y suele ser más alto.
- **Brecha cambiaria** (*exchange rate gap*): la diferencia porcentual entre el oficial y el paralelo. Surge, sobre todo, junto con los **controles de capital** (*capital controls*), las restricciones que limitan cuántos dólares se pueden comprar o sacar del país (fuente: [Chequeado, «Brecha cambiaria»](https://chequeado.com/el-explicador/brecha-cambiaria-que-es-como-se-produce-y-como-afecta-a-la-economia/)).

Para el plan, esto importa porque una empresa importadora que no consigue dólares al tipo oficial paga, en la práctica, un costo distinto. El ejemplo de Alimentos Ejemplo supone un solo tipo de cambio (el país no se nombra), pero cualquier plan en la región debe empezar por preguntar: ¿hay controles?, ¿a qué tipo de cambio puedo conseguir los dólares que necesito?, ¿al que reconoce el contrato o al que cobra el mercado?

Otras dos distinciones de la práctica diaria. El **promedio del periodo** y el **cierre del periodo** son cifras distintas: en Alimentos Ejemplo, el dólar promedió 1.000 en 2026 y cerró en 1.050. El promedio sirve para convertir flujos del año (ventas, costos, EBITDA); el cierre sirve para convertir saldos (deudas y cuentas por cobrar en dólares). Usar el equivocado cambia el resultado.

### El supuesto del plan es un rango, no un número

Nadie sabe cuánto valdrá el dólar en 2031. Por eso un buen plan no escribe «1.200» y sigue: escribe un camino **base** y lo acompaña de **casos** más altos y más bajos. En el curso, el caso base va de 1.000 pesos por dólar en 2026 a 1.200 en 2031, y el presupuesto de 2027 se prueba con tres casos: 1.050 (base), 1.200 (bajo) y 1.500 (estrés), que se verán en el capítulo 13.

*Diagrama: **El dólar como rango.** Un gráfico de líneas, de 2026 a 2031, en pesos por dólar. La línea azul es el caso base: 1.000, 1.050, 1.100, 1.140, 1.170 y 1.200. Dos círculos con borde naranja en 2027 marcan el caso bajo (1.200) y el de estrés (1.500) del presupuesto del capítulo 13. Un abanico sombreado, ilustrativo, se abre hacia la derecha para mostrar que la incertidumbre crece con el horizonte. El pie dice que un plan con un solo número para el dólar escoge, sin decirlo, una línea del abanico.* ([ver el diagrama](https://aaramirez.github.io/planificacion-estrategica/02-inflacion-y-tipo-de-cambio.html#02-diagrama-5))

### Práctica (en el navegador): Inflación y tipo de cambio de tu país

No necesitas registrarte. Elige el banco central de tu país (por ejemplo, [Banxico](https://www.banxico.org.mx/), [Banco de la República](https://www.banrep.gov.co/es), [Banco Central de Chile](https://www.bcentral.cl/), [Banco Central do Brasil](https://www.bcb.gov.br/), [Banco Central de Reserva del Perú](https://www.bcrp.gob.pe/) o [Banco Central de la República Argentina](https://www.bcra.gob.ar/)) y, en otra pestaña, las [Perspectivas de la economía mundial](https://www.imf.org/en/Publications/WEO) del Fondo Monetario Internacional (FMI), que se publican dos veces al año (abril y octubre).

1. En el sitio de tu banco central, busca la serie del índice de precios al consumidor (variación anual) y la del tipo de cambio frente al dólar. Anota los últimos dos años.
2. Para el tipo de cambio, busca las dos cifras: el promedio del periodo y el cierre (o fin de periodo). Compáralas para el último año.
3. Busca la meta de inflación del banco central (y su rango, si lo tiene) y compárala con la inflación observada.
4. En el FMI, abre la base de datos de las Perspectivas de la economía mundial y busca la proyección de inflación y de tipo de cambio de tu país.

**Qué observar:** la diferencia entre el tipo de cambio de fin de periodo y el promedio, y cuánto se aleja la inflación observada de la meta del banco central. Fíjate también en cuánto difiere la proyección del FMI de lo que realmente pasó el año anterior: es la medida práctica de por qué el supuesto del plan es un rango.

## Traspaso a precios (*pass-through*): cuánto de la devaluación llega a los precios

Cuando el dólar sube 20 %, ¿suben 20 % los precios? Casi nunca. El **traspaso** (*pass-through*) es la parte de la variación del tipo de cambio que llega a los precios, y depende de qué tan importado es lo que se vende, de cuánta competencia hay, de qué tan creíble es el banco central y de qué tanto se indexan los contratos.

Un análisis del Fondo Monetario Internacional encontró que, en las economías de la región que ya tenían metas de inflación establecidas, el traspaso a los precios al consumidor cayó cerca de cuatro quintos desde fines de los años noventa y hoy está por debajo del 10 %, y que las diferencias entre países siguen siendo grandes; atribuye la caída a la credibilidad de los bancos centrales, que ancla las expectativas (fuente: [blog del FMI, 2016](https://www.imf.org/en/Blogs/Articles/2016/05/11/learning-to-adjust-the-effects-of-currency-depreciations-on-inflation-in-latin-america)). Es un resultado de hace diez años, con una muestra de países concretos: el traspaso de **tu** país hoy hay que mirarlo con datos recientes.

Dos cuidados:

1. **Traspaso de la economía no es traspaso de tu empresa.** Que los precios al consumidor suban poco no dice cuánto puede subir *su* precio una empresa. Alimentos Ejemplo vende a cadenas de supermercados con poder de compra y a tiendas de barrio sensibles al precio: la parte de la devaluación que puede trasladar depende de su negociación con ellos y de lo que hagan sus competidores.
2. **El traspaso no es inmediato.** Los precios suben con rezago, por tramos, y a veces después de que el dólar ya se movió. En el plan se escribe como una **ruta** (por ejemplo, «un tercio en el primer trimestre»), no como un solo número.

La contabilidad de un golpe cambiario tiene tres respuestas, según qué se quiera recuperar. En Alimentos Ejemplo, con el dólar de 1.000 a 1.200 y el mismo volumen:

| Meta | Subida de precio necesaria |
|---|---|
| EBITDA en pesos igual a 20.000 millones | 3,24 % |
| Margen EBITDA de 20 % | 4,05 % |
| EBITDA en dólares igual a US$20 millones | 7,24 % |

La primera meta solo recupera pesos, la segunda el margen y la tercera lo que ve el dueño que mide en dólares. Elegir cuál es una decisión de dirección, no de cálculo. El laboratorio de devaluación contra margen (arriba) calcula las tres con los controles que mueves.

## Indexación y coberturas simples

La **indexación** (*indexation*) es atar un precio o un valor a un índice para que se ajuste solo. Los alquileres que suben con el IPC, los salarios que se ajustan por convenio, los contratos de suministro que se reajustan cada trimestre y los créditos que se expresan en una unidad que sigue la inflación son ejemplos. En Chile, por ejemplo, existe la **Unidad de Fomento**, una unidad de cuenta que el Banco Central de Chile determina y que se reajusta según la inflación; se usa en créditos hipotecarios, contratos entre particulares y precios de viviendas, y los pagos se hacen en pesos según el valor del día (fuente: [Wikipedia, «Unidad de Fomento»](https://es.wikipedia.org/wiki/Unidad_de_Fomento)).

La indexación protege a quien cobra y encarece a quien paga. Y tiene un efecto colectivo conocido: cuando casi todos los precios se ajustan por la inflación pasada, la inflación tiende a persistir. En el plan, hay que hacer una lista de qué contratos de la empresa están indexados, a qué índice, con qué frecuencia, y qué partidas no lo están.

Una **cobertura** (*hedge*) es una acción que reduce la exposición a un riesgo, en este caso el del dólar. Sin entrar en derivados complicados, hay cuatro peldaños, del más simple al más complejo:

1. **Calzar monedas**: que los costos y los ingresos estén en la misma moneda. Se llama **cobertura natural** (*natural hedge*): vender en dólares si se compra en dólares, o endeudarse en la moneda en que se cobra (fuente: [Wikipedia, «Natural hedge»](https://en.wikipedia.org/wiki/Natural_hedge)). Sin costo directo, pero no siempre se puede.
2. **Indexar**: cláusulas en los contratos de venta y de compra que ajusten el precio por la inflación o por el dólar. Depende de que el cliente las acepte.
3. **Comprar por adelantado**: asegurar hoy los insumos de varios meses y guardar inventario. Inmoviliza caja y ocupa bodega.
4. **Contrato a plazo** (*forward contract*): un acuerdo con un banco para comprar dólares en una fecha futura a un precio que se fija hoy (fuente: [Wikipedia, «Forward contract»](https://en.wikipedia.org/wiki/Forward_contract)). Da certeza, pero tiene un costo y depende del banco y del país: no todas las empresas ni todos los países tienen acceso a este instrumento.

*Diagrama: **Escalera de coberturas.** Cuatro peldaños que bajan hacia la derecha, del más simple (arriba) al más complejo (abajo). Uno, calzar monedas: vender o endeudarse en la moneda en que se paga; sin costo directo, a veces no se puede. Dos, indexar: cláusulas que ajustan precio o contrato; el cliente puede no aceptarlas. Tres, comprar por adelantado: asegurar insumos y guardar inventario; inmoviliza caja y ocupa bodega. Cuatro, contrato a plazo (*forward*): fijar hoy el precio de dólares para una fecha futura; tiene costo y depende del banco y del país. Debajo de cada peldaño, un recuadro punteado con su costo o trampa.* ([ver el diagrama](https://aaramirez.github.io/planificacion-estrategica/02-inflacion-y-tipo-de-cambio.html#02-diagrama-6))

> **En la práctica.** Con qué se hace esto hoy. La mayoría de los equipos de planificación lo resuelven en una **hoja de cálculo** con una hoja separada de **supuestos** donde dicen en qué moneda trabajan, el año base, el índice que usan para deflactar y los casos del dólar; las demás hojas solo leen de ahí. Los bancos centrales publican sus series con interfaces de programación para que la hoja se actualice sola: [Banxico](https://www.banxico.org.mx/SieAPIRest/service/v1/doc/consultaDatosSeries), el [Banco Central de Reserva del Perú](https://estadisticas.bcrp.gob.pe/estadisticas/series/ayuda/api) y el [Banco Central de Chile](https://si3.bcentral.cl/estadisticas/Principal1/web_services/index.htm) tienen la suya, igual que el [Banco Mundial](https://datahelpdesk.worldbank.org/knowledgebase/articles/898581-api-basic-call-structures). Las plataformas de planificación guardan los supuestos macro en un solo lugar para todos los modelos; el capítulo 15 lo muestra con detalle. La regla de oro: ninguna cifra en moneda local sin la moneda, el año base y el índice a la vista.

## El caso de Alimentos Ejemplo: Sebastián Prieto compra en dólares y vende en pesos

Volvamos a Sebastián. Con lo anterior, él y Daniela ya pueden contestar la pregunta del principio: no hay una moneda, hay una **regla de lectura** para el plan 2027 a 2031.

- **Moneda de operación: pesos de cada año.** Presupuesto, caja y tesorería, y los contratos con proveedores locales y clientes.
- **Moneda de metas: pesos de 2026**, deflactados con el IPC. Las metas de crecimiento de las áreas se hablan en volumen, no en pesos corrientes.
- **Moneda de comparación: dólares**, convertidos al promedio de cada año. La ambición de Ricardo (US$140 millones de ingresos y margen de 22 % en 2031) está en dólares y se mide en dólares.
- **Supuestos escritos:** inflación de 7, 6, 5, 4 y 4 % y dólar promedio de 1.050, 1.100, 1.140, 1.170 y 1.200 de 2027 a 2031, con el caso bajo y el de estrés de 2027 al lado; costos en dólares con alza de 2,5 % anual.

Con ese camino base, el modelo del laboratorio da, para 2031, ingresos de **US$124,4 millones** y un EBITDA de **US$28,8 millones** (23,1 %), si el volumen crece 3 % al año y los precios siguen toda la inflación. Dos lecturas:

- El **margen** de 22 % se cumple, pero los **ingresos** de US$140 millones no. Para llegar a 140 con ese camino del dólar, el volumen tendría que crecer cerca de 5,5 % al año, que es casi el doble de lo supuesto.
- Si los precios siguen solo la mitad de la inflación, el margen en 2031 baja a cerca de 13 %: el EBITDA en dólares sería US$14,2 millones, menos que los 20 de hoy. Es el riesgo que Sebastián ve desde compras: los costos suben con la inflación y con el dólar, y los precios, no necesariamente.

Esos dos resultados, en el plan, no son «errores de pronóstico». Son los dos números que Daniela le llevará a Ricardo para decidir qué prioridad merece más protección: el margen o el crecimiento. Es el tipo de discusión que se abre cuando el plan escribe su moneda y sus supuestos, y no se abre cuando solo escribe cifras.

Dos capítulos siguen de aquí. El [capítulo 3](https://aaramirez.github.io/planificacion-estrategica/03-politica-y-regulacion.html) trata de la segunda condición del terreno: los ciclos políticos y regulatorios. Y el [capítulo 13](https://aaramirez.github.io/planificacion-estrategica/13-del-plan-al-presupuesto.html) usa esta inflación y este dólar para armar el presupuesto de 2027 en tres casos. Si quieres ver cómo se conecta el costo del material con el EBITDA, el curso [Árboles de valor](https://aaramirez.github.io/arboles-de-valor/02-el-tronco-financiero.html) lo desarrolla.

La idea clave: **Una cifra sin moneda ni fecha de referencia no se puede planificar: cada plan declara en qué moneda piensa y con qué supuesto de inflación y de cambio.**

### Pruébate

- **¿Por qué no se puede comparar una cifra de 2031 en pesos con una de 2026 sin ajustar?**
  Respuesta: Porque la inflación hace que cada peso compre menos con los años: es como medir dos mesas con reglas de distinto largo. Hay que expresar las dos en los pesos de un mismo año (cifras reales) o en una moneda estable.
- **Las ventas crecen 15 % en pesos y la inflación es 18 %. ¿Cuál es el crecimiento real?**
  Respuesta: 1,15 ÷ 1,18 − 1 = −2,5 %. Las ventas en volumen caen, aunque la cifra en pesos suba.
- **¿Por qué se resta mal el crecimiento real como «15 − 18»?**
  Respuesta: La resta es solo una aproximación (da −3 puntos); la cuenta exacta divide entre uno más la inflación. La diferencia crece cuanto mayor es la inflación.
- **¿Para qué sirve cada moneda de un plan: pesos de cada año, pesos de un año fijo y dólares?**
  Respuesta: Los pesos de cada año, para caja y presupuesto; los pesos de un año fijo, para metas de crecimiento y de productividad; los dólares, para comparar con dueños, inversionistas y otros países.
- **Si el dólar pasa de 1.000 a 1.200 y los costos en dólares son 16,2 % de las ventas, ¿cuánto pierde el EBITDA y cuánto precio hay que subir para recuperar el EBITDA en pesos?**
  Respuesta: El EBITDA pasa de 20.000 a 16.760 millones de pesos (−16,2 %); hay que subir el precio 3,24 % con el mismo volumen.
- **¿Qué es el traspaso (*pass-through*) y por qué el de la economía no es el de la empresa?**
  Respuesta: Es la parte de la devaluación que llega a los precios. El de la economía mide los precios al consumidor; el de la empresa depende de su competencia y de su poder de negociación con los clientes.
- **¿Cuáles son los cuatro peldaños de cobertura simple frente al dólar?**
  Respuesta: Calzar monedas, indexar, comprar por adelantado y un contrato a plazo.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el **tipo de cambio real** y en qué se diferencia del tipo de cambio nominal?
   Pista: busca «tipo de cambio real efectivo explicado».
2. ¿Qué diferencia hay entre un régimen de tipo de cambio **flotante**, **fijo** y de **bandas**?
   Pista: busca «regímenes cambiarios flotante fijo bandas».
3. ¿Qué es la **paridad del poder adquisitivo** (PPA) y qué dice de una devaluación?
   Pista: busca «paridad del poder adquisitivo PPA explicada».
4. ¿Qué es la **hiperinflación** y cómo se ajustan los estados financieros de una empresa cuando ocurre?
   Pista: busca «IAS 29 hiperinflación estados financieros».
5. ¿De qué depende el precio de un **contrato a plazo** de dólares?
   Pista: busca «forward cambiario diferencial de tasas de interés».

### Para saber más

- [Blog del FMI (2016): «Learning to adjust: the effects of currency depreciations on inflation in Latin America» (inglés)](https://www.imf.org/en/Blogs/Articles/2016/05/11/learning-to-adjust-the-effects-of-currency-depreciations-on-inflation-in-latin-america) · artículo
- [Perspectivas de la economía mundial del FMI](https://www.imf.org/en/Publications/WEO) · datos
- [Chequeado: «Brecha cambiaria: qué es, cómo se produce y cómo afecta a la economía»](https://chequeado.com/el-explicador/brecha-cambiaria-que-es-como-se-produce-y-como-afecta-a-la-economia/) · lectura
- [Wikipedia: Índice de precios al consumidor](https://es.wikipedia.org/wiki/%C3%8Dndice_de_precios_al_consumidor) · lectura
- [Wikipedia: Unidad de Fomento](https://es.wikipedia.org/wiki/Unidad_de_Fomento) · lectura
- [Banco Mundial: llamadas básicas de la interfaz de programación de indicadores (inglés)](https://datahelpdesk.worldbank.org/knowledgebase/articles/898581-api-basic-call-structures) · referencia
