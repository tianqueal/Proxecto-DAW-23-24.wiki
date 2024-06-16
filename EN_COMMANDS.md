# Commands used in development

## Back-end

### Create the project

```bash
# Create a Laravel 10 project
composer create-project laravel/laravel:^10.0 <PROJECT_NAME>

# Sanctum is usually included by default, if not
composer require laravel/sanctum

# Implement Sanctum
php artisan vendor:publish --provider="Laravel\Sanctum\SanctumServiceProvider"
```

### Create i18n files

```bash
composer require laravel-lang/publisher laravel-lang/lang laravel-lang/attributes --dev
php artisan vendor:publish --provider="LaravelLang\Publisher\ServiceProvider"
```

### Create database migrations

```bash
# Models for the database are created here
# The arguments -cmf --api generate a controller with functions intended for an API,
# -m the database migration
# and -f creates a model factory for testing or data seeding
# --api is an argument to generate only the necessary functions for use as an API
php artisan make:model Note --all --api

php artisan make:model Topic --all --api

php artisan make:model Role --all --api

php artisan make:controller NoteCommunityController --api
php artisan make:controller NoteTopicController --api

# The User model does not come with a controller or seeder by default
php artisan make:controller UserController --api
php artisan make:seeder UserSeeder

# Creation of intermediate tables
php artisan make:migration create_note_topic_table

php artisan make:migration create_role_user_table
```

### Authentication controller

```bash
# Registration, login, and logout are managed here
php artisan make:controller AuthController
```

### Request files

The following files define the data type rules received by the API

```bash
php artisan make:request StoreUserRequest
php artisan make:request UpdateUserRequest
php artisan make:request BaseUserRequest

php artisan make:request UpdateNoteRequest
php artisan make:request StoreNoteRequest
php artisan make:request BaseNoteRequest

php artisan make:request UpdateNoteTopicRequest
php artisan make:request StoreNoteTopicRequest
php artisan make:request BaseNoteTopicRequest

php artisan make:request LoginRequest
php artisan make:request RegisterRequest

php artisan make:request EmailVerificationRequest
```

### Resource files

Allow for orderly, controlled, and customized output of data in JSON format

```bash
php artisan make:resource UserCollection
php artisan make:resource UserResource

php artisan make:resource TopicCollection
php artisan make:resource TopicResource
php artisan make:resource TopicWithoutNameResource

php artisan make:resource NoteCollection
php artisan make:resource NoteResource
php artisan make:resource NoteCommunityResource
php artisan make:resource NoteContentResource
php artisan make:resource NoteTopicResource

php artisan make:resource RoleCollection
php artisan make:resource RoleResource
```

### Policies

Policies are used to control who can access a specific resource. Additionally, they reduce logic overhead in controllers, allowing for cleaner code.

```bash
# If files are not included with the --all parameter when creating the model
# If naming conventions are followed, it is not necessary to specify which model to refer to
php artisan make:policy UserPolicy
php artisan make:policy NotePolicy
php artisan make:policy TopicPolicy
```

### Rules

```bash
# Rule to verify email or username on login
php artisan make:rule EmailOrUsername
```

### Middlewares

The intention is to create different Middlewares to develop the application optimally, filtering HTTP traffic and separating logic from code, following the pattern used by the Framework:

- Role verification
- Rate limiting
- CORS
- Ownership verification

```bash
# Example to create a middleware that can verify a user's role
php artisan make:middleware CheckUser
php artisan make:middleware EnsureEmailIsVerified
php artisan make:middleware CorsMiddleware
php artisan make:middleware PublicCorsMiddleware
```

### Mail

#### Controller for account verification

```bash
php artisan make:controller VerificationController
```

#### Get the default view of Laravel notifications

```bash
# In this case, it is required to modify the Blade view of the email verification message
php artisan vendor:publish --tag=laravel-notifications
php artisan vendor:publish --tag=laravel-mail
```

#### Create a notification for sending emails

```bash
php artisan make:notification CustomVerifyEmail
```

#### Simulate sending test emails

This file is needed to test the view of the verification emails

```bash
php artisan make:mail TestMail
```

And for that, Tinker will be used
```bash
# php artisan tinker
\Mail::to('test@example.com')->send(new \App\Mail\TestMail())
```
### Migration
After generating and completing migration files and Factories, proceed to migrate the database with the following command

```bash
php artisan migrate --seed

# Or if you need to delete the contents of the tables and complete them again
php artisan migrate:refresh --seed
```

### Administrator

