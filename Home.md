# Small-vet

## Necesidad

Centrarnos en clinicas veterinarias pequeñas, en las que sería de utilidad que el propio veterinario pudiera gestionar los datos desde su móvil (también desde escritorio).

## Flujo

Podemos arrancar por:
 - Datos cliente / mascota.
 - Calendario / Recordatorios (por ejemplo vacunaciones).

Más adelante podríamos ir a por más características (pero aquí paso a paso).

## Otros

Raul conoce una clínica veterinaria pequeña que nos podría servir para conocer el dominio.

## Modelo (relacional)

### Entidades

* Patients: Cada animal que va a ser tratado en la consulta. Nombre, especie, raza, fecha de nacimiento, foto.

* Clients: Cliete de la clinica. Nombre, telefono, email, etc.

* Appointments: Citas para cada paciente. Tratamiento (vacuna, revision, etc).

* History: Cada uno de los tratamientos que efectivamente se realizaron en el paciente. Incluye un campo comments con el informe medico. Incluyo tambien un campo price con el importe de la consulta.

### Consideraciones

* Cada cliente tiene al menus un animal (paciente).
* Por ahora supongo que existe un solo doctor en la clinica, pero es frecuente que haya otros doctores que colaboren (la clinica tambien la pueden llevar un matrimonio de veterinarios).