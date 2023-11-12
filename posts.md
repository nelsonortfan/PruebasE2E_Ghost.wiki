# Funcionalidad F3: Posts


## Caso F3.1: Crear post:

<table>
  <tr>
    <th>Escenario de prueba:</th>
    <td>Crear Post</td>
  </tr>
  <tr>
    <th>Hecho por:</th>
    <td>Jairo Bernal</td>
  </tr>
  <tr>
    <th>Objetivo:</th>
    <td>Probar el flujo de creación de un post con un titulo y contenido de texto plano.</td>
  </tr>
  <tr>
    <th>Descripción:</th>
    <td>Crear un post con titulo y contenido aleatorios, publicarlo, asegurase que este en la lista de posts y al ver su detalle el titulo y el contenido son los esperados.</td>
  </tr>
</table>

### Resultados cypress
Exitosos
https://github.com/nelsonortfan/PruebasE2E_Ghost/assets/10744050/73664822-3c96-4a36-8a7e-e650668da956

### Resultados Kraken
Exitosos
![localhost_8000_Kraken_Tests_E2E_reports_f972819840dac779c302_9d7a22486c8340e667d9_features_report_b11aab5c68a460de3d1fea626cded019a02cf08da0c1cb4a49dbd4f7476bf070 html](https://github.com/nelsonortfan/PruebasE2E_Ghost/assets/10744050/077f88b9-4f3d-485a-b2ec-847c923a2383)

## Caso F3.2: Modificar post:
<table>
  <tr>
    <th>Escenario de prueba:</th>
    <td>Modificar Post</td>
  </tr>
  <tr>
    <th>Hecho por:</th>
    <td>Jairo Bernal</td>
  </tr>
  <tr>
    <th>Objetivo:</th>
    <td>Cambiar un post existente ya publicado</td>
  </tr>
  <tr>
    <th>Descripción:</th>
    <td>Con un post creado cambiar su titulo y contenido, asegurar que el titulo es actualizado en la lista de post y al ver el detalle del post los nuevos campos son cambiados.</td>
  </tr>
</table>

### Resultados cypress
Exitoso
https://github.com/nelsonortfan/PruebasE2E_Ghost/assets/10744050/852f55cf-6089-4a38-bec7-f3ff4c88a313

### Resultados kraken
Exitoso
![localhost_8000_Kraken_Tests_E2E_reports_0573f9de2e2379c0a7f0_ca6bc794a338738123c2_features_report_fbd4e005efd5e45b8adeb7116310ff034e6105a2a23ef6d620bcb7fc0a6bf2aa html](https://github.com/nelsonortfan/PruebasE2E_Ghost/assets/10744050/4ee438aa-4c7f-481b-8195-20421d970609)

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
https://github.com/nelsonortfan/PruebasE2E_Ghost/assets/10744050/9dfc0456-9973-4288-b135-4f9c94204d63

### Resultados Kraken
Exitoso
![localhost_8000_Kraken_Tests_E2E_reports_ab15e7cdf4afc8dbeb7e_033516f0b00e5667e4b8_features_report_955bde29d4c74e851680d398e127e66cea4f63b6cbf2a86bafb426f6dd3940db html](https://github.com/nelsonortfan/PruebasE2E_Ghost/assets/10744050/f5bb4433-a832-4f24-bc12-005d3bcddb22)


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
https://uniandes-my.sharepoint.com/:v:/g/personal/ji_bernal27_uniandes_edu_co/EanEcSe3iJFMgjC5iFHP8CABgaXjeh7d8-uvnAOKv4rTKw?e=CSJt4b&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZyIsInJlZmVycmFsQXBwUGxhdGZvcm0iOiJXZWIiLCJyZWZlcnJhbE1vZGUiOiJ2aWV3In19

### Resultados kraken
Exitoso
![localhost_8000_Kraken_Tests_E2E_reports_5ac1ad53dcb971e8551c_c2ff8d4805be29209727_features_report_bb34359902e9460d24199d81710756dc17d94d6b99fab9c4c50ab2d3f43812fb html](https://github.com/nelsonortfan/PruebasE2E_Ghost/assets/10744050/dd5ffa41-d006-411d-8cce-d0fa6484f376)

