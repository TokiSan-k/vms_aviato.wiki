# System Architecture

The Vehicle Maintenance & Service Management System follows a modular and scalable design with a clear separation of concerns between the frontend and backend.

## Backend Architecture

The backend is implemented using Oracle PL/SQL and consists of:
- **Tables**: ROLE, USER_TABLE, CUSTOMER, VEHICLE, APPOINTMENT, INVOICE, PAYMENT, INVENTORY, etc.
- **Stored Procedures**: For CRUD operations (e.g., `add_customer`, `get_appointment`) and specialized functions (e.g., `generate_invoice`, `record_payment`).
- **Functions**: Examples include `get_customer_count`, `get_service_cost`, `check_low_stock`.
- **Triggers**: Ensure data integrity (e.g., `trg_customer_audit`, `trg_inventory_qty_warning`) and prevent duplicates (e.g., `trg_prevent_duplicate_invoices`).

## Frontend Architecture

The frontend is built using JavaFX and follows the Model-View-Controller (MVC) pattern:
- **Model**: Domain classes in `db.Types` (e.g., Customer, Vehicle).
- **View**: FXML files in `resources/pages` (e.g., Customer.fxml, Appointment.fxml) with CSS styling in `resources/styles`.
- **Controller**: In `com.aviato.Controllers`, handling user events and updating views.

The frontend interacts with the backend through a DAO (Data Access Object) layer in `db.dao`, which manages CRUD operations and calls stored procedures.

