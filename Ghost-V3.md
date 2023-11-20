# Funcionalidades para ghost v3.42

## Caso F1.1: Crear miembro:

<table>
  <tr>
    <th>Escenario de prueba:</th>
    <td>Crear Miembro</td>
  </tr>
  <tr>
    <th>Hecho por:</th>
    <td>Juan Andrés Ardila</td>
  </tr>
  <tr>
    <th>Objetivo:</th>
    <td>Probar el flujo de creación de un miembro con nombre y email</td>
  </tr>
  <tr>
    <th>Descripción:</th>
    <td>Crear un miembro con nombre y email aleatorios, guardarlo, asegurase que este en la lista de miembros y ver que tenga el nombre y correo esperados. </td>
  </tr>
</table>

### Resultados cypress
Exitosos

https://github.com/nelsonortfan/PruebasE2E_Ghost/assets/10744050/f114e555-e864-4fe4-8058-48835a3509b2

## Caso F1.3: Buscar nombre de miembro por buscador:

<table>
  <tr>
    <th>Escenario de prueba:</th>
    <td>Buscar nombre de miembro por buscador</td>
  </tr>
  <tr>
    <th>Hecho por:</th>
    <td>Juan Andrés Ardila</td>
  </tr>
  <tr>
    <th>Objetivo:</th>
    <td>Mostrar flujo de buscar por nombre un miembro previamente creado a través del buscador</td>
  </tr>
  <tr>
    <th>Descripción:</th>
    <td>Utilizar el buscador de members y utilizarlo para encontrar un miembro previamente creado. En este escenario de prueba se utiliza el nombre para buscar a dicho miembro</td>
  </tr>
</table>

### Resultados cypress
Exitosos
<img width="866" alt="image" src="https://github.com/nelsonortfan/PruebasE2E_Ghost/assets/10744050/c1285dd0-026c-4c94-8e0b-0d8d58fc97fe">

https://uniandes-my.sharepoint.com/:v:/g/personal/ji_bernal27_uniandes_edu_co/EVkmZWW3KLZKi96E3qUgsbwBg9zCMR_MG8xrYTxakrurBA?e=NfWI0D&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZyIsInJlZmVycmFsQXBwUGxhdGZvcm0iOiJXZWIiLCJyZWZlcnJhbE1vZGUiOiJ2aWV3In19

## Caso F2.1: Crear page:

<table>
  <tr>
    <th>Escenario de prueba:</th>
    <td>Crear Page</td>
  </tr>
  <tr>
    <th>Hecho por:</th>
    <td>Nelson Ortiz</td>
  </tr>
  <tr>
    <th>Objetivo:</th>
    <td>Observar que una pagina se crea de manera automática con una herramienta de pruebas E2E</td>
  </tr>
  <tr>
    <th>Descripción:</th>
    <td>Crear una page con titulo y descripción, publicarlo y asegurase que este en la lista de pages.</td>
  </tr>
</table>


### Resultados Cypress

https://github.com/nelsonortfan/PruebasE2E_Ghost/assets/10744050/ad628bf1-069b-47b8-ac24-721cd2534b51



## Caso F2.3: Eliminar page:

<table>
  <tr>
    <th>Escenario de prueba:</th>
    <td>Eliminar Page</td>
  </tr>
  <tr>
    <th>Hecho por:</th>
    <td>Nelson Ortiz</td>
  </tr>
  <tr>
    <th>Objetivo:</th>
    <td>Observar que una pagina creada es eliminada de manera automática con una herramienta de pruebas E2E</td>
  </tr>
  <tr>
    <th>Descripción:</th>
    <td>Eliminar una page que ya fue creada con titulo y descripción, publicarlo y asegurase que no este en la lista de pages.</td>
  </tr>
</table>

### Resultados Cypress
https://github.com/nelsonortfan/PruebasE2E_Ghost/assets/10744050/e2d09cf7-4994-4138-9968-6cca4a002c14



## Caso F3.3: Eliminar Post:

<table>
  <tr>
    <th>Escenario de prueba:</th>
    <td>Eliminar Post</td>
  </tr>
  <tr>
    <th>Hecho por:</th>
    <td>Jairo Bernal</td>
  </tr>
  <tr>
    <th>Objetivo:</th>
    <td>Probar un post eliminado no se vuelve a ver en el administrador.</td>
  </tr>
  <tr>
    <th>Descripción:</th>
    <td>Con un post existente eliminarlo asegurase que no se ve en la lista de posts.</td>
  </tr>
</table>

