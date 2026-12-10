# Bardo

App de gestión de La Sinergia (pizzas y catering). Todo está en `index.html`, publicado con GitHub Pages.
Los datos viven en Firebase Realtime Database (`objetivo-julio`), protegidos con login por email.

## Leer y escribir datos

Usá `scripts/bardo.mjs` (necesita `BARDO_EMAIL` y `BARDO_PASSWORD` en el entorno):

```bash
node scripts/bardo.mjs get gastos > /tmp/gastos.json
# editar /tmp/gastos.json
node scripts/bardo.mjs put gastos /tmp/gastos.json
```

- Cada nodo se reemplaza entero: siempre `get` justo antes de `put`, y modificá solo lo pedido.
- `put` guarda una copia del nodo anterior en `.bardo-backups/` (no se sube al repo).
- Antes de borrar o cambiar algo que ya existe, confirmalo con el usuario. Después de escribir, contale qué quedó cargado.
- Montos en pesos, como números. Fechas `YYYY-MM-DD` en hora de Argentina. Ids: `Date.now()` (número), únicos.
- Firebase no guarda listas vacías: un nodo o campo puede venir `null` y hay que tratarlo como `[]`/`{}`.

## Modelo de datos

**`datos`**: ingresos (lo facturado; la meta del mes se mide sobre ingresos − gastos). Lista de
`{ id, fecha, desc, monto }`. Los cobros de catering llevan además `eventoId` y `tipo` (`'seña'` | `'saldo'`),
con `desc` tipo `"Seña · Casamiento Pérez"`. El evento calcula lo cobrado sumando los ingresos con su `eventoId`.

**`catering`**: lista de eventos
`{ id, nombre, fecha, hora, lugar, personas, pizzas, precio, notas, sabores: [{nombre, cantidad}], checklist: [{nombre, cantidad, hecho}], personal: [{id, nombre, monto}] }`.
`personas` es la cantidad de pax. `precio` es el total del evento.
Para estimar la ganancia del evento: `menu` (`op1` | `op2` | `papas`), `km` (ida y vuelta), `peajes` y
`pizzasSalieron` (las que salieron, se carga después del evento; si falta se estima por persona).
Cada sabor lleva `cantidad` (las que se llevan) y `salieron` (las que salieron, después del evento); al cargar `salieron`
la app actualiza `pizzasSalieron` con la suma.
`costosExtra` (opcional): `[{ id, desc, monto, cat }]`, costos puntuales del evento (hielo, alquiler, viáticos) que restan
de su ganancia; con "Anotar en gastos" se crea un `gastos.movs` con `costoExtraId` y `eventoId`, la fecha del evento y la `cat` elegida.
`origen` (opcional): cómo nos conoció el cliente, `meta` (anuncio de Meta), `instagram`, `recomendacion`, `cliente`
(ya era cliente), `evento` (probó en otro evento) u `otro`, o el `id` de un canal propio de `costos.origenes`; sin el campo = sin dato. Catering muestra una torta por canal
(clientes, personas o facturación) y compara lo facturado por Meta con los gastos de `publicidad`.
`telefono` (opcional): teléfono del cliente tal como se escribió; la app arma con él "Enviar mensaje" (WhatsApp) y "Llamar".
`vajilla` (opcional): `true` si el cliente pide vajilla (platos de melamina), `false` si no la necesita (~80% de los eventos);
sin el campo = falta preguntarle. Solo con `true` la checklist lleva el ítem de vajilla (cantidad = personas); al marcarlo la app lo suma o lo quita.
Campos viejos que la app ya no muestra (`ingredientes`, `cerrado`, `cerradoEl`): dejarlos como están.

**`gastos`**: `{ fijos: [...], movs: [...], pagos: { 'YYYY-MM': [idFijo, ...] } }`
- `fijos`: `{ id, nombre, monto, dia, cat, desde: 'YYYY-MM', hasta?: 'YYYY-MM', medio? }`. Se repiten cada mes de `desde` a `hasta`.
  `medio` (opcional) es cómo se paga ese fijo (mismos valores que en los movimientos); por ahora no mueve la caja.
