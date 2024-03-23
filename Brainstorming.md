#### Registro de envío
1. Al registrar un envío (puede contener N productos), su estado inicial es *pendiente*.
	1. Si los N productos no están en almacén se programa un recojo con estado *pendiente*.
		- Una vez se recogió los N productos, el estado del envío es *aprobado*.
    2. Si los N producto se encuentra en almacén el envío pasa directamente al estado *aprobado* y si se reduce el stock.
2. Se programa el envío y se actualiza el estado a *programado*. Una vez programado el cliente ya no puede editar ninguna información. (¿En que momento pasa de *aprobado* a *programado*?)
3. Cuando el motorizado sale con N envíos, se va actualizar el estado de los envíos a *en ruta*.
4. Cuando se le entrega al usuario final y queda conforme se actualiza a *entregado*.
	- Si el motorizado no entrega el envío, se actualiza a *observado* y se detalla el motivo.
5. Si el motorizado no entrega el envío. El administrador actualizará el envío al estado correspondiente: *caída* o *reprogramado*.
	- Si el envío tiene el estado de *caída* se va devolver el stock de los N productos de ese envío.
    - Si el envío tiene el estado de *reprogramado*, se creará uno nuevo pero con los mismo N productos. (Se creará con el estado *programado*)

#### Reunión con Gustavo
- En el registro de envío. Se va eliminar las opciones de cambio con costo y cambio sin costo y la URL de maps. Al final solo quedará contra entrega y solo entregar (esto es la variable modo de entrega en la bd).
- El cardex debe ser un obligatorio en esta versión, en especial en la sección del almacén. Varios clientes se han ido por este motivo.
- Actualizaciones en realtime.
- Exportar excel en todas las tablas.
- En el registro de envío, se debe agregar una tarifa especial dependiendo de la hora. ¿Si a las 9:00 PM del 12 de Marzo se tiene los envíos programados para el día 13 de Marzo y solo sí un cliente ingresa un nuevo envío a las 9:04 PM con fecha de entrega para el día 13 de Marzo entonces se le indicará que habrá una tarifa adicional?
- Manejar los permisos de usuario.
- Si un cliente quiere que entregue 3 productos diferentes. Se debe generar 1 envío que contiene 3 productos (Se considera tener una tabla pedidos en la base de datos).
- Permitir editar el costo de envío luego de haber sigo generada (Definir hasta que estado se permitirá esta opción).
- En el registro de envío se tiene que considerar si desea un servicio express (para contra entrega y solo entregar). Esto incrementa el precio del servicio dependiendo del kilometraje, de momento se dejará que editen el precio y el administrador calcule el monto del servicio.
- La tarifa de recojo es de 2 soles y debe ser editable. Además va para el motorizado (No estoy seguro si esto solo ocurre cuando es un servicio express, confirmar con Gustavo).

#### Consideraciones
- Tipos de envío:
    1. entrega
    2. entrega-recojo
- Diferenciar Modo de envío (contra entrega y solo entregar) con Tipos de envío.
- ¿Se va tomar los cambios y cambios sin costo en esta versión?
	- Se puede dar el cambio de algún producto del envío. (¿Este proceso aún sigue vigente? Confirmar con Gustavo).
	- Tener en cuenta la funcionalidad de gestionar y reprogramar caídas y cambios (incidencias).
	- Un cambio se realiza en base a un envío. Puede ser un cambio con recojo o no, con costo o no, con almacén o no.
- Método de pago de un envío: (Confirmar si esto sigue siendo cierto)
    1. efectivo
    2. tarjeta
    3. abono a vendedor
    4. abono a japi
- Estados de un envío:
	1. pendiente
	2. aprobado
	3. programado
	4. **preparado (por definir)**
	5. en ruta
	6. entregado
	7. observado
	8. caída (cuando el cliente no te responde o algún otro motivo que impida la entrega)
	9. reprogramado (esto genera un nuevo cobro por el delivery)
- Estado de un recojo:
    1. pendiente
    2. programado
    3. en ruta
    4. recogido
    5. observado
- Crear tablero de kardex (por revisar). tabla `almacen_detalle`
    -  _id_empresa_
	- _id_producto_
    -  _cantidad_entrada_
    -  _cantidad_salida_
	-  _cantidad_restante_
- Cantidad de pedidos a entregar en el motorizado debe ser igual al del admin.
- Hacer que la cabecera de la tablas sea fija cuando se haga scroll.
- En las tablas se debe habilitar el checklist para poder elegir algunos o todas las filas.
- En el formulario de registrar agregar una opción para términos y condiciones.
- Al registrar un usuario enviar un correo de confirmación.
- Agregar un botón de WhatsApp en la UI de inicio de sesión y registro de envío que te lleve al soporte.
- **El cliente y administrador solo puede editar un envío mientras el estado no este en programado.**
- En la UI del resumen del envío:
	- Debe aparecer el monto del delivery y el monto del producto.
	- Se debe agregar el comprobante de pago (imagen o pdf) para poder registrar el envío.
