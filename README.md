# Ride-Hailing Management System

This repository contains the source code for an Intra-city Ride-Hailing Management System. It's built using Python with Tkinter for the user interface and an Oracle Database for the backend. The system provides a platform for riders to book trips and for drivers to manage ride requests.

## Features

-   **User Authentication**: Secure registration and login for both riders and drivers.
-   **Ride Booking**: Riders can specify pickup and drop-off locations to request a ride.
-   **Driver Allocation**: The system automatically assigns the highest-rated available driver to a ride request.
-   **Trip Management**: Drivers can view assigned trips, start the ride, and mark it as complete upon arrival.
-   **Fare Calculation**: Fares and company cuts are automatically calculated based on trip distance and triggered upon ride completion.
-   **User Dashboards**: Separate, functional UIs for riders and drivers to view analytics like trip history, total fares, and ratings.
-   **Real-time Status Updates**: Riders can see the status of their ride request (e.g., 'Searching', 'Alloted', 'Completed').

## Technology Stack

-   **Frontend**: Python, [Tkinter](https://docs.python.org/3/library/tkinter.html)
-   **Database**: Oracle Database
-   **Database Connector**: `oracledb` Python library

## Database Schema

The system uses an Oracle database with the following tables:

-   `rider`: Stores rider information.
    -   `user_id`, `password`, `name`, `mail_id`, `phone_num`, `DOB`, `address`, `avg_rating`
-   `driver`: Stores driver information.
    -   `user_id`, `password`, `name`, `mail_id`, `phone_num`, `DOB`, `address`, `avg_rating`, `vehicle_id`, `cut`, `current_loc`, `shift_id`
-   `vehicle`: Stores details of vehicles used by drivers.
    -   `vehicle_id`, `seating_capacity`, `type`, `color`, `status`, `model`, `plate_num`
-   `trip`: Contains information for each trip.
    -   `trip_id`, `pickup_loc`, `drop_loc`, `start_time`, `end_time`, `dist`, `driver_id`, `rider_id`, `status`, `rating`, `fare`, `tarcking_id`
-   `shift`: Defines driver work shifts.
    -   `shift_id`, `start_time`, `end_time`
-   `pays_for`: Manages payment records for trips.
    -   `user_id`, `trip_id`, `payment_id`, `event_timestamp`, `payment_mode`

## Setup and Usage

### Prerequisites

-   Python 3.x
-   An active Oracle Database instance

### 1. Database Setup

Execute the following SQL scripts on your Oracle database in the specified order. You can use a client like SQL*Plus or SQL Developer.

1.  **Create Tables**:
    ```sql
    @Tables (1).sql
    ```
2.  **Apply Constraints**:
    ```sql

    @Constraints (1).sql
    ```
3.  **Create Procedures & Triggers**:
    ```sql
    @Procedure.sql
    @PLSQL (2).sql
    @Trigger (1).sql
    ```
> Note: The `Drop_All (1).sql` script can be used to remove all tables from the database.

### 2. Application Configuration

1.  **Clone the Repository**:
    ```bash
    git clone https://github.com/saishashank25/ride-hailing-management-system.git
    cd ride-hailing-management-system
    ```

2.  **Install Dependencies**:
    ```bash
    pip install oracledb
    ```

3.  **Update Database Credentials**:
    Open the following Python files and update the `oracledb.connect()` parameters with your Oracle database credentials:
    -   `signup.py`
    -   `rider.py`
    -   `driver.py`

    ```python
    # Example connection to update
    con = oracledb.connect(
        user="your_username",
        password="your_password",
        dsn="your_dsn") # e.g., "localhost:1521/XEPDB1"
    ```

### 3. Running the Application

Launch the application by running the `signup.py` script. This will open the main login window.

```bash
python signup.py
```

From the login window, you can sign in as either a "Driver" or a "Rider" using credentials from your database to access the respective dashboards.
