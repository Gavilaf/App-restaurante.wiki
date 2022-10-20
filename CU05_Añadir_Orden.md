| Campo |  Información|
| --- | --- |
| Código |  CU05 |
| Nombre|  Añadir Orden  |
| Actores | Mesero |
| Descripción| Comienza cuando el usuario Mesero añade una orden de más a las órdenes de la mesa que se encuentre sin facturar.|
| Autor | Andres Avila Fajardo|

***Flujo***

| Acción de los actores|  Sistema|
| --- | --- |
| 1. El usuario ingresa Añadir Orden. |  2. El sistema comprueba que el usuario tenga la autorización para usar esta funcionalidad |
| |  3. El sistema entrega una lista de mesas que tiene órdenes asignadas para agregar nueva orden. |
| 4. El usuario selecciona una mesa para asignar la nueva orden.|  5. El sistema muestra los platos disponibles para asignar a la orden. |
|6. El usuario toma la orden de los platos por cantidades con las cantidades correspondientes. |7. El sistema guarda la información y lo registra en la base de datos |

**Flujo alterno**

| Flujo alterno |
| --- |
|**Acción 6:** El usuario puede cancelar la orden y volver a la ventana principal. |


