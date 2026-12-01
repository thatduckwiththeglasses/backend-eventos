# --- Sistema de reserva de eventos: ---

# Descripcion:
Simple sistema de reserva de diversos eventos

Se puede
    crear un evento, ver los eventos, actualizar un evento y eliminar un evento, crear un usuario, reservar un evento, consultar sesión del usuario y cerrar sesión



# Instrucciones:

## 1.Como instalar (en Visual Studio Code):
    se deben instalar las sig. dependencias
        -   1. dotenv:
                'npm install dotenv'
        -   2. Node.js:
                'npm install node'
        -   3.express:
                'npm install express'
        -   4.mongoose:
                'npm install mongoose'
        -   5.mongoose-paginate-v2:
                'npm install mongoose-paginate-v2'
        -   6.Bcrypt:
                'npm install bcrypt'
        -   7.JWT:
                'npm install jsonwebtoken'
        -   8.Cookie Parser:
                'npm install cookie-parser'
        -   9.Passport:
                'npm install passport'
                'npm install passport-local'
                'npm install passport-jwt'


## 2.Como ejecutar (en VSC):
    por ahora se debe ejecutar con el sig. comando
        'npm run dev'

## 3 Variables de entorno:
    hay 5 
    - PORT siendo la variable que indica que puerto se utilizara para el servidor 
    - NODE_ENV que define el tipo de entrono al ejecutar el servidor 
    - MONGO_URI contraseña para acceder a la base de datos en MongoDB (Obligatorio)
    - JWT_SECRET firma secreta para generacion de tokens de usuario
    - JWT_EXPIRES_IN tiempo que tarda en expirar el token creado
    
    Existe un archivo de ejemplo

# Descripcion de recursos:

##    1.Events:
        id: valor irrepetible para identificar los eventos; tipo int
        title: titulo del evento; tipo string
        description: descripcion del evento; tipo string
        duration: tiempo que dura el evento (en horas); tipo int
        price: precio del evento; tipo int
        capacity: Capacidad del evento; tipo int
        reserved: reservas acumuladas del evento; tipo int; no es requerido para crear servicios
        available: disponibilidad del evento; tipo boolean

##  2.Users:
        first_name: Nombre del usuario; tipo string
        last_name: Apellido del usuario; tipo string
        email: direccion de correo del usuario; tipo string
        password: contraseña que utilizara el usuario para acceder; tipo string

# Matriz de permisos
| Acción | user | organizer | admin |
| ------:|:----:|:---------:| -----:|
|Consultar eventos publicados |	✅ |	✅ |	✅ |
|Crear eventos |	❌ |	✅ |	✅ |
|Modificar/cancelar eventos propios |	❌ |	✅ |	✅ |
|Modificar cualquier evento |	❌ |	❌ |	✅ |
|Ver todos los usuarios |	❌ |	❌ |	✅ |

# Prueba de Usuarios

![Muestra de un usuario ya registrado cuya respuesta no muestra su contraseña](./example/userexamplenopass.png)
![Muestra de un usuario ya registrado en la base de datos con su contraseña hasheada](./example/userexample.png)
![Muestra de una cookie de un usuario ya logeado](./example/usercookieexample.png)
![Muestra de un caso de error donde se intenta acceder a una sesion abierta sin una cookie correspondiente](./example/nocookieexample.png)

    