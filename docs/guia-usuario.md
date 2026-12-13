# Importo — Guía de uso

**Calculadora propia para compras en Ciudad del Este, Paraguay.**
Calculá el costo real de cada producto y su precio de venta en segundos, y armá tu lista de precios para clientes a partir de las listas de tus proveedores.

---

## ¿Para qué sirve?

Cuando comprás productos en Ciudad del Este, el precio final que pagás depende de varios factores: el precio en dólares, la cotización del USDT con que le pagás a la tienda, la comisión del shipper, la fee de transferencia y el envío. Esta calculadora une todo eso automáticamente y te muestra cuánto te costó cada producto y a cuánto tenés que venderlo para ganar lo que querés.

La app tiene dos pestañas:

- **Calculadora** — para un pedido concreto: cargás los productos y ves costo, precio de venta y ganancia de cada uno.
- **Generador de listas** — para tu lista de precios: juntás las listas de tus proveedores, la app les pone precio a todos y publicás un catálogo para tus clientes.

---

## Paso 1 — Tasas y configuración

Todas las compras se pagan en **USDT directo a la tienda** (1 USDT ≈ 1 USD), así que la cotización que importa para los costos es la del USDT. El blue de Córdoba solo se usa para darle al cliente el precio en dólares. Se actualiza sola al abrir la calculadora; si el dato del día es distinto, podés editarla a mano.

| Campo | Qué es |
|---|---|
| **USDT (ARS)** | Cotización del USDT en pesos: el precio de Binance P2P, tomado de dolarapi.com (difiere por centavos). Se autocompleta. Con esto se calcula el costo de los productos, la comisión del shipper, la fee de transferencia y los valores en USDT. |
| **Blue Córdoba venta (ARS)** | Dólar blue venta en Córdoba (de infodolar.com). Se autocompleta. Solo sirve para pasarle el precio en dólares al cliente que te paga en billetes: no cambia ningún costo ni margen. Si no se puede leer el de Córdoba, toma el blue nacional y te avisa con ⚠. |
| **Comisión/producto** | Lo que cobra el shipper por producto, en USD. Se paga al valor del USDT. Generalmente 4. |
| **Envío total (ARS)** | Lo que de verdad le pagás al fletero por todo el embarque. No se le cobra así al cliente: se usa solo para mostrarte tu costo y ROI reales en el resumen. |
| **Envío fijo/producto** | Lo que le cobrás al cliente por cada producto, sin importar el costo real del embarque (por eso "fijo"). Si el cliente pide varios productos, cada uno suma este monto. |
| **Fee transferencia USDT** | Fee fija (en USDT) por cada transferencia real que hacés. Se cuenta una vez por cada nombre distinto del campo "Pedido" (ver más abajo). |
| **Redondeo precio** | Los precios de venta se redondean hacia arriba a este número. Es el mismo que usa el Generador de listas, así los precios de la calculadora y los del catálogo coinciden. |

> El botón **Actualizar cotizaciones** vuelve a buscar el USDT y el blue en cualquier momento. La comisión, los envíos, la fee USDT y el redondeo son configuración tuya: se guardan solos y no se pierden al recargar la página.

### Cómo se calcula el costo

```
precio_usd × cotización_usdt = costo del producto en ARS
+ comisión (USD × USDT)
+ envío fijo (solo productos para clientes)
+ parte de la fee de transferencia
= costo total
```

### Pedido (transferencias)

Cada fila tiene un campo **"Pedido"** debajo del cliente: escribí ahí un nombre que identifique cada transferencia real que vas a hacer. Si varios productos van en la misma transferencia, poneles el mismo nombre, así la calculadora cobra la fee de transferencia una sola vez entre esos productos. Si vas a transferir en momentos distintos (por ejemplo, el mismo pedido repartido en dos días), usá nombres distintos: cada uno cuenta como una transferencia con su propia fee. Si no completás ningún pedido, se cuenta una sola transferencia.

---

## Paso 2 — Múltiples listas

Encima de la tabla aparecen pestañas. Cada pestaña es una lista de productos independiente.

