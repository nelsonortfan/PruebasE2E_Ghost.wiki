
# Entrega final semana 1
## Video entrega 1
[Video](https://uniandes-my.sharepoint.com/:v:/g/personal/ji_bernal27_uniandes_edu_co/EdnP_88qsVVAveu0Ag_S4voBaByAcBq7ZejQzD1bpBH9MQ?e=AD5hR8&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D)

## Pruebas de exploración manuales
https://uniandes-my.sharepoint.com/:x:/g/personal/ji_bernal27_uniandes_edu_co/EYvVlKoC6RNMnvzKk1Jg1GYBd8M1orPulQtPtzW1YGGBmw?e=trFU2t
## Pruebas de exploración

Monkeys:
 - Exploración automatica y aleatoria de la funcionalidad Tags con el fin de encontrar errores funcionales y no funcionales. Link: [Monkey-Tags](https://github.com/nelsonortfan/PruebasE2E_Ghost/tree/main/Semana1_EstrategiaFinal/monkey-tags)

Ripper:
 - Exploración y generacion de paths mediante un grafo para la funcionalidad Tags con el fin de encontrar errores funcionales y no funcionales. Link: [Ripper-Tags](https://github.com/nelsonortfan/PruebasE2E_Ghost/tree/main/Semana1_EstrategiaFinal/RIPuppet-Tags)


## Pruebas VTR
### Ver post en diferented navegatores para un mismo tamaño de pantalla
[ejemplo reporte](https://github.com/nelsonortfan/PruebasE2E_Ghost/blob/main/Semana1_EstrategiaFinal/VTR/postDetailRegression/results/2023-12-02T23.34.24.841Z/0/report.html). Se encontraron diferencias del 1% o menos.
### Ver Pages sin Login en diferentes versiones de Ghost
[Versiones reporte pages](https://github.com/nelsonortfan/PruebasE2E_Ghost/blob/main/Semana1_EstrategiaFinal/VTR/BackstopReportPages/backstop_data/html_report/index.html). Se encontraron diferencias del 21% o menos.
### Ver change language en diferentes versiones de ghost para un mismo tamaño de pantalla
[Versiones reporte Change Language](https://github.com/nelsonortfan/PruebasE2E_Ghost/blob/main/Semana1_EstrategiaFinal/VTR/BackstopReportPages/backstop_data/html_report/index.html)


### Cambiar lenguaje en dos versiones de ghost diferentes con un mismo tamaño de pantalla



## Pruebas de integración y validación de datos 
|Funcionalidad|Escenario de prueba                                   |Pruebas Cypress|Estrategia de generacion de datos|Responsable |
|-------------|------------------------------------------------------|---------------|---------------------------------|------------|
|Integraciones|1. Crear Integración -> 1 Datos correctos             |Si             |Escenario Aleatorio              |Jairo Bernal|
|Integraciones|1. Crear Integración -> 2 Nombre largo                |Si             |Escenario Aleatorio              |Jairo Bernal|
|Integraciones|1. Crear Integración -> 3 datos vacios                |Si             |Escenario Aleatorio              |Jairo Bernal|
|Integraciones|1. Crear Integración -> 2 nombre muy largo            |Si             |Escenario Aleatorio              |Jairo Bernal|
|Integraciones|2. Editar integración -> 1 Editar nombre              |Si             |Escenario Aleatorio              |Jairo Bernal|
|Integraciones|2. Editar integración -> 2 Editar descripción         |Si             |Escenario Aleatorio              |Jairo Bernal|
|Integraciones|2. Editar integración -> 3 Editar nombre y descripción|Si             |Escenario Aleatorio              |Jairo Bernal|
|Integraciones|2. Editar integración -> 4 Editar a nombre largo      |Si             |Escenario Aleatorio              |Jairo Bernal|
|Integraciones|2. Editar integración -> 5 Editar a descripcion larga |Si             |Escenario Aleatorio              |Jairo Bernal|
|Integraciones|2. Editar integración -> 6 Quitar descripción         |Si             |Escenario Aleatorio              |Jairo Bernal|
|Integraciones|3. Regenerar credenciales -> 1 content api key        |Si             |Escenario Aleatorio              |Jairo Bernal|
|Integraciones|3. Regenerar credenciales -> 2 admin api key          |Si             |Escenario Aleatorio              |Jairo Bernal|
|Integraciones|4. Crear webhooks ->1 Valores validos                 |Si             |Escenario Aleatorio              |Jairo Bernal|
|Integraciones|4. Crear webhooks ->2 Nombre largo                    |Si             |Escenario Aleatorio              |Jairo Bernal|
|Integraciones|4. Crear webhooks ->3 Url largo                       |Si             |Escenario Aleatorio              |Jairo Bernal|
|Integraciones|4. Crear webhooks ->2 Nombre muy  largo               |Si             |Escenario Aleatorio              |Jairo Bernal|
|Integraciones|4. Crear webhooks ->5 Datos vacios                    |Si             |Escenario Aleatorio              |Jairo Bernal|
|Integraciones|4. Crear webhooks ->6  URL invalida                   |Si             |Escenario Aleatorio              |Jairo Bernal|
|Integraciones|5. Actualizar webhooks -> 1 cambiar nombre            |Si             |Escenario Aleatorio              |Jairo Bernal|
|Integraciones|5. Actualizar webhooks -> 2 cambiar evento            |Si             |Escenario Aleatorio              |Jairo Bernal|
|Integraciones|5. Actualizar webhooks -> 3 cambiar url               |Si             |Escenario Aleatorio              |Jairo Bernal|
|Integraciones|5. Actualizar webhooks -> 4 cambiar nombre largo      |Si             |Escenario Aleatorio              |Jairo Bernal|
|Integraciones|5. Actualizar webhooks -> 5 cambiar url largo         |Si             |Escenario Aleatorio              |Jairo Bernal|
|Integraciones|5. Actualizar webhooks -> 6 cambiar nombre muy largo  |Si             |Escenario Aleatorio              |Jairo Bernal|
|Integraciones|5. Actualizar webhooks -> 7 datos vacios              |Si             |Escenario Aleatorio              |Jairo Bernal|
|Integraciones|5. Actualizar webhooks -> 5 cambiar a url invalida    |Si             |Escenario Aleatorio              |Jairo Bernal|
|History|1. Crear un tag y validar la accion en user history    |Si             |Escenario Aleatorio              |Angel Racini|
|History|2. Crear un tag, luego eliminarlo y validar listado en orden en user history   |Si             |Escenario Aleatorio              |Angel Racini|
|Change Language|1. Actualizar a un lenguaje invalido lo guarda correctamente   |Si             |Escenario Aleatorio               |Angel Racini|
|Navigation|1. Vaciar botones de navigation, crear page, crear botón de navigation con la la url de la page creada previamente y verificar que en el site se muestre este botón y funcione. | Si | Escenario pseudo-aleatorio | Juan Andrés Ardila |
|Navigation|2. Vaciar botones de navigation, crear n cantidad de pages, crear n cantidad de botones de navigation con las pages creadas y verificar que en el site se muestren estos botones y funcionen todos.  | Si | Escenario pseudo-aleatorio y aleatorio | Juan Andrés Ardila |
|Pages|1. Crear una Page agregando un footer y header, luego hacer logout y visitar la página como un miembro final  |Si             |Datos A Priori              |Nelson Ortiz|

# Estrategias de generación de Datos en escenarios funcionales

| Estrategia      | Uso en los escenarios | 
| ----------- | ----------- |
| Pool de Datos a-Priori    | Para esta estrategia, en la herramienta de Cypress se cuenta con la carpeta **fixtures** y **data/aPriori** en donde se alojan archivos con datos fijos ya conocidos que pueden venir en formato json, csv y tambien en imagenes. Esta información se carga en el **BeforeEach** de cada escenario y de acuerdo a como vengan representados (filas o elementos) se accede a cada uno de ellos en los tests haciendo uso de indices. Adicionalmente para cargar archivos csv e imagenes se trabajaron con librerias adicionales de Cypress que se encuentran registradas en el archivo package.json para que sean usadas en el momento de la instalación. Algunos de estos elementos (Json) o registros de datos (filas en el archivo CSV) se usaban en más de un escenario. <br> Esta estrategia es replicable, sin embargo es la más costosa en horas humano por lo cual solo es utilizado cuando es necesario. |
| Pool de datos (pseudo) aleatorio dinámico    | En esta estrategia se hizo uso de la herramienta **Mockaroo** la cual permite establecer un **Schema** donde se definen los datos que se desean generar de manera aleatoria con los respectivos tipos de campos. La ventaja de esta estrategia es que para un elemento o un objeto se generaran datos aleatorios que están relacionados entre si, dándole mayor sentido a la prueba. Luego de definirse el Schema, se configura la generación del **API** en Mockaroo y la **url** brindada es copiada para que en el método **BeforeEach** se acceda a ella y se genere los datos aleatorios distintos cada vez que se corren los datos. Dado que es una API se configura en Mockaroo para que la data sea entregada haciendo uso del método **GET** y entregándolo en formato JSON. Nuevamente, para diferentes escenarios se puede usar más de un objeto de esta colección por medo de los indices. <br> Esta estrategia es la menos confiable ya que depende de un API externo que puede fallar, sin embargo al ser fácil de usar se ahorra tiempo en la generación de datos relacionados. Adicionalmente permite tener una mayor cobertura de casos al costo de poder tener escenarios flaky en donde no se hayan considerado todas las posibilidades. |
| Escenario Aleatorio    | Para esta estrategia se uso la librería **Faker** con la cual se generaban datos aleatorios de diferente tipo y longitud de acuerdo a la necesidad de cada campo en cada escenario. Algo a tener en cuenta es que los datos generados entre diferentes campos no tenían relación alguna entre ellos y esta generación se hacia durante la ejecución de cada escenario a diferencia las estrategias anteriores en la que primero se generaban los datos en el BeforeEach y luego se procedía a ejecutar el test. <br> Esta estrategia es la más tiempo ahorra ya que es fácil de usar. Adicionalmente permite tener una mayor cobertura de casos al costo de poder tener escenarios flaky en donde no se hayan considerado todas las posibilidades.   |

# Estrategias de generación de datos por funcionalidades

## Members
|Estrategia|Justificación|
| ----------- | ----------- |
|Pool de Datos a-Priori| Casi no se utilizaron en este debido a temas de facilidad. Era más sencillo correr las pruebas usando faker, ya que este genera los valores muy rápido y no hay que generar previamente ningún valor. |
|Pool de datos (pseudo) aleatorio dinámico|Los miembros solamente necesitan de dos datos obligatorios para poder ser creados, nombre y correo. Estos tienden a estar relacionados porque generalmente el correo de las personas lleva el nombre o partes del nombre de la persona. Por esta razón tiene mucho sentido utilizar Mockaroo en este ambiente.|
|Aleatorios|Por otro lado, utilizar faker cumple con la misma función, ya que no necesariamente el correo de alguien debe coincidir con su nombre. En el caso de generar un miembro con nota o con label es útil utilizar el faker para generar una gran cantidad de palabras sin sentido, esto con el fin de probar las capacidades del sistema. La otra ventaja es que, al no depender de un api, utilizar estos datos es mucho más rápido.|
## Posts
Los posts no deben tener una correlación estrecha entre sus campos por lo cual la estrategia de generación de datos no es vital. 

|Estrategia|Justificación|
| ----------- | ----------- |
|Pool de Datos a-Priori| Usado en casos que es necesario hacer una validación. por ejemplo en subir una imagen o hacer el embed de un video de youtube. Estos campos deben existir por lo cual esta es la única estrategia posible. |
|Pool de datos (pseudo) aleatorio dinámico|Usados para darle sentido a los títulos de los posts, sin embargo no es necesario usar esta estrategia ya que mokcaroo no permite tener una relación entre un título y un contenido. Podrían haber sido acertados para la relación entre el título de un post y su excepción entre el contenido y sus cards de redes sociales. Sin embargo no existe ninguna validación entre estas. |
|Aleatorios|La más usadas por su rapidez y conveniencia.|

## Pages

|Estrategia|Justificación|
| ----------- | ----------- |
|Pool de Datos a-Priori|Dado que se van a manejar más de 5 páginas con títulos y descripciones extensas, se prefirió trabajar con un archivo local para cargar más rápido la data y no presentar latencias a la hora de consultar un API externo. Adicional para tener una distribución homogénea de la data en las páginas. |
|Pool de datos (pseudo) aleatorio dinámico|Esta estrategia no fue necesaria ya que los campos de los diferentes formularios no necesitan estar relacionados entre sí y adicional no ofrecían la posibilidad de definir un número exacto de caracteres para hacer pruebas de valores de frontera.|
|Aleatorios|Se usó esta estrategia ya que en general para trabajar con los campos de título o descripción no se requiere que se tengan relación contextual entre ellos y lo que interesa es más la generación de palabras o párrafos con gran cantidad de caracteres para validar los campos.|

## Staff

|Estrategia|Justificación|
| ----------- | ----------- |
|Pool de Datos a-Priori| En este caso podíamos controlar Passwords conocidos de casos comunes que se pueden presentar al hacer cambios de passwords y además en caso de que algún escenario cambiara la contraseña pudiéramos tener conocimiento del valor de esta y que mejor manera que trabajarlo estáticamente. |
|Pool de datos (pseudo) aleatorio dinámico|Se utilizó esta estrategia ya que Mockaroo ofrecía datos con similar estructura a los encontrados en los formularios que se necesitaban diligenciar, tales como locaciones geográficas, redes sociales, nombres completos asociados con slugs y data aleatoria para llenar en la biografía. Adicional que con cada elemento generado por el API se podían correr múltiples tests. Otra razón fue que al ejecutar la prueba en todas las circunstancias se generaba data nueva pero con el mismo formato lo que nos permite ver con mayor seguridad que se estaban probando bien los escenarios.|
|Aleatorios|Se requiere contar con campos que siguieran determinado formato y que pudieran estar relacionados con otros campos que eran similares, por ende no se tuvo en cuenta esta opción. |

## Tags

|Estrategia|Justificación|
| ----------- | ----------- |
|Pool de Datos a-Priori| Se usó para probar casos borde en los diferentes formularios, ya que hacerlos de manera aleatoria puede resultar un poco complicado generarlos, por lo que se requiere una información contextual previa y que pueden involucrar más de una condición a la vez.|
|Pool de datos (pseudo) aleatorio dinámico|Se usó para probar cómo se comporta la aplicación con una gran cantidad de elementos bajo un esquema predefinido, ya que permite probar o inyectar múltiples instancias en muy corto tiempo y como ventaja añadida, con diferentes combinaciones de inputs para los campos, esto se uso mas que todo para crear y revisar que se listen correctamente muchos elementos creados de manera seguida sin que falle la aplicación.|
|Aleatorios|Se usó para validar campos que no necesitan información contextual, y que en su mayoría son casi todos los formularios dentro de la funcionalidad tags, además, para validar carga de imágenes de diferentes tamaños y formatos también es supremamente útil. |

# Funcionalidades a probar Semana 7

|Funcionalidad|Escenario de prueba                                                                              |Pruebas Cypress|Estrategia de generacion de datos                              |Responsable |
|-------------|-------------------------------------------------------------------------------------------------|---------------|---------------------------------------------------------------|------------|
|Posts        |F3.1 Crear posts                                                                                 |Si             |Pool de Datos a-Priori                                         |Jairo Bernal|
|Posts        |F3.2  Editar post publicado                                                                      |Si             |Escenario Aleatorio                                            |Jairo Bernal|
|Posts        |F3.3  Eliminar posts                                                                             |Si             |Escenario Aleatorio                                            |Jairo Bernal|
|Posts        |F3.4 Listar posts on dashboard                                                                   |Si             |Pool de datos (pseudo) aleatorio dinámico                      |Jairo Bernal|
|Posts        |F3.5 Crear post con titutlo largo                                                                |Si             |Escenario Aleatorio                                            |Jairo Bernal|
|Posts        |F3.6 Crear posts as featured                                                                     |Si             |Pool de datos (pseudo) aleatorio dinámico                      |Jairo Bernal|
|Posts        |F3.7 Verificar featured post se ve en el sitio                                                   |Si             |Pool de Datos a-Priori                                         |Jairo Bernal|
|Posts        |F3.8 Crear posts con tags                                                                        |Si             |Escenario Aleatorio                                            |Jairo Bernal|
|Posts        |F3.9 Crear post con imagen                                                                       |Si             |Pool de Datos a-Priori                                         |Jairo Bernal|
|Posts        |F3.10 Crear post con embed youtube                                                               |Si             |Pool de Datos a-Priori                                         |Jairo Bernal|
|Posts        |F3.11 Crear post con embed youtube link invalido                                                 |Si             |Escenario Aleatorio                                            |Jairo Bernal|
|Posts        |F3.12 Unpublish post                                                                             |Si             |Escenario Aleatorio                                            |Jairo Bernal|
|Posts        |F3.13 Publish draft post                                                                         |Si             |Escenario Aleatorio                                            |Jairo Bernal|
|Posts        |F3.14 Crear post con acceso                                                                      |Si             |Escenario Aleatorio y Pool de Datos a-Priori                   |Jairo Bernal|
|Posts        |F3.15 Crear post con metadata                                                                    |Si             |Escenario Aleatorio                                            |Jairo Bernal|
|Posts        |F3.16 -> 1. Crear post con metadata título invalido                                              |Si             |Escenario Aleatorio                                            |Jairo Bernal|
|Posts        |F3.16 -> 2. Crear post con metadata descripción invalida                                         |Si             |Escenario Aleatorio                                            |Jairo Bernal|
|Posts        |F3.17 Crear post con excerpt                                                                     |Si             |Escenario Aleatorio                                            |Jairo Bernal|
|Posts        |F3.18 Crear post excerpt invalido                                                                |Si             |Escenario Aleatorio                                            |Jairo Bernal|
|Posts        |F3.19  Filtrar post por acceso                                                                   |Si             |Pool de datos (pseudo) aleatorio dinámico y Escenario Aleatorio|Jairo Bernal|
|Posts        |F3.20 Post with excerpt se muestra en el sitio                                                   |Si             |Pool de datos (pseudo) aleatorio dinámico                      |Jairo Bernal|
|Posts        |F3.21 Crear post con x card                                                                      |Si             |Escenario Aleatorio                                            |Jairo Bernal|
|Posts        |F3.22 -> 1. Crear post con x card título invalido                                                |Si             |Escenario Aleatorio                                            |Jairo Bernal|
|Posts        |F3.22 -> 2. Crear post con x card descripción invalida                                           |Si             |Escenario Aleatorio                                            |Jairo Bernal|
|Posts        |F3.23 Crear post con facebook card                                                               |Si             |Escenario Aleatorio                                            |Jairo Bernal|
|Posts        |F3.24 -> 1. Crear post con facebook card título invalido                                         |Si             |Escenario Aleatorio                                            |Jairo Bernal|
|Posts        |F3.24 -> 2. Crear post con facebook card descripción invalida                                    |Si             |Escenario Aleatorio                                            |Jairo Bernal|
|Posts        |F3.23 Crear post con code injection card                                                         |Si             |Escenario Aleatorio                                            |Jairo Bernal|
|Posts        |F3.25 -> 1. Verificar code injection se muestra correctamente header                             |Si             |Pool de Datos a-Priori                                         |Jairo Bernal|
|Posts        |F3.25 -> 2. Verificar code injection se muestra correctamente footer                             |Si             |Pool de Datos a-Priori                                         |Jairo Bernal|
|Pages        |F2.1.newPageGhost                                                                                |Si             |Escenario Aleatorio                                            |Nelson Ortiz|
|Pages        |F2.2.createFivePagesGhost                                                                        |Si             |Pool de Datos a-Priori                                         |Nelson Ortiz|
|Pages        |F2.3.pageGhostTitleEmpty                                                                         |Si             |Escenario Aleatorio                                            |Nelson Ortiz|
|Pages        |F2.4.pageGhostTitleRepeated                                                                      |Si             |Escenario Aleatorio                                            |Nelson Ortiz|
|Pages        |F2.5.deletePageGhost                                                                             |Si             |Escenario Aleatorio                                            |Nelson Ortiz|
|Pages        |F2.6.updatePageGhost                                                                             |Si             |Escenario Aleatorio                                            |Nelson Ortiz|
|Pages        |F2.7.asociateTagWithPageGhost                                                                    |Si             |Escenario Aleatorio                                            |Nelson Ortiz|
|Pages        |F2.8.updateUrlPageGhost                                                                          |Si             |Escenario Aleatorio                                            |Nelson Ortiz|
|Pages        |F2.9.updateExcerptWithPageGhost                                                                  |Si             |Escenario Aleatorio                                            |Nelson Ortiz|
|Pages        |F2.10.excerptMaxWithPageGhost                                                                    |Si             |Escenario Aleatorio                                            |Nelson Ortiz|
|Pages        |F2.11.updateXTitleWithPageGhost                                                                  |Si             |Escenario Aleatorio                                            |Nelson Ortiz|
|Pages        |F2.12.updateXDescriptionPageGhost                                                                |Si             |Escenario Aleatorio                                            |Nelson Ortiz|
|Pages        |F2.13.maxXDescriptionPageGhost                                                                   |Si             |Escenario Aleatorio                                            |Nelson Ortiz|
|Pages        |F2.14.facebookTitlePageGhost                                                                     |Si             |Escenario Aleatorio                                            |Nelson Ortiz|
|Pages        |F2.15.facebookDescriptionPageGhost                                                               |Si             |Escenario Aleatorio                                            |Nelson Ortiz|
|Pages        |F.2.16.maxFacebookDescriptionPageGhost                                                           |Si             |Escenario Aleatorio                                            |Nelson Ortiz|
|Staff        |F5.3.1ToF5.3.9.changeInfoStaff (update the Bio successfully)                                     |Si             |Pool de datos (pseudo) aleatorio dinámico                      |Nelson Ortiz|
|Staff        |F5.3.1ToF5.3.9.changeInfoStaff (update the Bio with more of 200 characters)                      |Si             |Pool de datos (pseudo) aleatorio dinámico                      |Nelson Ortiz|
|Staff        |F5.3.1ToF5.3.9.changeInfoStaff (Update the full Name successfully)                               |Si             |Pool de datos (pseudo) aleatorio dinámico                      |Nelson Ortiz|
|Staff        |F5.3.1ToF5.3.9.changeInfoStaff (Update the slug successfully)                                    |Si             |Pool de datos (pseudo) aleatorio dinámico                      |Nelson Ortiz|
|Staff        |F5.3.1ToF5.3.9.changeInfoStaff (Slug with more than two words should not use spaces between them)|Si             |Pool de datos (pseudo) aleatorio dinámico                      |Nelson Ortiz|
|Staff        |F5.3.1ToF5.3.9.changeInfoStaff (Update the Location successfully)                                |Si             |Pool de datos (pseudo) aleatorio dinámico                      |Nelson Ortiz|
|Staff        |F5.3.1ToF5.3.9.changeInfoStaff (Update the WebSite of the Staff successfully)                    |Si             |Pool de datos (pseudo) aleatorio dinámico                      |Nelson Ortiz|
|Staff        |F5.3.1ToF5.3.9.changeInfoStaff (Update the Twitter of the Staff successfully)                    |Si             |Pool de datos (pseudo) aleatorio dinámico                      |Nelson Ortiz|
|Staff        |F5.3.1ToF5.3.9.changeInfoStaff (Update the Facebook url of the Staff successfully)               |Si             |Pool de datos (pseudo) aleatorio dinámico                      |Nelson Ortiz|
|Staff        |F5.3.10ToF5.3.14.changePasswordStaff (Change the passwords that do not match)                    |Si             |Pool de Datos a-Priori                                         |Nelson Ortiz|
|Staff        |F5.3.10ToF5.3.14.changePasswordStaff (Change the passwords that are insecures)                   |Si             |Pool de Datos a-Priori                                         |Nelson Ortiz|
|Staff        |F5.3.10ToF5.3.14.changePasswordStaff (Change the passwords with less than 10 characters)         |Si             |Pool de Datos a-Priori                                         |Nelson Ortiz|
|Staff        |F5.3.10ToF5.3.14.changePasswordStaff (Change the passwords with old password empty)              |Si             |Pool de Datos a-Priori                                         |Nelson Ortiz|
|Staff        |F5.3.10ToF5.3.14.changePasswordStaff (Change the passwords with a wrong old password)            |Si             |Pool de Datos a-Priori                                         |Nelson Ortiz|
|Tags         |F4.1 - Create new tag with title                                                                 |Si             |Pool de Datos a-Priori                                         |Angel Racini|
|Tags         |F4.2 - Create an internal tag and should be listed                                               |Si             |Escenario Aleatorio                                            |Angel Racini|
|Tags         |F4.3 - Create a title with more than 100 characters throws error                                 |Si             |Escenario Aleatorio                                            |Angel Racini|
|Tags         |F4.4 - Create a description with more than 500 characters throws error                           |Si             |Escenario Aleatorio                                            |Angel Racini|
|Tags         |F4.5 - Create a valid description then should be showed                                          |Si             |Pool de datos (pseudo) aleatorio dinámico                      |Angel Racini|
|Tags         |F4.6 - Edit a slug with an invalid one and verify error                                          |Si             |Escenario Aleatorio                                            |Angel Racini|
|Tags         |F4.7 - Edit a slug and proves that the tag have been saved                                       |Si             |Escenario Aleatorio                                            |Angel Racini|
|Tags         |F4.8 - Create a tag and assign a different color                                                 |Si             |Escenario Aleatorio                                            |Angel Racini|
|Tags         |F4.9 - Create a tag and assign a different invalid color                                         |Si             |Escenario Aleatorio                                            |Angel Racini|
|Tags         |F4.10 - Delete a Tag Successfully                                                                |Si             |Escenario Aleatorio                                            |Angel Racini|
|Tags         |F4.11 - Upload a valid image successfully                                                        |Si             |Escenario Aleatorio                                            |Angel Racini|
|Tags         |F4.12 - Upload an invalid image and show error                                                   |Si             |Escenario Aleatorio                                            |Angel Racini|
|Tags         |F4.13 - Upload an invalid format image and show error                                            |Si             |Escenario Aleatorio                                            |Angel Racini|
|Tags         |F4.14 - Create a tag with a custom Meta Data                                                     |Si             |Escenario Aleatorio                                            |Angel Racini|
|Tags         |F4.15 - Create a tag with a invalid custom Meta Data title                                       |Si             |Escenario Aleatorio                                            |Angel Racini|
|Tags         |F4.16 - Create a tag with a invalid custom Meta Data description                                 |Si             |Escenario Aleatorio                                            |Angel Racini|
|Tags         |F4.17 - Create a tag with a custom x card successfully                                           |Si             |Escenario Aleatorio                                            |Angel Racini|
|Tags         |F4.18 - Create a tag with an invalid custom x card title                                         |Si             |Escenario Aleatorio                                            |Angel Racini|
|Tags         |F4.19 - Create a tag with an invalid custom x card description                                   |Si             |Escenario Aleatorio                                            |Angel Racini|
|Tags         |F4.20 - Create a tag with a x card and a valid image for this card                               |Si             |Escenario Aleatorio                                            |Angel Racini|
|Tags         |F4.21 - Create a tag with a x card and an invalid image for this card                            |Si             |Escenario Aleatorio                                            |Angel Racini|
|Tags         |F4.22 - Create a tag with a x card and an invalid format image for this card                     |Si             |Escenario Aleatorio                                            |Angel Racini|
|Tags         |F4.17 - Create a tag with a custom facebook card successfully                                    |Si             |Escenario Aleatorio                                            |Angel Racini|
|Tags         |F4.17 - Create a tag with an invalid tittle for facebook card                                    |Si             |Escenario Aleatorio                                            |Angel Racini|
|Tags         |F4.25 - Create a tag with an invalid description for facebook card                               |Si             |Escenario Aleatorio                                            |Angel Racini|
|Tags         |F4.26 - Create a tag with an image for facebook card                                             |Si             |Escenario Aleatorio                                            |Angel Racini|
|Tags         |F4.27 - Create a tag with an invalid formar image for facebook card                              |Si             |Escenario Aleatorio                                            |Angel Racini|
|Tags         |F4.28 - Create a tag with a valid format image but incorrect encoding for facebook card          |Si             |Escenario Aleatorio                                            |Angel Racini|
|Tags         |F4.29 - Create a tag with empty title should show an error                                       |Si             |Escenario Aleatorio                                            |Angel Racini|
|Tags         |F4.30 - Should exists another button that allows to create tag if there are not elements         |Si             |Escenario Aleatorio                                            |Angel Racini|
|Members      |F1.1.new_member                                                                                  |Si             |Escenario Aleatorio                                            |Juan Ardila |
|Members      |F1.2.import_members                                                                              |Si             |A priori                                                       |Juan Ardila |
|Members      |F1.3.search_member                                                                               |Si             |Escenario Aleatorio                                            |Juan Ardila |
|Members      |F1.4.filter_member                                                                               |Si             |Escenario Aleatorio                                            |Juan Ardila |
|Members      |F1.5.delete_member                                                                               |Si             |Escenario Aleatorio                                            |Juan Ardila |
|Members      |F1.6.delete_all_members                                                                          |Si             |Pool de datos (pseudo) aleatorio dinámico                      |Juan Ardila |
|Members      |F1.7.filter_member_2_filters                                                                     |Si             |Pool de datos (pseudo) aleatorio dinámico                      |Juan Ardila |
|Members      |F1.8.bad_name_filter                                                                             |Si             |Escenario Aleatorio                                            |Juan Ardila |
|Members      |F1.9.bad_email_member                                                                            |Si             |A priori                                                       |Juan Ardila |
|Members      |F1.10.cancel_new_member                                                                          |Si             |Pool de datos (pseudo) aleatorio dinámico                      |Juan Ardila |
|Members      |F1.11.add_member_label                                                                           |Si             |Escenario Aleatorio                                            |Juan Ardila |
|Members      |F1.12.big_member_name                                                                            |Si             |Escenario Aleatorio                                            |Juan Ardila |
|Members      |F1.13.add_yourself_member                                                                        |Si             |A priori                                                       |Juan Ardila |
|Members      |F1.14.member_count                                                                               |Si             |Pool de datos (pseudo) aleatorio dinámico                      |Juan Ardila |
|Members      |F1.15.big_note_member                                                                            |Si             |Pool de datos (pseudo) aleatorio dinámico                      |Juan Ardila |
|Members      |F1.16.verify_members_activity                                                                    |Si             |Pool de datos (pseudo) aleatorio dinámico                      |Juan Ardila |
|Members      |F1.17.no_newsletter_member                                                                       |Si             |Pool de datos (pseudo) aleatorio dinámico                      |Juan Ardila |
|Members      |F1.18.equal_avatar_colors                                                                        |Si             |Pool de datos (pseudo) aleatorio dinámico                      |Juan Ardila |
|Members      |F1.19.repeated_mail                                                                              |Si             |Pool de datos (pseudo) aleatorio dinámico                      |Juan Ardila |
|Members      |F1.20.longword_name                                                                              |Si             |Escenario Aleatorio                                            |Juan Ardila |
|Members      |F1.21.longword_email                                                                             |Si             |Escenario Aleatorio                                            |Juan Ardila |
|Settings     |F5.1.change_timezone                                                                             |Si             |A priori                                                       |Juan Ardila |
|Settings     |F5.2.empty_language                                                                              |Si             |A priori                                                       |Juan Ardila |
|Settings     |F5.3.empty_title                                                                                 |Si             |Escenario Aleatorio                                            |Juan Ardila |
|Settings     |F5.4.change_title                                                                                |Si             |Escenario Aleatorio                                            |Juan Ardila |
|Settings     |F5.5.change_language                                                                             |Si             |Escenario Aleatorio                                            |Juan Ardila |
|Settings     |F5.6.big_description                                                                             |Si             |Escenario Aleatorio                                            |Juan Ardila |
|Settings     |F5.7.random_login                                                                                |Si             |Escenario Aleatorio                                            |Juan Ardila |
|Settings     |F5.8.change_nav_label                                                                            |Si             |Escenario Aleatorio                                            |Juan Ardila |
|Settings     |F5.9.new_nav_label                                                                               |Si             |Escenario Aleatorio                                            |Juan Ardila |


# Funcionalidades a probar Semana 5


| Funcionalidad   | Escenario de prueba | Pruebas Cypress | Pruebas Kraken | Responsable |
| ----------- | ----------- | ----------- |----------- | ----------- |
| [F1: Members](members)| [F1.1: Agregar un miembro](members#caso-f11-crear-miembro)|Sí|Sí| Juan Andrés Ardila |
| [F1: Members](members)|[F1.2: Importar miembros](members#caso-f12-importar-miembros)|Si|No| Juan Andrés Ardila |
| [F1: Members](members)|[F1.3: Buscar miembros](members#caso-f13-buscar-nombre-de-miembro-por-buscador)|Si|Si| Juan Andrés Ardila |
| [F1: Members](members)|[F1.4: Filtrar miembros](members#caso-f14-buscar-miembro-por-filtro-usando-email)|Si|Si| Juan Andrés Ardila |
| F2: Pages|[F2.1: Crear page](https://github.com/nelsonortfan/PruebasE2E_Ghost/wiki/crear-page) Crear una nueva Page con titulo y descripción por parte del usuario|Si|Si| Nelson Ortiz|
| F2: Pages|[F2.2: Actualizar page](https://github.com/nelsonortfan/PruebasE2E_Ghost/wiki/Actualizar-Page) Actualizar una page creada por el usuario cambiando el titulo que coloco inicialmente|Si|Si| Nelson Ortiz|
| F2: Pages|[F2.3: Eliminar page](https://github.com/nelsonortfan/PruebasE2E_Ghost/wiki/Eliminar-Page) Eliminar una page del usuario creada con anterioridad|Si|Si| Nelson Ortiz|
| F2: Pages|[F2.4: Crear page con titulo repetido](https://github.com/nelsonortfan/PruebasE2E_Ghost/wiki/Crear-2-pages-con-titulos-repetidos) Crear 2 paginas seguidas con el mismo titulo para validar que este campo no es un único|Si|Si| Nelson Ortiz|
| [F3: Posts](posts)|[F3.1: Crear post](posts#caso-f31-crear-post) |Si|Si| Jairo Bernal |
| [F3: Posts](posts)|[F3.2: Modificar un post](posts#caso-f32-modificar-post)|Si|Si| Jairo Bernal |
| [F3: Posts](posts)|[F3.3: Eliminar un post](posts#caso-f33-eliminar-post)|Si|Si| Jairo Bernal |
| [F3: Posts](posts)|[F3.4: Listar post](posts#caso-f34-listar-posts)|Si|Si| Jairo Bernal |
| F4: Tags|[F4.1](crear-tags): Crear un tag nuevo y guardarlo exitosamente, finalmente verificar que se encuentre listado|Si|Si|Angel Racini |
| F4: Tags|[F4.2](editar-tag): Editar un tag ya existente, cambiar el nombre y verificar que se encuentre listado con el nuevo nombre|Si|Si|Angel Racini |
| F4: Tags|[F4.3](eliminar-tag): Crear un tag, verificar que este listado, luego eliminar ese tag  y  verificar que no siga listado|Si|Si|Angel Racini |
| F4: Tags|[F4.4](create-different-tag-type): Crear 3 tags, 1 internos y 2 públicos, luego filtrar los tags existentes por tipo y verificar que haya el número correcto por tipo listado|Si|Si|Angel Racini |
| F4: Tags|[F4.5](create-invalid-tag): Crear un tag con elementos inválidos y verificar errores, finalmente verificar que no se encuentre listado|Si|Si|Angel Racini |
| F5: Settings|[F5.1](F5.1-Actualizar-configracion-mailgun): En configuración(Email newsletter) llenar el formulario de mailgun, verificar que se guarda|Si | Si|  Jairo Bernal ||
| F5: Settings|[F5.2](delete-all-content): Crear un tag y luego eliminar todo el contenido de la DB desde settings - labs - delete all content y finalmente verificar que no hayan tags listados| Si| Si |  Angel Racini |
| F5: Settings|[F5.3](https://github.com/nelsonortfan/PruebasE2E_Ghost/wiki/Actualizar-Datos-de-Staff) Actualizar la información de las redes sociales y ubicación del Owner en la opción Staff|Si |Si |Nelson Ortiz  |
| F5: Settings|[F5.4](change-title) Cambiar el título del site de Ghost|Sí|Sí| Juan Andrés Ardila |

# Funcionalidades a probar con VTR

Las 10 funcionalidades a probar en Ghost tanto en la version 5.68 y 3.42:
| Funcionalidad   | Escenario de prueba | Pruebas Cypress |Responsable |
| ----------- | ----------- | ----------- |----------- | 
| F1: Members| [F1.1: Agregar un miembro](Ghost-V3#caso-f11-crear-miembro) |Sí |Juan Andrés Ardila |
| [F1: Members](members)|[F1.3: Buscar miembros](Ghost-V3#caso-f13-buscar-nombre-de-miembro-por-buscador)|Si| Juan Andrés Ardila |
| F2: Pages| [F2.1: Crear page](Ghost-V3#caso-f21-crear-page) Crear una nueva Page con titulo y descripción por parte del usuario|Si| Nelson Ortiz|
| F2: Pages| [F2.3: Eliminar page](Ghost-V3#caso-f23-eliminar-page) Eliminar una page del usuario creada con anterioridad|Si| Nelson Ortiz|
| [F3: Posts](posts)| [F3.3: Eliminar un post](Ghost-V3#caso-f33-eliminar-post)|Si| Jairo Bernal |
| [F3: Posts](posts)|[F3.4: Listar post](Ghost-V3#caso-f34-listar-posts)|Si| Jairo Bernal |
| F4: Tags|[F4.3 Eliminar tag](Ghost-V3#caso-f43-eliminar-un-tag): Crear un tag, verificar que este listado, luego eliminar ese tag  y  verificar que no siga listado|Si|Angel Racini |
| F4: Tags|[F4.5 Crear Tag Invalido](Ghost-V3#caso-f45-crear-tags-con-campos-invalidos): Crear un tag con elementos inválidos y verificar errores, finalmente verificar que no se encuentre listado|Si|Angel Racini |
| F5: Settings|[F5.3 Staff Network Social ](Ghost-V3#caso-f54-cambiar-título-site) Actualizar la información de las redes sociales y ubicación del Owner en la opción Staff|Si |Nelson Ortiz  |
 | F5: Settings|[F5.4 Cambiar el título del site de Ghost](Ghost-V3#caso-f54-cambiar-título-site) Cambiar el título del site de Ghost|Sí| Juan Andrés Ardila |
 

  

# Ventajas y desventajas VTR

| Herramienta      | Ventajas | Desventajas | Link al reporte |
| ----------- | ----------- | ----------- | ----------- |
| Resemble JS     | <ul> <li>Documentación extensiva</li><li>Trabaja con librerías estándares de Node Js</li><li>Permite trabajar con diferentes browsers para la captura de pantallas</li><li>Flexibilidad en definir funciones JavaScript, CSS y HTML para construir los reportes de resultados, haciendo que las imágenes de comparación se vean mejor. Adicional, permite el autoajuste de las imágenes de referencia y test para que queden con las mismas dimensiones.</li></ul>|<ul><li>Requiere tener conocimientos de JavaScript para modificar los Scripts de acuerdo a las necesidades en comparación de las imágenes</li><li>Los reportes solo son visibles desde el navegador de Google Chrome</li><li>La comparación la hace entre imágenes pixel a pixel, lo cual ayuda a que el porcentaje de similitud pueda variar ampliamente a pesar de que ambas imágenes tengan el mismo contenido y mismos elementos en la visualización pero desplazados, lo cual no es útil para tener una comparación automática.</li><li>Requiere conocimiento de desarrollo Web para la construcción del reporte de comparación</li></ul>| ([Reporte Resemble](https://github.com/nelsonortfan/PruebasE2E_Ghost/blob/main/VRT_Scritps/results/report.html)) |
| Backstop JS  | <ul><li>Trabaja con librerías estándares de Node Js</li><li>Solo requiere la parametrización de los escenarios para tomar la imagen de referencia y la de test </li><li>Permite interactuar con aplicaciones Web de manera dinámica y sencilla para tomar las capturas de pantalla con el fin de hacer las comparaciones</li><li>Permite definir un porcentaje de similitud mínimo con el fin de saber automáticamente si la nueva versión de una cumple o no con características similares</li></ul> |<ul><li>Requiere múltiples pasos para tomar las imágenes de referencia y luego las de comparación</li><li>La comparación entre las imágenes de referencia, de test y las diferencias se muestran por default en una sola fila, lo cual no la hace ver agradable visualmente</li><li>Reportes ya predefinidos, no deja parametrizar o personalizarlos de acuerdo a las necesidades </li></ul>| [Reporte Backstop](https://uniandes-my.sharepoint.com/:u:/g/personal/ji_bernal27_uniandes_edu_co/EWE8tyds9FNBggHmCkLsZCsBb1jpu4MDVj0HqZwoZyA84Q?e=Ih4hlX)|




# Ventajas y desventajas

| Herramienta      | Ventajas | Desventajas |
| ----------- | ----------- | ----------- |
| Cypress      | <ul> <li>Documentación extensiva</li><li>Ecosistema desarrollado</li><li>Uso de chai y jquery</li><li> Encapsulación de funcionalidades</li><li>Las pruebas se ejecutan más rápido ya que no hay que esperar entre acciones.</li><li>Permite seleccionar elementos de forma genérica </li></ul>|<ul><li>Solo personas que conozcan el código pueden interpretar que se está haciendo </li><li>Solo pruebas web</li><li>Para eliminar objetos de la aplicación es muy sensible y en ocasiones se deben deshabilitar las excepciones</li></ul>|
| Kraken   | <ul><li>Tests descriptivos y documentados ya que se expresan en lenguaje natural </li><li>Es más flexible en cuanto al uso de librerías adicionales para el desarrollo de los test.</li><li>Permite prueba de aplicaciones móviles</li><li>Permite pruebas que requieren la comunicación de dos instancias o usuarios.</li></ul>       |<ul><li>Documentación pobre<li>La configuración inicial requerida para ejecutarse es algo compleja y puede variar entre SO</li><li>Debe hacer acciones a elementos específicos haciendo que si la página no se ve igual estos fallen.  </li><li>Para trabajar con Aserciones se debe instalar adicionalmente la librería de Chai</li><li>Múltiples escenarios en un solo archivo abre ventanas múltiples del navegador, lo cual consume recursos adicionales de la máquina.</li></ul>|

## Video semana 6
https://uniandes-my.sharepoint.com/:v:/g/personal/ji_bernal27_uniandes_edu_co/ESPSsRDyu-1GlgZk4ouT3EMBSu0fy6IMJVn02U3-MQNCmg?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0RpcmVjdCJ9fQ&e=maqDFe