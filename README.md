# Employee Expense Reimbursement System
## Complete Low Level Design (LLD) Case Study

## 1. Problem statement

Organizations often face difficulties managing employee expense claims manually. Paper-based or spreadsheet-based reimbursement systems lead to delayed approvals, data inconsistency, missing receipts, poor tracking, and accounting issues.

The Employee Expense Reimbursement System is designed to automate the entire reimbursement workflow including:

Expense request submission
Manager approval/rejection
Finance verification
Reimbursement processing
Expense tracking and reporting

This system improves transparency, reduces manual effort, and accelerates reimbursement processing.

## 2. Functional Requirements

### Employee Functionalities
- FR-1: User Login
  - Employees should log into the system securely.
- FR-2: Submit Expense Request
  - Employees can create reimbursement requests.
    - Employees can enter:
    - Expense title
    - Description
    - Expense category
    - Amount
    - Date
    - Attach receipts
- FR-3: View Expense History
  - Employees can view all submitted requests.
- FR-4: Track Request Status
  - Employees can track:
    - Pending
    - Approved
    - Rejected
    - Reimbursed
- FR-5: Edit Pending Requests
  - Employees can modify requests before approval.
- FR-6: Cancel Request
  - Employees can cancel pending requests.

### Manager Functionalities
- FR-7: View Assigned Expense Requests
  - Managers can view requests submitted by team members.
- FR-8: Approve Expense Request
  - Managers can approve valid requests.
- FR-9: Reject Expense Request
  - Managers can reject requests with comments.
- FR-10: Add Approval Comments
  - Managers can add remarks during approval/rejection.

### Finance Functionalities
- FR-11: Verify Approved Requests
  - Finance team validates approved requests.
- FR-12: Process Reimbursement
  - Finance can process payments.
- FR-13: Update Payment Status
  - Finance updates reimbursement status.
- FR-14: Generate Reports
  - Finance can generate monthly expense reports.

### Admin Functionalities
- FR-15: User Management
  - Admin can create/update/delete users.
- FR-16: Role Management
  - Admin manages user roles.
- FR-17: Category Management
  - Admin manages expense categories.

## 3. Non-Functional Requirements

- NFR-1: Security
  - Role-based authentication and authorization.
  - Password encryption.
  - Secure APIs.
- NFR-2: Performance
  - Expense submission should complete within 2 seconds.
  - System should support multiple concurrent users.
- NFR-3: Scalability
  - System should scale horizontally for growing users.
- NFR-4: Availability
  - System availability should be at least 99.5%.
- NFR-5: Reliability
No loss of expense records.
- NFR-6: Maintainability
Modular architecture for easy updates.
- NFR-7: Usability
User-friendly dashboard and navigation.
- NFR-8: Auditability
All approval actions should be logged.
- NFR-9: Backup & Recovery
Regular database backup support.


## 4. Use Case Diagram


```mermaid
flowchart TD

Employee((Employee))
Manager((Manager))
Finance((Finance))
Admin((Admin))

A[Login]
B[Submit Expense]
C[Track Expense]
D[Approve Request]
E[Reject Request]
F[Process Reimbursement]
G[Generate Reports]
H[Manage Users]

Employee --> A
Employee --> B
Employee --> C

Manager --> D
Manager --> E

Finance --> F
Finance --> G

Admin --> H
```



## 5. Activity Diagram

```mermaid
flowchart TD

A([Employee Submits Expense]) --> B{Manager Approval?}

B -->|Approved| C[Finance Verification]
C --> D[Process Reimbursement]
D --> E([Payment Completed])

B -->|Rejected| F([Request Rejected])
```


## 6. Sequence Diagram

```mermaid
sequenceDiagram

participant Employee
participant System
participant Manager
participant Finance

Employee->>System: Submit Expense Request
System->>Manager: Send Approval Request

alt Approved
Manager->>System: Approve Request
System->>Finance: Forward Approved Request
Finance->>System: Process Payment
System->>Employee: Notify Reimbursement

else Rejected
Manager->>System: Reject Request
System->>Employee: Notify Rejection
end
```


## 7. UML Class Diagram

```mermaid

classDiagram

class User {
  -String userId
  -String name
  -String email
  -String password
  +login()
  +logout()
}

class Employee {
  +submitExpense()
  +viewExpenses()
}

class Manager {
  +approveExpense()
  +rejectExpense()
}

class Finance {
  +verifyExpense()
  +processReimbursement()
}

class ExpenseRequest {
  -String expenseId
  -double amount
  -String status
  -Date expenseDate
  +createExpense()
  +updateStatus()
}

class Receipt {
  -String receiptId
  -String filePath
}

class Payment {
  -String paymentId
  -double amount
  -Date paymentDate
  +processPayment()
}

User <|-- Employee
User <|-- Manager
User <|-- Finance

Employee "1" --> "many" ExpenseRequest
ExpenseRequest "1" --> "1" Receipt
ExpenseRequest "1" --> "1" Payment
Manager --> ExpenseRequest
Finance --> Payment
```


## 8. System Workflow

#### Step 1: Login

  - User logs into the system.

#### Step 2: Expense Submission

  - Employee submits expense details and uploads receipt.

#### Step 3: Manager Review

  - Manager reviews the request.

#### Step 4: Approval Decision
  - If approved → sent to finance.
  - If rejected → employee notified.
#### Step 5: Finance Verification

  - Finance validates documents and amount.

#### Step 6: Reimbursement

  - Finance processes reimbursement.

#### Step 7: Notification

  - Employee receives reimbursement confirmation.