- **Crear lista:** hacé clic en el botón **+** para agregar una pestaña nueva.
- **Renombrar:** doble clic sobre el nombre de la pestaña.
- **Eliminar:** hacé clic en la **×** de la pestaña. Necesitás al menos una lista.
- **Guardado automático:** todas las listas se guardan en el navegador. Al cerrar y volver a abrir la calculadora, las listas siguen ahí.
- **Reset:** limpia los productos de la lista activa (queda una fila vacía) sin tocar las demás.

Usá una lista por cliente o por compra para mantener todo organizado.

---

## Paso 3 — Cargá tus productos

Hacé clic en **Agregar producto** para sumar una fila. Cada fila representa un producto.

Completá los campos editables:

- **Tipo** — **CLI** si el producto es para un cliente (paga envío fijo) o **STOCK** si es para vos (sin envío). Hacé clic para cambiarlo.
- **Cliente** — El nombre del cliente (solo en filas CLI). Sirve para contar clientes y para el desglose por cliente del resumen.
- **Producto** — El nombre del perfume. Si tenés listas cargadas, escribí parte del nombre y te aparecen sugerencias con precio y proveedor (si está en varios proveedores, se muestra el más barato). Al elegir una, se completan el nombre, el precio y el margen según la ganancia por categoría del Generador de listas.
- **Precio USD** — El precio en dólares que te cobra la tienda.
- **Cantidad** — Cuántas unidades de ese producto comprás.
- **Margen %** (en la tabla de abajo) — El margen de ganancia que querés. Un 30% significa que tu ganancia es el 30% del precio de venta final (no es un markup).
- **Gan. USD/unid** (en la tabla de abajo) — Si preferís, escribí directamente cuántos dólares (al valor del USDT) querés ganar por unidad, y el margen se calcula solo.

Los resultados están repartidos en **dos tablas**: la de arriba (costo real) y una más chica debajo, junto al Resumen (precio de venta). Las dos muestran los mismos productos en el mismo orden. Todas las columnas de resultados muestran el valor total (precio × cantidad).

**Tabla de arriba — Fase 1, costo del producto (azul):**
- **USDT total** — Cuántos USDT le mandás a la tienda por esa fila.
- **Costo ARS total** — Lo que te cuesta en pesos solo el producto, al valor del USDT.

**Tabla de arriba — Fase 2, gastos del shipper (verde):**
- **Comisión total** — La comisión del shipper por todas las unidades, en pesos.
- **Envío + fee total** — El envío fijo que le cobrás al cliente, más la parte proporcional de la fee de transferencia. Las filas STOCK no llevan envío, pero sí la fee USDT si corresponde.
- **Costo total** — El costo real final: producto + comisión + envío/fee.

**Tabla de abajo — Precio de venta (violeta), junto al Resumen:**
- **Margen %** — Editable.
- **Precio ARS** — El precio de venta para lograr ese margen, redondeado hacia arriba (Redondeo precio).
- **Precio USD** — Ese precio en dólares billete, al blue de Córdoba: lo que le pasás al cliente que te paga en dólares. Como el USDT suele estar más caro que el blue, es un número mayor que el de USDT, pero en pesos vale lo mismo.
- **Precio USDT** — Ese precio en USDT, al valor del USDT.
- **Ganancia** — Cuánto ganás en pesos después de cubrir todos los costos.
- **Gan. USD/unid** — La ganancia por unidad en dólares, al valor del USDT. Editable (ver arriba).
- **Margen real** — El margen que te queda después de redondear, con colores: verde (20% o más), amarillo (entre 10% y 20%), rojo (menos del 10%).

---

## Paso 4 — Revisá el resumen

El panel de resumen muestra el total de la operación:

- Unidades totales, USDT a mandar y costo en pesos del producto.
- Comisiones y envío **real** (el que le pagás al fletero).
- Costo total real: producto + comisiones + envío real + fees USDT.
- Venta y ganancia de los productos para clientes (las filas STOCK no suman venta), y la venta también en USD al blue.
- Ganancia en USD (al valor del USDT).
- ROI: ganancia sobre costo total real.
- Si hay más de un cliente, un desglose por cliente con unidades, costo, venta y ganancia.

