## **SIP PLUS**

El Sistema Informático Perinatal plus (SIP+) es un Sistema web constituido por un conjunto de formularios originalmente diseñados para uso en los servicios de gineco/obstetricia y neonatología. 
Es resultado de una la evolución que ha tenido el Sistema Informático Perinatal (SIP)  (CLAP/SMR).

## Web services provistos por SIP Plus
SIP Plus provee web services para el intercambio de datos con otros sistemas. La forma de utilizar el funcionamiento del web services se detalla en la siguiente documentación
[Web services SIP Plus](http://www.sipplus.org/fromDocs/webservices-provided.html).

Para conectarse al web services es necesario contar con un usuario y contraseña creado en SIP Plus. 
El tipo de Autorización utilizado es “Basic Auth” con username y password. El usuario debe tener el permiso "AccessWebServices", si además el usuario tiene el permiso "AccessAllInstitutions" podrá acceder a todos los registros del paciente.
Para agregar/modificar datos es necesario que el usuario tenga el permiso "EditForms".

Ejemplo autenticación por postman: 

![Authorization](https://user-images.githubusercontent.com/19591224/121073613-1a534f80-c7a9-11eb-8dea-42c637743325.png)


**Ejemplo de un registro clínico:**
La url para realizar registros y consultas es la siguiente: 
https://sipplus.org:9000/record/AR/DNI/numeroDocumento

La dirección url "https://sipplus.org:9000" deberá ser reemplazada por su servidor de sip y 
 "numeroDocumento" corresponde a un documento nacional de identidad Argentino.  ejemplo: https://sipplus.andes.gob.ar/record/AR/DNI/111111.
Si se utiliza alguna utilidad como Postman,  deberá ingresar los datos en la solapa Authorization y seleccionar el tipo Basic Auth.
Luego ingresar su usuario y contraseña



***

## Integración de SIP Plus y Andes

La integración entre Andes y SIP Plus es posible debido a qué para el registro de prestaciones de un paciente en Andes se utiliza la terminología clínica global (SNOMED) que permite realizar un mapeo con las variables definidas en el diccionario de datos de SIP Plus. 
El mapeo entre los conceptos Snomed referidos a controles perinatales y el diccionario de variables utilizado por SIP Plus se detalla a continuación:
[Mapeo Snomed-Sip Plus](https://github.com/andes/andesMicroservices/files/6345766/insert-query-mapping.txt).

## ¿Cómo funciona esta integración?

Cuando un profesional realiza un registro de una consulta de control de embarazo de una paciente, dentro del módulo RUP (Registro Universal de prestaciones) en Andes, se activará un microservicio qué se encargará de realizar el registro correspondiente del control en SIP Plus.

Es fundamental que el profesional ingrese el número de embarazo actual que atraviesa la paciente, a fin de lograr identificar correctamente el registro dentro SIP Plus.










