# Funcionalidades a probar 


| Funcionalidad   | Escenario de prueba | Pruebas Cypress | Pruebas Kraken | Responsable |
| ----------- | ----------- | ----------- |----------- | ----------- |
| [F1: Members](members)|||| Juan Ardila |
| [F2: Pages](pages)|||| Nelson Farfan|
| [F3: Posts](posts)|[F3.1: Crear post](https://github.com/nelsonortfan/PruebasE2E_Ghost/wiki/posts#caso-f31-crear-post) |Si|| Jairo Bernal |
| [F3: Posts](posts)|F3.2: Modificar un post|Si|| Jairo Bernal |
| [F3: Posts](posts)|F3.3: Eliminar un post|Si|| Jairo Bernal |
| [F3: Posts](posts)|F3.4: Listar post|Si|| Jairo Bernal |
| [F4: Tags](tags)|[F4.1](crear-tags): Crear un tag nuevo y guardarlo exitosamente, finalmente verificar que se encuentre listado|Si|Si|Angel Racini |
| [F4: Tags](tags)|[F4.2](editar-tag): Editar un tag ya existente, cambiar el nombre y verificar que se encuentre listado con el nuevo nombre|Si|Si|Angel Racini |
| [F4: Tags](tags)|[F4.3](eliminar-tag): Crear un tag, verificar que este listado, luego eliminar ese tag  y  verificar que no siga listado|Si|Si|Angel Racini |
| [F4: Tags](tags)|[F4.4](create-different-tag-type): Crear 3 tags, 1 internos y 2 públicos, luego filtrar los tags existentes por tipo y verificar que haya el número correcto por tipo listado|Si|Si|Angel Racini |
| [F4: Tags](tags)|[F4.5](create-invalid-tag): Crear un tag con elementos inválidos y verificar errores, finalmente verificar que no se encuentre listado|Si|Si|Angel Racini |
| [F5: Settings](settings)|F5.1: En configuración(Email newsletter) llenar el formulario de mailgun, verificar que se guarda| | |  Jairo Bernal |
| [F5: Settings](settings)|[F5.2](delete-all-content): Crear un tag y luego eliminar todo el contenido de la DB desde settings - labs - delete all content y finalmente verificar que no hayan tags listados| Si| Si |  Angel Racini |
| [F5: Settings](settings)|| | |  |

