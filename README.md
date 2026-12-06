# Peer2Rent – Self-Drive Vehicle Rental System

A web-based vehicle rental platform that connects vehicle owners with customers, enabling users to browse available vehicles, make rental bookings, and manage vehicle listings through a centralized system.

**Live Website:** https://nafisaworks.github.io/Peer2Rent-SelfDriveVehicleRentalSystem/

**GitHub Repository:** https://github.com/nafisaworks/Peer2Rent-SelfDriveVehicleRentalSystem

---

## Overview

Peer2Rent is a database-driven self-drive vehicle rental management system designed to simplify the process of renting and managing vehicles.

The platform provides separate interfaces for customers, vehicle owners, administrators, and drivers. Customers can explore available vehicles and make bookings, while owners can submit vehicles for listing. Administrators review vehicle submissions and manage platform operations.

The project demonstrates the practical application of database management concepts, full-stack web development, REST API integration, authentication, and cloud deployment.

## Key Features

### Customer Module
- Customer registration and login.
- Browse available and verified vehicles.
- View vehicle details, rental prices, and availability.
- Book vehicles for selected rental periods.
- View and manage booking history.
- Manage customer profile and driving licence details.

### Vehicle Owner Module
- Owner registration and authentication.
- Add and submit vehicles for verification.
- Provide vehicle information, pricing, and documentation.
- View and manage submitted vehicle listings.
- Track vehicle verification status.

### Admin Module
- Secure administrator login.
- Review submitted vehicle listings.
- Approve or reject vehicle submissions.
- Manage vehicle verification records.
- Monitor platform activity and booking information.

### Driver Module
- Dedicated driver dashboard.
- Driver-related request and management workflows.

## Technology Stack

| Component | Technologies |
|---|---|
| Frontend | HTML, CSS, JavaScript |
| Backend | Python, Flask |
| Database | MySQL-compatible TiDB Cloud |
| API Communication | REST APIs |
| Authentication | Flask sessions and password hashing |
| Deployment – Frontend | GitHub Pages |
| Deployment – Backend | Render |
| Database Hosting | TiDB Cloud |
| Version Control | Git and GitHub |

## System Architecture

Peer2Rent follows a three-tier architecture, separating the presentation layer, application logic, and data storage.

```text
             USER
               |
               v
       GITHUB PAGES
       (Frontend)
               |
               | HTTPS / REST API
               v
          RENDER
       (Flask Backend)
               |
               | MySQL Connection
               v
          TIDB CLOUD
          (Database)
```

**Frontend:** Hosted on GitHub Pages and responsible for the user interface and client-side interactions.

**Backend:** A Flask application hosted on Render that processes API requests, handles authentication, executes business logic, and communicates with the database.

**Database:** TiDB Cloud stores customer, owner, employee, vehicle, booking, payment, maintenance, and related records.

## Database Design

The system uses a relational database with interconnected entities to maintain data consistency and support rental operations.

The database contains the following major tables:

- `CUSTOMER` – Customer information and account details.
- `OWNER` – Vehicle owner information.
- `EMPLOYEE` – Administrative and employee records.
- `VEHICLE` – Vehicle details, pricing, availability, and verification status.
- `VEHICLE_TYPE` – Vehicle categories and descriptions.
- `VEHICLE_DOCUMENT` – Vehicle documentation and review status.
- `VEHICLE_VERIFICATION_LOG` – Records of vehicle verification decisions.
- `CUSTOMER_LICENSE` – Customer driving licence information.
- `BOOKING` – Rental booking records.
- `PAYMENT` – Payment-related records.
- `MAINTENANCE` – Vehicle maintenance records.
- `DRIVER` – Driver information.
- `DRIVER_REQUEST` – Driver-related requests.

## Application Workflow

1. **Registration:** Customers and vehicle owners create their accounts.
2. **Vehicle Submission:** Owners submit vehicle details and required documentation.
3. **Verification:** Administrators review submitted vehicles and approve or reject listings.
4. **Vehicle Discovery:** Approved and available vehicles become visible to customers.
5. **Booking:** Customers select vehicles and submit rental bookings.
6. **Database Updates:** Booking and vehicle availability information is updated through the backend.

## Deployment

The project is deployed using cloud-based services so that the application can be accessed without running a local development server.

| Service | Purpose |
|---|---|
| GitHub Pages | Hosts the frontend |
| Render | Hosts the Flask backend |
| TiDB Cloud | Hosts the relational database |

**Live Application:**  
https://nafisaworks.github.io/Peer2Rent-SelfDriveVehicleRentalSystem/

The frontend communicates with the deployed backend through HTTPS API requests, while the backend connects to the hosted TiDB database.

## Running the Project Locally

### Prerequisites
- Python 3.x
- pip
- Git
- MySQL-compatible database
- A web browser

### 1. Clone the repository

```bash
git clone https://github.com/nafisaworks/Peer2Rent-SelfDriveVehicleRentalSystem.git
cd Peer2Rent-SelfDriveVehicleRentalSystem
```

### 2. Set up the backend

```bash
cd backend
pip install -r requirements.txt
```

### 3. Configure environment variables

Create a `.env` file or configure the required environment variables:

```env
DB_HOST=your_database_host
DB_PORT=4000
DB_USER=your_database_user
DB_PASSWORD=your_database_password
DB_NAME=peer2rent
FLASK_SECRET_KEY=your_secret_key
```

Use your own database credentials and ensure that the database schema has been initialized.

**Important:** Never commit `.env` files, database passwords, secret keys, or files containing real user credentials to GitHub.

### 4. Start the Flask backend

From the `backend` directory:

```bash
python app.py
```

The backend will run locally using the host and port configured in the Flask application.

### 5. Open the frontend

Open the relevant HTML files from the `frontend` directory using a local development server or configure the frontend to communicate with your local backend.

## Project Objectives

- Apply relational database design and management concepts to a practical application.
- Implement CRUD operations and database relationships.
- Develop a multi-user web application with role-based workflows.
- Integrate a Flask backend with a relational database.
- Implement API-based communication between frontend and backend.
- Deploy a full-stack application using cloud infrastructure.

## Future Enhancements

- Online payment gateway integration.
- Automated booking notifications.
- Advanced vehicle search and filtering.
- Improved analytics and reporting dashboard.
- Enhanced document verification workflows.
- More comprehensive security and access controls.

## Contributors

Developed as an academic DBMS project.

**Repository:** [nafisaworks/Peer2Rent-SelfDriveVehicleRentalSystem](https://github.com/nafisaworks/Peer2Rent-SelfDriveVehicleRentalSystem)

---

*Peer2Rent – Making vehicle rentals simpler through technology.*