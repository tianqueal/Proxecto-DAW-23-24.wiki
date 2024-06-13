# Documentación parcial sobre la configuración del proyecto

## Índice
1. [Introducción](#introducción)
2. [Tecnologías utilizadas](#tecnologías-utilizadas)
3. [Laravel](#laravel)
   - [¿Cómo está configurada la API?](#cómo-está-configurada-la-api)
   - [Clientes](#clientes)
   - [Rutas](#rutas)
   - [Controladores](#controladores)
   - [Migraciones y Seeders](#migraciones-y-seeders)
   - [Mail](#mail)
   - [Políticas](#políticas)
   - [Internacionalización](#internacionalización)
   - [Middlewares](#middlewares)
   - [Pruebas](#pruebas)
4. [Front-end](#front-end)
   - [ReactJS](#reactjs)
   - [React Router DOM](#react-router-dom)
   - [Editorjs](#editorjs)
   - [TailwindCSS](#tailwindcss)
5. [Cliente Discord](#cliente-discord)
   - [¿Qué funciones tiene el bot?](#qué-funciones-tiene-el-bot)
   - [Pruebas antes del desarrollo](#pruebas-antes-del-desarrollo)
   - [Comandos](#comandos)

# Introducción

En este documento se intentará describir de manera muy resumida como se ha implementado cada tecnología en las funciones de la aplicación.

Adicionalmente, todos los comandos utilizados para crear el front-end como el back-end se encuentran en [Comandos](./ES_COMMANDS).

# Tecnologías utilizadas

**Backend**:
  - Framework Laravel 10:
      - PHP 8.2
      - Eloquent ORM
      - API RESTful
      - Sanctum Auth
      - Programación Orientada a Objetos
      - Patrón de diseño Modelo-Vista-Controlador
      - PHPUnit
  - SGBD:
      - MariaDB 10.11
      - SQLite (para testing)
  - Node.js 20 LTS:
      - Express.js 4.19
      - Discord.js v14.14.1

**Frontend**:
  - JavaScript (ES11):
      - React 18.2
      - React Router DOM v6
      - Editor.js 
      - Axios HTTP
      - SWR
      - Patrónes de diseño: Singleton, Context API, Custom Hook, Lazy Loading
  - TailwindCSS
  - React Toastify
  - Framer Motion
  - Vitest

**Despliegue Cloud Run**

Servicio de artefactos en la nube de Google.

 - Servidor web Apache para la API
 - Servidor web Nginx (Alpine) para el cliente Frontend

# Laravel

## ¿Cómo está configurada la API?

La API ha sido construida en Laravel, siguiendo la típica estructura Modelo-Controlador.
Para el servidor SMTP, se ha usado Mailtrap, por lo que en un entorno de despliege, posiblemente no funcione correctamente.
Es importante recordar que los recursos y ficheros de Laravel se han creado mediante Artisan, siguiendo las convenciones de nomenclatura.

El acceso mediante otro cliente distinto al Front-end, necesita declarar el Header 'Accept' en 'application/json' para indicar a Laravel el formato correcto para acceder 
a los recursos.

Por ejemplo:

```bash
curl --location '{API_URL}/api/v1/' \
--header 'Accept: application/json' \
```

Las peticiones de controlan mediante Middlewares. Ejemplos son CORS, y i18n (Internacionalizacion).

Los ficheros de configuración ``config/*`` y ``.env`` son lugares importantes donde cambiar parámetros si se quiere cambiar el entorno de la API.
- ``conf/app.php``: Aquí se encuentran datos como la localización, zona horaria, fichero env por defecto, etc.
- ``config/default_roles.php``: Se encuentran los roles predeterminados de la aplicación.
- ``.env``: Nombre de la app, credenciales del SGBD, servidores SMTP, Redis, Vite plugin, etc.

### Acceso público

El Middleware que controla los accesos públicos se encuentra en la ruta ``app/Http/Middleware/PublicCors.php``
Se permite el acceso desde cualquier origen.

### Acceso autenticado

El Middleware que controla los accesos de autenticación se encuentra en la ruta ``app/Http/Middleware/Cors.php``
Solo se accede desde el origen especificado (CLIENT_URL) en el fichero .env

## Clientes

En la actual versión del proyecto, se han desarrollado dos clientes que permiten interactuar con la API, cada uno con sus funcionalidades únicas o características comunes.

En la siguiente tabla se puede ver reflejado los clientes y las posibilidades de acceso a funcionalidades, o puede ser visto como un posible ***Roadmap*** de futuras mejoras.

| Funcionalidad | Cliente HTTP | Cliente Frontend web | Cliente Discord API |
| --------------|--------------|----------------------|---------------------|
| Obtener datos de la ruta raíz de la API | ✅ | ❌ | ✅ |
| Listar las notas de la comunidad | ✅ | ✅ | ✅ |
| Filtrar notas de la comunidad por contenido y temas | ✅ | ✅ | ✅ |
| Filtrar notas de la comunidad por identificador de usuario o nombre de usuario | ✅ | ❌ | ➖ (solo por username) |
| Mostrar una nota de la comunidad por identificador | ✅ | ✅ | ✅ |
| Listar los temas disponibles | ✅ | ✅ | ✅ |
| Filtrar los temas disponibles por nombre | ✅ | ✅ | ✅ |
| Mostrar un tema por identificador | ✅ | ❌ | ❌ |
| Registrarse; iniciar y cerrar sesión; y verificar la cuenta en la plataforma | ✅ | ✅ | ❌ |
| Solicitar reenviar el correo de verificación | ✅ | ✅ | ❌ |
| Listar las notas del usuario autenticado | ✅ | ✅ | ❌ |
| Filtrar las notas del usuario autenticado por contenido y temas | ✅ | ✅ | ❌ |
| Crear, leer, actualizar y eliminar las notas del usuario autenticado | ✅ | ✅ | ❌ |
| Listar las notas eliminadas del usuario autenticado | ✅ | ❌ | ❌ |
| Restaurar una nota eliminada del usuario autenticado | ✅ | ❌ | ❌ |
| Eliminar permanentemente una nota eliminada del usuario autenticado | ✅ | ❌ | ❌ |
| Restaurar una nota eliminada del usuario autenticado | ✅ | ❌ | ❌ |
| Listar los temas de una nota del usuario autenticado | ✅ | ✅ | ❌ |
| Sincronizar los temas de una nota del usuario autenticado | ✅ | ✅ | ❌ |
| Publicar una nota del usuario autenticado en la comunidad | ✅ | ✅ | ❌ |
| Despublicar una nota del usuario autenticado en la comunidad | ✅ | ✅ | ❌ |
| Mostrar la información del usuario autenticado | ✅ | ✅ | ❌ |
| Cerrar la sesión del usuario autenticado en otros dispositivos | ✅ | ✅ | ❌ |
| Listar todos los usuarios como usuario administrador | ✅ | ✅ | ❌ |
| Crear, leer, actualizar y eliminar usuarios como usuario administrador | ✅ | ✅ | ❌ |
| Leer, actualizar y eliminar el estado de una nota en la comunidad como usuario administrador | ✅ | ✅ | ❌ |
| Crear, leer, actualizar y eliminar temas como usuario administrador | ✅ | ➖ (solo leer y eliminar) | ❌ |
| Listar todos los roles como usuario administrador | ✅ | ❌ | ❌ |
| Crear, leer, actualizar y eliminar roles como usuario administrador | ✅ | ❌ | ❌ |
| Listar las estadísticas de la aplicación | ✅ | ✅ | ❌ |

## Rutas

Las rutas están definidas en ``routes/api.php``
En ese fichero es posible agregar nuevos endpoints de la API para nuevas funcionalidades

Laravel no tiene una integración nativa con los filtros por parámetros, aunque existen diferentes librerías que facilitan su integración.
Para agregar nuevos filtros a la API, pueden incluirse en el directorio ``app/Filters``. Al no ser un estándar, se han seguido recomendaciones de la comunidad.

### Ejemplo rutas de acceso público

| Método | URI | Descripción |
|---------|-----|-------------|
| ``GET`` | ``api/v1/public/communityNotes`` | Obtiene las notas públicas de forma descendente usando paginación |
| ``GET`` | ``api/v1/public/communityNotes/{noteId}`` | Obtiene el contenido completo de la nota pública |
| ``GET`` | ``api/v1/public/communityNotes?topicId[]={topicId}`` ``api/v1/communityNotes?topicId[]={topicId}&topicId[]={topicId}&...`` | Filtra las notas por temas (no excluyentes) |
| ``GET`` | ``api/v1/public/communityNotes?userId={userId}`` | Filtra las notas por autor |

### Ejemplo rutas de autenticación

> Advertencia: Cors Middleware comentado (desabilitado) en el código fuente

Algunas de las rutas que requieren estar en el origen solicitado:

| Método | URI | Descripción |
|---------|-----|-------------|
| ``POST`` | ``api/v1/login`` | Permite iniciar sesión en la aplicación. Se devuelve el token de acceso e información del usuario identificado |
| ``POST`` | ``api/v1/register`` | Permite registrarse en la aplicación. Devuelve el token de acceso |
| ``GET`` | ``api/v1/email`` | Permite registrarse en la aplicación. Devuelve el token de acceso |

Ejemplo para autenticarse:

```bash
curl --location '{API_URL}/api/v1/login' \
--header 'Accept: application/json' \
--header 'Accept-Language: es' \
--header 'Content-Type: application/json' \
--data '{
    "email_or_username": "admin",
    "password": "Abcd12345$"
--header 'Cookie: XSRF- ... ' \
}'
```

### Resumen rutas API v1

| Método  | URI                                   | Nivel de acceso | Descripción |
|---------|---------------------------------------|-----------------|-------------|
| `GET`   | `sanctum/csrf-cookie`                 | All             | Obtener la Cookie XSRF-TOKEN, que es necesaria para manejar la protección contra CSRF (Cross-Site Request Forgery) |
| `GET`   | `api/v1`                              | All             | Página de bienvenida con información básica de la API. |
| `GET`   | `api/v1/public/test`                  | All             | Prueba de acceso público. |
| `GET`   | `api/v1/public/communityNotes`        | All             | Listar notas de la comunidad. |
| `GET`   | `api/v1/public/communityNotes/{id}`   | All             | Mostrar una nota específica de la comunidad. |
| `POST`  | `api/v1/register`                     | Guest           | Registro de un nuevo usuario. |
| `POST`  | `api/v1/login`                        | Guest           | Inicio de sesión para usuarios. |
| `GET`   | `api/v1/topics`                       | All             | Listar temas disponibles. |
| `GET`   | `api/v1/topics/{id}`                  | All             | Mostrar un tema específico. |
| `GET`   | `api/v1/auth/test`                    | User            | Prueba de acceso autenticado. |
| `POST`  | `api/v1/logout`                       | User            | Cerrar sesión del usuario autenticado. |
| `GET`   | `api/v1/email/resend`                 | User            | Reenviar correo de verificación. |
| `GET`   | `api/v1/notes/trashed`                | User            | Listar notas eliminadas (en papelera). |
| `GET`   | `api/v1/notes/trashed/{trashedNote}`  | User            | Mostrar una nota eliminada específica. |
| `DELETE`| `api/v1/notes/{trashedNote}/force`    | User            | Eliminar permanentemente una nota. |
| `POST`  | `api/v1/notes/{trashedNote}/restore`  | User            | Restaurar una nota eliminada. |
| `GET`   | `api/v1/notes`                        | User            | Listar todas las notas del usuario. |
| `POST`  | `api/v1/notes`                        | User            | Crear una nueva nota. |
| `GET`   | `api/v1/notes/{id}`                   | User            | Mostrar una nota específica. |
| `PUT`   | `api/v1/notes/{id}`                   | User            | Actualizar una nota específica. |
| `DELETE`| `api/v1/notes/{id}`                   | User            | Eliminar una nota específica. |
| `GET`   | `api/v1/notes/{note}/topics`          | User            | Listar temas de una nota específica. |
| `POST`  | `api/v1/notes/{note}/topics`          | User            | Añadir temas a una nota. |
| `PUT`   | `api/v1/notes/{note}/topics`          | User            | Actualizar temas de una nota. |
| `DELETE`| `api/v1/notes/{note}/topics`          | User            | Eliminar temas de una nota. |
| `GET`   | `api/v1/user`                         | User            | Mostrar información del usuario autenticado. |
| `PATCH` | `api/v1/user`                         | User            | Actualizar información del usuario autenticado. |
| `DELETE`| `api/v1/user`                         | User            | Eliminar cuenta del usuario autenticado. |
| `POST`  | `api/v1/user/logout-other-devices`    | User            | Cerrar sesión en otros dispositivos. |
| `GET`   | `api/v1/verified/test`                | User (Verified) | Prueba de acceso para usuarios con email verificado. |
| `POST`  | `api/v1/notes/{note}/publish`         | User (Verified) | Publicar una nota. |
| `POST`  | `api/v1/notes/{note}/unpublish`       | User (Verified) | Despublicar una nota. |
| `GET`   | `api/v1/admin/test`                   | Admin           | Prueba de acceso para administradores. |
| `GET`   | `api/v1/admin/users`                  | Admin           | Listar todos los usuarios. |
| `GET`   | `api/v1/admin/users/{id}`             | Admin           | Mostrar un usuario específico. |
| `PUT`   | `api/v1/admin/users/{id}`             | Admin           | Actualizar un usuario específico. |
| `DELETE`| `api/v1/admin/users/{id}`             | Admin           | Eliminar un usuario específico. |
| `GET`   | `api/v1/admin/notes`                  | Admin           | Listar todas las notas que sean públicas. |
| `GET`   | `api/v1/admin/notes/{id}`             | Admin           | Mostrar una nota pública específica. |
| `PUT`   | `api/v1/admin/notes/{id}`             | Admin           | Actualizar el estado de una nota pública específica. |
| `DELETE`| `api/v1/admin/notes/{id}`             | Admin           | Eliminar una nota pública específica. |
| `GET`   | `api/v1/admin/topics`                 | Admin           | Listar todos los temas. |
| `GET`   | `api/v1/admin/topics/{id}`            | Admin           | Mostrar un tema específico. |
| `POST`  | `api/v1/admin/topics`                 | Admin           | Crear un nuevo tema. |
| `PUT`   | `api/v1/admin/topics/{id}`            | Admin           | Actualizar un tema específico. |
| `DELETE`| `api/v1/admin/topics/{id}`            | Admin           | Eliminar un tema específico. |
| `GET`   | `api/v1/admin/roles`                  | Admin           | Listar todos los roles. |
| `GET`   | `api/v1/admin/roles/{id}`             | Admin           | Mostrar un rol específico. |
| `POST`  | `api/v1/admin/roles`                  | Admin           | Crear un nuevo rol. |
| `PUT`   | `api/v1/admin/roles/{id}`             | Admin           | Actualizar un rol específico. |
| `DELETE`| `api/v1/admin/roles/{id}`             | Admin           | Eliminar un rol específico. |
| `GET`   | `api/v1/admin/stats`                  | Admin           | Obtener las principales estadísticas de la aplicación |

## Controladores

Cada modelo está asociado por defecto a un controlador, y tener más de uno es normal dependiendo del tipo de proyecto. Además, las convenciones recomiendan encargar a un controlador a una funcionalidad en
concreto. Asi que si es posible separar lógica, mejor es hacerlo.

## Migraciones y Seeders

Siguiendo las convenciones de Laravel, todos los cambios sobre el SGBD deben generarse mediante migraciones ``database/migrations``. Esto permite almacenar los cambios y revertirlos con total control. 
Para este proyecto ya se tenía en mente la estructura de la base de datos, por lo que solo existe una migración registrada.

Además de las migraciones, para hacer mockups en desarrollo, se han usado Seeders y Factories, los cuales son clases que ayudan a generar datos ficticios sobre las tablas para pruebas. Estos se encuentran en ``database/factories``, ``database/seeders``.

## Mail

Es uno de mis módulos favoritos de la API. La funcionalidad principal de implementar esto en el proyecto, es permitir a un usuario registrado en la plataforma verificar su cuenta para desbloquear nuevas funciones en la aplicación (en esta versión, publicar una nota en la comunidad).

Laravel intrega por defecto métodos que facilitan el envio de correos a través de plantillas Blade. Aunque naturalmente en el Framework, esta función es pensada para usarse en un monolito (todo sobre el mismo marco de trabajo), es posible adaptarlo a funcionalidades API.

En el desarrollo, se ha usado un SMTP de prueba (Mailtrap). Durante la fase de despliegue se cuenta con un hosting que permite el envío limitado de correos. Cabe recalcar que es **limitado** y en sus políticas lo dejan en claro.


<img width="400px" alt="Mail from MailTrap" src="https://github.com/tianqueal/Proxecto-DAW-23-24/assets/132884719/c1d6b05a-a4d8-4852-a27a-01fab06fa912">


Ejemplo de lo que debería llegar mediante un correo temporal, idioma ES:

<img width="854" alt="Captura de pantalla 2024-05-20 a las 18 54 15" src="https://github.com/tianqueal/Proxecto-DAW-Borrador/assets/132884719/8ad11989-8d2f-4de0-b2b5-bba594cbbd93">

## Políticas

Cada acción sobre un recurso de controla mediante políticas. Por ejemplo, al momento de actualizar una nota, se comprueba que el usuario sea propietario del recurso y si es así, continúa con la operación.
Las políticas se definen en la ruta ``app/Policies``.

## Internacionalización

Tambien conocido como ***i18n***.
Los ficheros en la ruta ``resources/lang`` sirven para devolver respuestas i18n según el parámetro ``Accept-Language`` de una petición a la API.
Se ha seguido la normativa ISO 639-1 para los códigos de los idiomas.

Un ejemplo de uso de i18n sería el siguiente:

```bash
curl --location '{API_URL}/api/v1/public/test' \
--header 'Accept: application/json' \
--header 'Accept-Language: es' \
```

En este caso se está solicitando que los recursos sean devueltos en Español.

Por el momento, solo se han traducido 2 idiomas (en, es). Para continuar con la internacionalización, es necesario traducir los ficheros de ``resources/lang/{LANGUAGE}`` a otros idiomas. Laravel acepta ficheros JSON o PHP para la localización (prioriza ficheros PHP si hay conflicto).

Para autorizar nuevos lenguages en la API, se necesita modificar el array ``allowed`` en ``config/locales.php``.

## Middlewares

Como fue mencionado, las rutas están bajo middlewares que filtran el tráfico hacia la API.
Estos se pueden visualizar en ``app/Http/Middleware``

Algunos interesantes de mencionar pueden ser:
- CheckRole: verifica si el usuario tiene el rol solicitado, en caso contrario, se deniega la solicitud
- EnsureEmailIsVerified: verifica si un usuario tiene verificado su correo electrónico antes de publicar una nota
- PublicCors y Cors: Verifican si el tráfico de origen está autorizado
- SetLocale: Aplica i18n para las respuestas

## Pruebas

Se han programado pruebas de funcionalidad gracias a que Laravel introduce PHPUnit nativamente. Cada fichero de 'Test' comprueba un resultado esperado en cada llamada a las rutas de la API.

Como ejecutar todos los test del proyecto

```bash
cd ./backend
php artisan test
```
**¡Importante!**

Algunos tests trabajan directamente sobre la base de datos, como la prueba de migración; por lo que se recomienda no ejecutar ese test si ya se está trabajando sobre un entorno real con datos importantes. En cambio, en otros solo se instancia una 'Base de datos virtual' usando el trait ``DatabaseTransactions`` de Laravel.

Puede excluirse el test ``DatabaseTest`` mediante el siguiente comando:

```bash
php artisan test --exclude-group=database
```

Ejemplo del último test hecho a la API:

<img width="873" alt="image" src="https://github.com/tianqueal/Proxecto-DAW-23-24/assets/132884719/415ff3d8-9434-4225-be59-493f85a13372">

### Descripciones de pruebas exitosas hechas en PHPUnit

- La aplicación responde en la ruta de incio
- Listado de notas comunitarias para usuario no autenticados
- Mostrado de una nota comunitaria específica para usuarios no autenticados
- Registro de un nuevo usuario
- Inicio de sesión de un usuario existente
- Obtención de datos de un usuario autenticado
- Finalizado de sesión de un usuario autenticado
- Permitir volver a reenviar el email de verificación a un usuario autenticado
- Verificar un email con una URL firmada
- Un usuario autenticado puede gestionar completamente sus notas (ver, mostrar, editar, eliminar y forzar su eliminado)
- Un usuario autenticado puede gestionar completamente su cuenta
- Obtener los temas de una nota en contreto
- Sincronizar los temas de una nota en contreto
- Listar los temas disponibles
- Mostrar un tema disponible
- Cambiar el estado de una nota
- Verificar que solo un usuario administrador puede acceder a las rutas ``/admin`` y gestionar los recursos


# Front-end

## ReactJS

### Validación de formularios

La API contiene mayoritariamente la lógica de negocio, es por eso que no se han "*controlado*" todos los formularios con JavaScript (validación de datos correctos antes de enviar), a pesar de eso, se tienen en cuenta algunos campos que pueden ser confusos, como el de la contraseña en el registro.

La validación se realiza mediante clases 'Request' en Laravel, la cual se puede ajustar de manera muy precisa a los datos requeridos. Laravel limpia y trata todos los datos recibidos, por lo que agregar validaciones adicionales en el Frontend puede no ser tan necesario, sobre todo si cambian los requisitos de los datos, como por ejemplo, cambiar los requerimientos del nombre de usuario o contraseña.

Laravel envía un objeto con los identificadores de los campos (los aceptados por la API) y en los valores se encuentran colecciones con todos los 'Target Errors'. En el siguiente GIF se visualiza el funcionamiento del envío de mensajes de la API en los campos incorrectos y como se asignan en el formulario con React.

![register_form](https://github.com/tianqueal/Proxecto-DAW-23-24/assets/132884719/4ec215f0-031f-409e-9f84-dee737af988b)

### Lazy Loading

Las aplicaciones SPA se caracterizan por cargar todo el contenido de la web al cargar la página y luego almacenarlo en caché. Esto puede ser bueno y malo a la vez, puede empeorar la primera experiencia de usuario aunque luego podrá acceder a diferentes sectores de la aplicación de manera casi instantánea. Angular tiene una forma de controlar esto mediante el uso de módulos descendientes y por la parte de React, también
proporciona su propia solucíón al patrón de diseño Lazy Loading. Lazy Loading es una técnica de optimización que permite cargar componentes de manera diferida, es decir, solo cuando se necesitan. Esto mejora significativamente el rendimiento de la aplicación, ya que reduce la cantidad de recursos que se cargan inicialmente, disminuyendo así el tiempo de carga de la página.

Los resultados de rendimiento sobre la página web en modo desarrollo, sin usuario autenticado; con y sin Lazy Loading son los siguientes:

```plaintext
Con Lazy Loading:
76 solicitudes
2.8 MB transferidos
2.8 MB recursos
Finalizar: 782 ms
DOMContentLoaded: 192 ms
Cargar: 228 ms

Sin Lazy Loading:
135 solicitudes
3.4 MB transferidos
3.4 MB recursos
Finalizar: 936 ms
DOMContentLoaded: 290 ms
Cargar: 591 ms
```

Como se puede observar, Lazy Loading reduce significativamente el número de solicitudes, la cantidad de datos transferidos y los tiempos de carga.

#### Beneficios de Lazy Loading

- **Mejora el rendimiento**: Reduce el tiempo de carga inicial de la aplicación al cargar componentes solo cuando son necesarios.
- **Optimiza la experiencia del usuario**: La página se carga más rápido y es más receptiva.
- **Reducción de datos transferidos**: Menos recursos se transfieren al inicio, lo cual es beneficioso para usuarios con conexiones lentas.

## React Router DOM

React Router DOM es una biblioteca utilizada para manejar la navegación en aplicaciones de React. Permite definir rutas en la aplicación, lo cual facilita la creación de una SPA (Single Page Application) con múltiples vistas y navegación entre ellas.

### Configuración básica

Para configurar React Router DOM, primero se debe instalar la biblioteca:

```bash

pnpm i react-router-dom

```

Luego, se puede configurar el enrutamiento en la aplicación:

```jsx

import { BrowserRouter as Router, Route, Switch } from 'react-router-dom'

const router = createBrowserRouter([
  {
    path: '/',
    element: <Layout />,
    children: [
      { path: 'home', index: true, element: <Home /> },
      { path: 'about', element: <About /> },
      { path: 'dashboard', element: <Dashboard /> },
      { path: 'contact', element: <Contact /> },
    ],
  },
])

export default router

```

En este ejemplo, se definen cuatro rutas que heredan de un componente `Layout`. Esto permite utilizar `Layout` como una plantilla para componer el resto de los elementos hijos, proporcionando un diseño base que se aplica consistentemente a los componentes que se muestran en la web. Este enfoque es útil para mantener una estructura y estilo coherentes en las diferentes secciones de la aplicación.

## Editorjs

Editor.js es una biblioteca de JavaScript para la creación de editores de texto enriquecido. Es modular, lo que permite agregar y quitar herramientas según las necesidades del proyecto.

### WYSIWYG

WYSIWYG (What You See Is What You Get) es un concepto que se refiere a editores de contenido donde el texto editado se muestra de forma muy similar a su apariencia final. Editor.js permite crear editores WYSIWYG altamente personalizables.

### Configuración básica de Editor.js

Para configurar Editor.js en un proyecto de React, primero se debe instalar la biblioteca:

```bash
pnpm i @editorjs/editorjs --save
```

Luego, se puede integrar en un componente de React:

```jsx
import { useEffect } from 'react'
import EditorJS from '@editorjs/editorjs'

export default function Editor() {
  useEffect(() => {
    const editor = new EditorJS({
      holder: 'editorjs',
      tools: {
        // ...
      },
    })

    // La función de limpieza se asegura de que el editor se destruya cuando el componente se desmonte.
    return () => {
      editor.destroy()
    }
  }, [])

  return <div id="editorjs"></div>
}
```

### Desafíos al implementar Editor.js en React

#### Problemas de doble renderizado

Uno de los desafíos al integrar Editor.js en una aplicación React es manejar el doble renderizado. En el entorno de desarrollo, React Strict Mode puede causar que los efectos secundarios (como la inicialización de Editor.js) se ejecuten dos veces. Esto puede llevar a la creación de múltiples instancias del editor y potencialmente a errores inesperados. En el código se puede solucionar con el uso de una referencia (useRef).

#### Uso del `useEffect`

Para manejar la inicialización y limpieza del editor, se utiliza el hook `useEffect`. Este hook permite ejecutar código cuando el componente se monta y desmonta. Al especificar un array de dependencias vacío (`[]`), asegura de que el efecto se ejecute solo una vez, después del primer renderizado. Las dependencias pueden cambiar el en desarrollo, debido a que se tiene que controlar diferentes casos de uso.

#### Función de limpieza

La función de limpieza dentro del `useEffect` es necesario para evitar fugas de memoria y otros problemas relacionados con el ciclo de vida del componente. En este caso, `editor.destroy()` se llama cuando el componente se desmonta, asegurando que cualquier recurso asignado por Editor.js se libere correctamente.

### Estados de una nota

Estos son los estados por los que una nota pasa:
- Icono de un libro azul: Nota en modo lectura
- Icono de círculo de flechas en gris: Nota en proceso de guardado
- Icono verde de confirmación: Nota guardada correctamente
- Icono rojo de alerta: Error al guardar la nota

> *El GIF puede verse un poco diferente a la funcionalidad real*

<img width="200px" alt="Estado de una nota" src="https://github.com/tianqueal/Proxecto-DAW-23-24/assets/132884719/b0ee7d45-a7b5-4a55-b9e6-dc297c7213ec">

## TailwindCSS

TailwindCSS es un framework CSS de utilidad que permite crear diseños personalizados de manera rápida y eficiente mediante clases predefinidas.

### Por qué TailwindCSS

- **Rapidez de desarrollo**: Permite crear estilos directamente en los componentes sin necesidad de escribir CSS adicional.
- **Consistencia**: Facilita mantener un diseño consistente en toda la aplicación.
- **Personalización**: Es altamente personalizable, permitiendo ajustar las clases de utilidad según las necesidades del proyecto.

### Estilos

Los estilos se aplican mediante clases de utilidad directamente en los elementos HTML:

```html
<button className="bg-blue-500 hover:bg-blue-700 text-white font-bold py-2 px-4 rounded">
  Button
</button>
```

### Modo oscuro

TailwindCSS facilita la implementación de temas oscuros utilizando la clase `dark`.

Para habilitar el modo oscuro, primero se debe configurar TailwindCSS en el archivo de configuración (`tailwind.config.js`):

```javascript
module.exports = {
  darkMode: 'class', // or 'media' or false
  // ...
};
```

Luego, se pueden utilizar clases específicas para el modo oscuro:

```html
<div className="bg-white dark:bg-gray-800 dark:text-gray-200">
  <p>Texto que cambia con el modo oscuro.</p>
</div>
```

En este ejemplo, el fondo y el color del texto cambiarán cuando el modo oscuro esté activado.

# Cliente Discord

<img width="658" alt="image" src="https://github.com/tianqueal/Proxecto-DAW-23-24/assets/132884719/e5bd8b3d-a22c-47a6-ad31-1b5f63b4ef19">


## ¿Qué funciones tiene el bot?

El bot ha sido programado utilizando la biblioteca `discord.js`, que permite interactuar con la API de Discord de manera sencilla y eficiente.
Actualmente proporciona contexto sobre las notas públicas en la comunidad. Esto es posible usando el endpoint público de las notas programado
en Laravel.

## Pruebas antes del desarrollo

Con el Bot se ejecutaron una serie de pruebas apuntando a una API pública, con el fin de investigar y tratar datos mediante solicitudes HTTP.

`Slash Commands` es una funcionalidad agregada hace poco. La API de Discord ha cambiado mucho en los últimos años, y parte de los
desarrolladores están migrando el código a nuevas versiones.

<img width="436" alt="image" src="https://github.com/tianqueal/Proxecto-DAW-23-24/assets/132884719/89958e62-5944-4cb1-a748-9730f9a38dc6">

En este caso, se implementó un nuevo comando que lista el precio de la luz en el día actual. El uso de la API es pública y devuelve datos en formato JSON. En la [web](https://api.preciodelaluz.org) se muestran ejemplos de uso y los endpoints disponibles.

Usando los [embeds](https://discordjs.guide/popular-topics/embeds.html#embed-preview) se puede mostrar la serie de precios de manera visual.

<img width="623" alt="image" src="https://github.com/tianqueal/Proxecto-DAW-23-24/assets/132884719/64ba4e44-56ef-4990-ac82-4a6248823eb4">

## Comandos

Los `Slash Commands` desarrollados permiten interactuar con las rutas públicas de la API de una manera sencilla e intuitiva, con el fin de expandir la comunidad de notas en otras plataformas comunitarias.

- `/community`. Comando principal para visualizar las notas de la comunidad
  - `list`. Lista las últimas notas en un embed con botones interactivos para navegar entre las páginas obtenidas. Es posible asignar diferentes combinaciones de filtros, además de uno adicional con respecto a la web.
    - `content`. Filtra las notas por un contenido en específico
    - `topics-ids`. Filtra las notas por temas en específico. Los temas deben ser introducidos en formato `1,2,3,4`. Solo se contemplarán los códigos correctos.
    - `username`. Filtra las notas por un nombre de usuario en específico.
  -  `note`. Muestra una nota comunitaria específica en un embed y un enlace para visualizarlo en la web de MasterNote. No se mostrarán las notas donde el contenido sea superior al permitido por el elemento.
-  `/info`. Muestra información relevante sobre el proyecto.
-  `/ping`. Comando de prueba del bot.
-  `/topics`. Permite listar los temas, con identificador y nombre.
   - `name`. Filtra los temas por búsqueda parcial de nombres. Puede usarse tanto el nombre original (inglés) como los permitidos en la localización de la API. La localización es asignada automáticamente por la API de Discord y asignada desde el bot hacía la API de MasterNote.

## Enlace de invitación

Discord, mediante los ajustes de la aplicación hecha, permite compartir un enlace público para permitir invitar al Bot a cualquier servidor donde el usuario tenga permiso. El enlace se genera en el Frontend mediante un parámetro adicional a la URL base de Discord API.


```jsx

export const DiscordClientURL = () => {
  // Se obtiene el Identificador del cliente Discord
  const clientId = import.meta.env.VITE_DISCORD_CLIENT_ID

  // Se asigna el o los parámetros que componen la invitación  
  const params = new URLSearchParams({
    client_id: clientId,
  })

  // Se devuelve la URL final
  return `https://discord.com/oauth2/authorize?${params.toString()}`
}

```

El proceso de vincular el Bot a un servidor es muy intuitivo.

<img width="617" alt="image" src="https://github.com/tianqueal/Proxecto-DAW-23-24/assets/132884719/33b16067-e5b6-4881-85fe-60268a35eb86">

# Referencias

- [Lazy - Documentación oficial de React](https://react.dev/reference/react/lazy).
- [React Router DOM - Documentación oficial](https://reactrouter.com/web/guides/quick-start).
- [Editor.js - Documentación oficial](https://editorjs.io/).
- [TailwindCSS - Documentación oficial](https://tailwindcss.com/docs).
- [Discord.js - Documentación oficial](https://discord.js.org).
- [Implementar Editor.js en React](https://dev.to/sumankalia/how-to-integrate-editorjs-in-reactjs-2l6l)
- [API Precio de la luz](https://api.preciodelaluz.org)
- [Embeds en Discord](https://discordjs.guide/popular-topics/embeds.html)
- [Documentación Discord.js para la versión elegida](https://discord.js.org/docs/packages/discord.js/14.14.1)