---

## Catálogos en la calculadora

El botón **Importar catálogo** de la calculadora carga una planilla Excel o un PDF de un proveedor. Desde ahí, al escribir un producto en la tabla te aparecen sugerencias con nombre y precio.

Las listas que cargás desde la calculadora y las que cargás desde el Generador de listas son **las mismas**: se ven en las dos pestañas y las dos las usan. Cada lista aparece como una etiqueta con su nombre y cantidad de productos; para quitarla, hacé clic en la **×**.

El PDF tiene que tener texto seleccionable (no sirve uno escaneado o sacado como foto). Los productos marcados como tester ("P.TT.") se cargan con la palabra TESTER adelante del nombre.

### Buscar en Compras Paraguai

Si el perfume no está en tus listas, podés buscar ofertas de tiendas desde la Calculadora.

1. Tocá **Buscar en Compras Paraguai**, escribí el perfume y tocá **Buscar**.
2. Elegí un modelo para ver sus ofertas por tienda y el precio de venta calculado. Las publicaciones sueltas aparecen plegadas; **Más resultados** carga otra página si está disponible.
3. Revisá la categoría y elegila si no se detectó. Tocá **Agregar** en la tienda elegida para sumar una fila a la Calculadora.

Mega Eletro y Mega Eletrônicos no se muestran: no se compra en esas tiendas. El «desde» de la lista de modelos lo calcula Compras Paraguai y puede ser el precio de una de ellas.

**Ya en tu pedido** indica que la tienda coincide con un Pedido existente: no suma otro fee de transferencia. El costo es el precio que la tienda publica en Compras Paraguai y el producto puede no tener stock; confirmalo con la tienda.

### Optimizar tiendas

Si agregaste al menos 2 perfumes desde Compras Paraguai, tocá **Optimizar tiendas** para buscar opciones con menos transferencias: cada una cobra un fee. El panel muestra lo que cuesta hoy, planes de 1, 2 o 3 tiendas con el fee incluido, el plan **Más barato** y una tabla de ofertas por tienda. Si un plan no cubre todos los perfumes, los demás quedan en su tienda actual.

Al tocar **Aplicar**, cambian el costo y el Pedido de los perfumes asignados; el margen se recalcula por categoría, salvo si escribiste **Gan. USD** a mano. Las demás filas quedan fijas y su Pedido cuenta como transferencia. Si cambiás el nombre de una fila a mano, deja de participar en la optimización.


---

## Generador de listas

En la pestaña **Generador de listas** armás tu lista de precios para clientes a partir de las listas de tus proveedores.

### Perfumes y cosmética coreana

Arriba del generador hay dos pestañas: **Perfumes** y **Cosmética coreana**. Son dos listas separadas: lo que cargás en una no aparece en la otra, y cada una tiene su propio resultado, su filtro de marcas y su Excel. Al cambiar de pestaña y volver, la revisión sigue como la dejaste. La Calculadora usa solo la de perfumes.

En **Cosmética coreana**:

- **Traer Bigs / Ponto Com / Mega Eletro / Star Company** (y **Traer todos (cosmética)**, unos 35 segundos: Mega Eletro es la más lenta porque hay que pedirle las páginas de a una): traen el skincare con stock de cada tienda y reemplazan la carga anterior de esa tienda en cosmética, sin tocar la de perfumes. Se guardan solo los productos de las marcas coreanas que la app conoce (Medicube, SKIN1004, Anua, Round Lab, Mixsoon, Celimax, Dr. Althea, Beauty of Joseon, COSRX, Sungboon Editor, Mizon, Jumiso y otras, unas 85); el aviso final dice cuántos cargó cada tienda y qué marcas descartó. Con estas cuatro y Terra Nova se consigue casi todo lo que se vende en Argentina al mejor precio; Atacado Connect, Shopping China, Cellshop, LG Importados, Flash Importados, Genove e Intershop se sacaron de cosmética (en perfumes siguen las que había) y sus cargas viejas de cosmética se borran solas al abrir la app.
- **Importar archivo Terra Nova:** shoppingterranova.com.py no deja que la app lea el catálogo directo, así que funciona como Macedonia: arrastrá **⬇ Terra Nova** a la barra de marcadores, abrí shoppingterranova.com.py, tocá el marcador (en alrededor de un minuto descarga `terranova-AAAA-MM-DD.json`) y cargá ese archivo con **Importar archivo Terra Nova**. Trae todas las marcas de Estética facial: el aviso lista las que no son de la lista coreana, útil para ver marcas que falten.
- **Texto pegado y Excel/PDF** también funcionan: se cargan en la pestaña que esté abierta.
- Al generar entra solo el **skincare** de marcas coreanas: limpieza, tónicos, sérums, cremas, máscaras, protectores solares (también los cushion con SPF), desmaquillantes, cuidado de labios y kits. Quedan excluidos 🌐 las marcas que no son coreanas y 🚫 el maquillaje (cushions, bases, tintas, labiales), cabello, aparatos (AGE-R Booster y sus repuestos), accesorios (pinceles, neceseres, pouches; por ahora afuera) y fragancias. Se pueden ver y restaurar con **Mostrar excluidos**; si corregís la marca de un producto a una coreana, deja de estar excluido.
- Los nombres se muestran **limpios**: sin la palabra de tipo que agregan las tiendas en portugués o español ("Sérum Facial", "Creme Facial Hidratante"), sin la marca (va en su columna), sin códigos y con el **tamaño aparte** ("30 ml", "70 pads"). Si varias tiendas tienen el mismo producto, se muestra el nombre más completo en inglés. El Excel trae las columnas Tamaño y Tipo.
- Cada producto tiene un **tipo** (limpiador, tónico, sérum, máscara, crema, protector solar, contorno de ojos, pads, parches, kit…) que la app saca del nombre. En la revisión aparece en la columna **Tipo**: si está mal o dice **⚠ Sin tipo**, elegí el correcto y queda guardado para ese producto. El selector al lado del buscador filtra por tipo (con la cantidad de cada uno) y el Excel trae la columna Tipo.
- En la revisión de cosmética, la columna **Foto** muestra la imagen elegida. Tocala para usar la foto de otra tienda o **Sin foto**; la elección queda guardada. Volver a la opción automática borra la corrección.
- **Duplicados:** el mismo producto en varias tiendas se junta en una fila (precio de la más barata; en **Origen** 🔗×N muestra las otras tiendas con su nombre) solo cuando el nombre es equivalente: mismo tipo (Creme = Cream, Tônico = Toner), tamaño (ml o g), números y palabras. Lo que se parece pero no es igual aparece en **Posibles duplicados a revisar** con el tipo, el tamaño y cómo lo llama cada tienda: elegí **Es el mismo** o **Son distintos** y queda guardado. Si **una misma tienda** publica dos veces el mismo nombre (mismo producto, tamaño y caja), se toma como una publicación repetida: queda la más barata. Con nombres que difieren en algo (un "+", "2.0", Unscented), dos publicaciones de una tienda **nunca se juntan**. **Descargar pares** baja los pendientes en un archivo para revisarlos con agentes; las decisiones vuelven con **Importar decisiones**. Las decisiones de cosmética se rehicieron el 4 de noviembre de 2026 con las 5 tiendas actuales (1.436 pares revisados con agentes; vienen incluidas en la app y no pisan lo que decidas vos). Las que había, tomadas con las tiendas anteriores, se borraron una sola vez. Las de perfumes siguen.
- El precio de cosmética tiene costos y ganancia propios: precio del proveedor × USDT, comisión del **12 % sobre el producto**, envío de **$2.000 por unidad** y una parte del fee USDT (envío por unidad ÷ envío total, hasta el fee entero; si alguno es 0, se suma el fee entero). La ganancia es **$2.000 + 42,5 % del producto**. Cambiá la comisión, el envío y la fórmula en **2. Configuración de precios**, dentro de Cosmética. El redondeo es el mismo de la Calculadora. Se guardan los cambios y se recalcula la lista; perfumes conserva sus costos y fórmulas. Cosmética no pasa a la calculadora. Se publica como una lista aparte, **Silkface** (ver **5. Publicar**), y se exporta con **Exportar Excel** (`lista_cosmetica_coreana_AAAA-MM-DD.xlsx`). **Borrar todo** borra solo la pestaña abierta.

