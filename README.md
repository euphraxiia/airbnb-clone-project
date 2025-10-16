# AirBnB Clone Project

## Project Overview

This project aims to build a comprehensive booking platform similar to Airbnb, focusing on creating a scalable and secure web application. The main goals include developing a robust backend system, implementing efficient database architecture, and ensuring seamless user experiences across property listings, bookings, and payments.

### Project Goals
- Build a functional booking system with property management capabilities
- Implement secure user authentication and payment processing
- Create a scalable backend architecture that can handle growing user demands
- Develop RESTful APIs for seamless frontend-backend communication
- Ensure data integrity through proper database design and relationships

### Tech Stack
- **Backend Framework**: Django (Python)
- **Database**: MySQL/PostgreSQL
- **API Architecture**: GraphQL and REST
- **Containerisation**: Docker
- **CI/CD**: GitHub Actions
- **Authentication**: JWT-based authentication

---

## Team Roles

Understanding the division of responsibilities helps streamline development and ensures each aspect of the project receives focused attention.

### Project Manager
Oversees the entire project lifecycle, co-ordinates between team members, manages timelines, and ensures deliverables meet requirements. They handle risk assessment and keep the project on track.

### Frontend Developer
Responsible for building the user interface, implementing responsive designs, and ensuring smooth user interactions. They work closely with backend developers to integrate APIs and create a seamless experience.

### Backend Developer
Develops server-side logic, creates and maintains APIs, handles business logic implementation, and ensures data flows correctly between the database and frontend. They focus on performance optimisation and security.

### Database Administrator
Designs the database schema, manages data integrity, optimises queries for performance, and handles database migrations. They ensure data is stored efficiently and retrieved quickly.

### DevOps Engineer
Manages deployment pipelines, configures servers, implements CI/CD workflows, and monitors application performance. They ensure the application runs smoothly in production environments.

### Quality Assurance Engineer
Tests features for bugs and issues, ensures the application meets functional requirements, performs security testing, and validates that user stories are properly implemented.

---

## Technology Stack

Each technology in our stack serves a specific purpose in building a reliable and efficient booking platform.

### Django
A high-level Python web framework that handles the backend logic. Django provides built-in features for authentication, database management, and URL routing, which accelerates development whilst maintaining security standards.

### MySQL/PostgreSQL
Relational database management systems that store all application data. These databases ensure data consistency, support complex queries, and provide ACID compliance for reliable transactions, especially important for booking and payment operations.

### GraphQL
A query language for APIs that allows clients to request exactly the data they need. This reduces over-fetching and provides flexibility in how the frontend consumes backend services, improving performance.

### Docker
A containerisation platform that packages the application with all its dependencies. Docker ensures consistency across development, testing, and production environments, eliminating "it works on my machine" issues.

### GitHub Actions
An automation tool for building CI/CD pipelines. It automatically tests code, runs security checks, and deploys applications when changes are pushed, reducing manual work and catching errors early.

### JWT (JSON Web Tokens)
A secure method for handling user authentication. JWTs allow stateless authentication where user identity is verified without storing session data on the server, improving scalability.

---

## Database Design

The database structure reflects real-world relationships between users, properties, bookings, and other entities in a booking platform.

### Users
Represents individuals using the platform, whether as property owners or guests.

**Key Fields:**
- `user_id` (Primary Key): Unique identifier for each user
- `email`: User's email address for login and communication
- `password_hash`: Encrypted password for security
- `full_name`: User's display name
- `phone_number`: Contact information
- `created_at`: Account creation timestamp

**Relationships:** A user can own multiple properties and make multiple bookings. One-to-many relationship with both Properties and Bookings tables.

### Properties
Contains information about listings available for booking.

**Key Fields:**
- `property_id` (Primary Key): Unique identifier for each property
- `owner_id` (Foreign Key): References the user who owns this property
- `title`: Property listing name
- `description`: Detailed information about the property
- `price_per_night`: Rental cost
- `location`: Property address or co-ordinates
- `max_guests`: Maximum occupancy

**Relationships:** Each property belongs to one user (owner) but can have multiple bookings and reviews. Many-to-one with Users, one-to-many with Bookings and Reviews.

### Bookings
Tracks reservations made by guests for specific properties.

**Key Fields:**
- `booking_id` (Primary Key): Unique identifier for each booking
- `property_id` (Foreign Key): The property being booked
- `user_id` (Foreign Key): The guest making the booking
- `check_in_date`: Start date of the stay
- `check_out_date`: End date of the stay
- `total_price`: Final calculated price
- `status`: Current booking state (pending, confirmed, cancelled)

**Relationships:** Each booking belongs to one property and one user. Many-to-one relationships with both Properties and Users tables. One-to-one with Payments.

### Reviews
Stores guest feedback and ratings for properties they've stayed at.

