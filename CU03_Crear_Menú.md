| Campo |  Información|
| --- | --- |
| Código |  **CU03** |
| Nombre|  Crear Menu |
| Actores | Chef |
| Descripción|Comienza cuando el usuario Chef decide crear un menú del día.|
| Autor | Andres Avila Fajardo|

***Flujo***

| Acción de los actores|  Sistema|
| --- | --- |
| 1. El usuario decide crear un menú. |  2. El sistema comprueba que el usuario que está intentando ingresar a la función esté autorizado. |
| |  3. El sistema muestra una lista de platos para registrar el nuevo menú y un valor para su venta. |
| 4. El usuario elige los platos para crear el nuevo menú.| 5. El sistema comprueba que los datos coincidan y guarda los cambios realizados. |
| |  6. El sistema lo devuelve a la ventana de anterior.  |

**Flujo alterno**

| Flujo alterno |
| --- |
|**Acción 4:** Si usuario decide cancelar la opción volverá al paso 1. |