### 1. Importar listas de proveedor

Podés cargar varias listas, de cualquiera de estas formas:

- **Texto de WhatsApp:** pegá el mensaje del proveedor (con las marcas en negrita y viñetas ▪) y apretá **Procesar texto pegado**.
- **Excel/Numbers/PDF:** uno o varios archivos a la vez.
- **Traer catálogo Ponto Com:** carga directo desde pontocom.com todos los perfumes y kits de perfume con stock, sin descargar nada. Tarda entre 10 y 30 segundos. No se cargan los agotados ("indisponível"), los body splash, sprays corporales, perfumes para cabello ni decants. Si ya lo habías traído antes, se reemplaza por la versión nueva en vez de duplicarse. Si aparecen marcas que la app todavía no conoce, te avisa cuáles son, porque se van a preciar con la fórmula de diseñador.
- **Importar archivo Macedonia:** compras.macedonia.com.py no deja que la app lea el catálogo directo, así que se baja con un marcador del navegador. La primera vez, arrastrá el botón **⬇ Macedonia** a la barra de marcadores. Cada vez que quieras actualizar: abrí compras.macedonia.com.py, tocá el marcador (en unos 20 segundos descarga `macedonia-AAAA-MM-DD.json`) y cargá ese archivo con **Importar archivo Macedonia**. La tienda muestra los precios en guaraníes. Para pasarlos a dólares se usa la tasa del campo **Gs/USD** de al lado, que se guarda: 7.484,5 por defecto, la misma que usa la tienda para convertir sus precios en dólares. Si los precios no te cierran, verificala: dividí el precio en guaraníes de un producto por su precio en US$ en comprasparaguai.com.br. Si la cambiás, volvé a importar el archivo. No se cargan los agotados, los body mist, splash, desodorantes, cremas, productos de cabello, infantiles ni las marcas de muy bajo costo (Cuba, Lovali, Real Time, New Brand y otras). Los kits de perfume sí entran. Si algún producto queda sin marca, aparece con ⚠ para corregirlo en la tabla de revisión.
- **Importar archivo Madrid Center:** madridcenterimportados.com tampoco deja leer el catálogo directo, así que funciona igual que Macedonia: arrastrá **⬇ Madrid Center** a la barra de marcadores, abrí madridcenterimportados.com, tocá el marcador (en unos 20 segundos descarga `madridcenter-AAAA-MM-DD.json`) y cargá ese archivo con **Importar archivo Madrid Center**. Los precios ya vienen en dólares. No se cargan los body splash, cremas, desodorantes, infantiles ni los clones de muy bajo costo (Instyle, Dorall Collection, Smart Collection y otros). Los kits de perfume sí entran.
- **Traer catálogo Elegancia / Atacado Connect / Genove / Star Company / Intershop / ASM Importados:** igual que Ponto Com, cada uno trae los perfumes con stock de su sitio (eleganciacompany.com, atacadoconnect.com, genove.com.py, starcompany-py.com, intershop.com.py y asmimportados.com.py) en unos segundos y reemplaza la carga anterior. Los precios vienen en dólares, salvo los de ASM Importados, que se pasan de guaraníes a dólares con la cotización que publica la tienda; el campo "Gs/USD ASM" permite usar otra. ASM deja afuera cosméticos, shampoo y splash. Elegancia viene sin IVA, Genove usa el precio minorista. Atacado Connect trae lo mismo que su Excel "Baixar lista", así que ya no hace falta descargarlo. Star Company usa los mismos nombres que sus listas de WhatsApp, así que reemplaza a pegarlas. Intershop no informa la marca: sale del nombre, y los que no se reconocen quedan con ⚠. No se cargan los infantiles, body splash, cremas, viales ni las marcas de muy bajo costo.
- **Traer todos:** trae Ponto Com, Elegancia, Atacado Connect, Genove, Star Company, Intershop y ASM Importados uno detrás del otro (un par de minutos) y al final muestra un solo aviso con lo que cargó cada uno. Macedonia y Madrid Center quedan aparte porque necesitan su archivo.