- `movs`: `{ id, fecha, cat, monto, desc }`. El pago de personal de un evento lleva además `personalId` y `eventoId`, con `desc` tipo `"Mozo Juan · Casamiento Pérez"` y la fecha del evento.
- Categorías (`cat`): `insumos`, `packaging`, `impuestos`, `auto`, `servicios`, `equipo`, `publicidad`, `personal`, `envios`, `otros`.
  `envios` es lo que costó llevar congeladas (Uber, cadete); la nafta del auto sigue en `auto`.

**Medio de pago** (`medio`, opcional en ingresos de `datos` y en `gastos.movs`): `efectivo`, `mp` (Mercado Pago),
`transferencia` (otra cuenta) o `tarjeta`. Al cargar desde un extracto, poné el medio que corresponde.
Los ingresos que no son en efectivo llevan además `cuenta`: `thiago` o `juan`, la cuenta que recibió el cobro
(cada socio factura con su monotributo; la app muestra lo facturado por cuenta en el año).

**Quién cargó** (`por`, opcional en ingresos de `datos`, `gastos.movs` y `pizzas.ventas`): el nombre de quien lo anotó
(ej. `Thiago`). La app lo pone sola según la cuenta con la que se entró (`costos.usuarios: [{ email, nombre }]`: cada
uno escribe su nombre una vez en Inicio). Lo que se carga con `scripts/bardo.mjs` lleva `por: 'Thiago'` (lo carga Claude a pedido de Thiago). Los movimientos viejos no lo tienen.

**Dólares**: un ingreso o gasto en dólares lleva `moneda: 'USD'`, `usd` (lo que fue en dólares) y `tc` (pesos por US$);
`monto` sigue en pesos (`usd × tc`, redondeado) para que todos los totales sigan en pesos.

**`pedidos`**: `{ id, cliente, telefono?, fecha, hora, entrega, direccion, notas, items: [{nombre, cantidad}] }` (pendientes de entrega).
`telefono` se guarda como se escribió (ej. `11 2345 6789`); la venta del pedido entregado lo conserva, y un pedido nuevo
de un cliente conocido lo completa solo.
`entrega`: `envio` (se lo llevamos) o `retira`; sin el campo, con dirección = envío y sin dirección = retira.

**`pizzas`**: `{ stock: [{nombre, cantidad}], ventas: [{id, fecha, cliente?, items: [{nombre, cantidad}], entrega?, envio?}] }`.
Las ventas de pedidos llevan `entrega`; las enviadas, `envio: { cobrado, via }`: lo que se cobró de envío (incluido en el
ingreso, no cuenta como venta de pizzas) y cómo se llevó (`uber`, `bici`, `auto`, `otro`). Lo que costó el envío es un
`gastos.movs` con `cat: 'envios'` y `ventaId`. Pizzas › Envíos del mes compara lo cobrado contra lo que costó.

Las **Flex** del stock son bases congeladas sin terminar: la `Flex roja` (base de tomate) se arma como Diavola, Margarita
o Honey pesto, y la `Flex blanca` como Di patate, Caramellata o 4 Formaggi. Si un pedido lleva un sabor sin stock y hay Flex
del color que corresponde, se pasa una unidad de la Flex a ese sabor en `pizzas.stock`.
En la app: Producción › Stock › "Armar sabor" en cada Flex (y un atajo en el sabor que falta para un pedido).

**`metas`**: `{ 'YYYY-MM': monto }`, meta de ganancia (ingresos − gastos) de cada mes.

**`precios`**: precios por kilo de ingredientes (ya no se usan en la app).

**`caja`**: `{ monto, usd?, fecha: 'YYYY-MM-DD', ts }`, último conteo de efectivo (`monto` en pesos, `usd` en billetes de dólar).
La app suma y resta los movimientos con `medio: 'efectivo'` posteriores (fecha mayor, o misma fecha e `id` mayor que `ts`)
para mostrar el efectivo en caja; los que tienen `moneda: 'USD'` mueven la caja en dólares.

