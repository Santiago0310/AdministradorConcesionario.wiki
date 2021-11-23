Se usara una base de datos de tipo relacional la cual, almacenara los datos de los clientes y vehículos que se registren. Para esto se usara MySQL como motor de almacenamiento.

Las tablas que se usaran para este proyecto son las siguientes:

# Clientes 

- cedula int(9)

- nombre varchar(10)

- matricula Varchar(6)

- primary key(cedula)

# Vehiculos
- matricula varchar(6)

- marca varchar(10)

- color varchar(10)

- numPuertas int(6)

- tipoVehiculo varchar(10)

- precioCompra bigint(9)

- precioVenta bigint(9)

- primary key(matricula)