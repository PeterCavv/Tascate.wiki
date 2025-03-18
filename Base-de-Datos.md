# Modelo Entidad Relación de la Base de Datos

![ER_TFG_2 drawio](https://github.com/user-attachments/assets/cb80dd77-9a3d-458a-b4f4-ed246154300f)

## Explicación del Modelo ER

En la aplicación existen usuarios que tienen:

* Nombre del usuario.
* Email.
* Contraseña.

Un Usuario puede o no ser premium. Además, pueden tener amistad con otros usuarios. La amistad entre usuarios tiene estados (si está aceptada, pendiente o bloqueada).

Un usuario debe de ser obligatoriamente uno de los siguientes subtipos:

* **_Dueño_**: El dueño de una tasca. **Pueden tener más de una tasca**.
* **_Empleado_**: Empleado de una tasca.
* **_Encargado_**: Empleado de una tasca que supervisa a los demás empleados.
* **_Cliente_**: Tipo de usuario que consume. **Puede realizar reservas en las tascas y escribir reviews en las mismas**.