**`costos`**: valores aproximados para la ganancia de cada evento, editables desde Catering:
`{ costoPizza, pizzasPorPersona, merma (%), extras: { op1, op2, papas } ($ por persona), tanque ($ tanque lleno), kmTanque,
servilletasPorPizza, servPaquete, servPrecio, servOfertas: [{ id, donde, medida, cantidad, precio, fecha }] }`.
Lista de precios: `precios: { op1, op2, papas, logistica, tapeoExtra? }` ($ por persona, logística CABA y tapeo extra por persona) y `minPersonas`; al crear un
evento con menú y personas, `precio` = max(personas, minPersonas) × precio del menú + logística.
También `gananciaMinima` (aviso "bajo mínimo" si un evento deja menos), `sueldoDueno` y `duenos` (para ver la ganancia
con el trabajo de los dueños pagado). `servOfertas` son precios de servilletas anotados para comparar; el que se usa queda en `servPaquete`/`servPrecio`.
`sabores: { 'nombre en minúscula': costo }` es el costo de cada sabor con packaging (de la planilla de costos), para la
ganancia de las congeladas en Ventas; los sabores que faltan usan `costoPizza`.
`congeladas: { escalones: [{ desde, precio }] }` es la lista de precios de congeladas: todos los sabores valen lo mismo y el
precio por pizza es el del escalón más alto que alcanza el total de pizzas de la compra (packs, mezclando sabores).
`origenes: [{ id, nombre, emoji, color }]`: canales propios de "Cómo nos conoció" (ej. TikTok), que se agregan desde la torta
en Catering y aparecen antes de "Otro"; un canal con eventos no se puede quitar.
`envio: { precio, gratisDesde }`: envío de congeladas, mismo precio a cualquier lado ($5.000), gratis desde `gratisDesde`
pizzas (11, o sea más de 10; 0 = siempre se cobra).
Insumos = pizzas × costoPizza × (1 + merma) + pax × extra del menú; nafta = km × tanque / kmTanque;
servilletas = pizzas × servilletasPorPizza × servPrecio / servPaquete.

**`plantilla`**: lo que se lleva a cada evento, editable desde Catering: `{ sabores: [nombre], pizzaDelMes, checklist: [{ nombre, cantidad, grupo }] }`.
Los eventos nuevos arrancan con esos sabores (más la pizza del mes) y esa checklist. Los ítems de la checklist de un evento
llevan `grupo`: `Cajas`, `Bases`, `Quesos`, `Toppings`, `Finishers` (mise en place), `Equipamiento`, `Comprar` u `Otros`.

**`compras`**: tablero "Cosas que necesitamos", arriba de todo en Inicio: lo que hay que comprar o hacer.
Lista de `{ id, texto, cat, prioridad, creado: 'YYYY-MM-DD' }`. `prioridad`: `urgente`, `pronto` o `luego` (cuando se pueda);
`cat`: `equipo`, `materia` (materia prima), `packaging`, `imprenta` (imprenta y diseño) u `otros`. Al resolverlo se borra de la lista.
La ganancia del mes quedó al final de Inicio (la prioridad es el servicio).

**`recetas`**: costos de productos (pestaña Costos), armado con los datos de la planilla de costos:
`{ insumos: [{ id, nombre, unidad: 'g'|'ml'|'u', envase?, precio?, actualizado?, proveedor? }],
preparaciones: [{ id, nombre, rinde?, items }], productos: [{ id, nombre, tipo, porciones, precio?, items }] }`.
`items`: `[{ tipo: 'i'|'p', id, cant }]` (insumo o preparación, en la unidad del insumo; las preparaciones en gramos).
Precio por unidad de un insumo = `precio / envase` (envase en g, ml o unidades); sin `precio` = falta cargarlo.
Una preparación cuesta lo que suman sus ítems dividido `rinde` (si falta, la suma de los gramos). Un producto cuesta la suma
de sus ítems dividido `porciones`. `tipo`: `pizza`, `plato`, `postre`, `trago` u `otro`; `precio` es el de venta.
Las pizzas llevan "Masa napoletana" (preparación de 1 kg) con el peso del bollo. Desde un producto, "Usar este costo en
Ventas" copia su costo a `costos.sabores`.

