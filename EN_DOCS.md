# Technical Documentation on Project Configuration

## Table of Contents
1. [Introduction](#introduction)
2. [Technologies Used](#technologies-used)
3. [Laravel Framework](#laravel-framework)
   - [How is the API Configured?](#how-is-the-api-configured)
   - [Clients](#clients)
   - [Routes](#routes)
   - [Controllers](#controllers)
   - [Migrations and Seeders](#migrations-and-seeders)
   - [Mail](#mail)
   - [Policies](#policies)
   - [Internationalization](#internationalization)
   - [Middlewares](#middlewares)
   - [Rate Limit](#rate-limit)
   - [PSR-12](#psr-12)
   - [Testing with PHPUnit](#testing-with-phpunit)
4. [Front-end](#front-end)
   - [ReactJS](#reactjs)
     - [What is React?](#what-is-react)
     - [Why Not TypeScript?](#why-not-typescript)
     - [Directories](#directories)
     - [Authentication](#authentication)
     - [Form Validation](#form-validation)
     - [Debouncing](#debouncing)
     - [Lazy Loading](#lazy-loading)
     - [Testing with Vitest](#testing-with-vitest)
   - [React Router DOM](#react-router-dom)
   - [Intersection Observer API](#intersection-observer-api)
   - [Editorjs](#editorjs)
   - [TailwindCSS](#tailwindcss)
   - [Framer Motion](#framer-motion)
   - [About Cookies](#about-cookies)
5. [Discord Client](#discord-client)
   - [What Functions Does the Bot Have?](#what-functions-does-the-bot-have)
   - [Pre-development Testing](#pre-development-testing)
   - [Commands](#commands)
   - [Testing with Jest](#testing-with-jest)

# Introduction

This document aims to briefly describe how each technology has been implemented in the various functions of the application.

This project represents the culmination of numerous knowledge gained throughout the academic course, along with intense self-directed learning and the application of technologies in real environments, skills that I have developed during my internship at the company. Every line of code, every technical decision, reflects not only the theory learned in the classrooms but also the practical experience and challenges overcome in the professional world.

The implementation of this application is a testimony to my dedication, effort, and passion for technology. It is a mosaic of advanced techniques and innovative tools, united with the purpose of creating a functional and efficient solution. The integration of multiple technologies not only demonstrates a deep understanding of each one but also the ability to combine them to solve complex and real problems.

Additionally, all commands used to develop both the front-end and the back-end are documented in [Commands](https://github.com/tianqueal/Proxecto-DAW-23-24/wiki/ES_DOCS/ES_COMMANDS), providing a replicable reference for any developer wishing to understand and reproduce this project.

This work is not just an academic project; it is a reflection of my learning journey, my ability to face and overcome technological challenges, and my commitment to excellence. I am excited to present this work, which is a significant milestone in my professional development and a solid step towards my future in the technology world.

# Technologies Used

**Backend**:
  - Laravel Framework 10:
      - PHP 8.2
      - Eloquent ORM
      - RESTful API
      - Sanctum Auth
      - Object-Oriented Programming
      - Model-View-Controller Design Pattern
      - PHPUnit
  - Database Management System:
      - MariaDB 10.11
      - SQLite (for testing)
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
      - Design Patterns: Singleton, Context API, Custom Hook, Lazy Loading
  - TailwindCSS
  - React Toastify
  - Framer Motion
  - Vitest

**Cloud Deployment**

Google Cloud Run artifact service.

- Apache web server for API: Apache is serving as the web server handling API requests.
- Nginx web server (Alpine) for Frontend client: Nginx on an Alpine image is serving static files for the frontend client.
- Express.js server for Discord.js client: Express.js is serving as the web server for the Discord.js client.

Everything is deployed to the cloud with a simple approved commit to the `deploy` branch.

**Continuous Integration (CI) with GitHub Actions**

Implementation of automated tests to validate incoming code to the `main` branch. Workflows run automatically during the creation of a Pull Request, checking the code status through the defined tests for each service. This process ensures that only code that meets established quality and functionality standards is integrated.

**Monitoring Service Status**

Tools like UptimeRobot allow recording statistics on the performance, status, and connection of deployed services. On the repository's homepage, you can visualize the status of the API, Frontend, and Discord client with the Badgets from Shields.io.

# Laravel Framework

<img width="782" alt="image" src="https://github.com/tianqueal/Proxecto-DAW-23-24/assets/132884719/7a372180-930b-4a92-a3c7-5a00100d4cbd">

## How is the API set up?

The API has been built in Laravel, following the typical Model-Controller structure. For the SMTP server, Mailtrap has been used, so in a deployment environment, it may not work correctly. It's important to remember that Laravel's resources and files have been created using Artisan, following naming conventions.

Accessing the API through a client other than the Front-end requires declaring the 'Accept' Header as 'application/json' to indicate to Laravel the correct format to access the resources.

For example:

```bash
curl --location '{API_URL}/api/v1/' \
--header 'Accept: application/json' \
```

Requests are handled through Middlewares. Examples include CORS and i18n (Internationalization).

The configuration files `config/*` and `.env` are important places to change parameters if you want to change the API environment.
- `conf/app.php`: Here you can find data such as localization, timezone, default env file, etc.
- `config/default_roles.php`: Contains the default roles of the application.
- `.env`: App name, database credentials, SMTP servers, Redis, Vite plugin, etc.

### Public Access

The Middleware controlling public access is located at `app/Http/Middleware/PublicCors.php`.
Access is allowed from any origin.

### Authenticated Access

The Middleware controlling authenticated access is located at `app/Http/Middleware/Cors.php`.
Access is only allowed from the specified origin (CLIENT_URL) in the .env file.

## Clients

In the current version of the project, two clients have been developed to interact with the API, each with its unique functionalities or common characteristics.

The following table reflects the clients and the possibilities of accessing functionalities, or it can be seen as a possible **Roadmap** for future improvements.

| Functionality | HTTP Client | Web Frontend Client | Discord API Client |
| --------------|-------------|---------------------|--------------------|
| Get data from the root route of the API | ✅ | ❌ | ✅ |
| List community notes | ✅ | ✅ | ✅ |
| Filter community notes by content and topics | ✅ | ✅ | ✅ |
| Filter community notes by user identifier or username | ✅ | ❌ | ➖ (only by username) |
| Show a community note by identifier | ✅ | ✅ | ✅ |
| List available topics | ✅ | ✅ | ✅ |
| Filter available topics by name | ✅ | ✅ | ✅ |
| Show a topic by identifier | ✅ | ❌ | ❌ |
| Register; login and logout; and verify account on the platform | ✅ | ✅ | ❌ |
| Request to resend the verification email | ✅ | ✅ | ❌ |
| List notes of the authenticated user | ✅ | ✅ | ❌ |
| Filter notes of the authenticated user by content and topics | ✅ | ✅ | ❌ |
| Create, read, update, and delete notes of the authenticated user | ✅ | ✅ | ❌ |
| List deleted notes of the authenticated user | ✅ | ❌ | ❌ |
| Restore a deleted note of the authenticated user | ✅ | ❌ | ❌ |
| Permanently delete a deleted note of the authenticated user | ✅ | ❌ | ❌ |
| Restore a deleted note of the authenticated user | ✅ | ❌ | ❌ |
| List topics of a note of the authenticated user | ✅ | ✅ | ❌ |
| Sync topics of a note of the authenticated user | ✅ | ✅ | ❌ |
| Publish a note of the authenticated user in the community | ✅ | ✅ | ❌ |
| Unpublish a note of the authenticated user in the community | ✅ | ✅ | ❌ |
| Show information of the authenticated user | ✅ | ✅ | ❌ |
| Logout the authenticated user on other devices | ✅ | ✅ | ❌ |
| List all users as an admin user | ✅ | ✅ | ❌ |
| Create, read, update, and delete users as an admin user | ✅ | ✅ | ❌ |
| Read, update, and delete the status of a note in the community as an admin user | ✅ | ✅ | ❌ |
| Create, read, update, and delete topics as an admin user | ✅ | ➖ (only read and delete) | ❌ |
| List all roles as an admin user | ✅ | ❌ | ❌ |
| Create, read, update, and delete roles as an admin user | ✅ | ❌ | ❌ |
| List application statistics | ✅ | ✅ | ❌ |

## Routes

Routes are defined in `routes/api.php`.
In that file, it's possible to add new API endpoints for new functionalities.

Laravel doesn't have native integration with parameter filters, although there are different libraries that facilitate their integration.
To add new filters to the API, they can be included in the `app/Filters` directory. Since it's not a standard, recommendations from the community have been followed.

### Example routes for public access

| Method | URI | Description |
|---------|-----|-------------|
| `GET` | `api/v1/public/communityNotes` | Get public notes in descending order using pagination. |
| `GET` | `api/v1/public/communityNotes/{noteId}` | Get the full content of a public note. |
| `GET` | `api/v1/public/communityNotes?topicId[]={topicId}` `api/v1/communityNotes?topicId[]={topicId}&topicId[]={topicId}&...` | Filter notes by topics (non-exclusive). |
| `GET` | `api/v1/public/communityNotes?userId={userId}` | Filter notes by author. |

### Example routes for authentication

> Warning: Cors Middleware commented (disabled) in the source code

Some of the routes that require being on the requested origin:

| Method | URI | Description |
|---------|-----|-------------|
| `POST` | `api/v1/login` | Allows logging into the application. Returns the access token and information of the identified user. |
| `POST` | `api/v1/register` | Allows registering in the application. Returns the access token. |
| `GET` | `api/v1/email` | Allows registering in the application. Returns the access token. |

Example for logging in:

```bash
curl --location '{API_URL}/api/v1/login' \
--header 'Accept: application/json' \
--header 'Accept-Language: en' \
--header 'Content-Type: application/json' \
--data '{
    "email_or_username": "admin",
    "password": "Abcd12345$"
--header 'Cookie: XSRF- ... ' \
}'
```

### Summary of API v1 routes

| Method  | URI                                   | Access Level | Description |
|---------|---------------------------------------|--------------|-------------|
| `GET`   | `sanctum/csrf-cookie`                 | All          | Get the XSRF-TOKEN Cookie, which is necessary to handle CSRF (Cross-Site Request Forgery) protection. |
| `GET`   | `api/v1`                              | All          | Welcome page with basic API information. |
| `GET`   | `api/v1/public/test`                  | All          | Public access test. |
| `GET`   | `api/v1/public/communityNotes`        | All          | List community notes. |
| `GET`   | `api/v1/public/communityNotes/{id}`   | All          | Show a specific community note. |
| `POST`  | `api/v1/register`                     | Guest        | Register a new user. |
| `POST`  | `api/v1/login`                        | Guest        | User login. |
| `GET`   | `api/v1/topics`                       | All          | List available topics. |
| `GET`   | `api/v1/topics/{id}`                  | All          | Show a specific topic. |
| `GET`   | `api/v1/auth/test`                    | User         | Authenticated access test. |
| `POST`  | `api/v1/logout`                       | User         | Logout the authenticated user. |
| `GET`   | `api/v1/email/resend`                 | User         | Resend verification email. |
| `GET`   | `api/v1/notes/trashed`                | User         | List trashed notes. |
| `GET`   | `api/v1/notes/trashed/{trashedNote}`  | User         | Show a specific trashed note. |
| `DELETE`| `api/v1/notes/{trashedNote}/force`    | User         | Permanently delete a note. |
| `POST`  | `api/v1/notes/{trashedNote}/restore`  | User         | Restore a trashed note. |
| `GET`   | `api/v1/notes`                        | User         | List all user's notes. |
| `POST`  | `api/v1/notes`                        | User         | Create a new note. |
| `GET`   | `api/v1/notes/{id}`                   | User         | Show a specific note. |
| `PUT`   | `api/v1/notes/{id}`                   | User         | Update a specific note. |
| `DELETE`| `api/v1/notes/{id}`                   | User         | Delete a specific note. |
| `GET`   | `api/v1/notes/{note}/topics`          | User         | List topics of a specific note. |
| `POST`  | `api/v1/notes/{note}/topics`          | User         | Add topics to a note. |
| `PUT`   | `api/v1/notes/{note}/topics`          | User         | Update topics of a note. |
| `DELETE`| `api/v1/notes/{note}/topics`          | User         | Delete topics from a note. |
| `GET`   | `api/v1/user`                         | User         | Show information of the authenticated user. |
| `PATCH` | `api/v1/user`                         | User         | Update information of the authenticated user. |
| `DELETE`| `api/v1/user`                         | User         | Delete account of the authenticated user. |
| `POST`  | `api/v1/user/logout-other-devices`    | User         | Logout from other devices. |
| `GET`   | `api/v1/verified/test`                | User (Verified) | Access test for users with verified email. |
| `POST`  | `api/v1/notes/{note}/publish`         | User (Verified) | Publish a note. |
| `POST`  | `api/v1/notes/{note}/unpublish`       | User (Verified) | Unpublish a note. |
| `GET`   | `api/v1/admin/test`                   | Admin        | Access test for administrators. |
| `GET`   | `api/v1/admin/users`                  | Admin        | List all users. |
| `GET`   | `api/v1/admin/users/{id}`             | Admin        | Show a specific user. |
| `PUT`   | `api/v1/admin/users/{id}`             | Admin        | Update a specific user. |
| `DELETE`| `api/v1/admin/users/{id}`             | Admin        | Delete a specific user. |
| `GET`   | `api/v1/admin/notes`                  | Admin        | List all public notes. |
| `GET`   | `api/v1/admin/notes/{id}`             | Admin        | Show a specific public note. |
| `PUT`   | `api/v1/admin/notes/{id}`             | Admin        | Update the status of a specific public note. |
| `DELETE`| `api/v1/admin/notes/{id}`             | Admin        | Delete a specific public note. |
| `GET`   | `api/v1/admin/topics`                 | Admin        | List all topics. |
| `GET`   | `api/v1/admin/topics/{id}`            | Admin        | Show a specific topic. |
| `POST`  | `api/v1/admin/topics`                 | Admin        | Create a new topic. |
| `PUT`   | `api/v1/admin/topics/{id}`            | Admin        | Update a specific topic. |
| `DELETE`| `api/v1/admin/topics/{id}`            | Admin        | Delete a specific topic. |
| `GET`   | `api/v1/admin/roles`                  | Admin        | List all roles. |
| `GET`   | `api/v1/admin/roles/{id}`             | Admin        | Show a specific role. |
| `POST`  | `api/v1/admin/roles`                  | Admin        | Create a new role. |
| `PUT`   | `api/v1/admin/roles/{id}`             | Admin        | Update a specific role. |
| `DELETE`| `api/v1/admin/roles/{id}`             | Admin        | Delete a specific role. |
| `GET`   | `api/v1/admin/stats`                  | Admin        | Get the main statistics of the application. |

## Controllers

By default, each model is associated with a controller, and having more than one is common depending on the type of project. Additionally, conventions recommend assigning a specific functionality to a controller. So, if it's possible to separate logic, it's better to do so.

## Migrations and Seeders

Following Laravel conventions, all changes to the DBMS should be generated through migrations in `database/migrations`. This allows storing changes and rolling them back with full control. For this project, the database structure was already planned, so there is only one registered migration.

In addition to migrations, for development mockups, Seeders and Factories have been used, which are classes that help generate dummy data for tables for testing. These are located in `database/factories` and `database/seeders`.

## Mail

It's one of my favorite modules of the API. The main functionality of implementing this in the project is to allow a user registered on the platform to verify their account to unlock new features in the application (in this version, publishing a note in the community).

Laravel integrates default methods that facilitate sending emails through Blade templates. Although naturally in the Framework, this function is intended to be used in a monolith (all on the same framework), it is possible to adapt it to API functionalities.

In development, a test SMTP (Mailtrap) has been used. During the deployment phase, there is a hosting service that allows limited email sending. It is important to note that it is **limited**, and its policies make it clear.

Example of what should arrive through a temporary email, in EN language:

<img width="758" alt="image" src="https://github.com/tianqueal/Proxecto-DAW-23-24/assets/132884719/60e593fc-6bcf-4de5-bcbc-191ba42e3d45">

## Policies

Every action on a resource is controlled through policies. For example, when updating a note, it is checked whether the user is the owner of the resource, and if so, the operation continues. Policies are defined in the `app/Policies` route.

## Internationalization

Also known as ***i18n***.
Files in the route `resources/lang` are used to return i18n responses according to the `Accept-Language` parameter of an API request. ISO 639-1 standard has been followed for language codes.

An example of using i18n would be as follows:

```bash
curl --location '{API_URL}/api/v1/public/test' \
--header 'Accept: application/json' \
--header 'Accept-Language: en' \
```

In this case, it is requested that the resources be returned in English.

At the moment, only 2 languages (en, es) have been translated. To continue with internationalization, it is necessary to translate the files in `resources/lang/{LANGUAGE}` to other languages. Laravel accepts JSON or PHP files for localization (prioritizing PHP files if there is a conflict).

To authorize new languages in the API, it is necessary to modify the `allowed` array in `config/locales.php`.

## Middlewares

As mentioned, routes are under middlewares that filter traffic to the API.
These can be viewed in `app/Http/Middleware`.

Some interesting ones to mention are:
- CheckRole: verifies if the user has the requested role; otherwise, the request is denied.
- EnsureEmailIsVerified: checks if a user has verified their email before publishing a note.
- PublicCors and Cors: Verify if the origin traffic is authorized.
- SetLocale: Applies i18n for responses.

## Rate Limit

Rate limiting is a technique used to control the number of requests a user can make to the API within a specific period. This helps protect the API against abuse and excessive resource usage.

In the API's core, the `RateLimiter::for` function of Laravel is being used to define a rate limiter for API routes. Route `app/Providers/RouteServiceProvider.php`.

```php
RateLimiter::for('api', function (Request $request) {
    return Limit::perMinute(60)->by($request->user()?->id ?: $request->ip());
});
```

1. **RateLimiter::for('api', function (Request $request))**:
   - Defines a specific rate limiter for API routes.
   - The function takes a request (`$request`) as a parameter.

2. **Limit::perMinute(60)**:
   - Sets the limit of allowed requests to 60 per minute.
   - This means a user can make a maximum of 60 requests per minute to the API.

3. **by($request->user()?->id ?: $request->ip())**:
   - Determines the unique identifier for rate limiting.
   - If the user is authenticated, their ID is used (`$request->user()?->id`).
   - If the user is not authenticated, the IP address of the request is used (`$request->ip()`).
   - The null coalescing operator (`?->`) is used to safely handle possible null values.

When a user exceeds the defined request limit, the API returns a "Too Many Requests" error (HTTP 429).

<img width="350" alt="Descripción del error 429" src="https://httpcats.com/429.jpg">

**Benefits:**

- **Protection against abuse**: Prevents a user or set of users from abusing the API with too many requests.
- **Performance improvement**: Helps maintain API performance by limiting server load.
- **Better user experience**: By avoiding overloads, all users get a better service experience.

By implementing this configuration, it ensures that the API is used fairly and efficiently, protecting it against excessive usage and potential denial-of-service (DoS) attacks.

## PSR-12

To apply PSR-12 rules to the API source code, the following commands must be followed on `src/backend`.

```bash
mkdir -p tools/php-cs-fixer
composer require --working-dir=tools/php-cs-fixer friendsofphp/php-cs-fixer
```

```bash
tools/php-cs-fixer/vendor/bin/php-cs-fixer fix .
```

These commands validate that the code follows code structure standards and indicate possible improvements (fixing them).

## Testing with PHPUnit

Functionality tests have been programmed thanks to Laravel natively introducing PHPUnit. Each 'Test' file checks an expected result in each API route call.

How to run all the project tests:

```bash
cd ./backend
php artisan test
```

**Important!**

Some tests work directly on the database, such as the migration test; therefore, it is recommended not to run that test if you are already working on a real environment with important data. Instead, in others, a 'Virtual Database' is instantiated using Laravel's `DatabaseTransactions` trait.

You can exclude the `DatabaseTest` test using the following command:

```bash
php artisan test --exclude-group=database
```

Example of the latest API test:

<img width="400" alt="image" src="https://github.com/tianqueal/Proxecto-DAW-23-24/assets/132884719/415ff3d8-9434-4225-be59-493f85a13372">

### Descriptions of Successful Tests done in PHPUnit

- Application responds on the home route
- Listing of community notes for unauthenticated users
- Display of a specific community note for unauthenticated users
- Registration of a new user
- Login of an existing user
- Obtaining data of an authenticated user
- Logout of an authenticated user
- Allowing to resend the verification email to an authenticated user
- Verifying an email with a signed URL
- An authenticated user can fully manage their notes (view, show, edit, delete, and force delete)
- An authenticated user can fully manage their account
- Getting the topics of a specific note
- Syncing the topics of a specific note
- Listing available topics
- Showing an available topic
- Changing the status of a note
- Verifying that only an admin user can access the `/admin` routes and manage resources

# Front-end

<img width="600" alt="image" src="https://github.com/tianqueal/Proxecto-DAW-23-24/assets/132884719/08ce654d-9077-4e02-9bb7-86507bfdf376">

> Frontend not translated into English in this version of the project

## ReactJS

### What is React?

React is a JavaScript library developed by Meta for building user interfaces. It focuses on creating reusable components that allow building web applications efficiently and maintainably.

#### Components

Components are the fundamental pieces of an application in React. They can be functional or class-based.

- **Functional components**: These are functions that receive props (properties) and return React elements. They are simpler and used when complex state or lifecycle management is not needed.

```jsx
function Greeting(props) {
  return <h1>Hello, {props.name}!</h1>;
}
```

Or:

```jsx
function Greeting({ name }) {
  return <h1>Hello, {name}!</h1>;
}
```

- **Class components**: These are classes that extend `React.Component` and have more functionalities, such as state management and lifecycle methods.

```jsx
class Greeting extends React.Component {
  render() {
    return <h1>Hello, {this.props.name}!</h1>;
  }
}
```

#### Virtual DOM

The Virtual DOM is a lightweight representation of the real DOM in memory. When the state of an application changes, React creates a new Virtual DOM, compares the new version with the previous one (diffing), and performs minimal updates necessary on the real DOM. This process is known in the community as "reconciliation".

This brings benefits like better **efficiency**, as it minimizes direct DOM access and manipulation (a costly operation in terms of performance); and **optimal updates**, where only the parts of the DOM that have changed are updated, instead of re-rendering everything.

#### General Benefits of React

1. **Reusable components**: Components allow code reuse and improve maintainability.
2. **Modular development**: The application is divided into small, manageable components.
3. **Extensive ecosystem**: A large number of libraries and tools complement and extend React's capabilities.
4. **Active community**: Wide support and contributions from the community, making it easy to find solutions and examples.
5. **React Hooks**: Facilitate state and other effects usage in functional components without the need for classes.

#### Optimization in React

1. **Use of keys**: In lists, keys help identify which items have changed, been added, or removed.
2. **Memoization**: `React.memo`, `useMemo`, and `useCallback` are used to avoid unnecessary renderings.
3. **Lazy Loading**: Load components or parts of the code only when necessary.
4. **Pagination and lazy loading**: Reduce the amount of data loaded at once.
5. **Profiling**: React development tools to identify and optimize bottlenecks (can be somewhat complex).

#### Other React Facts

- **React Router**: For handling navigation and routes in a React application.
- **Redux**: Library for managing the global state of the application.
- **Context API**: Simpler alternative to Redux for managing global states.
- **Server-side rendering (SSR)**: With frameworks like Next.js to improve performance and SEO.
- **Static site generation (SSG)**: Generate static pages from React.

### Why not TypeScript?

One of the current needs of software is to maintain clarity in the way it is developed. JavaScript isn't inherently bad, but it lacks things that can improve scalability for an enterprise application. That's why Google has embraced TypeScript after abandoning the old AngularJS.

TypeScript has a moderate learning curve, but it hasn't been implemented in this project due to a major constraint: time. New versions of TypeScript have become very limiting in the way types are declared, despite that, "type inference" is heavily used, which is basically avoiding declaring types everywhere and trusting TypeScript to deduce the type itself. However, this isn't always enough and can lead to more extensive and detailed code. Below are some examples to illustrate the difference.

#### Typing Example in Forms

In React with TypeScript, when typing forms, we can have something like this:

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

In JavaScript, the same form would be simpler:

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

#### Event Typing Example

In TypeScript, when handling events, it's common to specify the event type:

```tsx
const handleClick = (e: React.MouseEvent<HTMLButtonElement>) => {
  console.log(e.currentTarget);
};
```

While in JavaScript:

```jsx
const handleClick = (e) => {
  console.log(e.currentTarget);
};
```

#### Disadvantages and Benefits of TypeScript

**Disadvantages:**

- **Code verbosity:** As seen in the examples, TypeScript can make the code more verbose. Declaring interfaces and additional types can increase development time.
- **Learning curve:** For developers not familiar with type systems, it can be a significant initial barrier.
- **Initial setup:** Integrating TypeScript into an existing project or setting it up from scratch may require more time and effort compared to JavaScript.

**Benefits:**

- **Autocompletion and documentation:** TypeScript provides much more advanced autocompletion in code editors, improving productivity and reducing errors.
- **Error prevention:** Static typing helps identify errors at compile time, which can prevent many hard-to-find bugs at runtime.
- **Safer refactoring:** Changes to the code are easier to handle and less likely to break functionality when you know exactly what types of data you're dealing with.

**Conclusion**

While TypeScript may add complexity and be more verbose, the long-term benefits in terms of code maintainability are significant. However, the choice between JavaScript and TypeScript may depend on factors such as available time, project complexity, and the development team's experience.

### Directories

```text

# Structure from src/frontend/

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

#### Directory Structure

The directory structure in `src/frontend/src` follows a modular and organized pattern that facilitates scalability and project maintenance. Below is a brief explanation of the purpose of each directory:

##### assets
Contains all static files, such as images, icons, and other multimedia resources.
- **discord-section**: Images or resources specific to the Discord section.
- **heroicons**: Set of icons.
  - **outline**: Icons in outline style.
  - **solid**: Icons in solid style.

##### components
Contains reusable components of the application. Each subdirectory groups functionally related components.
- **admin**: Specific components for the admin panel.
- **alerts**: Components for displaying alerts and notifications.
- **auth**: Components related to user authentication.
- **contents**: Components handling content visualization.
- **form**: Form components.
- **home-components**: Components used in the home page.
- **loaders**: Components for displaying loading indicators.
- **navigations**: Navigation components, such as menus and navigation bars.
- **notes**: Components for note management.
  - **properties**: Components specific to note properties.
- **profile**: Components related to user profile.
- **skeletons**: Loading templates (skeletons) to improve user experience while data is loading.
- **stats**: Components for displaying statistics.
- **tables**: Table components for tabular data visualization.

##### config
Contains project-specific configuration files.

##### context
Includes React context files, used for managing the global state of the application and sharing data between components without manually passing props.

##### data
Stores static data or mock data that can be used during development or testing of the application.

##### helpers
Contains helper functions and utilities used in different parts of the application.

##### hooks
Includes custom React hooks to encapsulate reusable logic.
- **admin**: Hooks specific to admin panel functionality.

##### layouts
Contains layout components defining the overall structure of pages, such as headers, footers, and sidebars.

##### views
Stores view components, which generally represent complete pages.
- **admin**: Specific views for the admin panel.

#### Directory Pattern

The pattern employed is a combination of functional and modular organization. This means that files and components are grouped by functionality and by specific project modules. This approach has several advantages:

- **Scalability**: Makes it easy to add new features without the need to reorganize the project.
- **Maintainability**: Makes the code easier to maintain and understand, as developers can quickly locate files related to specific functionality.
- **Reusability**: Promotes component and hook reuse, reducing code duplication and improving application consistency.

This modular and well-organized structure helps developers work more efficiently and maintain high-quality code in the project.

### Authentication

"How does React communicate with the API? How are user credentials validated? How does React know which user is logged in?" These are some questions that will be addressed in this section.

Laravel Sanctum allows authenticating users through Tokens that are stored in the Backend's database. In authenticated routes, it is mandatory to declare the authorization provided by Sanctum in the request `Header`. This authorization is obtained when registering for the first time on the platform or when logging in successfully. By default, they do not expire, but that can be easily changed when creating the user token.

When a user registers or logs in to the platform, the Token returned by the API is stored in the browser's `localStorage`. React, through SWR, automatically revalidates the user's session periodically. If the API rejects the Token, either due to expiration, error, or deletion of Tokens linked to the user (Functionality: Logout on other devices), the client must re-authenticate and await the new Sanctum Token.

The Token is linked to a user, and there can be multiple Tokens for the same user. When SWR revalidates the user's authentication, the API returns an object with the user's information, allowing the client to obtain controlled and relevant information about the connected user.

### Form Validation

The API mainly contains the business logic; that's why not all forms have been "*controlled*" with JavaScript (validating correct data before submission). Nevertheless, some fields that can be confusing, such as the password in the registration, are taken into account.

Validation is performed using 'Request' classes in Laravel, which can be adjusted very precisely to the required data. Laravel cleans and processes all received data, so adding additional validations on the Frontend may not be necessary, especially if the data requirements change, such as changing the requirements for the username or password.

Laravel sends an object with the field identifiers (those accepted by the API), and in the values, collections with all the 'Target Errors' are found. The following GIF illustrates how the API's message sending works on incorrect fields and how they are assigned in the form with React.

![register_form](https://github.com/tianqueal/Proxecto-DAW-23-24/assets/132884719/4ec215f0-031f-409e-9f84-dee737af988b)

<img width="573" alt="image" src="https://github.com/tianqueal/Proxecto-DAW-23-24/assets/132884719/b870f189-e0ae-4f88-b2c7-2cb84117fb7c">

> Register form with local validation messages

### Debouncing

One of my concerns when creating the API was the number of requests the client would receive when launching the entire project. This, preventively, has been [limited with Laravel](#rate-limit) through the routing provider, but it was not going to be enough.

That's why I was able to learn about Debouncing or Debounce.

Debouncing is a programming technique used to control the frequency with which a function is executed, ensuring that it is invoked only once after a period of inactivity. In other words, when an event is repeatedly triggered, debouncing delays the execution of the associated function until the action has ceased for a specific time.

#### How Does Debouncing Work?

When debouncing is applied to a function, each time the event is triggered, a timer is reset. If the event does not occur again within the specified time period, the function is executed. If the event occurs again before the timer ends, the timer is reset.

#### API Calls

In the context of API calls, debouncing is particularly useful for improving network performance and efficiency. For example, when searching for suggestions while typing in a search box. Here's an example in JavaScript:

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

In this case, `fetchSuggestions` will be called only once 500 milliseconds after the user has stopped typing, significantly reducing the number of requests sent to the server.

#### Without Libraries?

Implementing debouncing without libraries in an environment like React can be complex due to handling `setTimeout`, `clearTimeout`, and the need to memoize functions with `useMemo` or `useCallback`.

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
    // API call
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

I gave it a chance, but I didn't get the expected result using the above code as an example.

#### In summary

- **Performance improvement**
  - **Reduction of unnecessary calls**: By limiting the frequency of function execution, multiple unnecessary calls that could overload the system are avoided.
  - **Resource optimization**: By debouncing functions that execute in response to frequent events (such as `scroll` or `resize`), CPU and memory usage are optimized.
- **User experience**
  - **Avoiding slow responses**: Too many requests to the server can slow down the application. Debouncing helps avoid this by providing a smoother experience.
  - **Prevention of erratic behavior**: Frequent updates to the user interface can cause flickering or erratic behavior. Debouncing helps maintain a more stable and pleasant interface.
- **Use cases**
  - **Real-time searches**: When typing in a search box, API requests to retrieve suggestions are debounced to prevent excessive calls.
  - **Form validation**: Validate user input only after they have stopped typing for a moment.

### Lazy Loading

Single Page Applications (SPAs) are characterized by loading all web content when the page loads and then caching it. This can be both good and bad—it can worsen the initial user experience, although users can then access different sections of the application almost instantly. Angular has a way to control this through the use of lazy-loading modules, and on the React side, it also provides its own solution to the Lazy Loading design pattern. Lazy Loading is an optimization technique that allows components to be loaded asynchronously, i.e., only when they are needed. This significantly improves the application's performance by reducing the amount of resources loaded initially, thereby reducing the page load time.

The performance results on the web page in development mode, without an authenticated user; with and without Lazy Loading, are as follows:

```plaintext
With Lazy Loading:
76 requests
2.8 MB transferred
2.8 MB resources
Finish: 782 ms
DOMContentLoaded: 192 ms
Load: 228 ms

Without Lazy Loading:
135 requests
3.4 MB transferred
3.4 MB resources
Finish: 936 ms
DOMContentLoaded: 290 ms
Load: 591 ms
```

As can be seen, Lazy Loading significantly reduces the number of requests, the amount of transferred data, and the loading times.

#### Benefits of Lazy Loading

- **Improves performance**: Reduces the initial loading time of the application by loading components only when needed.
- **Optimizes user experience**: The page loads faster and is more responsive.
- **Reduction in transferred data**: Fewer resources are transferred initially, which is beneficial for users with slow connections.

### Testing with Vitest

Unlike Laravel, which natively integrates PHPUnit, React is a frontend library that requires a different approach to testing. In the project, a combination of tools such as `@testing-library/react` and `vitest` has been used to perform automated testing.

#### Vite Testing Process and Used Functions

1. **Testing Setup**: `@testing-library/react` is used for testing React components, and `vitest` is used to organize and execute tests in a more structured way.

2. **Preparation of Testing Environment**: Through React Router DOM (a library used for routing), a memory router is created using `createMemoryRouter`, and the `routes` key of the object created in `router.jsx` at the beginning of the project, which contains all declared routes, is provided.

3. **Execution of Tests**:
   - `should render the Home page on "/"`
     - Verifies that the home page renders correctly when navigating to the root route.
     - Uses `screen.findByText` to search for an element containing the text "Discover a new way to achieve your goals" in a case-insensitive manner.
   - `should render the Community page on "/community"`
     - Verifies that the community page renders correctly when navigating to the "/community" route.
     - Searches for an element containing the text "Community Notes".
   - `should render the Discord page on "/discord"`
     - Verifies that the Discord page renders correctly when navigating to the "/discord" route.
     - Searches for an element containing the text "Meet MasterNote Bot".
   - `should render the Page Not Found on invalid route`
     - Verifies that the 404 error page is displayed when navigating to an invalid route.
     - Searches for an element containing the text "404".

**Test Results**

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

4. **Future Considerations**: Currently, these are just some of the tests that have been implemented. The idea is to add more tests in future versions to cover more use cases.

It is important to note that the tests are not limited to those declared above; manually, the project has been tested in different environments (devices, browsers, servers, hostings, etc.) in order to cover a wide range of compatibility and performance testing.

Automated tests allow 'reusing' the effort previously made to verify that new changes work correctly on existing functionalities, thus enabling better agility in development.

## React Router DOM

React Router DOM is a library used to handle navigation in React applications. It allows defining routes in the application, making it easy to create a Single Page Application (SPA) with multiple views and navigation between them.

### Basic Setup

To set up React Router DOM, the library must first be installed:

```bash

pnpm i react-router-dom

```

Then, routing can be configured in the application:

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

In this example, four routes are defined that inherit from a `Layout` component. This allows using `Layout` as a template to compose the rest of the child elements, providing a base layout that is consistently applied to the components displayed on the web. This approach is useful for maintaining a consistent structure and style across different sections of the application.

## Intersection Observer API

The debate over API call efficiency and user experience has been pivotal in this project. I've delved deeply into understanding the complete functionality and stages of sending and receiving data between these systems.

JavaScript has provided a significant standard since 2016-2017 with the [W3C's Intersection Observer](https://www.w3.org/standards/history/intersection-observer/). It was in the academic setting where I became acquainted with this complex yet streamlined API.

The way elements are observed has greatly improved thanks to this API. Although it may be initially challenging to grasp, its clean structure and ability to optimize functionalities make it invaluable.

In the project, it's utilized in various sections to manage elements such as the listing of community notes, users' personal notes, and in the search functionality for assignable topics to notes. Its flexibility has greatly contributed to enhancing the user experience and optimizing site performance.

## Editor.js

Editor.js is a JavaScript library for creating rich text editors. It is modular, allowing tools to be added and removed according to the project's needs.

### WYSIWYG

WYSIWYG (What You See Is What You Get) is a concept that refers to content editors where the edited text is displayed very similarly to its final appearance. Editor.js allows creating highly customizable WYSIWYG editors.

### Basic Setup of Editor.js

To set up Editor.js in a React project, the library must first be installed:

```bash
pnpm i @editorjs/editorjs --save
```

Then, it can be integrated into a React component:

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

    // The cleanup function ensures that the editor is destroyed when the component unmounts.
    return () => {
      editor.destroy()
    }
  }, [])

  return <div id="editorjs"></div>
}
```

### Challenges When Implementing Editor.js in React

#### Double Rendering Issues

One of the challenges when integrating Editor.js into a React application is handling double rendering. In the development environment, React Strict Mode can cause side effects (such as Editor.js initialization) to run twice. This can lead to the creation of multiple instances of the editor and potentially unexpected errors. This issue can be addressed by using a reference (useRef) in the code.

#### Using `useEffect`

To handle editor initialization and cleanup, the `useEffect` hook is utilized. This hook allows executing code when the component mounts and unmounts. By specifying an empty dependencies array (`[]`), it ensures that the effect runs only once, after the initial render. Dependencies might change during development, so different use cases need to be accounted for.

#### Cleanup Function

The cleanup function within the `useEffect` is necessary to avoid memory leaks and other issues related to the component's lifecycle. In this case, `editor.destroy()` is called when the component unmounts, ensuring that any resources allocated by Editor.js are properly released.

### Note States

These are the states a note goes through:
- Blue book icon: Note in read mode
- Gray circular arrows icon: Note being saved
- Green confirmation icon: Note saved successfully
- Red alert icon: Error while saving the note

> *The GIF may look slightly different from the actual functionality*

<img width="200px" alt="Note States" src="https://github.com/tianqueal/Proxecto-DAW-23-24/assets/132884719/b0ee7d45-a7b5-4a55-b9e6-dc297c7213ec">

## TailwindCSS

TailwindCSS is a utility-first CSS framework that allows for quickly and efficiently creating custom designs using predefined classes.

### Why TailwindCSS

- **Development Speed**: Enables creating styles directly in components without the need for writing additional CSS.
- **Consistency**: Makes it easy to maintain consistent design throughout the application.
- **Customization**: Highly customizable, allowing adjustment of utility classes to fit project needs.

### Styles

Styles are applied using utility classes directly on HTML elements:

```html
<button className="bg-blue-500 hover:bg-blue-700 text-white font-bold py-2 px-4 rounded">
  Button
</button>
```

### Dark Mode

TailwindCSS facilitates the implementation of dark themes using the `dark` class.

To enable dark mode, TailwindCSS must first be configured in the configuration file (`tailwind.config.js`):

```javascript
module.exports = {
  darkMode: 'class', // or 'media' or false
  // ...
};
```

Then, specific classes for dark mode can be used:

```html
<div className="bg-white dark:bg-gray-800 dark:text-gray-200">
  <p>Text that changes with dark mode.</p>
</div>
```

In this example, the background and text color will change when dark mode is activated.

## Framer Motion

Framer Motion is a library that allows for creating complex and fluid animations with a simple and declarative syntax. It's particularly useful for front-end development where dynamic animations are desired without the complexity often associated with pure CSS or JavaScript.

### What is Framer Motion?

Framer Motion provides an intuitive API for handling animations in React components. It offers several advantages, such as the ability to animate any CSS property, smooth transitions, and easy management of component entry and exit animations.

### Basic Configuration Example

Here's a simple example of how to set up a basic animation using Framer Motion:

```jsx
import { motion } from 'framer-motion'

const ExampleComponent = () => {
  return (
    <motion.div
      initial={{ opacity: 0 }}
      animate={{ opacity: 1 }}
      transition={{ duration: 1 }}
    >
      Hello, world!
    </motion.div>
  );
};

export default ExampleComponent
```

In this example:
- `initial` defines the initial state of the animation.
- `animate` defines the final state of the animation.
- `transition` configures the transition duration.

#### Comparison with CSS

Creating the same animation in CSS can be more verbose:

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
      Hello, world!
    </div>
  )
}

export default ExampleComponent
```

With CSS, we need to manually handle the `visible` class to trigger the animation, which can be more error-prone.

### Exit Animations

One area where Framer Motion shines is exit animations. With CSS, managing exit animations can be tricky, especially when we need to remove elements after the animation.

With Framer Motion, we can handle this easily using the `AnimatePresence` component:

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
            Hello, world!
          </motion.div>
        )}
      </AnimatePresence>
    </>
  )
}

export default ExampleComponent
```

In this example:
- `initial` defines the initial state of the animation.
- `animate` defines the final state of the animation.
- `exit` defines the exit animation.
- `AnimatePresence` ensures that exit animations play out before the component is removed from the virtual DOM.

Achieving that with CSS requires more work and can be less intuitive.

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
          Hello, world!
        </div>
      )}
    </>
  )
}

export default ExampleComponent
```

In this case, we need to manually handle the `hidden` class and use a timer to remove the component from the (virtual) DOM after the animation.

## About Cookies

Required as they are of a technical nature, according to the General Data Protection Regulation and the Directive on Privacy and Electronic Communications of the European Union. More information at [About Cookies](https://www.aboutcookies.org) and [GDPR](https://eur-lex.europa.eu/legal-content/en/TXT/?uri=CELEX%3A32016R0679)

The following keys are stored in each browser:

- **theme**: Upon loading the page, the central provider will attempt to assign the default theme of the application based on what is stored in `theme`. If the key does not exist, the default system theme will be assigned using the CSS property [prefers-color-scheme](https://developer.mozilla.org/en-US/docs/Web/CSS/@media/prefers-color-scheme). The value changes when the user chooses the theme preference using the option buttons in the navigation bar, both in desktop mode (possibility to assign the system theme) or in mobile mode (toggle between light and dark mode).
- **cookieConsent**: A string is stored which is used to verify if the user accepted cookies in the past. Cookies are automatically accepted if the user browses the Home website for at least 5 seconds. They will not be asked again unless removed from the browser.
- **accessToken**: Credential to log in to the API and necessary to identify the user and allow obtaining and writing resources on the persistence system. When logging out of the website, the token is invalidated by the API and removed from local storage. It also allows an owner of a series of tokens to invalidate all tokens created except the token from which the request is made.

<img width="361" alt="image" src="https://github.com/tianqueal/Proxecto-DAW-23-24/assets/132884719/f8530533-ec7c-4c24-80f1-b11371191766">

> Cookie information in Spanish

# Discord Client

<img width="625" alt="image" src="https://github.com/tianqueal/Proxecto-DAW-23-24/assets/132884719/7038f3d0-4bca-4c3d-a965-5ed7bc5af6d4">

## What Functions Does the Bot Have?

The bot has been programmed using the `discord.js` library, which allows for interacting with the Discord API in a simple and efficient manner.
Currently, it provides context about public notes in the community. This is made possible by using the public endpoint of the notes programmed
in Laravel.

## Pre-development Testing

With the Bot, a series of tests were run targeting a public API, aiming to investigate and manipulate data via HTTP requests.

`Slash Commands` is a recently added feature. The Discord API has changed a lot in recent years, and part of the
developers are migrating the code to new versions.

<img width="436" alt="image" src="https://github.com/tianqueal/Proxecto-DAW-23-24/assets/132884719/89958e62-5944-4cb1-a748-9730f9a38dc6">

In this case, a new command was implemented to list the price of electricity for the current day. The use of the API is public and returns data in JSON format. On the [website](https://api.preciodelaluz.org), examples of use and available endpoints are shown.

Using [embeds](https://discordjs.guide/popular-topics/embeds.html#embed-preview) we can display the price series visually.

<img width="623" alt="image" src="https://github.com/tianqueal/Proxecto-DAW-23-24/assets/132884719/64ba4e44-56ef-4990-ac82-4a6248823eb4">

## Commands

The developed `Slash Commands` allow interacting with the public routes of the API in a simple and intuitive way, in order to expand the community of notes to other community platforms.

- `/community`. Main command to visualize community notes
  - `list`. Lists the latest notes in an embed with interactive buttons to navigate between obtained pages. Different combinations of filters can be assigned, as well as an additional one with respect to the website.
    - `content`. Filters notes by specific content.
    - `topics-ids`. Filters notes by specific topics. Topics must be entered in the format `1,2,3,4`. Only correct codes will be considered.
    - `username`. Filters notes by specific username.
  - `note`. Displays a specific community note in an embed and a link to view it on the MasterNote website. Notes where the content exceeds the allowed limit will not be shown.
- `/info`. Displays relevant information about the project.
- `/ping`. Bot test command.
- `/topics`. Allows listing topics, with identifier and name.
  - `name`. Filters topics by partial name search. Both the original (English) name and those allowed in the API localization can be used. Localization is automatically assigned by the Discord API and assigned from the bot to the MasterNote API.

<img width="622" alt="image" src="https://github.com/tianqueal/Proxecto-DAW-23-24/assets/132884719/bd6751de-9ce1-47c7-84c3-ae12fb032980">

## Invitation Link

Discord, through the application settings, allows sharing a public link to invite the Bot to any server where the user has permission. The link is generated in the Frontend through an additional parameter to the Discord API base URL.


```jsx

export const DiscordClientURL = () => {
  // Obtains the Discord Client Identifier
  const clientId = import.meta.env.VITE_DISCORD_CLIENT_ID

  // Assigns the parameter(s) that compose the invitation  
  const params = new URLSearchParams({
    client_id: clientId,
  })

  // Returns the final URL
  return `https://discord.com/oauth2/authorize?${params.toString()}`
}

```

## Testing with Jest

Jest is a popular testing framework for JavaScript that provides a simple syntax for writing unit and integration tests.

#### 1. Unit Testing

Unit tests focus on testing individual units of code, such as functions or methods, in isolation.

**Example of a Unit Test:**
```js
test("Ping Command Test", async () => {
  const interaction = {
    reply: jest.fn(),
  }

  await commandsMap.get("ping")(interaction)

  expect(interaction.reply).toHaveBeenCalledWith("Pong!")
})
```

This test verifies if the "ping" command responds with "Pong!" when an interaction is received.

#### 2. Integration Testing

Integration tests focus on testing how different components or parts of the system interact. In the context of a Discord bot, this could involve testing how user interactions are handled and how the bot responds to different events.

**Example of an Integration Test:**
```js
test("Bot Initialization Test", async () => {
  // Simulate the bot 'ready' event
  client.emit("ready")

  // Verify if the bot is ready after initialization
  expect(client.user).toBeDefined()
})
```

This test verifies if the bot initializes correctly and emits the "ready" event.

#### 3. Mocking

Mocking is a common technique in testing where simulated objects (mocks) are created to mimic the behavior of real objects. In this context, it involves simulating user interactions, bot responses, and Discord events.

**Example of Mocking:**
```js
jest.mock("discord.js")

describe("Bot Tests", () => {
  let client

  beforeAll(() => {
    client = new Client()
    Client.mockImplementation(() => client)
  })

  // Command tests, events, etc.
})
```

In this example, `discord.js` is being mocked to avoid making real calls to the Discord API during testing.
Another alternative is to have a separate test application and make calls to the Discord API, but in different environments, this may not be recommended.

<img width="355" alt="image" src="https://github.com/tianqueal/Proxecto-DAW-23-24/assets/132884719/cbc12cfb-d0d2-42af-a7f2-019fed6b3e2e">

### Test Result for 'Ping'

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

# References

- [Introduction to React](https://www.microverse.org/blog/introduction-to-reactjs-a-guide-for-beginners)
- [Vitest with React Testing Library In React](https://victorbruce82.medium.com/vitest-with-react-testing-library-in-react-created-with-vite-3552f0a9a19a)
- [Lazy - Official React Documentation](https://react.dev/reference/react/lazy).
- [React Router DOM - Official Documentation](https://reactrouter.com/web/guides/quick-start).
- [Editor.js - Official Documentation](https://editorjs.io/).
- [TailwindCSS - Official Documentation](https://tailwindcss.com/docs).
- [Discord.js - Official Documentation](https://discord.js.org).
- [Implementing Editor.js in React](https://dev.to/sumankalia/how-to-integrate-editorjs-in-reactjs-2l6l)
- [Electricity Price API - ES](https://api.preciodelaluz.org)
- [Embeds in Discord](https://discordjs.guide/popular-topics/embeds.html)
- [Discord.js Documentation for the Chosen Version](https://discord.js.org/docs/packages/discord.js/14.14.1)
- [Testing and Mocking Discord.js](https://dev.to/heymarkkop/how-to-implement-test-and-mock-discordjs-v13-slash-commands-with-typescript-22lc)

All additional references can be found in [MasterNote - Sources](./SOURCES)