### Resultados cypress
Exitoso
![image](https://github.com/nelsonortfan/PruebasE2E_Ghost/assets/10744050/9c36bbb0-45a6-4bfb-bffd-a09c8f032c76)

https://uniandes-my.sharepoint.com/:v:/g/personal/ji_bernal27_uniandes_edu_co/EbzzQ5eXBPFDsgdHbglueoMBqHQ4RrWDB10As7suEBXjDQ?e=iT5Snf&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZyIsInJlZmVycmFsQXBwUGxhdGZvcm0iOiJXZWIiLCJyZWZlcnJhbE1vZGUiOiJ2aWV3In19
## Caso F3.4: Listar Posts:

<table>
  <tr>
    <th>Escenario de prueba:</th>
    <td>Listar Posts</td>
  </tr>
  <tr>
    <th>Hecho por:</th>
    <td>Jairo Bernal</td>
  </tr>
  <tr>
    <th>Objetivo:</th>
    <td>Verificar el listado de posts</td>
  </tr>
  <tr>
    <th>Descripción:</th>
    <td>Creando dos posts en draf y 2 publicados verrificarverificar el orden.</td>
  </tr>
</table>

### Resultados cypress
Exitoso

https://github.com/nelsonortfan/PruebasE2E_Ghost/assets/10744050/d3bce3bf-31a2-47b9-ac03-0658ee143366

## Caso F4.3: Eliminar un tag:

<table>
  <tr>
    <th>Escenario de prueba:</th>
    <td>Eliminar un tag</td>
  </tr>
  <tr>
    <th>Hecho por:</th>
    <td>Angel Racini</td>
  </tr>
  <tr>
    <th>Objetivo:</th>
    <td>Verificar que al eliminar un tag este se borre correctamente y no siga listado</td>
  </tr>
  <tr>
    <th>Descripción:</th>
    <td>Crear un tag, verificar que este listado, luego eliminar ese tag  y  verificar que no siga listado</td>
  </tr>
</table>

### Resultados cypress

https://github.com/nelsonortfan/PruebasE2E_Ghost/assets/10744050/227c71f7-3515-4143-910a-46cf50acaee8


## Caso F4.5: Crear tags con campos invalidos:

<table>
  <tr>
    <th>Escenario de prueba:</th>
    <td>Crear tags con campos invalidos</td>
  </tr>
  <tr>
    <th>Hecho por:</th>
    <td>Angel Racini</td>
  </tr>
  <tr>
    <th>Objetivo:</th>
    <td>Verificar que al crear diferentes tipos de tags estos se listen en su seccion correspondiente</td>
  </tr>
  <tr>
    <th>Descripción:</th>
    <td>Crear un tag con elementos inválidos y verificar errores, finalmente verificar que no se encuentre listado</td>
  </tr>
</table>

### Resultados cypress

https://github.com/nelsonortfan/PruebasE2E_Ghost/assets/10744050/1ef7875d-176a-44e4-b6d1-f0e5e4a1a218

## Caso F5.3: Actualizar Datos de Staff:

<table>
  <tr>
    <th>Escenario de prueba:</th>
    <td>Actualizar Datos de Staff</td>
  </tr>
  <tr>
    <th>Hecho por:</th>
    <td>Nelson Ortiz</td>
  </tr>
  <tr>
    <th>Objetivo:</th>
    <td>Actualizar información de redes sociales del Owner de la aplicación usando una herramienta de pruebas automáticas E2E</td>
  </tr>
  <tr>
    <th>Descripción:</th>
    <td>Ingresar a los settings del Owner, actualizar la location, el sitio web y la pagina de facebook</td>
  </tr>
</table>



### Resultados Cypress


https://github.com/nelsonortfan/PruebasE2E_Ghost/assets/10744050/1978cea1-d3db-4e45-84a0-a3ae34980d0b


## Caso F5.4: Cambiar título site:

<table>
  <tr>
    <th>Escenario de prueba:</th>
    <td>Cambiar título site</td>
  </tr>
  <tr>
    <th>Hecho por:</th>
    <td>Juan Andrés Ardila</td>
  </tr>
  <tr>
    <th>Objetivo:</th>
    <td>Mostrar flujo de cambio de título del site de Ghost</td>
  </tr>
  <tr>
    <th>Descripción:</th>
    <td>Cambiar el título del site de Ghost y verificar que se haya guardado correctamente.</td>
  </tr>
</table>

### Resultados Cypress
Exitoso

https://github.com/nelsonortfan/PruebasE2E_Ghost/assets/10744050/f9a2e7b5-a643-4178-85fc-2fee96357fe2