**`facturacion`**: datos de cada emisor de Factura C (ver `docs/facturacion-arca.md`):
`{ entorno: 'homo'|'prod', emisores: { thiago: {...}, juan: { nombre, nombreCorto, fantasia, cuit, domicilio, iibb, inicio: 'YYYY-MM-DD', ptoVtaHomo, ptoVta? } } }`.
`entorno` está en `'prod'` (facturas reales); `'homo'` es homologación, sin validez fiscal. No cambiarlo sin confirmación explícita de Thiago.
`ptoVta` es el punto de venta de web services de producción (el 00001 es el de Comprobantes en línea y no sirve).
Juan factura con su monotributo desde el 1/12/2026 (emisor `juan`). `noFacturar: true` en un ingreso lo saca de "Falta facturar":
se usó en los cobros de Juan anteriores a esa fecha; no ponerlo en cobros nuevos salvo que se pida.
Los cobros que se cargan con `scripts/bardo.mjs` no abren el cartel de la factura: después de cargar uno por MP o transferencia,
avisar que queda en Inicio › "Falta facturar" para emitirla.
Un evento o un ingreso puede llevar `facturaA: { nombre, cuit (solo números, CUIT 11 o DNI 7-8), condIva: 'cf'|'monotributo'|'ri'|'exento', domicilio? }`
(el del ingreso manda sobre el del evento; sin campo = consumidor final). `facturaManual: '00001-00000015'` en un ingreso
marca que ya se facturó a mano en ARCA: no se vuelve a facturar. Objetivo › "Falta facturar" lista por cuenta los cobros del mes
que no son en efectivo y no tienen factura (`facturas` o `facturaManual`). Al anotar un cobro (evento, ingreso, venta o pedido entregado)
que va a una cuenta con emisor, la app ofrece hacer la factura en el momento; la emisión va de a una factura por llamada, con barra de progreso. Las facturas emitidas van en `facturas` (prod) o
`facturas_homo` (pruebas), por id de ingreso.

**`calendario`** (no lo usa la app): `{ invitados: [{ nombre, email }] }`, a quiénes se invita en cada evento de Google Calendar.

**`titulares`** (no lo usa la app): `{ reglas: [texto], lista: [{ titular, es, tipo, cat?, nota? }] }`.
Cómo clasificar los movimientos de los extractos (Mercado Pago, tarjetas): `tipo` es `empresa`, `personal`,
`no es gasto` o `dudoso`, y `cat` la categoría de gasto. Leelo antes de procesar un extracto y sumá ahí
los titulares nuevos que el usuario aclare.

## Convenciones de la interfaz

- Cada campo lleva etiqueta visible (`<label class="campo"><span>Monto</span><input …></label>`) con un ejemplo en el
  placeholder; los que se pueden dejar vacíos dicen `· opcional`.
- Montos que se escriben a mano: `type="text" inputmode="decimal" class="inp-plata"` y se leen con `parsearMonto`
  (entiende "15.000" y "1.450,50"); debajo se muestra cómo se entendió.
- Errores: `errorEn(campo, 'qué falta y un ejemplo')` junto al campo, nunca `alert`.
- Después de guardar: `hecho('qué pasó', foto())` muestra el aviso con "Deshacer". Las acciones reversibles no piden
  confirmación; `confirm` queda para lo grave (borrar un evento, cerrar sesión con cambios sin subir).
- Medio, cuenta y moneda se eligen con botones (`chipear` sobre los `<select class="sel-medio|sel-cuenta|sel-moneda">`).
- Si un guardado falla, el nodo queda en `lasinergia_pendientes`: la sincronización no lo pisa y lo reintenta sola.

## Novedades (notas de cambios)

Cada cambio de la app que se mergea a `main` suma una entrada **al principio** de `NOVEDADES` en `index.html`:
`{ id: <el siguiente>, fecha: 'YYYY-MM-DD', titulo, cambios: ['…'] }`, de 1 a 3 líneas en tono neutral y profesional,
sin tutear ni nombrar a nadie (qué cambió y dónde se ve). Al abrir la app, cada celular ve una vez las entradas nuevas; todas quedan en "Novedades",
abajo de todo. Los cambios internos o solo de documentación no llevan entrada.

