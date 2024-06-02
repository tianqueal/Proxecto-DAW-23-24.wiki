# Commands Used in Development

## Back-end

### Create the Project

```bash
# Create a Laravel 10 project
composer create-project laravel/laravel:^10.0 <PROJECT_NAME>

# Sanctum is usually pre-installed, if not:
composer require laravel/sanctum

# Implement Sanctum
php artisan vendor:publish --provider="Laravel\Sanctum\SanctumServiceProvider"
```

### Create i18n Files

```bash
composer require laravel-lang/publisher laravel-lang/lang laravel-lang/attributes --dev
php artisan vendor:publish --provider="LaravelLang\Publisher\ServiceProvider"
```

### Create Database Migrations

```bash
# This creates the database models
# The arguments -cmf --api generate a controller with functions intended for an API,
# -m for the database migration,
# and -f creates a model factory for testing or seeding data.
# --api is an argument to generate only the functions necessary for API use.
php artisan make:model Note --all --api

php artisan make:model Topic --all --api

php artisan make:model Role --all --api

php artisan make:controller NoteCommunityController --api
php artisan make:controller NoteTopicController --api

# The User model does not come with a default controller or seeder.
php artisan make:controller UserController --api
php artisan make:seeder UserSeeder

# Create pivot tables
php artisan make:migration create_note_topic_table

php artisan make:migration create_role_user_table
```

### Authentication Controller

```bash
# Manages registration, login, and logout
php artisan make:controller AuthController
```

### Request Files

The following files define the data type rules received by the API.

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

### Resource Files

These allow for an orderly, controlled, and customized output of data in JSON format.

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

Policies control who can access a specific resource. Additionally, they reduce the logic load in controllers, resulting in cleaner code.

```bash
# In case the files are not included with the --all parameter when creating the model
# If naming conventions are followed, it's not necessary to specify the model referred to.
php artisan make:policy UserPolicy
php artisan make:policy NotePolicy
php artisan make:policy TopicPolicy
```

### Rules

```bash
# Rule to verify email or username during login
php artisan make:rule EmailOrUsername
```

### Middlewares

The intention is to create different middlewares to develop the application optimally, filtering HTTP traffic and dividing code logic, following the framework's pattern:

- Role verification
- Rate limiting
- CORS
- Ownership verification

```bash
# Example to create a middleware to verify a user's role
php artisan make:middleware CheckUser
php artisan make:middleware EnsureEmailIsVerified
php artisan make:middleware CorsMiddleware
php artisan make:middleware PublicCorsMiddleware
```

### Mail

#### Controller for Account Verification

```bash
php artisan make:controller VerificationController
```

#### Get Laravel's Default Notification Views

```bash
# This is required to modify the Blade view of the email verification message.
php artisan vendor:publish --tag=laravel-notifications
php artisan vendor:publish --tag=laravel-mail
```

#### Create a Notification for Sending Emails

```bash
php artisan make:notification CustomVerifyEmail
```

#### Simulate Sending Test Emails

This file is needed to test the email verification views.

```bash
php artisan make:mail TestMail
```

And use Tinker for this:

```bash
# php artisan tinker
\Mail::to('test@example.com')->send(new \App\Mail\TestMail())
```

### Migration

After generating and completing the migration and Factory files, proceed to migrate the database with the following command:

```bash
php artisan migrate --seed

# Or if you need to clear and refill the tables
php artisan migrate:refresh --seed
```

### Administrator

For an admin user role, it's best to separate the logic of the controllers for each action by users with different privileges.

Additional controllers have been created to perform actions on users, notes (deletion and status change of public notes), and topics.

```bash
php artisan make:controller AdminUserController
php artisan make:controller AdminTopicController
...
```

Additionally, control the input data through Request rules:

```bash
php artisan make:request BaseTopicRequest
php artisan make:request UpdateAdminNoteRequest
...
```

And additional rules to protect user privacy:

```bash
php artisan make:rule NoteIsPublic
```

### Tests

During the creation and development of the application, unit and feature tests will be generated.

```bash
# Unit tests
php artisan make:test UserTest --unit

# Feature tests
php artisan make:test UserModelTest

# For controllers
php artisan make:test AuthControllerTest
```

Example of the last API test:

<img width="873" alt="image" src="https://github.com/tianqueal/Proxecto-DAW-23-24/assets/132884719/415ff3d8-9434-4225-be59-493f85a13372">

### Standard

This project complies with the PSR-12 standard. One way to verify and correct the code is with the `php-cs-fixer` tool developed by the [Symfony team on their GitHub](https://github.com/PHP-CS-Fixer/PHP-CS-Fixer), which governs the code under a number of standards, including PSR-12.

```bash
mkdir -p tools/php-cs-fixer  
composer require --working-dir=tools/php-cs-fixer friendsofphp/php-cs-fixer

tools/php-cs-fixer/vendor/bin/php-cs-fixer fix .
```

## Front-end

### Create the Project

Vite.js will be used for the project's front-end. In short, Vite is a development environment that facilitates web application creation, providing instant start-up times and fast page reloads, thanks to its utilization of native browser support for ES modules.

```bash
# This project uses pnpm as a package manager for better optimization than npm. However,
# it is possible to use npm without issue, simply replacing pnpm with npm in each command.
pnpm create vite@latest
# React -> JavaScript + SWC

# Navigate to the project folder generated by Vite and install the missing dependencies
pnpm i
```

SWC is a compiler similar to Babel but written in Rust (faster) that converts JSX into JavaScript code understandable by a browser. Additionally, it extends compatibility with older web browsers. This project ensures compatibility with modern web browsers.

### Install Dependencies

You can install all dependencies by separating each with spaces; however, some are needed only in development mode.

```bash
pnpm i -D tailwindcss postcss autoprefixer

# This publishes the configuration files that need to be completed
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

Possibly the lesser-known dependency here is SWR.

SWR is a React library developed by Vercel for managing remote data. Its use is justified by its main advantages:

- Performance: SWR first returns the data from the cache (stale), then sends the fetch request (revalidate), allowing an application to remain fast and responsive.
- Real-time synchronization: SWR automatically revalidates data in the background when the browser regains focus or the internet connection is restored, keeping data always synchronized.
- Automatic retries: SWR uses an exponential retry strategy for failed requests, making it useful in unstable network environments.

### Installing Editorjs Blocks

Editorjs has the advantage of being completely modular, so installing new components is really easy. 
In the official GitHub [GitHub codex-team/editor.js](https://github.com/codex-team/editor.js), you can list some of the compatible blocks, both created by the developers and by the community. Yes, it is possible to create custom blocks, which is one of the potential future improvements for this project. The API is well documented and is supported by a large community.

For this project, the following blocks will be used:
- Heading
- Marker
- Checklist

```bash
pnpm i @editorjs/editorjs --save
pnpm i --save @editorjs/header
pnpm i --save @editorjs/paragraph
pnpm i --save @editorjs/marker
pnpm i --save @editorjs/inline-code
pnpm i --save @editorjs/code
pnpm i --save @editorjs/simple-image
pnpm i --save @editorjs/checklist

...
```