For the role of an administrator user, it is best to separate the logic of controllers for each action of a user with different privileges.

Additional controllers have been created to perform actions on users, notes (deletion and change of state of public notes), and topics.

```bash
php artisan make:controller AdminUserController
php artisan make:controller AdminTopicController
...
```

In addition to controlling input data through Request rules

```bash
php artisan make:request BaseTopicRequest
php artisan make:request UpdateAdminNoteRequest
...
```

And additional rules to protect user privacy
```bash
php artisan make:rule NoteIsPublic
```

### Testing

During the creation and development of the application, unit and feature tests will be generated

```bash
# Unit tests
php artisan make:test UserTest --unit

# Feature tests
php artisan make:test UserModelTest

# For controllers
php artisan make:test AuthControllerTest
```

### Standard

This project complies with the PSR-12 standard. One way to verify and correct the code is with the `php-cs-fixer` tool developed by the Symfony team [on their GitHub](https://github.com/PHP-CS-Fixer/PHP-CS-Fixer), which governs the code under a series of regulations, including PSR-12.

```bash
mkdir -p tools/php-cs-fixer  
composer require --working-dir=tools/php-cs-fixer friendsofphp/php-cs-fixer

tools/php-cs-fixer/vendor/bin/php-cs-fixer fix .
```

## Front-end

### Create the project

Vite.js will be used for the front-end part of the project. In a nutshell, Vite is a development environment that facilitates the creation of web applications, providing instant startup times and fast page reloads, thanks to its use of the browser's native support for ES modules (ECMAScript)

```bash
# pnpm is used as the package manager in this project for being more optimized than npm. However,
# it is possible to use npm without any problems, simply by changing pnpm to npm in each command
pnpm create vite@latest
# React -> JavaScript + SWC

# Navigate to the project folder generated by Vite and execute and install the missing dependencies
pnpm i
```

SWC is a compiler similar to Babel, but written in Rust (faster) that converts JSX into JavaScript code understandable by a browser. Additionally, it extends compatibility with other older web browsers. This project ensures compatibility with modern web browsers.

### Dependency Installation

It is possible to install all dependencies by separating each one by spaces; although some are only needed in development mode

```bash
pnpm i -D tailwindcss postcss autoprefixer

# This publishes the configuration files that must be completed
pnpx tailwindcss init -p

pnpm i prop-types
pnpm i react-router-dom
pnpm i editorjs
pnpm i axios
pnpm add swr
pnpm i react-toastify
pnpm i framer-motion
pnpm i react-content-loader --save

# Dependencies for the editor
pnpm i prettier-plugin-tailwindcss -D
```
Possibly unfamiliar here is SWR.

SWR is a React library developed by Vercel used for remote data management. Its main advantages are justified by:
- Performance: SWR first returns data from the cache (stale), then sends the fetch request (revalidate), allowing an application to remain fast and responsive.
- Real-time synchronization: SWR automatically revalidates data in the background when the browser regains focus or the internet connection is restored, keeping the data always synchronized.
- Automatic retries: SWR uses an exponential retry strategy for failed requests, making it useful in unstable network environments.

### Installation of Editorjs blocks

Editorjs has the advantage of being completely modular, so installing new components is really easy. 
On the official GitHub [GitHub codex-team/editor.js](https://github.com/codex-team/editor.js), you can list some of the compatible blocks, both created by the developers themselves and some made by the community. So yes, it is possible to create custom blocks and it is really one of the possible future improvements of this project. The API is very well documented and is reinforced by the extensive existing community.

For the project, the following blocks will be used:
- Heading
- Marker
- Checklist
- Code / Inline Code
- Table

```bash
pnpm i @editorjs/editorjs --save
pnpm i --save @editorjs/header
pnpm i --save @editorjs/paragraph
pnpm i --save @editorjs/marker
pnpm i --save @editorjs/inline-code
pnpm i --save @editorjs/code
pnpm i --save @editorjs/simple-image
pnpm i --save @editorjs/checklist
pnpm i --save @editorjs/table

...

```

### Testing

During my learning journey with React, I've come across some testing libraries that facilitate automated testing of functionalities. In the project, only the essential ones will be generated.

```bash

pnpm i vitest @testing-library/react @testing-library/jest-dom

```

## Discord API Client

### Create the project

```bash

pnpm init -y

pnpm i discord.js

pnpm i dotenv --save

pnpm i express --save

pnpm i undici

pnpm i express-rate-limit

pnpm i sanitize-filename
```

### Testing with Jest

```bash

npm i --save-dev jest

```