**Key Fields:**
- `review_id` (Primary Key): Unique identifier for each review
- `property_id` (Foreign Key): The reviewed property
- `user_id` (Foreign Key): The reviewer
- `rating`: Numerical score (typically 1-5)
- `comment`: Written feedback
- `created_at`: When the review was posted

**Relationships:** Each review is associated with one property and one user. Many-to-one relationships with both Properties and Users.

### Payments
Records financial transactions for bookings.

**Key Fields:**
- `payment_id` (Primary Key): Unique identifier for each payment
- `booking_id` (Foreign Key): Associated booking
- `amount`: Payment amount
- `payment_method`: How the payment was made (credit card, PayPal, etc.)
- `transaction_date`: When payment was processed
- `status`: Payment state (completed, pending, failed)

**Relationships:** Each payment is linked to exactly one booking. One-to-one relationship with Bookings table.

---

## Feature Breakdown

### User Management
Handles user registration, authentication, and profile management. Users can create accounts, log in securely, update their personal information, and manage their roles as either property owners or guests. This feature ensures proper access control throughout the application.

### Property Management
Allows property owners to list their spaces, including uploading photos, setting prices, defining availability calendars, and updating property details. Guests can browse listings with advanced search filters like location, price range, amenities, and guest capacity.

### Booking System
Manages the entire reservation workflow from search to confirmation. Users can check availability, calculate total costs including fees, make reservations, and receive booking confirmations. The system prevents double-bookings and handles cancellation requests according to property-specific policies.

### Payment Processing
Integrates secure payment gateways to handle financial transactions. This feature processes payments when bookings are confirmed, manages refunds for cancellations, stores payment methods securely, and generates receipts for completed transactions.

### Review and Rating System
Enables guests to share their experiences and helps future guests make informed decisions. After a stay, guests can rate properties and leave detailed reviews. Property owners can respond to feedback, and ratings are aggregated to show overall property scores.

### Notifications
Keeps users informed about important events through email and in-app notifications. Users receive alerts for booking confirmations, upcoming check-ins, payment receipts, new reviews, and messages from hosts or guests.

---

## API Security

Security measures are critical for protecting sensitive user data and maintaining trust in the platform.

### Authentication
We implement JWT-based authentication to verify user identities. When users log in, they receive a token that must be included in subsequent requests. This prevents unauthorised access to protected resources like booking management and payment processing. Without proper authentication, malicious actors could access or modify other users' data.

### Authorisation
Role-based access control ensures users can only perform actions they're permitted to. Property owners can modify their own listings but not others', whilst guests can only manage their own bookings. This prevents privilege escalation attacks where users might try to access admin functions or manipulate other users' data.

### Data Encryption
All sensitive data, including passwords and payment information, must be encrypted both in transit (using HTTPS/TLS) and at rest. This protects user information if network traffic is intercepted or if the database is compromised. Payment card data should never be stored directly; instead, we use tokenisation through payment processors.

### Input Validation
Every API endpoint validates incoming data to prevent injection attacks like SQL injection or cross-site scripting (XSS). We sanitise user inputs, enforce data type requirements, and reject malformed requests. This is particularly important for search queries, property descriptions, and review comments.

### Rate Limiting
API rate limiting prevents abuse and denial-of-service attacks by restricting how many requests a user can make within a time window. This protects server resources and ensures fair access for all users. For example, limiting login attempts helps prevent brute-force password attacks.

---

## CI/CD Pipeline

Continuous Integration and Continuous Deployment (CI/CD) automate the software delivery process, making development more efficient and reducing human error.

### What is CI/CD?
CI/CD is a set of practices that automate building, testing, and deploying applications. Continuous Integration means code changes are automatically tested when developers push updates. Continuous Deployment takes this further by automatically releasing tested code to production. This approach catches bugs early and delivers features to users faster.

### Why CI/CD Matters for This Project
For a booking platform handling sensitive data like payments and reservations, reliability is non-negotiable. CI/CD pipelines automatically run test suites to catch bugs before they reach production. They ensure database migrations don't break existing data, security checks are performed on every code change, and deployments happen consistently without manual errors. This reduces downtime and maintains user trust.

### Tools for Implementation

**GitHub Actions**: Our primary CI/CD tool, integrated directly with our repository. It triggers automated workflows when code is pushed, running tests, security scans, and deployments without leaving the GitHub ecosystem.

**Docker**: Ensures our application runs identically across development, staging, and production environments. By containerising the application, we eliminate environment-specific bugs and simplify deployment processes.

**pytest/unittest**: Python testing frameworks that validate our backend logic automatically with every code change, ensuring new features don't break existing functionality.

**Database Migration Tools**: Django's built-in migration system works within our pipeline to safely update database schemas without data loss, with automatic rollback capabilities if issues arise.

---

## Getting Started

Instructions for setting up the development environment will be added as the project progresses.

## Contributing

Guidelines for contributing to this project will be established during the initial development phase.

## Licence

This project is developed as part of a learning curriculum.
