| Campo |  Información|
| --- | --- |
| Código |  CU01 |
| Nombre|  Iniciar Sesión |
| Actores | Root, Mesero y Chef |
| Descripción| Permite a los usuarios acceder a la plataforma, diligenciando los campos nombre de usuario y contraseña de usuario. |
| Datos entrada| USUARIO Y CONTRASEÑA|
| Mockup|![image](https://user-images.githubusercontent.com/60724823/196994064-d7fa74f0-51b0-4878-9081-ff36b535e058.png)|
| Autor | Andres Avila Fajardo|

***Flujo***

| Acción de los actores|  Sistema|
| --- | --- |
| 1. El usuario ingresa nombre y contraseña.|  2. El sistema comprueba que los datos ingresados por el usuario coincidan con los de la bases de datos |
| |  3. El sistema deja al usuario acceder al perfil. |

**Flujo alterno**

| Flujo alterno |
| --- |
|**Acción 2:** Si el sistema detecta que los usuarios  son incorrectos debe notificarle al usuario que los **datos son incorrectos** y debe regresar al paso 1. |







