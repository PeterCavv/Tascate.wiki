Índice:
1.  [Funcionalidad de Usuario](https://github.com/PeterCavv/Tascate/wiki/Funcionalidad#funcionalidad-de-usuario)
2.  [Funcionalidad de Tascas](https://github.com/PeterCavv/Tascate/wiki/Funcionalidad#funcionalidad-de-las-tascas)
3.  [Funcionalidad de Employees y Managers](https://github.com/PeterCavv/Tascate/wiki/Funcionalidad#funcionalidad-de-employees-y-managers)

***

# Funcionalidad de Usuario

Es posible acceder a la aplicación **_Tascate_** y visionar ciertos datos como las tascas sin necesidad de tener una sesión iniciada. No obstante, es necesario tener una cuenta en la aplicación para poder realizar las siguientes funciones:

* **Realizar una reserva.**
* **Dejar una review a una tasca.**
* **Guardar tascas en favoritos.**
* **Realizar posts.**
* **Dejar likes o comentarios en posts.**
* **Tener contactos.**

> ⚠️ Es importante destacar que solo los usuarios de subtipo Cliente son capaces de dejar reviews, de añadir tascas a favoritos y realizar reservas.

## Creación de un Usuario

A la hora de crear un usuario, se debe elegir el subtipo de usuario que es (Cliente, Tasca, Propietario, Empleado o Encargado), y deberá proporcionar diferente información dependiendo del elegido.

![Sistema_Flujo_Creación_Usuarios](https://github.com/user-attachments/assets/331dda79-80c3-405f-adee-93f07394470b)

### Creación de Customers y Tascas

Para crear un Usuario de tipo _Customer_, simplemente se deberá seleccionar al crear el usuario que se desea ser un consumidor. El usuario deberá proporcionar cierta información para poder continuar con la creación del mismo, como el nombre completo y el correo electrónico. Una vez confirmados estos datos, el usuario deberá confirmar la creación desde su correo electrónico.

Por otro lado, si se selecciona que se desea crear una _Tasca_, se deberá aportar información más específica, como:

* **Nombre del establecimiento.**
* **Dirección del local.**
* **CIF de la empresa.**
* **Nombre del titular.**
* **DNI del titular.**
* **Correo electrónico.**

La demás información (como es el horario, la gestión de los empleados, el menú etc) es posible introducirla una vez ya creada la cuenta.
Al enviar los datos, **deberá esperar confirmación de un administrador que compruebe la veracidad de los datos aportados**. Si da su aprobación, el usuario deberá confirmar por correo electrónico y, la tasca ya se habrá creado junto a la cuenta personal del dueño (subtipo _Owner_). 

### Creación de Employees y Managers

**Los _Usuarios_ de subtipo _Employee_ y _Managers_ solo pueden ser creados por una tasca, siéndoles asignados la misma como local en el que trabajan.**

Una _Tasca_ puede cambiar a un usuario de subtipo _Employee_ a subtipo _Manager_ y viceversa, **siempre y cuando pertenezcan a la tasca.**

> ⚠️ Si un usuario ya existe con el mail que se intenta introducir, no se podrá crear. Eso cuenta para todos menos para las Tascas, que dependerá del CIF.

## Posts

Todos los usuarios son capaces de realizar un post. Estos tienen:

* El ID del usuario que lo creó.
* El **titulo** del post, cuya **longitud debe de ser inferior o igual a 50**.
* El **contenido** del post, cuya **longitud debe de ser inferior o igual a 500**.

Cualquier usuario puede dejar un comentario en el post y/o dar like.

***

# Funcionalidad de las Tascas

Las Tascas son un subtipo de Usuario, por lo que heredan del mismo. Los atributos especiales que tiene un usuario Tasca son los siguientes:

* El ID del Usuario al que pertenece.
* El nombre de la Tasca.
* La hora tanto de apertura como de cierre.
* La capacidad del local. **La capacidad permitida a introducir no puede ser inferior o igual a 0**.
* El menú de bebidas/comidas que ofrece. Este se subirá por el usuario en un formato permitido (PDF) o también crear un documento PDF con un diseño
predeterminado en la misma aplicación.
* La dirección de la tasca.

## Reviews de una Tasca

Una Tasca puede tener opiniones sobre el local de clientes que hayan visitado sus instalaciones. Estas se componen de un cuerpo y de una nota numérica. **La nota debe de estar entre 1 y 5, ambos inclusive. Solo puede existir una review del mismo cliente en la tasca**, pero sí puede ser editada y eliminada por el mismo que la publicó (o por el administrador). La propia Tasca también puede eliminar las reviews que los clientes dejan.

## Tascas Favoritas

Los Clientes pueden guardar sus tascas favoritas para así ser mostradas con mayor prioridad. **Si la tasca es eliminada, el valor de favorito no se eliminará, sino que no le será mostrado al usuario.**

## Reservas

La propia Tasca decide si su local permite reservas o no. Si tiene las reservas activadas, el cliente podrá realizarla mediante la aplicación, rellenando un simple formulario. **Las reservas pueden tener un precio que debe de ser mayor o igual a 0**.

# Funcionalidad de Employees y Managers
