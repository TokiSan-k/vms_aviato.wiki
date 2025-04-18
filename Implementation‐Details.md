# Implementation Details

## Backend Implementation

The backend uses Oracle PL/SQL and includes:
- **Tables**: ROLE, USER_TABLE, AUDIT_LOG, CUSTOMER, VEHICLE, EMPLOYEE, APPOINTMENT, EMPLOYEE_APPOINTMENT, SERVICE, INVOICE, PAYMENT, INVENTORY, SERVICE_INVENTORY.
- **Stored Procedures**: e.g., `add_customer`, `get_appointment`, `generate_invoice`, `record_payment`.
- **Functions**: e.g., `get_customer_count`, `get_service_cost`, `check_low_stock`.
- **Triggers**: e.g., `trg_customer_audit`, `trg_inventory_qty_warning`, `trg_prevent_duplicate_invoices`.

## Frontend Implementation

The frontend uses JavaFX with the MVC pattern:
- **Model**: Domain classes in `db.Types` (e.g., Customer, Vehicle).
- **View**: FXML files in `resources/pages` and CSS in `resources/styles`.
- **Controller**: In `com.aviato.Controllers` (e.g., Customer_Ctrl, Appointment_Ctrl).

The DAO layer in `db.dao` handles database interactions via Hibernate.

## Utility Classes

| Class         | Purpose                          |
|---------------|----------------------------------|
| AlertBox      | Custom alerts                   |
| ErrorHandler  | Centralized error handling       |
| Field         | Input validation                |
| Worker        | Background task execution        |