Las tiendas que tienen fotos las guardan al importar. Para obtenerlas en listas de perfumes cargadas antes del 11 de noviembre de 2026, volvé a importar las tiendas. En Macedonia y Madrid Center, arrastrá otra vez los marcadores desde la app y descargá archivos nuevos: los marcadores anteriores no guardaban fotos.

**Borrar todo** quita todas las listas cargadas y el resultado de la pestaña abierta (Perfumes o Cosmética coreana).

**Marcas conocidas:** la marca de cada producto se detecta buscando su nombre dentro del nombre del producto (la app ya conoce más de 300 marcas). Si falta una, agregala acá, o corregila directamente en la tabla de revisión: la próxima vez la reconoce sola.

### 2. Configuración de precios

- **Costo:** se calcula igual que en la calculadora (USDT directo), asumiendo una sola transferencia.
- **Envío fijo y redondeo:** se toman de la pestaña Calculadora, así los precios coinciden.
- **Ganancia por categoría:** para cada categoría (diseñador, árabe y nicho) definís una ganancia = **monto fijo + % del producto** (por ejemplo, diseñador: $2.000 + 35% del precio del proveedor). La comisión, el envío y el fee se suman al costo, sin ganancia encima. La ganancia en pesos siempre crece con el costo del perfume. Debajo de cada fórmula ves ejemplos con la cotización del momento. Los productos sin categoría usan la de diseñador.

Apretá **Generar lista de precios**.

### 3. Posibles duplicados

El mismo perfume suele venir escrito distinto en cada proveedor. Si un producto está igual en varias listas, la app se queda con el más barato. Si dos nombres se parecen pero no son iguales, te los muestra en **Posibles duplicados a revisar**: elegí **Es el mismo** o **Son distintos**. La app recuerda tu respuesta y no te lo vuelve a preguntar.

**Precios rotos.** A veces una tienda publica un precio que no puede ser real (un perfume a USD 0,01). Como la app se queda con el más barato, ese precio le ganaría a la oferta real de otra tienda. Por eso:

- Si una oferta cuesta menos de USD 1, se ignora sola.
- Si cuesta menos de la cuarta parte que la siguiente tienda para el mismo producto, aparece en **Precios sospechosos a revisar**: elegí **Es real** (se usa ese precio) o **Es un error** (se ignora). Mientras no decidas, se usa la siguiente tienda. La app recuerda tu respuesta; si la tienda cambia ese precio, te lo vuelve a preguntar.

El resumen de la lista dice cuántos precios rotos se ignoraron.

Nunca se mezclan tamaños distintos, versiones masculina y femenina, testers con productos normales, ni variantes como Intense, Elixir o recargable.

### 4. Revisión final

La tabla muestra cada producto con su marca, proveedor (🔗 si está en varios), costo, margen, precio final y ganancia (en pesos y en dólares al USDT).

- En la columna **Foto** podés tocar la imagen para elegir la de otra tienda o **Sin foto**. La elección se guarda y se aplica a los tamaños del mismo perfume; volver a elegir la foto automática borra la corrección.
- Podés **corregir la marca** (queda recordada para la próxima vez).
- Podés **cambiar el precio final** a mano (↺ vuelve al calculado).
- **+** agrega el producto como fila en la lista activa de la Calculadora.
- **×** lo excluye de la lista. Los productos que no son perfume (cremas, productos para el cabello, infantiles, cosmética facial, sprays de 200 ml o más sin concentración de perfume ni indicación de kit y filas llamadas solo PRODUCTO) se excluyen solos 🚫 con el motivo «no es perfume». Las marcas de clones seleccionadas (Brand Collection, Love Collection, Onlyou/Onlyou Collection/0nlyou Collection, Folie Pure, SPPC, Yves de Sistelle, NYC Scents, Legacy King y Legaly), Coral Escape y los nombres con SPPC al inicio o SISTELLE se excluyen con el motivo «marca excluida». Tubbees y el resto de Coral y Paris Bleu siguen entrando. Podés verlos y restaurarlos con **Mostrar excluidos**.
- **Filtro de marcas para publicar:** destildá las marcas que no querés publicar. Se recuerda, y las marcas que aparecen por primera vez se marcan como "nueva".

