# Gestión de materiales

App web instalable (Android) que une **Proveedores** e **Inventario del taller** en una sola. Uso personal, sin servidor: los datos viven en el celular (IndexedDB, base `materiales-db`) y funciona sin internet. El dinero (contratado, pagado, saldos) sigue solo en el Control de pagos.

Dirección: https://handeress.github.io/Gestion-de-materiales/

## Pestañas

- **Proveedores**: directorio (llamar, WhatsApp, mapa) y cotizaciones con fotos/PDF, transporte y disponibilidad.
- **Materiales**: catálogo único (foto, marca, referencia, especificaciones, unidad base, controlar uso), historial de precios con diferencia contra el más bajo vigente y aviso de alzas de más del 10 %, comparador por proveedor y precios de referencia.
- **Proyectos**: lista de materiales por proyecto, importación CSV de Revit, comparativo y mensajes de WhatsApp. Los ids son los de `proyectos.json` de Obras-base (`tibana-y-guaduas`, `silvania`, `suesca`, `fontanar`); los demás quedan como proyectos locales sin página.
- **Bodega**: inventario por ubicación, buscador de retales, muebles desarmados, movimientos y etiquetas QR (el botón QR de arriba escanea).
- **Más**: versión, sincronización, respaldo, restaurar, sumar desde archivo, repetir migración, valor por categoría, ubicaciones y borrar ítems seleccionados.

## Proyectos y compras (fase 2)

- Cada material de la lista de un proyecto muestra 6 cantidades en la unidad base: **presupuestado** (con desperdicio), **comprado** (ítems de compras repartidos a ese proyecto), **recibido**, **usado** (solo materiales con "controlar uso"), **pendiente por recibir** y **falta por comprar** (en rojo si se compró de más).
- Las compras llegan del Control "por detallar"; se les agregan materiales y cantidades, o se marcan "no aplica". También se puede registrar un pedido local.
- Recepción parcial: se recibe lo que llegó y el resto queda pendiente (estados pedida, parcial, recibida).
- Compra compartida: cada material lleva su reparto por proyecto (ej. Fontanar 12; Tibaná 8). Solo cantidades; el flete se reparte por valor como referencia. El valor oficial sigue siendo el del Control.
- Traslados y devoluciones desde la ficha del material o del ítem; quedan en el historial de las dos ubicaciones.
- Sobrantes: lo que queda en la ubicación de una obra se traslada a Bodega o a otro proyecto al cerrarla.

## Kardex

La existencia nunca se escribe a mano: sale de sumar movimientos (`entrada`, `recepcion`, `salida`, `traslado`, `devolucion`, `ajuste`). Un movimiento no se edita; se corrige con un ajuste con nota.

## Migración

Al primer arranque lee `proveedores-db` e `inventario-db` **en solo lectura** (nunca las borra ni las modifica), copia todo a `materiales-db`, muestra un resumen antes/después y espera la confirmación. Repetirla desde Más suma lo que falte sin duplicar.

## Sincronización con Claude (desde v6, 29-nov-2026)

La app usa **la llave de la Bitácora** (la lee del mismo navegador; si no está, se pega una en Más → Sincronización → Llave) y sincroniza con el repo privado `handeress/Bitacora-datos`, carpeta `gestion/`:

- `gestion/app/datos.json`: estado completo de la app (sin fotos) `{app:'materiales',v:1,fecha,aparato,version,data:{contactos,cotizaciones,materiales,precios,proyectos,ubicaciones,lista,compras,items,kits,movs}}`. Lo escribe **solo la app**: al abrir, al volver la señal y 5 s después de cada cambio. Claude y la app Presupuestos lo leen.
- `gestion/claude/entrada/AAAA-MM-DD_tema.json`: cargas que deja Claude, en el mismo formato del buzón (`{"app":"materiales","v":1,"desc":"…","data":{…}}`), sin cifrar (el repo es privado). La app suma cada archivo una sola vez (por nombre). Claude **nunca** escribe en `gestion/app/`.
- **Unión entre PC y celular (desde v7.2, 30-nov-2026):** al sincronizar, si `datos.json` cambió desde la última vez, la app lo baja y lo une ítem por ítem con lo suyo: gana el cambio más nuevo (campo `mod`), lo borrado en cualquiera de los dos no vuelve (`borrados: {"coleccion:id": fecha}` dentro de `datos.json`) y las fotos se suman. Luego sube el resultado sobre la versión que acaba de leer; si el otro aparato subió justo en ese momento (409), no pisa: vuelve a unir y sube 5 s después. Revisa cada minuto mientras está abierta, al volver a la app y al volver la señal.
- Restaurar un respaldo marca que este aparato manda en la siguiente subida (no se une con lo de GitHub esa vez).
- Lo borrado antes de la v7.2 no tiene constancia: si un aparato aún lo tiene, puede volver a aparecer una vez.

## Buzón cifrado (retirado 30/11/2026)

Desde la versión 7.0 la app ya no lee `buzon/`. Claude carga solo por `Bitacora-datos/gestion/claude/entrada/`. El historial de cargas cifradas queda en el historial de git.

## Cargas con empate (7.3, 04-dic-2026)

- Al sumar una carga de Claude, un **contacto** existente se reconoce por id, alias, NIT, teléfono o nombre (sin S.A., SAS, Ltda); un **material** por id, alias o nombre. Lo que ya existe no se duplica: se completan los campos vacíos, las notas nuevas se agregan y el nombre o id distinto queda en `alias` (la búsqueda también mira `alias`, NIT y referencia).
- `unir: [{col:'materiales'|'contactos', de, a}]`: pasa todas las referencias de `de` a `a` (cotizaciones, precios, compras, lista, movimientos), completa `a` y borra `de` (queda en `borrados`, no vuelve desde el otro aparato).
- `borrar: ['precios:id' | 'materiales:id']`: un material solo se borra si nada lo usa.
- Precios de referencia `auto: true` (los arma `herramientas/gestion.py referencias`); un precio con `fijo: true` no lo pisa una carga automática.
- Las cargas con `unir` o `borrar` van en `gestion/claude/entrada-7.3/` (las versiones viejas no las leen y así no las marcan como hechas sin aplicarlas).
- Orden al sincronizar: primero une con lo del otro aparato, luego suma lo de Claude, luego sube. `datos.json` lleva `entradas`: las cargas ya sumadas, para que Claude sepa cuáles faltan.

## Versiones
- 7.4 (28-dic-2026): botón para pedir cambios de la app; registro de uso 2.2 (pantallas, botones y solo tiempo activo).
- 7.3 (04-dic-2026): cargas con empate, unir duplicados, carpeta entrada-7.3, `entradas` en datos.json.
- 7.2 (30-nov-2026): unión PC–celular ítem por ítem.
