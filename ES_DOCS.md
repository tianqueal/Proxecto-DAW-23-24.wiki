# Documentación técnica sobre la configuración del proyecto

## Índice
1. [Introducción](#introducción)
2. [Tecnologías utilizadas](#tecnologías-utilizadas)
3. [Laravel Framework](#laravel-framework)
   - [¿Cómo está configurada la API?](#cómo-está-configurada-la-api)
   - [Clientes](#clientes)
   - [Rutas](#rutas)
   - [Controladores](#controladores)
   - [Migraciones y Seeders](#migraciones-y-seeders)
   - [Mail](#mail)
   - [Políticas](#políticas)
   - [Internacionalización](#internacionalización)
   - [Middlewares](#middlewares)
   - [Rate Limit](#rate-limit)
   - [PSR-12](#psr-12)
   - [Pruebas con PHPUnit](#pruebas-con-phpunit)
4. [Front-end](#front-end)
   - [ReactJS](#reactjs)
     - [¿Qué es React?](#qué-es-react)
     - [¿Por qué no TypeScript?](#por-qué-no-typescript)
     - [Directorios](#directorios)
     - [Autenticación](#autenticación)
     - [Validación de formularios](#validación-de-formularios)
     - [Debouncing](#debouncing)
     - [Lazy Loading](#lazy-loading)
     - [Pruebas con Vitest](#pruebas-con-vitest)
   - [React Router DOM](#react-router-dom)
   - [Intersection Observer API](#intersection-observer-api)
   - [Editorjs](#editorjs)
   - [TailwindCSS](#tailwindcss)
   - [Framer Motion](#framer-motion)
   - [Sobre las Cookies](#sobre-las-cookies)
5. [Cliente Discord](#cliente-discord)
   - [¿Qué funciones tiene el bot?](#qué-funciones-tiene-el-bot)
   - [Pruebas antes del desarrollo](#pruebas-antes-del-desarrollo)
   - [Comandos](#comandos)
   - [Pruebas con Jest](#pruebas-con-jest)

# Introducción

En este documento se espera describir de manera breve cómo se ha implementado cada tecnología en las distintas funciones de la aplicación.

Este proyecto representa la culminación de numerosos conocimientos adquiridos a lo largo del curso académico, junto con un intenso aprendizaje autodidacta y la aplicación de tecnologías en entornos reales, habilidades que he desarrollado durante mi estancia en la empresa de prácticas. Cada línea de código, cada decisión técnica, refleja no solo la teoría aprendida en las aulas, sino también la experiencia práctica y los desafíos superados en el mundo profesional.

La implementación de esta aplicación es un testimonio de mi dedicación, esfuerzo y pasión por la tecnología. Es un mosaico de técnicas avanzadas y herramientas innovadoras, unidas con el propósito de crear una solución funcional y eficiente. La integración de múltiples tecnologías no solo demuestra una comprensión profunda de cada una, sino también la capacidad de combinarlas para resolver problemas complejos y reales.

Adicionalmente, todos los comandos utilizados para desarrollar tanto el front-end como el back-end están documentados en [Comandos](https://github.com/tianqueal/Proxecto-DAW-23-24/wiki/ES_DOCS/ES_COMMANDS), proporcionando una referencia replicable para cualquier desarrollador que desee entender y reproducir este proyecto.

Esta obra no es solo un proyecto académico; es un reflejo de mi trayectoria de aprendizaje, mi capacidad para enfrentar y superar desafíos tecnológicos, y mi compromiso con la excelencia. Estoy emocionado de presentar este trabajo, que es un hito significativo en mi formación profesional y un paso firme hacia mi futuro en el mundo de la tecnología.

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
      - Jest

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

- Servidor web Apache para la API: Apache está sirviendo como el servidor web que maneja las solicitudes de la API.
- Servidor web Nginx (Alpine) para el cliente Frontend: Nginx en una imagen de Alpine está sirviendo los archivos estáticos del cliente frontend.
- Servidor Express.js para el cliente Discord.js: Express.js está sirviendo como el servidor web para el cliente Discord.js.

Todo se despliega a la nube con un simple commit aprobado a la rama `deploy`.

**Integración Continua (CI) con GitHub Actions**

Implementación de pruebas automatizadas para validar el código entrante a la rama `main`. Los workflows se ejecutan automáticamente durante la creación de un Pull Request, verificando el estado del código mediante las pruebas definidas para cada servicio. Este proceso asegura que solo se integre código que cumple con los estándares de calidad y funcionalidad establecidos.

**Monitoreo del estado de los servicios**

Herramientas como UptimeRobot permiten registrar unas estadísticas sobre el rendimiento, estado y conexión de los servicios desplegados. En la portada del repositorio se puede visualizar el estado de la API, del Frontend y del cliente Discord con los Badgets de Shields.io.

# Laravel Framework

<img width="784" alt="image" src="https://github.com/tianqueal/Proxecto-DAW-23-24/assets/132884719/984c9296-959f-45c6-9532-bad8a904aa62">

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

| Método  | URI                                   | Nivel de acceso | Descripción | Parámetros/Contenido necesario |
|---------|---------------------------------------|-----------------|-------------|------|
| `GET`   | `sanctum/csrf-cookie`                 | All             | Obtener la Cookie XSRF-TOKEN, que es necesaria para manejar la protección contra CSRF (Cross-Site Request Forgery) | |
| `GET`   | `api/v1`                              | All             | Página de bienvenida con información básica de la API. | |
| `GET`   | `api/v1/public/test`                  | All             | Prueba de acceso público. | |
| `GET`   | `api/v1/public/communityNotes`        | All             | Listar notas de la comunidad. | |
| `GET`   | `api/v1/public/communityNotes/{id}`   | All             | Mostrar una nota específica de la comunidad. | |
| `POST`  | `api/v1/register`                     | Guest           | Registro de un nuevo usuario. | `{ username, email, password, password_confirmation }`   |
| `POST`  | `api/v1/login`                        | Guest           | Inicio de sesión para usuarios. | `{ email_or_username, password }` |
| `GET`   | `api/v1/topics`                       | All             | Listar temas disponibles. | |
| `GET`   | `api/v1/topics/{id}`                  | All             | Mostrar un tema específico. | |
| `GET`   | `api/v1/auth/test`                    | User            | Prueba de acceso autenticado. | |
| `POST`  | `api/v1/logout`                       | User            | Cerrar sesión del usuario autenticado. | |
| `GET`   | `api/v1/email/resend`                 | User            | Reenviar correo de verificación. | |
| `GET`   | `api/v1/notes/trashed`                | User            | Listar notas eliminadas (en papelera). | |
| `GET`   | `api/v1/notes/trashed/{trashedNote}`  | User            | Mostrar una nota eliminada específica. | |
| `DELETE`| `api/v1/notes/{trashedNote}/force`    | User            | Eliminar permanentemente una nota. | |
| `POST`  | `api/v1/notes/{trashedNote}/restore`  | User            | Restaurar una nota eliminada. | |
| `GET`   | `api/v1/notes`                        | User            | Listar todas las notas del usuario. | |
| `POST`  | `api/v1/notes`                        | User            | Crear una nueva nota. | `{ content }` |
| `GET`   | `api/v1/notes/{id}`                   | User            | Mostrar una nota específica. | |
| `PUT`   | `api/v1/notes/{id}`                   | User            | Actualizar una nota específica. | |
| `DELETE`| `api/v1/notes/{id}`                   | User            | Eliminar una nota específica. | |
| `GET`   | `api/v1/notes/{note}/topics`          | User            | Listar temas de una nota específica. | |
| `POST`  | `api/v1/notes/{note}/topics`          | User            | Añadir temas a una nota. | |
| `PUT`   | `api/v1/notes/{note}/topics`          | User            | Actualizar temas de una nota. | |
| `DELETE`| `api/v1/notes/{note}/topics`          | User            | Eliminar temas de una nota. | |
| `GET`   | `api/v1/user`                         | User            | Mostrar información del usuario autenticado. | |
| `PATCH` | `api/v1/user`                         | User            | Actualizar información del usuario autenticado. | |
| `DELETE`| `api/v1/user`                         | User            | Eliminar cuenta del usuario autenticado. | |
| `POST`  | `api/v1/user/logout-other-devices`    | User            | Cerrar sesión en otros dispositivos. | |
| `GET`   | `api/v1/verified/test`                | User (Verified) | Prueba de acceso para usuarios con email verificado. | |
| `POST`  | `api/v1/notes/{note}/publish`         | User (Verified) | Publicar una nota. | |
| `POST`  | `api/v1/notes/{note}/unpublish`       | User (Verified) | Despublicar una nota. | |
| `GET`   | `api/v1/admin/test`                   | Admin           | Prueba de acceso para administradores. | |
| `GET`   | `api/v1/admin/users`                  | Admin           | Listar todos los usuarios. | |
| `GET`   | `api/v1/admin/users/{id}`             | Admin           | Mostrar un usuario específico. | |
| `POST`   | `api/v1/admin/users`                 | Admin           | Crear un nuevo usuario. | `{ username, email, password, password_confirmation, roles }` |
| `PUT`   | `api/v1/admin/users/{id}`             | Admin           | Actualizar un usuario específico. | |
| `DELETE`| `api/v1/admin/users/{id}`             | Admin           | Eliminar un usuario específico. | |
| `GET`   | `api/v1/admin/notes`                  | Admin           | Listar todas las notas que sean públicas. | |
| `GET`   | `api/v1/admin/notes/{id}`             | Admin           | Mostrar una nota pública específica. | |
| `PUT`   | `api/v1/admin/notes/{id}`             | Admin           | Actualizar el estado de una nota pública específica. | |
| `DELETE`| `api/v1/admin/notes/{id}`             | Admin           | Eliminar una nota pública específica. | |
| `GET`   | `api/v1/admin/topics`                 | Admin           | Listar todos los temas. | |
| `GET`   | `api/v1/admin/topics/{id}`            | Admin           | Mostrar un tema específico. | |
| `POST`  | `api/v1/admin/topics`                 | Admin           | Crear un nuevo tema. | `{ name }` |
| `PUT`   | `api/v1/admin/topics/{id}`            | Admin           | Actualizar un tema específico. | |
| `DELETE`| `api/v1/admin/topics/{id}`            | Admin           | Eliminar un tema específico. | |
| `GET`   | `api/v1/admin/roles`                  | Admin           | Listar todos los roles. | |
| `GET`   | `api/v1/admin/roles/{id}`             | Admin           | Mostrar un rol específico. | |
| `POST`  | `api/v1/admin/roles`                  | Admin           | Crear un nuevo rol. | `{ name }` |
| `PUT`   | `api/v1/admin/roles/{id}`             | Admin           | Actualizar un rol específico. | |
| `DELETE`| `api/v1/admin/roles/{id}`             | Admin           | Eliminar un rol específico. | |
| `GET`   | `api/v1/admin/stats`                  | Admin           | Obtener las principales estadísticas de la aplicación | |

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

## Rate Limit

El rate limiting es una técnica utilizada para controlar la cantidad de solicitudes que un usuario puede realizar a la API dentro de un período de tiempo específico. Esto ayuda a proteger la API contra el abuso y el uso excesivo de recursos.

En las entrañas de la API, se está utilizando la función `RateLimiter::for` de Laravel para definir un limitador de tasa para las rutas de la API. Ruta `app/Providers/RouteServiceProvider.php`.

```php
RateLimiter::for('api', function (Request $request) {
    return Limit::perMinute(60)->by($request->user()?->id ?: $request->ip());
});
```

1. **RateLimiter::for('api', function (Request $request))**:
   - Define un limitador de tasa específico para las rutas de la API.
   - La función toma una solicitud (`$request`) como parámetro.

2. **Limit::perMinute(60)**:
   - Establece el límite de solicitudes permitidas a 60 por minuto.
   - Esto significa que un usuario puede hacer un máximo de 60 solicitudes por minuto a la API.

3. **by($request->user()?->id ?: $request->ip())**:
   - Determina el identificador único para la limitación de tasa.
   - Si el usuario está autenticado, se utiliza su ID (`$request->user()?->id`).
   - Si el usuario no está autenticado, se utiliza la dirección IP de la solicitud (`$request->ip()`).
   - El operador de fusión de nulo (`?->`) se utiliza para manejar posibles valores nulos de manera segura.

Cuando un usuario supera el límite de solicitudes definido, la API devuelve un error de ["Too Many Requests" (HTTP 429)](https://http.dev/429).

<img width="350" alt="Descripción del error 429" src="https://httpcats.com/429.jpg">

**Beneficios:**

- **Protección contra abuso**: Evita que un usuario o un conjunto de usuarios abusen de la API con demasiadas solicitudes.
- **Mejora del rendimiento**: Ayuda a mantener el rendimiento de la API al limitar la carga en el servidor.
- **Mejor experiencia de usuario**: Al evitar sobrecargas, todos los usuarios obtienen una mejor experiencia de servicio.

Al implementar esta configuración, se asegura que la API sea utilizada de manera justa y eficiente, protegiéndola contra el uso excesivo y por ejemplo, potenciales ataques de denegación de servicio (DoS).

## PSR-12

Para aplicar las reglas de PSR-12 sobre el código fuente de la API, se deben seguir los siguientes comandos sobre `src/backend`.

```bash
mkdir -p tools/php-cs-fixer
composer require --working-dir=tools/php-cs-fixer friendsofphp/php-cs-fixer
```

```bash
tools/php-cs-fixer/vendor/bin/php-cs-fixer fix .
```

Estos comandos validan que el código siga las normas de estructura de código e indica las posibles mejoras (reparándolas).

## Pruebas con PHPUnit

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

<img width="400" alt="image" src="https://github.com/tianqueal/Proxecto-DAW-23-24/assets/132884719/415ff3d8-9434-4225-be59-493f85a13372">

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

<img width="600" alt="image" src="https://github.com/tianqueal/Proxecto-DAW-23-24/assets/132884719/08ce654d-9077-4e02-9bb7-86507bfdf376">

## ReactJS

### ¿Qué es React?

React es una biblioteca de JavaScript desarrollada por Meta para la construcción de interfaces de usuario. Se centra en la creación de componentes reutilizables que permiten construir aplicaciones web de manera eficiente y mantenible.

#### Componentes

Los componentes son las piezas fundamentales de una aplicación en React. Pueden ser funcionales o basados en clases.

- **Componentes funcionales**: Son funciones que reciben props (propiedades) y retornan elementos de React. Son más simples y se utilizan cuando no se necesita gestionar estado o ciclos de vida complejos.

```jsx
function Greeting(props) {
  return <h1>Hello, {props.name}!</h1>;
}
```

O también:

```jsx
function Greeting({ name }) {
  return <h1>Hello, {name}!</h1>;
}
```


- **Componentes de clase**: Son clases que extienden `React.Component` y tienen más funcionalidades, como el manejo de estado y métodos de ciclo de vida.

```jsx
class Greeting extends React.Component {
  render() {
    return <h1>Hello, {this.props.name}!</h1>;
  }
}
```

#### Virtual DOM

El Virtual DOM es una representación ligera del DOM real en memoria. Cuando el estado de una aplicación cambia, React crea un nuevo Virtual DOM, compara la nueva versión con la anterior (diferencia), y realiza las actualizaciones mínimas necesarias en el DOM real. Esto proceso se conoce en la comunidad como "reconciliación".

Esto trae beneficios como una mejor **eficiencia**, ya que se minimiza el acceso y manipulación directa del DOM, (operación costosa en términos de rendimiento); y **actualizaciones óptimas**, donde solo las partes del DOM que han cambiado se actualizan, en lugar de volver a renderizar todo.

#### Beneficios generales de React

1. **Componentes reutilizables**: Los componentes permiten reutilizar código y mejorar la mantenibilidad.
2. **Desarrollo modular**: La aplicación se divide en componentes pequeños y manejables.
3. **Ecosistema extenso**: Gran cantidad de librerías y herramientas que complementan y amplían las capacidades de React.
4. **Comunidad activa**: Amplio soporte y contribuciones de la comunidad, lo que facilita encontrar soluciones y ejemplos.
5. **React Hooks**: Facilitan el uso del estado y otros efectos en componentes funcionales sin necesidad de clases.

#### Optimización en React

1. **Uso de keys**: En listas, las keys ayudan a identificar qué items han cambiado, agregado o eliminado.
2. **Memorization**: `React.memo`, `useMemo` y `useCallback` se utilizan para evitar renderizaciones innecesarias.
3. **Lazy Loading**: Cargar componentes o partes del código sólo cuando son necesarios.
4. **Paginación y carga diferida**: Reducir la cantidad de datos cargados de una sola vez.
5. **Profiling**: Herramientas de desarrollo de React para identificar y optimizar cuellos de botella (Puede llegar a ser algo complejo).

#### Otros datos sobre React

- **React Router**: Para manejar la navegación y rutas en una aplicación React.
- **Redux**: Librería para el manejo del estado global de la aplicación.
- **Context API**: Alternativa más sencilla a Redux para manejar estados globales.
- **Server-side rendering (SSR)**: Con frameworks como Next.js para mejorar la performance y SEO.
- **Static site generation (SSG)**: Generar páginas estáticas a partir de React.

### ¿Por qué no TypeScript?

Una de las necesidades actuales del software es mantener una claridad en la forma en la que se desarrolla. JavaScript no es que sea malo de naturaleza, pero le faltan cosas que pueden mejorar de cara a una aplicación empresarial escalable. Y es por eso que Google ha apostado en TypeScript tras su renuncia al antiguo AngularJS.

TypeScript tiene una curva de aprendizaje moderada, no ha sido implementado en este proyecto debido a un gran limitante: el tiempo. Las nuevas versiones de TypeScript se han vuelto muy limitantes en la forma de declarar tipos, a pesar de eso, se utiliza mucho la 'inferencia de tipos', que es básicamente evitar declarar en todos los datos, los tipos y confiar en que TypeScript deduzca el tipo por sí mismo. Sin embargo, esto no siempre es suficiente y puede llevar a código más extenso y detallado. A continuación, se presentan algunos ejemplos para ilustrar la diferencia.

#### Ejemplo de Tipado en Formularios

En React con TypeScript, al tipar formularios podemos tener algo así:

```tsx
interface FormValues {
  name: string;
  age: number;
}

const MyForm: React.FC = () => {
  const [values, setValues] = useState<FormValues>({ name: '', age: 0 });

  const handleChange = (e: React.ChangeEvent<HTMLInputElement>) => {
    const { name, value } = e.target;
    setValues({
      ...values,
      [name]: name === 'age' ? parseInt(value) : value,
    });
  };

  return (
    <form>
      <input
        type="text"
        name="name"
        value={values.name}
        onChange={handleChange}
      />
      <input
        type="number"
        name="age"
        value={values.age}
        onChange={handleChange}
      />
    </form>
  );
};
```

En JavaScript, el mismo formulario sería más simple:

```jsx
const MyForm = () => {
  const [values, setValues] = useState({ name: '', age: 0 });

  const handleChange = (e) => {
    const { name, value } = e.target;
    setValues({
      ...values,
      [name]: name === 'age' ? parseInt(value) : value,
    });
  };

  return (
    <form>
      <input
        type="text"
        name="name"
        value={values.name}
        onChange={handleChange}
      />
      <input
        type="number"
        name="age"
        value={values.age}
        onChange={handleChange}
      />
    </form>
  );
};
```

#### Ejemplo de Tipado de Eventos

En TypeScript, al manejar eventos es común especificar el tipo del evento:

```tsx
const handleClick = (e: React.MouseEvent<HTMLButtonElement>) => {
  console.log(e.currentTarget);
};
```

Mientras que en JavaScript:

```jsx
const handleClick = (e) => {
  console.log(e.currentTarget);
};
```

#### Desventajas y Beneficios de TypeScript

**Desventajas:**

- **Extensión del código:** Como se ve en los ejemplos, TypeScript puede hacer que el código sea más verboso. Declarar interfaces y tipos adicionales puede aumentar el tiempo de desarrollo.
- **Curva de aprendizaje:** Para desarrolladores que no están familiarizados con los sistemas de tipos, puede ser una barrera inicial significativa.
- **Configuración inicial:** Integrar TypeScript en un proyecto existente o configurarlo desde cero puede requerir más tiempo y esfuerzo en comparación con JavaScript.

**Beneficios:**

- **Autocompletado y documentación:** TypeScript proporciona un autocompletado mucho más avanzado en los editores de código, lo que mejora la productividad y reduce errores.
- **Prevención de errores:** La tipificación estática ayuda a identificar errores en tiempo de compilación, lo que puede evitar muchos bugs difíciles de encontrar en tiempo de ejecución.
- **Refactorización más segura:** Los cambios en el código son más fáciles de manejar y menos propensos a romper la funcionalidad cuando se sabe exactamente qué tipos de datos se están manipulando.

**Conclusión**

Si bien TypeScript puede añadir complejidad y ser más detallado, los beneficios a largo plazo en términos de mantenibilidad del código son significativos. No obstante, la elección entre JavaScript y TypeScript puede depender de factores como el tiempo disponible, la complejidad del proyecto y la experiencia del equipo de desarrollo.

### Directorios

```text

# Extructura desde src/frontend/

src
├── assets
│   ├── discord-section
│   └── heroicons
│       ├── outline
│       └── solid
├── components
│   ├── admin
│   ├── alerts
│   ├── auth
│   ├── contents
│   ├── form
│   ├── home-components
│   ├── loaders
│   ├── navigations
│   ├── notes
│   │   └── propierties
│   ├── profile
│   ├── skeletons
│   ├── stats
│   └── tables
├── config
├── context
├── data
├── helpers
├── hooks
│   └── admin
├── layouts
└── views
    └── admin

```

#### Estructura de Directorios

La estructura de directorios en `src/frontend/src` sigue un patrón modular y organizado que facilita la escalabilidad y el mantenimiento del proyecto. A continuación, se explica brevemente el propósito de cada directorio:

##### assets
Contiene todos los archivos estáticos, como imágenes, iconos y otros recursos multimedia.
- **discord-section**: Imágenes o recursos específicos para la sección de Discord.
- **heroicons**: Conjunto de iconos.
  - **outline**: Iconos en estilo contorno.
  - **solid**: Iconos en estilo sólido.

##### components
Contiene los componentes reutilizables de la aplicación. Cada subdirectorio agrupa componentes relacionados funcionalmente.
- **admin**: Componentes específicos para el panel de administración.
- **alerts**: Componentes para mostrar alertas y notificaciones.
- **auth**: Componentes relacionados con la autenticación de usuarios.
- **contents**: Componentes que manejan la visualización de contenidos.
- **form**: Componentes de formularios.
- **home-components**: Componentes utilizados en la página principal.
- **loaders**: Componentes para mostrar indicadores de carga.
- **navigations**: Componentes de navegación, como menús y barras de navegación.
- **notes**: Componentes para la gestión de notas.
  - **propierties**: Componentes específicos de las propiedades de las notas.
- **profile**: Componentes relacionados con el perfil del usuario.
- **skeletons**: Plantillas de carga (skeletons) para mejorar la experiencia del usuario mientras se cargan los datos.
- **stats**: Componentes para mostrar estadísticas.
- **tables**: Componentes de tablas para la visualización de datos tabulares.

##### config
Contiene archivos de configuración específica del proyecto.

##### context
Incluye los archivos de contexto de React, utilizados para manejar el estado global de la aplicación y compartir datos entre componentes sin necesidad de pasar props manualmente.

##### data
Almacena datos estáticos o mock data que pueden ser utilizados durante el desarrollo o pruebas de la aplicación.

##### helpers
Contiene funciones auxiliares y utilidades que son utilizadas en diferentes partes de la aplicación.

##### hooks
Incluye hooks personalizados de React para encapsular lógica reutilizable.
- **admin**: Hooks específicos para la funcionalidad del panel de administración.

##### layouts
Contiene los componentes de diseño que definen la estructura general de las páginas, como encabezados, pies de página y barras laterales.

##### views
Almacena los componentes de vista, que generalmente representan páginas completas.
- **admin**: Vistas específicas del panel de administración.

#### Patrón de Directorios

El patrón empleado es una combinación de la organización funcional y modular. Esto significa que los archivos y componentes se agrupan por su funcionalidad y por módulos específicos del proyecto. Este enfoque tiene varias ventajas:

- **Escalabilidad**: Facilita la adición de nuevas funcionalidades sin necesidad de reorganizar el proyecto.
- **Mantenibilidad**: Hace que el código sea más fácil de mantener y entender, ya que los desarrolladores pueden localizar rápidamente los archivos relacionados con una funcionalidad específica.
- **Reusabilidad**: Promueve la reutilización de componentes y hooks, reduciendo la duplicación de código y mejorando la consistencia de la aplicación.

Esta estructura modular y bien organizada ayuda a los desarrolladores a trabajar de manera más eficiente y a mantener una alta calidad en el código del proyecto.

### Autenticación

"¿Cómo se comunica React con la API? ¿Cómo se validan las credenciales de los usuarios? ¿Cómo sabe React qué usuario está conectado?" Estas con algunas preguntas que se responderán en este apartado.

Laravel Sanctum permite autenticar usuarios mediante Tokens que se almacenan en la base de datos del Backend. En las rutas autenticadas, es obligatorio declarar en el `Header` de la solicitud la autorización brindada por Sanctum. Esta autorización se obtiene al registrarse por primera vez en la plataforma, o al iniciar sesión correctamente. Por defecto, no tienen expiración, pero se puede cambiar eso fácilmente al momento de la creación del token de usuario.

Cuando un usuario se registra o inicia sesión en la plataforma, el Token devuelto por la API es almacenado en el `localStorage` del navegador. React mediante SWR revalidará la sesión del usuario cada cierto tiempo de manera automática. En caso de que la API rechace el Token, ya sea por caducidad, error o eliminado de Tokens vinculados al usuario (Funcionalidad: Cerrar sesión en otros dispositivos), el cliente deberá volver a autenticarse y esperar el nuevo Token de Sanctum.

El Token está vinculado a un usuario, y pueden existir varios Tokens para un mismo usuario. Cuando SWR revalida la autenticación del usuario, la API devuelve un objeto con la información del usuario, y así el cliente obtiene información controlada y relevante del usuario conectado.

### Validación de formularios

La API contiene mayoritariamente la lógica de negocio, es por eso que no se han "*controlado*" todos los formularios con JavaScript (validación de datos correctos antes de enviar), a pesar de eso, se tienen en cuenta algunos campos que pueden ser confusos, como el de la contraseña en el registro.

La validación se realiza mediante clases 'Request' en Laravel, la cual se puede ajustar de manera muy precisa a los datos requeridos. Laravel limpia y trata todos los datos recibidos, por lo que agregar validaciones adicionales en el Frontend puede no ser tan necesario, sobre todo si cambian los requisitos de los datos, como por ejemplo, cambiar los requerimientos del nombre de usuario o contraseña.

Laravel envía un objeto con los identificadores de los campos (los aceptados por la API) y en los valores se encuentran colecciones con todos los 'Target Errors'. En el siguiente GIF se visualiza el funcionamiento del envío de mensajes de la API en los campos incorrectos y como se asignan en el formulario con React.

![register_form](https://github.com/tianqueal/Proxecto-DAW-23-24/assets/132884719/4ec215f0-031f-409e-9f84-dee737af988b)

### Debouncing

Una de mis preocupaciones al crear la API era la cantidad de solicitudes que el cliente iba a recibir al poner en marcha todo el proyecto. Esto, de forma preventiva, se ha [limitado con Laravel](#rate-limit) a través del proveedor de enrutamiento, pero no iba a ser suficiente.

Es por ello que pude aprender el Debouncing o Debounce.

El debouncing es una técnica de programación utilizada para controlar la frecuencia con la que se ejecuta una función, asegurando que se invoque solo una vez después de un período de inactividad. En otras palabras, cuando un evento se dispara repetidamente, el debouncing retrasa la ejecución de la función asociada hasta que la acción ha cesado por un tiempo específico.

#### ¿Cómo funciona el Debouncing?

Cuando se aplica debouncing a una función, cada vez que se activa el evento, se hace un 'reset' a un temporizador. Si el evento no vuelve a ocurrir dentro del período de tiempo especificado, la función se ejecuta. Si el evento ocurre de nuevo antes de que el temporizador finalice, el temporizador se reinicia.

#### Llamadas a la API

En el contexto de llamadas a la API, el debouncing es particularmente útil para mejorar el rendimiento y la eficiencia de la red. Por ejemplo, al buscar sugerencias mientras se escribe en un cuadro de búsqueda. Este es un ejemplo en JavaScript:

```js
import debounce from "just-debounce-it"

function fetchSuggestions(query) {
  fetch(`https://api.example.com/suggestions?q=${query}`)
    .then((response) => response.json())
    .then((data) => {
      console.log(data)
    })
}

const debouncedFetchSuggestions = debounce(fetchSuggestions, 500)

document.getElementById("searchBox").addEventListener("input", (event) => {
  debouncedFetchSuggestions(event.target.value)
})
```

En este caso, `fetchSuggestions` se llamará solo una vez 500 milisegundos después de que el usuario haya dejado de escribir, reduciendo significativamente el número de solicitudes enviadas al servidor.

#### ¿Sin Librerías?

Implementar debouncing sin librerías en un entorno como React puede ser complejo debido al manejo del `setTimeout`, `clearTimeout`, y la necesidad de memorizar funciones con `useMemo` o `useCallback`.

```jsx
function useDebouncedFunction(fn, delay) {
  const timeoutRef = useRef(null)

  const debouncedFn = useCallback(
    (...args) => {
      if (timeoutRef.current) {
        clearTimeout(timeoutRef.current)
      }
      timeoutRef.current = setTimeout(() => {
        fn(...args)
      }, delay)
    },
    [fn, delay]
  )

  return debouncedFn
}

function SearchComponent() {
  const [query, setQuery] = useState("")
  const fetchSuggestions = (query) => {
    // Llamada a la API
  }

  const debouncedFetchSuggestions = useDebouncedFunction(fetchSuggestions, 500)

  return (
    <input
      value={query}
      onChange={(e) => {
        setQuery(e.target.value)
        debouncedFetchSuggestions(e.target.value)
      }}
    />
  )
}
```

Le he dado la oportunidad, pero no he recibido el resultado esperado usando como ejemplo el anterior código.

#### En resumen

- Mejora del rendimiento
  - **Reducción de llamadas innecesarias**: Al limitar la frecuencia de ejecución de una función, se evitan múltiples llamadas innecesarias que podrían sobrecargar el sistema.
  - **Optimización de recursos**: Al debouncing funciones que se ejecutan en respuesta a eventos frecuentes (como `scroll` o `resize`), se optimiza el uso de CPU y memoria.
- Experiencia de usuario
  - **Evitar respuestas lentas**: Demasiadas solicitudes al servidor pueden ralentizar la aplicación. El debouncing ayuda a evitar esto, proporcionando una experiencia más fluida.
  - **Prevención de comportamiento errático**: Las actualizaciones frecuentes de la interfaz de usuario pueden causar parpadeos o comportamiento errático. El debouncing ayuda a mantener la interfaz más estable y agradable.
- Casos de uso
  - **Búsquedas en tiempo real**: Al escribir en un cuadro de búsqueda, las solicitudes a la API para obtener sugerencias se debouncing para evitar demasiadas llamadas.
  - **Validación de formularios**: Validar la entrada del usuario solo después de que hayan dejado de escribir por un momento.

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

### Pruebas con Vitest

A diferencia de Laravel, que integra nativamente PHPUnit, React es una librería de frontend que requiere un enfoque diferente para las pruebas. En el proyecto, se ha utilizado una combinación de herramientas como `@testing-library/react` y `vitest` para realizar pruebas automatizadas.

#### Proceso de Testing de Vite y Funciones Utilizadas

1. **Configuración de Pruebas**: `@testing-library/react` sirve para realizar pruebas en componentes React y `vitest` para organizar y ejecutar nuestras pruebas de forma más estructurada.

2. **Preparación del Entorno de Pruebas**: Mediante React Router DOM (librería usada para el routing), se crea un enrutador de memoria utilizando `createMemoryRouter` y se proporcionan la clave `routes` del objeto creado en `router.jsx` al inicio del proyecto, el cual contiene todas las rutas declaradas.

3. **Ejecución de las Pruebas**:
   - `should render the Home page on "/"`
     - Verifica que la página de inicio se renderice correctamente al navegar a la ruta principal.
     - Se utiliza `screen.findByText` para buscar un elemento que contenga el texto "Descubre una nueva forma de alcanzar tus metas" de forma insensible a mayúsculas y minúsculas.
   - `should render the Community page on "/community"`
     - Verifica que la página de comunidad se renderice correctamente al navegar a la ruta "/community".
     - Busca un elemento que contenga el texto "Notas de la comunidad".
   - `should render the Discord page on "/discord"`
     - Verifica que la página de Discord se renderice correctamente al navegar a la ruta "/discord".
     - Busca un elemento que contenga el texto "Te presentamos a MasterNote Bot".
   - `should render the Page Not Found on invalid route`
     - Verifica que se muestre la página de error 404 cuando se navega a una ruta no válida.
     - Busca un elemento que contenga el texto "404".

**Resultado de las pruebas**

```bash

 ✓ __tests__/App.test.jsx (4)
   ✓ App Routes (4)
     ✓ should render the Home page on "/"
     ✓ should render the Community page on "/community"
     ✓ should render the Discord page on "/discord"
     ✓ should render the Page Not Found on invalid route

 Test Files  1 passed (1)
      Tests  4 passed (4)
   Start at  19:18:42
   Duration  1.20s (transform 337ms, setup 68ms, collect 493ms, tests 117ms, environment 259ms, prepare 173ms)

```

4. **Consideraciones Futuras**: Actualmente, estas son solo algunas de las pruebas que se han implementado. La idea es agregar más pruebas en futuras versiones para cubrir más casos de uso. 

Es importante recalcar, que las pruebas no se limitan a las declaradas anteriormente; de forma manual, se ha estado probando el proyecto en diferentes entornos (dispositivos, navegadores, servidores, hostings, etc.) con el fin de abarcar un amplio estudio de pruebas de compatibilidad y rendimiento.

Las pruebas automatizadas permiten 'reutilizar' ese esfuerzo hecho anteriormente para verificar que nuevos cambios funcionen correctamente sobre las funcionalidades existentes, así permitiendo una mejor agilidad en el desarrollo.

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

## Intersection Observer API

El debate sobre la eficiencia de las llamadas a la API y la experiencia del usuario ha sido fundamental en este proyecto. Especialmente, he profundizado en la comprensión completa del funcionamiento y las etapas para enviar y recibir datos entre estos sistemas.

JavaScript ha proporcionado un estándar importante desde 2016-2017 con la [Intersection Observer de W3C](https://www.w3.org/standards/history/intersection-observer/). Fue en el centro de estudios donde me familiaricé con esta compleja pero simplificada API.

La manera en que se observan los elementos ha mejorado significativamente gracias a esta API. Aunque puede ser compleja de entender al principio, su estructura limpia y su capacidad para optimizar funcionalidades la hacen invaluable.

En el proyecto, se utiliza en diferentes apartados para gestionar elementos como el listado de notas comunitarias, las notas personales de los usuarios y en el buscador de los temas asignables a las notas. Su flexibilidad han contribuido enormemente a la mejora de la experiencia del usuario y a la optimización del rendimiento del sitio.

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

## Framer Motion

Framer Motion es una biblioteca que permite crear animaciones complejas y fluidas con una sintaxis simple y declarativa. Es particularmente útil para un desarrollo Front-end donde se busca implementar animaciones dinámicas sin la complejidad que a menudo conlleva el uso de CSS o JavaScript puro.

### ¿Qué es Framer Motion?

Framer Motion proporciona una API intuitiva para manejar animaciones de componentes React. Ofrece varias ventajas, como la capacidad de animar cualquier propiedad CSS, transiciones suaves, y la gestión de animaciones de entrada y salida de componentes con facilidad.

### Ejemplo Básico de Configuración

A continuación, un ejemplo sencillo de cómo configurar una animación básica usando Framer Motion:

```jsx
import { motion } from 'framer-motion'

const ExampleComponent = () => {
  return (
    <motion.div
      initial={{ opacity: 0 }}
      animate={{ opacity: 1 }}
      transition={{ duration: 1 }}
    >
      ¡Hola, mundo!
    </motion.div>
  );
};

export default ExampleComponent
```

En este ejemplo:
- `initial` define el estado inicial de la animación.
- `animate` define el estado final de la animación.
- `transition` configura la duración de la transición.

#### Comparación con CSS

Crear la misma animación en CSS puede ser más verboso:

```css
/* styles.css */
.fade-in {
  opacity: 0;
  transition: opacity 1s;
}

.fade-in.visible {
  opacity: 1;
}
```

```jsx
import React, { useEffect, useState } from 'react'
import './styles.css'

const ExampleComponent = () => {
  const [visible, setVisible] = useState(false)

  useEffect(() => {
    setVisible(true)
  }, [])

  return (
    <div className={`fade-in ${visible ? 'visible' : ''}`}>
      ¡Hola, mundo!
    </div>
  )
}

export default ExampleComponent
```

Con CSS, necesitamos manejar manualmente la clase `visible` para activar la animación, lo cual puede ser más propenso a errores.

### Animaciones de Salida

Una de las áreas donde Framer Motion brilla es en las animaciones de salida. Con CSS, gestionar animaciones de salida puede ser complicado, especialmente cuando necesitamos eliminar elementos después de la animación.

Con Framer Motion, podemos manejar esto fácilmente usando el componente `AnimatePresence`:

```jsx
import { motion, AnimatePresence } from 'framer-motion'
import { useState } from 'react'

const ExampleComponent = () => {
  const [isVisible, setIsVisible] = useState(true)

  return (
    <>
      <button onClick={() => setIsVisible(!isVisible)}>
        Toggle Visibility
      </button>
      <AnimatePresence>
        {isVisible && (
          <motion.div
            initial={{ opacity: 0 }}
            animate={{ opacity: 1 }}
            exit={{ opacity: 0 }}
            transition={{ duration: 1 }}
          >
            ¡Hola, mundo!
          </motion.div>
        )}
      </AnimatePresence>
    </>
  )
}

export default ExampleComponent
```

En este ejemplo:
- `initial` define el estado inicial de la animación.
- `animate` define el estado final de la animación.
- `exit` define la animación de salida.
- `AnimatePresence` se asegura de que las animaciones de salida se reproduzcan antes de que el componente sea eliminado del Virtual DOM.

Lograr eso con CSS, requiere más trabajo y puede ser menos intuitivo.

```jsx
import React, { useEffect, useState } from 'react'
import './styles.css'

const ExampleComponent = () => {
  const [isVisible, setIsVisible] = useState(true)

  useEffect(() => {
    if (!isVisible) {
      const timer = setTimeout(() => setIsVisible(null), 1000)
      return () => clearTimeout(timer)
    }
  }, [isVisible])

  return (
    <>
      <button onClick={() => setIsVisible(!isVisible)}>
        Toggle Visibility
      </button>
      {isVisible !== null && (
        <div className={`fade-in-out ${isVisible ? '' : 'hidden'}`}>
          ¡Hola, mundo!
        </div>
      )}
    </>
  )
}

export default ExampleComponent
```

En este caso, necesitamos manejar manualmente la clase `hidden` y utilizar un temporizador para eliminar el componente del DOM (Virtual) después de la animación.

## Sobre las Cookies

Obligatorias al ser de carácter técnico, según la Reglamento General de Protección de Datos y la Directiva sobre Privacidad y Comunicaciones Electrónicas de la Unión Europea. Más información en [About Cookies](https://www.aboutcookies.org) y en [GDPR](https://eur-lex.europa.eu/legal-content/es/TXT/?uri=CELEX%3A32016R0679)

Se almacena el cada navegador las siguientes claves:

- **theme**: Al cargar la página, el proveedor central intentará asignar el tema por defecto de la aplicación según lo almacenado en `theme`. En caso de que no exista la clave, se le asignará el tema por defecto del sistema mediante la propiedad CSS [prefers-color-scheme](https://developer.mozilla.org/en-US/docs/Web/CSS/@media/prefers-color-scheme). El valor cambia cuando el usuario elige la preferencia del tema mediante los botones de opciones en la barra de navegación, tanto en modo escritorio (posibilidad de asignar el tema del sistema) o en modo móvil (toggle entre modo claro y oscuro).
- **cookieConsent**: Se almacena un string donde el cual se usa para verificar si el usuario aceptó las cookies en el pasado. Las cookies son aceptadas automáticamente si el usuario navega por el sitio web Home durante al menos 5 segundos. No se le volverá a preguntar al menos que se remuevan del navegador.
- **accessToken**: Credencial para iniciar sesión en la API y necesaria para identificar al usuario y permitir obtener y escribir recursos sobre el sistema de persistencia. Al cerrar sesión en la web, el token es invalidado por la API y removido del almacenamiento local. También se le permite a un propietario de una serie de tokens invalidar todos los creados excepto el token desde cual hace la solicitud.

<img width="361" alt="image" src="https://github.com/tianqueal/Proxecto-DAW-23-24/assets/132884719/f8530533-ec7c-4c24-80f1-b11371191766">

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

## Pruebas con Jest

Jest es un popular framework de pruebas para JavaScript que proporciona una sintaxis simple para escribir pruebas unitarias y de integración.

#### 1. Pruebas Unitarias

Las pruebas unitarias se centran en probar unidades individuales de código, como funciones o métodos, de manera aislada.

**Ejemplo de una Prueba Unitaria:**
```js
test("Ping Command Test", async () => {
  const interaction = {
    reply: jest.fn(),
  }

  await commandsMap.get("ping")(interaction)

  expect(interaction.reply).toHaveBeenCalledWith("Pong!")
})
```

Esta prueba verifica si el comando "ping" responde con "Pong!" cuando se recibe una interacción.

#### 2. Pruebas de Integración

Las pruebas de integración se centran en probar cómo interactúan diferentes componentes o partes del sistema. En el contexto de un bot de Discord, esto podría implicar probar cómo se manejan las interacciones de usuario y cómo el bot responde a diferentes eventos.

**Ejemplo de una Prueba de Integración:**
```js
test("Bot Initialization Test", async () => {
  // Simular el evento 'ready' del bot
  client.emit("ready")

  // Verificar si el bot está listo después de la inicialización
  expect(client.user).toBeDefined()
})
```

Esta prueba verifica si el bot se inicializa correctamente y emite el evento "ready".

#### 3. Pruebas de Mocking

El mocking es una técnica común en las pruebas donde se crean objetos simulados (mocks) para simular el comportamiento de objetos reales. En este contexto, implicar simular interacciones de usuario, respuestas del bot y eventos de Discord.

**Ejemplo de Mocking:**
```js
jest.mock("discord.js")

describe("Bot Tests", () => {
  let client

  beforeAll(() => {
    client = new Client()
    Client.mockImplementation(() => client)
  })

  // Pruebas de comandos, eventos, etc.
})
```

En este ejemplo, `discord.js` se está simulando para evitar realizar llamadas reales a la API de Discord durante las pruebas.
Otra alternativa es tener una segunda aplicación para hacer pruebas y realizar llamadas a la API de Discord, pero en diferentes entornos puede no ser lo recomendable:

<img width="355" alt="image" src="https://github.com/tianqueal/Proxecto-DAW-23-24/assets/132884719/cbc12cfb-d0d2-42af-a7f2-019fed6b3e2e">

### Resultado de la prueba 'Ping'

```bash

 PASS  __test__/bot.test.js
  Bot Tests
    ✓ Ping Command Test (1 ms)

Test Suites: 1 passed, 1 total
Tests:       1 passed, 1 total
Snapshots:   0 total
Time:        0.587 s, estimated 1 s
Ran all test suites.

```

# Referencias

- [Introducción a React](https://www.microverse.org/blog/introduction-to-reactjs-a-guide-for-beginners)
- [Vitest with React Testing Library In React](https://victorbruce82.medium.com/vitest-with-react-testing-library-in-react-created-with-vite-3552f0a9a19a)
- [Lazy - Documentación oficial de React](https://react.dev/reference/react/lazy).
- [React Router DOM - Documentación oficial](https://reactrouter.com/web/guides/quick-start).
- [Editor.js - Documentación oficial](https://editorjs.io/).
- [TailwindCSS - Documentación oficial](https://tailwindcss.com/docs).
- [Discord.js - Documentación oficial](https://discord.js.org).
- [Implementar Editor.js en React](https://dev.to/sumankalia/how-to-integrate-editorjs-in-reactjs-2l6l)
- [API Precio de la luz](https://api.preciodelaluz.org)
- [Embeds en Discord](https://discordjs.guide/popular-topics/embeds.html)
- [Documentación Discord.js para la versión elegida](https://discord.js.org/docs/packages/discord.js/14.14.1)
- [Testing y Mocking Discord.js](https://dev.to/heymarkkop/how-to-implement-test-and-mock-discordjs-v13-slash-commands-with-typescript-22lc)

Todas las referencias adicionales se encuentran en [MasterNote - Sources](./SOURCES)