### 5. Publicar

- **Publicar catálogo:** sube la lista de la pestaña abierta como una página buscable, siempre al mismo link. Perfumes va a `agustincrov.github.io/calculadora-importacion-perfumes/catalogo.html` (Crovato Fragrances) y Cosmética coreana a `agustincrov.github.io/calculadora-importacion-perfumes/silkface.html` (Silkface). La primera vez hay que configurar la clave de publicación (abajo del botón).
- **Descargar página buscable:** descarga ese mismo archivo (`catalogo.html` o `silkface.html`) en vez de publicarlo.
- **Exportar Excel:** descarga la lista con marca, producto y precio.

Al publicar o descargar cualquiera de las dos listas con la clave configurada, se preparan solo las fotos nuevas y aparece **Preparando fotos…**. La primera carga grande de perfumes tardó aproximadamente 4 fotos por segundo. El resultado informa cuántas tienen foto y, si corresponde, las fotos sin preparar: se reintentan la próxima vez. También avisa si se agotó el cupo. Las marcas apagadas y los productos excluidos no preparan ni gastan fotos. Si descargás sin clave, la página sale sin fotos y la app lo avisa.

Mientras se publica o se descarga no se puede cambiar entre Perfumes y Cosmética coreana ni volver a Generar; si la lista cambia en el medio, no se publica nada y la app pide volver a tocar el botón.

En el catálogo, tus clientes pueden:

- **Buscar** con palabras en cualquier orden y sin acentos ("dior sauvage", "khamrah 100ml", "jpg"). Si escriben mal una letra, la página corrige ("aqua di gio" → Acqua di Gio). Si no hay resultados, les ofrece consultarte por WhatsApp.
- **Filtrar** por precio, categoría (nicho, diseñador, árabe), tamaño, testers y marca, y **ordenar** por precio.
- Ver cada perfume con el **nombre limpio** y sus **tamaños** como etiquetas al lado de la concentración: al elegir un tamaño cambian el precio y el botón. Los testers y los perfumes sin código de lote llevan una etiqueta que, al tocarla, explica qué son.
- Ver la **foto** disponible y tocarla para agrandarla; si falta, aparece la inicial de la marca. La tarjeta también muestra el precio en 3 cuotas.
- **Saltar entre marcas:** el nombre de la marca queda fijo arriba mientras se recorre; al tocarlo se abre la lista de marcas (con buscador) para ir directo a otra.
- **Armar el carrito y mandarte el pedido por WhatsApp** con su nombre, provincia, forma de entrega y de pago. Antes de enviarlo ven el mensaje tal cual te llega.

La página también muestra las condiciones de los encargos: pedidos de sábado a jueves con cierre el viernes, llegada en 7 a 10 días hábiles, pago completo al encargar (transferencia, o tarjeta en 1, 2 o 3 cuotas con +9, 18 o 27 %) y envío a sucursal de Correo Argentino por $ 7.000, gratis sumando un decant (en Córdoba, en mano). Estos valores están fijos en el catálogo: si cambian, hay que actualizarlos en el código.

Si el mismo perfume y tamaño aparece en dos proveedores con menos de 10 % de diferencia de precio, el catálogo muestra solo el más barato. Si la versión de hombre y la de mujer quedan con el mismo nombre, se les agrega "· Hombre" o "· Mujer".

Después de publicar, los precios se actualizan solos cuando el USDT se mueve 0,5 % o más, sin volver a Generar. Si cambia un precio en USD o el stock de un proveedor, hay que Generar y Publicar como siempre.

#### Silkface (cosmética coreana)

Desde la pestaña **Cosmética coreana**, **Publicar catálogo** sube la lista Silkface (`silkface.html`). En esa lista tus clientes pueden:

- **Elegir por paso de la rutina:** tarjetas numeradas arriba (1 Limpieza, 2 Exfoliante, 3 Tónico y pads, 4 Esencia, 5 Sérum, 6 Máscara, 7 Contorno de ojos, 8 Crema, 9 Protector solar; parches, labios y kits aparte).
- **Buscar** por marca, producto, tipo o ingrediente ("boj relief", "niacinamida", "protector"), en cualquier orden y sin acentos. Si escriben mal una letra, la página corrige.
- **Filtrar** por marca, ingrediente (centella, niacinamida, PDRN, retinol…) y precio, y **ordenar** (selector "Ordenar por" arriba de la lista) por marca, menor o mayor precio o tipo de producto. Las opciones sin productos no se muestran. El ingrediente sale de las palabras del nombre: alguno puede quedar sin etiqueta.
- Al bajar por la lista aparece un botón flotante **Filtros**, también en computadora. En el celular, las hojas de filtros y Cómo encargar se pueden cerrar deslizando hacia abajo desde arriba.
- Ver la **foto** de cada producto disponible y tocarla para agrandarla; si no hay foto se muestra la inicial de la marca.
- Ver cada producto con el **tipo**, hasta dos ingredientes, los **tamaños** como etiquetas, el precio por transferencia y lo que sale en 3 cuotas.
- **Armar el pedido y mandártelo por WhatsApp**, igual que en perfumes. El carrito es aparte del de perfumes.

Las condiciones son las mismas que en perfumes, sin lo del decant: envío a sucursal de Correo Argentino por $ 7.000 o en mano en Córdoba.

El Worker necesita el binding de imágenes `IMAGES` y el bucket privado `silkface-fotos` vinculado como `FOTOS`.

La primera vez, antes de publicar Silkface, hay que pegar el `worker.js` nuevo en Cloudflare. Si no está pegado, la app avisa y no publica nada.

---

## Exportar resumen

**Exportar resumen** descarga un archivo de texto con todos los datos de la compra: USDT, blue y configuración del día, detalle por producto (costo, precio de venta en pesos, USD al blue y USDT, y ganancia) y totales (con el total a cobrar en USD). Sirve para guardar como registro o compartir por WhatsApp.

---

## Ejemplo rápido

Querés comprar un perfume que cuesta **USD 50**. El USDT está en **$1.500**, la comisión es **4 USD**, el envío fijo es **$10.000/producto** y la fee de transferencia es **2 USDT**.

1. Verificá que "USDT" diga 1.500.
2. Cargá el producto con precio 50 y cantidad 1.
3. Poné un margen del 30%.

Costo: 50 × 1.500 = $75.000 + comisión $6.000 + envío $10.000 + fee $3.000 = **$94.000**. Precio de venta: $94.000 ÷ 0,70 = $134.286, redondeado a **$134.300**. Ganancia: **$40.300** (USD 26,87).

Si cargás más productos para el mismo cliente, cada uno suma su propio envío fijo, y la fee de transferencia se reparte entre todos los productos del mismo pedido.

---

## Preguntas frecuentes

**¿Tengo que instalar algo?**
No. La calculadora funciona directo desde el navegador.

**¿Funciona en el celular?**
Sí, aunque se ve mejor en computadora por la cantidad de columnas.

**¿Los datos se guardan?**
Sí, en el navegador que estés usando: las listas de productos, tu configuración, las listas de proveedores, la ganancia por categoría, las marcas que agregaste o corregiste, tus respuestas sobre duplicados y precios sospechosos, y el filtro de marcas. La cotización del USDT no se guarda: se vuelve a buscar al abrir. Si cambiás de navegador o de computadora, no vas a ver tus datos.

**¿Con qué frecuencia se actualiza el USDT?**
Cada vez que abrís la calculadora o apretás "Actualizar cotizaciones". No se actualizan solas mientras la tenés abierta.

**¿Puedo tener listas para distintos clientes?**
Sí. Usá el botón **+** para crear una pestaña por cliente o por compra, o cargá varios clientes en la misma lista con el campo "Cliente".

**¿Puedo usar los catálogos de varias tiendas a la vez?**
Sí. Cada lista que importás se suma a las anteriores, y tanto la búsqueda de la calculadora como el Generador de listas las recorren todas.
