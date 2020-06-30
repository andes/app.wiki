 Módulo que permite gestionar y visualizar la internación de los pacientes en una organización. Además, permite observar sus camas y obtener datos estadísticos de las internaciones.

## Características Generales del módulo

1. Mapa de camas: situación (estado) de la camas en un determinado momento en el tiempo.
2. Posibilidad de realizar altas, bajas y modificaciones de camas.
3. Internación de un paciente: permite reflejar los movimientos de un paciente por las distintas camas y unidades organizacionales.
4. Egreso de un paciente de una internación.
5. Lista de espera: permite visualizan pacientes que están esperando por una cama.
6. Listado de internación: permite visualizar el listado de pacientes internados en determinado período de tiempo.
7. Censo diario: permite visualizar los datos por día y unidad organizativa. Se ven datos de los movimientos de un paciente, el día de ingreso, los pases entre unidades organizativas y los egresos. Además brinda un estadística general de la unidad organizativa para ese día.
8. Censo mensual: permite visualizar los datos por un período de tiempo de una unidad organizativa con los mismos datos aclarados anteriormente.


## Descripción

### Mapa de camas: 
Cada organización puede definir sus propios estados para las camas. 
Los estados creados por defecto para una cama son:

* **disponible**: representa una cama que se encuentra en condiciones de ser ocupada por cualquier paciente.
* **ocupada**: cama en uso por un paciente internado.

* **bloqueada**: cama que se inactivó temporalmente debido a reparación, por contener un paciente en aislamiento, por falta de personal o algún otro motivo.

* **inactiva**: cama que fue dada de baja. Este estado refleja una cama que ya no se puede volver a utilizar, por lo que no se puede cambiar de esta estado a otro.

### Alta, Baja y Modificación de la cama

* **Alta**: se carga una cama con los siguientes datos: nombre, fecha y hora en la que la que la cama está disponible para la organización, si es cesable (censable =true refiere si será utilizada para un paciente a internar), unidad Organizativa, 
especialidades vinculadas a dicha cama, tipo de cama, ubicación, género.
* **Baja**: Se desactiva una cama. La cama pasa a estado inactiva, se puede ver pero no utilizar.
* **Modificación**: Se editan datos de una cama. No se puede editar el campo “disponible desde”.

