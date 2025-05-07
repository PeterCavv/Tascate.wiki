# Actas de Reuniones

Aquí se registran todas las reuniones realizadas por el equipo:

<details>
  <summary><b>📅 Reunión 14 de Abril de 2025</b></summary>
  <br />
  
## Acta de Reunión 14/04/2025

### Asistentes a la reunión:

| Asistente                  | Confirmación asistencia                       |
|----------------------------|-----------------------------------------------|
| [@Pedro Abad García](https://github.com/PeterCavv)        | ✅ He asistido|
| [@Miguel Ángel Navarro Liron](https://github.com/Snippyyy)| ✅ He asistido|
| [@María Martínez Ros](https://github.com/MariaMartinezRos)| ✅ He asistido|

### Temas tratados

Se han realizado todas las tareas marcadas para la fecha acordada.

Es necesario una investigación más profunda sobre el funcionamiento de **Vue** con **Laravel** en una misma aplicación para así evitarnos tener que separar el desarrollo en dos, lo que llevaría más tiempo y más confusión al tratarse de un equipo pequeño.

Se da comienzo a la creación de los **_CRUD_** necesarios, teniendo en cuenta que estos a futuro pueden ser modificados, ya sea por eliminación, cambio o adición de nuevas funcionalidades.

Los test que se acordaron realizar para el día en el que se celebra esta reunión no están finalizados, además de que aún presentan fallos. Se ha decidido que se alargará el proceso de estos hasta la siguiente reunión.

### Tareas asignadas

Con esto, se da paso a la creación y a la asignación de tareas con la siguiente estructura:

| Tarea a realizar           | Asignación |
|----------------------------|------------|
| [[TASCATE] - 11 CRUD de Usuarios](https://trello.com/c/Kk7dTnLK/14-tascate-11-crud-de-usuarios)| [@Miguel Ángel Navarro Liron](https://github.com/Snippyyy) |
| [[TASCATE] - 12 CRUD de Posts](https://trello.com/c/jYkrTdsG/15-tascate-12-crud-de-posts)| [@María Martínez Ros](https://github.com/MariaMartinezRos) |
| [[TASCATE] - 13 CRUD de Tascas](https://trello.com/c/WnFbSvob/16-tascate-13-crud-de-tasca)|  [@Pedro Abad García](https://github.com/PeterCavv)  |

</details>

<details>
  <summary><b>📅 Reunión 28 de Abril de 2025</b></summary>
  <br />

## Acta de Reunión 28/04/2025

### Asistentes a la reunión:

| Asistente                  | Confirmación asistencia                       |
|----------------------------|-----------------------------------------------|
| [@Pedro Abad García](https://github.com/PeterCavv)        | ✅ He asistido|
| [@Miguel Ángel Navarro Liron](https://github.com/Snippyyy)| ✅ He asistido|
| [@María Martínez Ros](https://github.com/MariaMartinezRos)| ✅ He asistido|

### Temas tratados

Tras la realización del CRUD de Tascas, se ha llegado a la conclusión de una adición útil: la posibilidad de que un usuario sea capaz de guardar sus tascas favoritas, por lo que se ha creado una nueva tabla en la base de datos para reflejar esta relación N:N.

También se ha completado la documentación sobre el diseño de la interfaz de la aplicación y la creación tanto del logo como del nombre.

El CRUD de Usuarios aún queda por completarlo, y se ha añadido la autenticación de los usuarios al mismo. Además, los test también siguen sin funcionar completamente. Se dejará para la siguiente reunión.

Se llega a la conclusión de que esta semana se la dedicará a terminar tareas pendientes, documentación de la aplicación y a continuar con la investigación y formación de Vue.

### Tareas asignadas

Las tareas a realizar serán tareas anteriores:

| Tarea a realizar           | Asignación |
|----------------------------|------------|
| [[TASCATE] - 05 Test de Conexión con BDD](https://trello.com/c/ylCcfNj7/7-tascate-05-test-de-conexi%C3%B3n-bdd)| [@Miguel Ángel Navarro Liron](https://github.com/Snippyyy) |
| [[TASCATE] - 11 CRUD de Usuarios](https://trello.com/c/Kk7dTnLK/14-tascate-11-crud-de-usuarios)| [@Miguel Ángel Navarro Liron](https://github.com/Snippyyy) |
| [[DOC] - 01 Documentación de UI](https://trello.com/c/gzxOn3pH/17-doc-01-documentaci%C3%B3n-de-ui)| [@María Martínez Ros](https://github.com/MariaMartinezRos) |
| [[DOC] - 02 Documentación de la Aplicación](https://trello.com/c/EHgV4hID/29-doc-02-documentaci%C3%B3n-de-la-aplicaci%C3%B3n) |  [@Pedro Abad García](https://github.com/PeterCavv)  |

</details>

<details>
  <summary><b>📅 Reunión 5 de Mayo de 2025</b></summary>
  <br />

## Acta de Reunión 05/05/2025

### Asistentes a la reunión:

| Asistente                  | Confirmación asistencia                       |
|----------------------------|-----------------------------------------------|
| [@Pedro Abad García](https://github.com/PeterCavv)        | ✅ He asistido|
| [@Miguel Ángel Navarro Liron](https://github.com/Snippyyy)| ✅ He asistido|
| [@María Martínez Ros](https://github.com/MariaMartinezRos)| ✅ He asistido|

### Temas tratados

Tras la finalización de los **_CRUD_**, se dará comienzo a la implementación de diversos servicios como el envío de emails para confirmación de creación de usuarios o para confirmar la reserva que se ha realizado en una de las tascas, además de la implementación de los roles y permisos de los distintos tipos de usuarios.

Se queda en claro que: 

* Una tasca debe de crear a sus propios empleados, por lo que **es capaz de crear usuarios pero solo de tipo Employee y Manager**.
* Un administrador es capaz de obtener todo tipo de información, hasta los elementos eliminados de cada modelo, además de poder modificar y/o eliminar lo que sea conveniente. 
* Nuestra aplicación funciona como una SPA (Single Page Aplication), por lo que solo dispone de un archivo `html`(en este caso se llama `app.blade.php` donde se cargará todos los archivos `.vue`.
* Las rutas del frontend funcionan con **VueRouter**.
* Los archivos javascript que conectan con la API serán servicios (**services**) y tendrán un formato como el siguiente: `UserService.js`.
* La lógica de las vistas se separarán en archivos javascript llamados **composables**, cuyo nombre seguirá la siguiente lógica: `useLogin.js`.

### Tareas asignadas

Con esto, se da paso a la creación y a la asignación de tareas con la siguiente estructura:

| Tarea a realizar           | Asignación |
|----------------------------|------------|
| [[TASCATE] - 14 Services y Composables de Vue](https://trello.com/c/esYLUmDK/20-tascate-14-services-y-composables-de-vue)| [@Pedro Abad García](https://github.com/PeterCavv)  | 
| [[TASCATE] - 16 Implementación de Email](https://trello.com/c/taO9aDf9/23-tascate-16-implementaci%C3%B3n-de-email) | [@Pedro Abad García](https://github.com/PeterCavv) |
| [[TASCATE] - 17 Implementación de Autenticación](https://trello.com/c/6RxelaJJ/24-tascate-17-implementaci%C3%B3n-de-autenticaci%C3%B3n) | [@Miguel Ángel Navarro Liron](https://github.com/Snippyyy) |
| [[TASCATE] - 18 Roles/Permisos](https://trello.com/c/CwcWNVfv/25-tascate-18-roles-permisos) | [@Miguel Ángel Navarro Liron](https://github.com/Snippyyy) |
| [[TASCATE] - 19 Vista de Inicio de Sesión](https://trello.com/c/mEeucCdp/26-tascate-19-vista-de-inicio-de-sesi%C3%B3n) | [@María Martínez Ros](https://github.com/MariaMartinezRos) |
| [[TASCATE] -  20 Creación del Nav, VueRouter y Traducciones con i18n](https://trello.com/c/5WRsOuqc/27-tascate-20-creaci%C3%B3n-del-nav-vuerouter-y-traducciones-con-i18n) | [@Pedro Abad García](https://github.com/PeterCavv)  | 

</details>

<details>
  <summary><b>📅 Reunión 12 de Mayo de 2025</b></summary>
  <br />
</details>