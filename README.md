# ✦ Blog App

<p align="center">
  <strong>A modern full-stack blogging platform built with Symfony & PHP.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/PHP-8.2%2B-777BB4?style=flat-square&logo=php&logoColor=white" />
  <img src="https://img.shields.io/badge/Symfony-7.2-000000?style=flat-square&logo=symfony&logoColor=white" />
  <img src="https://img.shields.io/badge/Doctrine-ORM-FC6A31?style=flat-square&logo=doctrine&logoColor=white" />
  <img src="https://img.shields.io/badge/Twig-3.x-8BC34A?style=flat-square&logo=twig&logoColor=white" />
  <img src="https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white" />
</p>

<p align="center">
  <a href="#-overview">Overview</a>
  •
  <a href="#-features">Features</a>
  •
  <a href="#-tech-stack">Tech Stack</a>
  •
  <a href="#-getting-started">Getting Started</a>
  •
  <a href="#-project-structure">Structure</a>
</p>

---

## 🖼️ Preview

> Add screenshots or a demo GIF of the application here.

```text
┌──────────────────────────────────────────────────────┐
│                                                      │
│                    BLOG APP                          │
│                                                      │
│       Write. Share. Discover. Connect.               │
│                                                      │
└──────────────────────────────────────────────────────┘
```

---

## ✦ Overview

**Blog App** is a full-stack blogging platform developed with **PHP and Symfony**.

The project provides a structured foundation for building a modern content publishing platform, combining Symfony's powerful backend ecosystem with Doctrine ORM, Twig templates, authentication, database migrations, email functionality, and modern frontend tooling.

The application is designed with maintainability and scalability in mind, following Symfony's conventions and a modular project structure.

---

## 🚀 Features

### ✍️ Content Management

* Create and manage blog content
* Structured content organization
* Server-side rendering with Twig
* Database persistence through Doctrine ORM
* Database migrations with Doctrine Migrations

### 🔐 Authentication & Security

* Symfony Security integration
* User authentication
* Protected application functionality
* Form validation and secure request handling

### 🎨 Modern UI

* Responsive interface
* Tailwind CSS integration
* Twig-based reusable templates
* Modern frontend asset pipeline
* Stimulus integration
* Turbo-powered interactions

### 📧 Communication

* Symfony Mailer integration
* MIME email support
* Local email development with Mailpit

### 🗄️ Database

* Doctrine ORM
* Doctrine DBAL
* Database migrations
* Fixture support for development/testing

### 🧪 Development & Testing

* PHPUnit
* Symfony PHPUnit Bridge
* Symfony Web Profiler
* Browser testing utilities
* Development debugging tools

---

## 🧰 Tech Stack

| Technology              | Role                               |
| ----------------------- | ---------------------------------- |
| **PHP 8.2+**            | Backend language                   |
| **Symfony 7.2**         | Application framework              |
| **Doctrine ORM 3**      | Database abstraction & ORM         |
| **Doctrine Migrations** | Database versioning                |
| **Twig**                | Server-side templating             |
| **Tailwind CSS**        | UI styling                         |
| **Stimulus**            | Frontend interactions              |
| **Turbo**               | Enhanced navigation & interactions |
| **Symfony Security**    | Authentication & authorization     |
| **Symfony Mailer**      | Email functionality                |
| **Webpack Encore**      | Asset management                   |
| **PHPUnit**             | Automated testing                  |
| **Docker Compose**      | Local development services         |

The repository's Composer configuration specifies PHP 8.2+, Symfony 7.2 components, Doctrine ORM 3.3+, Twig, Security, Mailer, Stimulus, Turbo, Webpack Encore, and Symfony's Tailwind integration.

---

## 🏗️ Architecture

```text
Blog-App/
│
├── assets/
│   ├── controllers/
│   ├── styles/
│   └── app.js
│
├── bin/
│   └── console
│
├── config/
│   ├── packages/
│   ├── routes/
│   └── services.yaml
│
├── migrations/
│   └── Database migrations
│
├── public/
│   └── Public assets & entry point
│
├── src/
│   ├── Controller/
│   ├── Entity/
│   ├── Form/
│   ├── Repository/
│   └── ...
│
├── templates/
│   ├── base/
│   ├── blog/
│   └── ...
│
├── tests/
│   └── Application tests
│
├── translations/
│   └── Translation files
│
├── compose.yaml
├── compose.override.yaml
├── composer.json
├── package.json
└── symfony.lock
```

The current repository includes the standard Symfony application directories plus migrations, templates, tests, translations, Docker Compose configuration, and frontend tooling.

---

## ⚡ Getting Started

### Prerequisites

Make sure you have the following installed:

* **PHP 8.2 or newer**
* **Composer**
* **Node.js & npm**
* **Git**
* **Docker & Docker Compose** *(recommended)*

---

### 1. Clone the repository

```bash
git clone https://github.com/osamaayub/Blog-App.git
```

### 2. Navigate to the project

```bash
cd Blog-App
```

### 3. Install PHP dependencies

```bash
composer install
```

### 4. Install frontend dependencies

```bash
npm install
```

