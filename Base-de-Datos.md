Índice:

1. [Entidad Relación de la BDD](https://github.com/PeterCavv/Tascate/wiki/Base-de-Datos#modelo-entidad-relación-de-la-base-de-datos)
2. [Relacional de la BDD](https://github.com/PeterCavv/Tascate/wiki/Base-de-Datos#modelo-relacional-de-la-base-de-datos)

***

# Modelo Entidad Relación de la Base de Datos

![ER_TFG_4 drawio](https://github.com/user-attachments/assets/6e32c00c-1e3c-42d2-8fa6-e273d666e3f3)

## Explicación del Modelo ER

En la aplicación existen usuarios que tienen:

* Nombre del usuario.
* Email.
* Contraseña.
* Avatar

Un Usuario **puede o no ser premium**. Además, pueden tener amistad con otros usuarios. **La amistad entre usuarios tiene estados** (si está **aceptada**, **pendiente** o **bloqueada**).

Un usuario debe de ser obligatoriamente uno de los siguientes subtipos:

* **_Dueño_**: El dueño de una tasca. **Pueden tener más de una tasca**.
* **_Empleado_**: Empleado de una tasca.
* **_Encargado_**: Empleado de una tasca que supervisa a los demás empleados.
* **_Cliente_**: Tipo de usuario que consume. **Puede realizar reservas en las tascas y escribir reviews en las mismas**.
* **_Tasca_**: Entidad representante del local. Pertenece a los subtipos ya que sigue la misma funcionalidad que un usuario, como puede ser iniciar
sesión, publicar posts, además de los campos y funcionalidades únicas de la tasca.

Una Tasca tiene los siguientes atributos:

* Nombre de la tasca.
* Ubicación de la tasca.
* Horario de Apertura y Cierre.
* El Aforo máximo.
* El menú del local.

**Una tasca puede tener reservas de muchos clientes**. Una tasca **tiene uno o varios dueños**, pero como mínimo debe de tener uno. En una tasca trabajan empleados y un encargado.

Tanto los **Usuarios** como las **Tascas** son **Publicadores**. **Un publicador** tiene su ID y **pueden publicar Posts**. Los Posts tienen los siguientes atributos:

* _**Titulo del Post**_.
* _**Contenido del Post**_.
* _**Comentarios**_. Todos los publicadores pueden añadir comentarios.
* _**La Fecha de Publicación del Post**_.
* _**Likes**_. Un like tiene la fecha de cuando se dio y quién fue.

# Modelo Relacional de la Base de Datos

![RELACIONAL_TFG_4](https://github.com/user-attachments/assets/802bfdd4-a19d-4f13-a5f6-276d0167bd49)