## Presupuestos de catering

- Autorización de Thiago: los presupuestos se arman, se guardan en Canva y se mueven a la carpeta sin preguntar.
  Solo se consulta si falta un dato que cambia el precio (logística de una zona nueva, cantidad de personas) o si la fecha
  choca con otro evento.
- Se copia el último presupuesto de Canva y se cambia la página de presupuesto (nombre, fecha, horario, lugar, invitados,
  logística y totales). Se guarda en la carpeta `FAHZH4oGQLw`.
- A Thiago se le pasa el link `https://www.canva.com/design/<ID>/view`: él descarga el PDF desde Canva. Junto con el link va
  el mensaje para el cliente, sin link, porque el presupuesto se manda como PDF adjunto.
- Antes de armarlo, revisar en Bardo y en el calendario si esa fecha ya tiene eventos.
- El mensaje para el cliente lleva siempre, al final, un párrafo con la carta dulce (Canva `DAHcbSWdgsg`, "DULCES_LA_SINERGIA"):
  shots y tartas vascas para sumar al evento, servidos por nuestro equipo y sumados al presupuesto. Junto con el link del
  presupuesto se le pasa a Thiago el de la carta (`https://www.canva.com/design/DAHcbSWdgsg/view`) para que mande los dos PDF.
- El PDF ofrece la vajilla como opcional ("Vajilla de melamina (opcional: indicar si se necesita)"). Cuando el cliente confirma,
  preguntarle si la necesita y anotarlo en `vajilla` del evento.
- Logística por zona: CABA, Olivos, Vicente López, Martínez y San Isidro $60.000; Pilar, Tigre, Benavídez, Hurlingham e Ituzaingó
  $80.000; Canning $100.000; Zárate $120.000. Una zona que no está en la lista se consulta.

## Calendario de eventos

Los eventos de catering también se anotan en Google Calendar ("La Sinergia | Eventos"), con cliente, PAX, menú,
dirección, llegada, servicio, equipo y notas. **El calendario no lleva cobros**: ni total, ni seña, ni saldo, ni forma
de pago. Esos datos van solo en Bardo (`catering.precio`, notas del evento e ingresos en `datos`).

- Cada evento se crea invitando a Juan y a Naina: sus mails están en el nodo `calendario.invitados` de Bardo
  (`node scripts/bardo.mjs get calendario`; no van en el repo, que es público). Siempre con `notificationLevel: NONE`.

## Cargar gastos desde extractos

- Todo lo de Mercado Pago (cuenta y tarjeta) es de la empresa; la tarjeta Visa Santander es personal. Ante la duda, preguntar.
- Los dueños no cobran como personal de eventos. Sus gastos personales no se cargan en Bardo: se arma un texto aparte para descontarlos de su parte a fin de mes.
- Desde noviembre 2026 cada dueño cobra un sueldo fijo (`gastos.fijos` "Sueldo Thiago" y "Sueldo Juan", $1.000.000, día 5, cat `personal`),
  así la ganancia del mes ya viene con los sueldos descontados. Lo que se lleve cada uno por encima del sueldo es retiro y se descuenta en la liquidación.
- Las señas de eventos futuros son parte del colchón de la empresa, pero el colchón no baja de lo que cuestan esos eventos (~28% de su precio).
- Personal de eventos: $40.000 por persona salvo que se indique otro monto.
- A Jordi se le paga siempre en efectivo y a Xavi por transferencia: sus pagos llevan ese `medio`. La app usa, para cada persona, el medio de su último pago.
- No son gastos: pagos de resumen de tarjeta, transferencias entre cuentas propias o a socios para liquidez, reservas de dinero.
- Compras en cuotas: cada cuota en el mes del resumen en que aparece; las largas, como gasto fijo con `desde`/`hasta`.
- Compras en dólares: al tipo de cambio del resumen; percepciones e IVA de las compras de la empresa van en `impuestos`.
- Antes de cargar, revisar que no esté ya en `gastos` (pagos de personal de eventos, fijos como alquiler o cuotas).