### 5. Configure environment variables

Create or update your local environment configuration.

```bash
cp .env .env.local
```

Configure your database connection and other application-specific variables inside `.env.local`.

> ⚠️ Never commit credentials, API keys, or production secrets to Git.

---

## 🗄️ Database Setup

Create the database:

```bash
php bin/console doctrine:database:create
```

Run migrations:

```bash
php bin/console doctrine:migrations:migrate
```

If fixtures are configured, you can load development data with:

```bash
php bin/console doctrine:fixtures:load
```

---

## 🎨 Frontend Assets

Install and build frontend assets:

```bash
npm install
```

For development:

```bash
npm run watch
```

Or build the assets:

```bash
npm run build
```

---

## 🐳 Docker Development

The project includes Docker Compose configuration for development services.

Start the containers:

```bash
docker compose up -d
```

Stop the containers:

```bash
docker compose down
```

The development configuration includes a database service and a **Mailpit** service for testing emails locally. The repository's Docker override exposes Mailpit's SMTP service on port `1025` and its web interface on port `8025`.

---

## ✉️ Local Email Testing

Mailpit can be used to inspect emails generated by the application during development.

Once the Docker services are running, open:

```text
http://localhost:8025
```

This allows you to inspect outgoing development emails without sending them to real recipients.

---

## 🧪 Testing

Run the test suite with:

```bash
php bin/phpunit
```

Or:

```bash
vendor/bin/phpunit
```

The project includes PHPUnit and Symfony's testing utilities in its development dependencies.

---

## 🛠️ Useful Symfony Commands

Clear the application cache:

```bash
php bin/console cache:clear
```

View available routes:

```bash
php bin/console debug:router
```

Inspect services:

```bash
php bin/console debug:container
```

Create a new controller:

```bash
php bin/console make:controller
```

Create an entity:

```bash
php bin/console make:entity
```

Create a migration:

```bash
php bin/console make:migration
```

---

## 📁 Project Structure

### `src/`

Contains the main application logic.

```text
src/
├── Controller/
├── Entity/
├── Form/
├── Repository/
└── ...
```

### `templates/`

Contains Twig templates used to render the application's UI.

### `assets/`

Contains frontend JavaScript, CSS, and Stimulus controllers.

### `config/`

Contains Symfony application configuration, routes, services, and package configuration.

### `migrations/`

Contains database schema migrations managed through Doctrine.

### `tests/`

Contains automated application tests.

### `public/`

Contains the application's public entry point and publicly accessible assets.

---

## 🔄 Development Workflow

A typical development workflow looks like:

```text
        ┌──────────────┐
        │   Browser    │
        └──────┬───────┘
               │
               ▼
        ┌──────────────┐
        │   Symfony    │
        │  Controller  │
        └──────┬───────┘
               │
        ┌──────┴───────┐
        ▼              ▼
   ┌─────────┐    ┌─────────┐
   │  Twig   │    │ Doctrine│
   │ Templates│    │   ORM   │
   └─────────┘    └────┬────┘
                       │
                       ▼
                 ┌──────────┐
                 │ Database │
                 └──────────┘
```

---

## 🔒 Security

Security is handled through Symfony's security ecosystem.

When deploying this application:

* Use environment variables for secrets
* Never commit `.env.local`
* Use secure database credentials
* Configure production environment variables
* Disable development/debug tools in production
* Use HTTPS in production
* Keep PHP and Composer dependencies updated

---

## 🛣️ Roadmap

* [x] Symfony application foundation
* [x] Doctrine ORM integration
* [x] Database migrations
* [x] Twig templating
* [x] Security integration
* [x] Mailer integration
* [x] Tailwind integration
* [x] Docker development services
* [ ] Enhanced blog editor
* [ ] Categories & tags
* [ ] Search functionality
* [ ] Pagination
* [ ] User profiles
* [ ] Comments & reactions
* [ ] Image/media management
* [ ] Production deployment

---

## 🤝 Contributing

Contributions, ideas, and improvements are welcome.

### Fork the repository

```bash
git fork https://github.com/osamaayub/Blog-App.git
```

### Create a feature branch

```bash
git checkout -b feature/your-feature
```

### Commit your changes

```bash
git commit -m "feat: add your feature"
```

### Push your branch

```bash
git push origin feature/your-feature
```

Then open a **Pull Request**.

---

## 📄 License

This project currently does not specify an open-source license in the repository metadata.

If you intend to make the project open source, consider adding an appropriate `LICENSE` file, such as the MIT License.

---

## 👨‍💻 Author

### Osama Ayub

**Full-Stack Developer**

Building modern web applications with a focus on clean architecture, scalable backend systems, and great user experiences.

<p align="center">
  <a href="https://github.com/osamaayub">
    <img src="https://img.shields.io/badge/GitHub-osamaayub-181717?style=for-the-badge&logo=github" />
  </a>
</p>

---

<p align="center">
  <strong>Built with PHP & Symfony.</strong>
  <br />
  <sub>Write • Publish • Share</sub>
</p>

<p align="center">
  ⭐ If you find this project useful, consider giving it a star!
</p>
