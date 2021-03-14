# Fragmentos relevantes de la consigna

> El mecanismo de registración de los postores se realiza en dos etapas, la primera donde el postor ingresa sus datos, estos datos son verificados por la empresa de subastas y si lo acepta, le envía un mail informándole que debe ingresar a la app y completar el registro en este paso es cuando el usuario genera su clave personal.   
>
> Cuando la empresa registra a un usuario le asigna una categoría de acuerdo con la investigación realizada para autorizarlo. Las categorías son común, especial, plata, oro y platino, esta categoría determina en que subastas puede participar.

# Pasos

1. Ingreso de datos
    Desde la **pantalla** de "ingreso de datos" vamos a solicitar:
        - Nombre(s)
        - Apellido(s)
        - DNI (Único, no puede repetirse con el de otro usuario)
        - Mail de contacto (Único, no puede repetirse con el de otro usuario)

    Con esta información, se manda un **request** al backend para registrar la creación del usuario.
2. Validación de datos y confirmación al usuario
    No nos preocupa el proceso de validación del usuario. Sin embargo, cuando lo aceptan, se envía un mail al *mail de contacto* con un código para pasar al paso siguiente.
3. Creación de una contraseña
    El usuario tiene su código y vuelve a la app. En la pantalla de Crear una cuenta muestra la opción de "ya tengo mi código", y al hacer click nos lleva a una nueva pantalla. *Esto puede ser también en la pantalla de login, con la opción "Entrar por primera vez"*.
    Se pedirá el DNI y el código. Cuando se valide la validez de los datos, se pedirá al usuario una contraseña para su cuenta. 
    Cuando se confirme el cambio de contraseña, se iniciará sesión automáticamente y lo llevaremos al Home de nuestra aplicación.

### Pantallas
1. Form para pedir datos por primera vez
2. Pantalla para pedir código y DNI ("Ingresar por primera vez" o "Ya tengo mi código")

### Backend
1. POST `/users` para registrar al usuario. Responde un 201 (Accepted) En caso de recibir correctamente el request.
2. POST `/users/:id/validate` para validar el combo DNI+Código Responde 200 en caso de estar bién, 404 si no encuentra el id y 403 si no coincide el dni con el código
3. PUT `/users/:id` para actualizar información (En este caso la contraseña). 

#### Requisitos adicionales 
1. Mail cuando se acepta a un usuario con el código para crear contraseña

### Diagrama de sequencia

![Diagrama de secuencia - Crear cuenta](https://github.com/Fgeorgescu/uade-app-distribuidas-tpo/blob/master/documentation/assets/crear-cuenta.png)
