Índice:

1. [Inspiración en Metodología Scrum](https://github.com/PeterCavv/Tascate/wiki/Estructuraci%C3%B3n-del-desarrollo#inspiración-en-metodología-scrum)
2. [Reparto de tareas](https://github.com/PeterCavv/Tascate/wiki/Estructuraci%C3%B3n-del-desarrollo#reparto-de-tareas)
3. [Control de versiones](https://github.com/PeterCavv/Tascate/wiki/Estructuraci%C3%B3n-del-desarrollo#control-de-versiones)

# Inspiración en Metodología Scrum

Este trato con el desarrollo del proyecto y organización entre los desarrolladores del mismo es fuertemente inspirado en la **metodología ágil Scrum** que divide el trabajo en ciclos o "sprints" donde, al final de cada uno, se revisa el trabajo realizado, se reajustan los planes y se pone en valor al cliente.

La estructura del desarrollo de la aplicación se podría reducir a lo siguiente:

| Product owner                    | Scrum Master       | Equipo de desarrollo        |
|----------------------------------|--------------------|-----------------------------|
| @Juan Carlos Fernández Pellicer  | [@Pedro Abad García](https://github.com/PeterCavv)                   | [@Pedro Abad García](https://github.com/PeterCavv)          |
|                                  |                    | [@María Martínez Ros](https://github.com/MariaMartinezRos)                            |
|                                  |                    | [@Miguel Ángel Navarro Liron](https://github.com/Snippyyy)                            |

# Reparto de tareas

Se ha de utilizar la aplicación **_Trello_**, donde se crearán las tareas y serán asignadas a cada uno de los miembros del equipo de desarrollo. Se irán creando tareas dependiendo de las necesidades del desarrollo en el momento, haciendo así un avance más estructurado y eficiente.

## Tareas

**Todas las tareas tendrán una fecha estimada de fin**. A no ser que sea una tarea que requiera más tiempo, cada una tendrá como margen para ser realizada una semana. Cada semana se tendrá una reunión para ponernos al tanto del desarrollo y seguir con el mismo, añadiendo nuevas tareas para continuar la creación de la aplicación.

Los estados de las tareas serán los siguientes:

* **Pendiente**: Aquellas que aún no han empezado a ser desarrolladas.
* **En proceso**: Las tareas en las que se están trabajando actualmente.
* **En espera**: Las que han sido pausadas por algún motivo.
* **Finalizadas**: Tareas que ya fueron terminadas.
* **Denegadas**: Aquellas que, ya sea por cambios en el desarrollo o en la lógica de la aplicación, ya no es necesaria realizar.

Cada tarea será creada siguiendo esta estructuración:

* La tarea debe de contener en el nombre de la misma **[TASCATE]**.
* Un guion y un número que refleje el número de la tarea.
* Título que describa brevemente la tarea.

_Por ejemplo: [TASCATE] - 01 Creación de Base de Datos_

# Control de versiones

El proyecto será desarrollado y subido a GitHub y seguirá la siguiente estructuración:

* **Cada tarea tendrá su propia rama.**
* El nombre de la rama debe de ser el nombre de la aplicación y el número de la tarea. _Por ejemplo: TASCATE-01_.

Las ramas requerirán de revisión antes de poder ser hacer merge a la rama principal. Además, deberán pasar los checks necesarios. **Las ramas solo serán subidas en el caso de que todo esté bien y la tarea se haya completado**. **El nombre del pull request que se haga de la rama al main debe de contener el nombre completo de la tarea.**

# Uso de los principios DRY y SOLID