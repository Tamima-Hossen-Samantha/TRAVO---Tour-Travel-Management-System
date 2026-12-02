
<div align="center">

# TRAVO

### Tour & Travel Management System

**Explore. Book. Travel.**

A full-stack travel management platform connecting travelers,
accommodation providers, and transportation service providers
through a centralized booking system.

![Laravel](https://img.shields.io/badge/Laravel-FF2D20?style=for-the-badge&logo=laravel&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-777BB4?style=for-the-badge&logo=php&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Bootstrap](https://img.shields.io/badge/Bootstrap-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white)

[Overview](#project-overview) •
[Demo](#video-demonstration) •
[Features](#key-features) •
[Screenshots](#application-screenshots) •
[Installation](#installation-and-setup)

<br>

<img src="docs/screenshots/banner.png" alt="TRAVO Banner" width="100%">

</div>

---

## Project Overview

TRAVO is a full-stack Tour & Travel Management System developed
to simplify travel planning, accommodation booking, and vehicle
rental through a single web-based platform.

The system connects travelers with service providers while
providing vendors with tools to manage their properties and
services. A centralized administrative module oversees users,
vendors, listings, and booking-related activities.

Inspired by modern travel platforms such as Booking.com,
TRAVO was developed as an academic web programming project
with a focus on practical full-stack development, database
management, user experience, and role-based authentication.

### Project Information

| Information | Details |
|---|---|
| Project Name | TRAVO |
| Project Type | Full-Stack Web Application |
| Domain | Travel and Tourism |
| Architecture | Model-View-Controller (MVC) |
| Course | CSE 3120 – Web Programming |
| Institution | University of Liberal Arts Bangladesh |
| Development Period | Spring 2025 |
| Project Type | Academic Group Project |

---


## Video Demonstration

<div align="center">

<img src="docs/demo/demo-thumbnail.png"
     alt="TRAVO System Demonstration"
     width="85%">

**Full system demonstration coming soon.**

</div>


The demonstration covers the traveler interface, hotel and
vehicle booking workflows, vendor operations, and the
administrative dashboard.

---

## Key Features

TRAVO is organized into three primary user modules.

### Traveler Module

- User registration and authentication
- User profile management
- Destination exploration
- Hotel and accommodation browsing
- Hotel search and filtering
- Room booking and reservation
- Vehicle browsing and rental
- Booking checkout
- Dynamic booking price calculation
- Booking confirmation interface
- Password recovery and reset interface

### Vendor Module

- Dedicated vendor registration and authentication
- Vendor dashboard and service overview
- Property listing submission
- Hotel and room listing management
- Vehicle listing submission
- Property and service information management
- Listing approval workflow

### Admin Module

- Dedicated administrator authentication
- Centralized administrative dashboard
- Traveler account management
- Vendor account management
- Hotel and property listing management
- Room listing review
- Vehicle listing review
- Vendor listing approval and rejection
- Booking and payment management interface

### System-Level Features

- Role-based authentication
- Custom authentication middleware
- MVC-based application architecture
- Relational database management
- Laravel database migrations
- Blade template-based frontend
- Interactive user interface
- Dynamic booking calculations
- Modular application structure

---

## Technology Stack

### Frontend

| Technology | Purpose |
|---|---|
| HTML5 | Web page structure |
| CSS3 | Styling and visual presentation |
| JavaScript | Interactive functionality |
| Blade | Laravel server-side templating |
| Tailwind CSS | Utility-first styling |
| Bootstrap | UI components and layouts |
| jQuery | DOM manipulation and interactions |
| Swiper.js | Interactive homepage sliders |
| Vite | Frontend asset bundling |

### Backend

| Technology | Purpose |
|---|---|
| PHP | Server-side programming |
| Laravel | Application framework |
| Eloquent ORM | Database interaction |
| Laravel Middleware | Authentication and access control |
| Composer | PHP dependency management |

### Database and Development

| Technology | Purpose |
|---|---|
| MySQL | Relational database management |
| Laravel Migrations | Database schema management |
| npm | Frontend dependency management |
| Pest / PHPUnit | Application testing infrastructure |
| Git | Version control |
| GitHub | Source code hosting |

---

## System Architecture

TRAVO follows Laravel's Model-View-Controller architecture,
separating application logic, database operations, and
user interface components.

```mermaid
flowchart TD
    A[Traveler] --> D[Web Interface]
    B[Vendor] --> D
    C[Administrator] --> D

    D --> E[Laravel Routes]
    E --> F[Authentication Middleware]
    F --> G[Controllers]

    G --> H[Application Models]
    H --> I[(MySQL Database)]

    G --> J[Blade Templates]
    J --> D
```

### Architecture Components

- **Model:** Handles database entities and relationships
  through Laravel Eloquent ORM.

- **View:** Provides user interfaces using Blade templates,
  HTML, CSS, and JavaScript.

- **Controller:** Processes user requests, application logic,
  and interactions between models and views.

- **Middleware:** Manages authentication and role-specific
  access control.

- **Database:** Stores users, vendors, administrators,
  properties, rooms, vehicles, and orders.

---

## Application Screenshots

### 1. Traveler Interface

#### Homepage

<img src="docs/screenshots/homepage.png"
     alt="TRAVO Homepage" width="100%">

The homepage provides access to travel destinations,
accommodation services, vehicle rentals, and search options.

#### Traveler Authentication

<table>
  <tr>
    <td width="50%">
      <img src="docs/screenshots/traveler-login.png"
           alt="Traveler Login" width="100%">
      <p align="center"><b>Traveler Login</b></p>
    </td>
    <td width="50%">
      <img src="docs/screenshots/traveler-registration.png"
           alt="Traveler Registration" width="100%">
      <p align="center"><b>Traveler Registration</b></p>
    </td>
  </tr>
</table>

### 2. Hotel Booking System

<table>
  <tr>
    <td width="50%">
      <img src="docs/screenshots/hotel-listing.png"
           alt="Hotel Listing" width="100%">
      <p align="center"><b>Hotel Exploration</b></p>
    </td>
    <td width="50%">
      <img src="docs/screenshots/hotel-booking.png"
           alt="Hotel Booking" width="100%">
      <p align="center"><b>Room Booking</b></p>
    </td>
  </tr>
</table>

Travelers can explore available accommodations, view
property information, select rooms, and proceed with
the booking process.

### 3. Vehicle Rental System

<table>
  <tr>
    <td width="50%">
      <img src="docs/screenshots/car-listing.png"
           alt="Vehicle Listing" width="100%">
      <p align="center"><b>Vehicle Exploration</b></p>
    </td>
    <td width="50%">
      <img src="docs/screenshots/car-booking.png"
           alt="Vehicle Booking" width="100%">
      <p align="center"><b>Vehicle Rental</b></p>
    </td>
  </tr>
</table>

The vehicle rental module allows travelers to explore
transportation options and access vehicle booking services.

### 4. Checkout and Booking Confirmation

<table>
  <tr>
    <td width="50%">
      <img src="docs/screenshots/checkout.png"
           alt="Booking Checkout" width="100%">
      <p align="center"><b>Checkout Interface</b></p>
    </td>
    <td width="50%">
      <img src="docs/screenshots/booking-confirmation.png"
           alt="Booking Confirmation" width="100%">
      <p align="center"><b>Booking Confirmation</b></p>
    </td>
  </tr>
</table>

The checkout interface presents booking information and
dynamically calculated pricing before confirmation.

### 5. Vendor Dashboard

<img src="docs/screenshots/vendor-dashboard.png"
     alt="Vendor Dashboard" width="100%">

The vendor module provides service providers with a
dedicated interface to manage their travel-related listings.

#### Property Listing Management

<img src="docs/screenshots/vendor-property-listing.png"
     alt="Vendor Property Management" width="100%">

Vendors can submit property information and service
details for administrative review.

### 6. Admin Dashboard

<img src="docs/screenshots/admin-dashboard.png"
     alt="Admin Dashboard" width="100%">

The administrative module provides centralized oversight
of platform users, vendors, listings, and booking activities.

<table>
  <tr>
    <td width="50%">
      <img src="docs/screenshots/admin-user-management.png"
           alt="User Management" width="100%">
      <p align="center"><b>User Management</b></p>
    </td>
    <td width="50%">
      <img src="docs/screenshots/admin-listing-management.png"
           alt="Listing Management" width="100%">
      <p align="center"><b>Listing Management</b></p>
    </td>
  </tr>
</table>

#### Payment Management

<img src="docs/screenshots/admin-payment-management.png"
     alt="Payment Management" width="100%">

---

## System Design

### Use Case Diagram

<div align="center">
  <img src="docs/diagrams/use-case-diagram.png"
       alt="TRAVO Use Case Diagram" width="85%">
</div>

The use case diagram illustrates the interactions between
the three primary actors: Traveler, Vendor, and Administrator.

### System Flowchart

<div align="center">
  <img src="docs/diagrams/system-flowchart.png"
       alt="TRAVO System Flowchart" width="85%">
</div>

The system flowchart represents the application workflow,
including user interactions and role-specific operations.

### Entity Relationship Diagram

<div align="center">
  <img src="docs/diagrams/er-diagram.png"
       alt="TRAVO Entity Relationship Diagram" width="85%">
</div>

The database design uses relational entities to manage
travel services, users, vendors, properties, and orders.

---

## Database Design

The application uses MySQL with Laravel migrations
for database schema management.

### Core Database Entities

| Entity | Description |
|---|---|
| Users | Traveler accounts and profile information |
| Admins | Administrator accounts |
| Vendors | Service provider accounts |
| Properties | Accommodation and property listings |
| Rooms | Individual accommodation room information |
| Cars | Vehicle rental listings |
| Orders | Booking and order information |

Laravel migrations provide a structured approach
to creating and maintaining the database schema.

---

## Project Structure

```text
TRAVO/
│
├── app/
│   ├── Console/
│   │   └── Commands/
│   │       └── CreateAdmin.php
│   ├── Http/
│   │   ├── Controllers/
│   │   │   ├── Auth/
│   │   │   ├── AdminAuthController.php
│   │   │   ├── UserController.php
│   │   │   ├── VendorController.php
│   │   │   └── ProfileController.php
│   │   ├── Middleware/
│   │   └── Requests/
│   ├── Models/
│   │   ├── Admin.php
│   │   ├── Car.php
│   │   ├── Order.php
│   │   ├── Property.php
│   │   ├── Room.php
│   │   ├── User.php
│   │   └── Vendor.php
│   ├── Providers/
│   └── View/
│
├── bootstrap/
├── config/
│
├── database/
│   ├── factories/
│   ├── migrations/
│   └── seeders/
│
├── public/
│   ├── css/
│   ├── images/
│   └── js/
│
├── resources/
│   ├── css/
│   ├── js/
│   └── views/
│       ├── admin/
│       ├── auth/
│       ├── components/
│       ├── layouts/
│       ├── profile/
│       └── user/
│
├── routes/
│   ├── auth.php
│   ├── console.php
│   └── web.php
│
├── storage/
├── tests/
│   ├── Feature/
│   └── Unit/
│
├── docs/
│   ├── screenshots/
│   ├── diagrams/
│   └── demo/
│
├── .env.example
├── .gitignore
├── artisan
├── composer.json
├── composer.lock
├── package.json
├── package-lock.json
├── phpunit.xml
├── tailwind.config.js
├── vite.config.js
└── README.md
```

---

## Installation and Setup

### Prerequisites

Ensure the following software is installed:

- PHP compatible with the project's Composer requirements
- Composer
- Node.js and npm
- MySQL
- Git
- A local development environment such as XAMPP
  or an equivalent PHP and MySQL setup

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/travo-travel-management-system.git
```

Navigate to the project directory:

```bash
cd travo-travel-management-system
```

### 2. Install Backend Dependencies

```bash
composer install
```

### 3. Install Frontend Dependencies

```bash
npm ci
```

### 4. Configure Environment Variables

Create a local `.env` file from the provided template.

For Windows PowerShell:

```powershell
Copy-Item .env.example .env
```

For Linux or macOS:

```bash
cp .env.example .env
```

### 5. Generate the Application Key

```bash
php artisan key:generate
```

### 6. Configure the Database

Start your MySQL server and create a database named:

```sql
CREATE DATABASE travo;
```

Update the database configuration in your local `.env` file:

```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=travo
DB_USERNAME=root
DB_PASSWORD=
```

Replace the username and password with your own local
MySQL credentials where necessary.

### 7. Run Database Migrations

```bash
php artisan migrate
```

Review the database seeder before optionally running:

```bash
php artisan db:seed
```

### 8. Create the Storage Link

```bash
php artisan storage:link
```

### 9. Create an Administrator Account

The project includes a custom administrator creation
command in:

```text
app/Console/Commands/CreateAdmin.php
```

To identify the available Artisan command, run:

```bash
php artisan list
```

Locate the administrator creation command and use its
documented arguments to create a local administrator.

### 10. Start the Application

Open two separate terminals.

**Terminal 1 — Laravel Development Server**

```bash
php artisan serve
```

**Terminal 2 — Vite Development Server**

```bash
npm run dev
```

Open the application in your browser:

```text
http://127.0.0.1:8000
```

Alternatively, compile frontend assets using:

```bash
npm run build
```

### Important Setup Notes

- Never commit your actual `.env` file.
- Use a separate local database for development.
- Database migrations create the database structure.
- Sample listings may need to be added manually.
- Demo data and user-uploaded images are not automatically
  included unless explicitly provided.
- Local development settings should not be used directly
  in a production environment.

---

## Testing

The project contains Laravel feature and unit test files,
including authentication and profile-related tests.

Run the test suite using:

```bash
php artisan test
```

Configure a separate testing database before running
database-related tests.

---

## Security and Access Control

The project includes security-related mechanisms such as:

- Laravel authentication
- Password hashing
- CSRF protection
- Custom role-based middleware
- Environment-based configuration
- Laravel Eloquent ORM
- Authentication request validation

The application was developed for academic purposes
and requires additional security testing before any
production deployment.

---

## Challenges and Learning Outcomes

The development of TRAVO provided practical experience in:

- Developing a full-stack Laravel application
- Implementing multiple user roles
- Managing authentication and access control
- Designing relational database schemas
- Implementing hotel and vehicle booking workflows
- Developing dynamic booking interfaces
- Integrating frontend and backend components
- Managing database migrations
- Working collaboratively on a software project
- Designing user interfaces for different user roles

---

## Future Improvements

Potential future enhancements include:

- Production-ready payment gateway integration
- Real-time booking availability verification
- Automated booking confirmation notifications
- Hotel and vehicle review systems
- Interactive map integration
- Personalized travel recommendations
- Advanced reporting and analytics
- Expanded automated test coverage
- API development for mobile applications
- Cloud deployment and performance optimization

---

## Contributors

TRAVO was developed as a collaborative academic project.

| Name |
|---|
| Thamima Hossen |
| Surovi Sarker |
| Md. Jobayer Hossain |

### Academic Supervision

**Md. Nazmul Abdal**  
Lecturer, Department of Computer Science and Engineering  
University of Liberal Arts Bangladesh

**Course:** CSE 3120 – Web Programming  
**Semester:** Spring 2025

---

## Acknowledgements

- University of Liberal Arts Bangladesh
- Laravel and its open-source community
- Booking.com for travel platform inspiration
- Tailwind CSS and Bootstrap communities
- Course faculty and project contributors

---

## References

- [Laravel Documentation](https://laravel.com/docs)
- [PHP Documentation](https://www.php.net/docs.php)
- [MySQL Documentation](https://dev.mysql.com/doc/)
- [Tailwind CSS Documentation](https://tailwindcss.com/docs)
- [Bootstrap Documentation](https://getbootstrap.com/docs/)
- [Swiper.js](https://swiperjs.com/)
- [Laracasts](https://laracasts.com/)

---

## Project Status

Academic project completed in April 2025.

This repository is maintained as an academic and
software development portfolio project.

The application is intended for educational and
demonstration purposes.

---


## License

This project is licensed under the MIT License.
See the [LICENSE](LICENSE) file for more details.

---

<div align="center">

### TRAVO — Explore. Book. Travel.

Developed as part of the Web Programming course at
the University of Liberal Arts Bangladesh.

If you find this project interesting, consider giving
the repository a star.

</div>
