# Funcionalidad F1: Members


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
![Captura de pantalla 2023-11-12 a la(s) 6 42 36 p  m](https://github.com/nelsonortfan/PruebasE2E_Ghost/assets/142345624/9c807de9-bfaf-4581-91ea-6e4fb5b173f0)


### Resultados Kraken
Exitosos
![Report F1 1 Kraken_page-0001](https://github.com/nelsonortfan/PruebasE2E_Ghost/assets/142345624/e27c02cc-5bfc-415c-adbe-b01c016ab769)
![Report F1 1 Kraken_page-0002](https://github.com/nelsonortfan/PruebasE2E_Ghost/assets/142345624/00f435a4-095f-4af3-93f2-7611312a0400)
![Report F1 1 Kraken_page-0003](https://github.com/nelsonortfan/PruebasE2E_Ghost/assets/142345624/b0cdba64-fff2-47db-babd-67de8986ba6c)


## Caso F1.2: Importar miembros:
<table>
  <tr>
    <th>Escenario de prueba:</th>
    <td>Importar miembros</td>
  </tr>
  <tr>
    <th>Hecho por:</th>
    <td>Juan Andrés Ardila</td>
  </tr>
  <tr>
    <th>Objetivo:</th>
    <td>Probar el flujo de importación de miembros creados previamente en un archivo CSV.</td>
  </tr>
  <tr>
    <th>Descripción:</th>
    <td>Importar miembros mediante la herramienta de importación de miembros de Ghost. Importar 3 miembros y verificar que los 3 estén guardados correctamente. </td>
  </tr>
</table>

### Resultados cypress
Exitoso
![Captura de pantalla 2023-11-12 a la(s) 6 43 48 p  m](https://github.com/nelsonortfan/PruebasE2E_Ghost/assets/142345624/c78bebf5-175b-422a-9078-8b11d8b7a14f)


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
Exitoso
![Captura de pantalla 2023-11-12 a la(s) 6 44 53 p  m](https://github.com/nelsonortfan/PruebasE2E_Ghost/assets/142345624/242f3896-c06a-455e-9d9c-28c1a31ae33a)


### Resultados Kraken
Exitoso
![Report F1 3 Kraken_page-0001](https://github.com/nelsonortfan/PruebasE2E_Ghost/assets/142345624/ba50e5b9-ccc1-4e59-9160-51bfea3a701d)
![Report F1 3 Kraken_page-0002](https://github.com/nelsonortfan/PruebasE2E_Ghost/assets/142345624/b8409927-efd4-4bd7-bb92-f41d1ff0ec76)
![Report F1 3 Kraken_page-0003](https://github.com/nelsonortfan/PruebasE2E_Ghost/assets/142345624/02970cb4-9bd2-4095-b8d5-226d39a2bf00)


## Caso F1.4: Buscar miembro por filtro usando email:

<table>
  <tr>
    <th>Escenario de prueba:</th>
    <td>Filtrar miembro</td>
  </tr>
  <tr>
    <th>Hecho por:</th>
    <td>Juan Andrés Ardila</td>
  </tr>
  <tr>
    <th>Objetivo:</th>
    <td>Mostrar el flujo de búsqueda de un miembro a través de filtros</td>
  </tr>
  <tr>
    <th>Descripción:</th>
    <td>Buscar un miembro con la herramienta de filtro utilizando la opción de buscar al miembro con su email escrito exacto.</td>
  </tr>
</table>

### Resultados cypress
Exitoso
![Captura de pantalla 2023-11-12 a la(s) 6 45 44 p  m](https://github.com/nelsonortfan/PruebasE2E_Ghost/assets/142345624/7df1be35-d6fd-4252-babc-2b034727de31)


### Resultados kraken
Exitoso

![Report F1 4 Kraken_page-0001](https://github.com/nelsonortfan/PruebasE2E_Ghost/assets/142345624/15e51ad7-f713-4ad7-a88f-f75710cd2db2)
![Report F1 4 Kraken_page-0002](https://github.com/nelsonortfan/PruebasE2E_Ghost/assets/142345624/1ee0a4c4-25c1-49c7-82f4-358db7b66fc7)
![Report F1 4 Kraken_page-0003](https://github.com/nelsonortfan/PruebasE2E_Ghost/assets/142345624/3a6cbe9a-a854-4fce-8e27-68e29b48f06c)

