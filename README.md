# Administración de Biblioteca

Descripción

Proyecto de Sprint donde se implementara la Administración de una Biblioteca

1. Las tablas de catálogos tipo\_inventario, estatus\_prestamo, costos\_multa, estatus\_devolucion, categoria\_inventario y tipo\_usuario, estaran en el esquema de catalogos. Crear DbLink y sinonimos.
2. Cuando se haga un prestamo, se debe de generar su devolución, con un estatus PENDIENTE, a través de un procedimiento almacenado.
3. Todas las tablas que no sean catálogos  nombrados en el punto 1 llevan bitácora en el after (AUI)
4. Crear las secuencias correspondientes por tabla y bitácora
5. Crear usuario biblioteca, con password biblio
6. El campo de control estatusregistro, el cero es para registro valido y 99 para invalido
7. En las tablas de bitácoras se agrega el id de la bitácora y los campos de accion e ip
8. Cuando una devolución sea entregada, el prestamo se cambia de estatus a concluido por procedimiento almacenado

