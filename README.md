# Personal Expense & Credit Tracker

An **academic team project** built as a Windows desktop application using **C# WinForms**, **ADO.NET**, and **Microsoft SQL Server**. It helps an individual record daily expenses and credits, track money lent and borrowed, manage tasks and notes, and review upcoming deadlines in a single local database.

> **Note:** This is a coursework/learning project, not a new product launch or a production-ready financial system. Use dummy data only when running it locally.

---

## Features

- **Authentication & Profile:** Register, login, forgot/change password, logout, and basic profile editing (name, email, phone, photo).
- **Dashboard:** Summary totals, date-range filtering, category charts, and upcoming/overdue reminders (within 7 days) for lent, borrow, and task deadlines.
- **Expense & Credit Tracking:** Record transactions with category, sub-category, payment type, description, and filters (category, sub-category, date range, amount range).
- **Lent & Borrow Tracking:** Link records to a shared person directory (`tblPersons`), record partial or full repayments, and mark overdue entries via `spUpdateOverdueStatus`.
- **Tasks & Notes:** Manage tasks (status, priority, deadline) and notes (priority, color, date range filtering).
- **Settings:** Manage custom expense/credit categories and sub-categories, plus the shared person directory.

---

## Architecture

The application uses a **3-layer architecture**. **SQL Server** is the relational database accessed by the Data Access Layer — it is not a fourth application layer.

```text
┌──────────────────────────────────────────────┐
│  WinForms Presentation Layer                 │
│  PersonalExpenseCreditTracker (UI Forms)     │
└──────────────────────┬───────────────────────┘
                       │
┌──────────────────────▼───────────────────────┐
│  Business Logic Layer (BLLayer)              │
│  Input validation & business rules           │
└──────────────────────┬───────────────────────┘
                       │
┌──────────────────────▼───────────────────────┐
│  Data Access Layer (DALayer)                 │
│  ADO.NET (SqlConnection / SqlCommand)        │
└──────────────────────┬───────────────────────┘
                       │ Stored procedure calls
                       ▼
           [ Microsoft SQL Server ]
        Database used by the Data Access Layer
```

- **Solution:** [PersonalExpenseCreditTracker.sln](WinFormsApp/PersonalExpenseCreditTracker/PersonalExpenseCreditTracker.sln)
- **Database calls:** Application data-access code invokes SQL Server stored procedures via ADO.NET.

---

## Example Workflow: Partial Loan Repayment (Lent Module)

When a user records a partial or full repayment for money they previously lent, the flow crosses all three application layers and updates two database tables in **one SQL Server transaction**:

1. **UI Form:** From [LentControls.cs](WinFormsApp/PersonalExpenseCreditTracker/PersonalExpenseCreditTracker/Modules/Lent/LentControls.cs), the user opens [PayLentReturnAmountControls.cs](WinFormsApp/PersonalExpenseCreditTracker/PersonalExpenseCreditTracker/Modules/Lent/PayLentReturnAmountControls.cs), enters the returned amount, payment type, return date, and description, and confirms the dialog.
2. **UI Bridge:** [LentUi.cs](WinFormsApp/PersonalExpenseCreditTracker/PersonalExpenseCreditTracker/Modules/Lent/LentUi.cs) copies those values into `LentBLL`.
3. **Business Logic Layer:** [LentBLL.cs](WinFormsApp/PersonalExpenseCreditTracker/BLLayer/Lent/LentBLL.cs) (`DataValidatorIntoReturnLentBll`) validates the return amount, payment type, return date, and description using [CommonValidator.cs](WinFormsApp/PersonalExpenseCreditTracker/BLLayer/Common/CommonValidator.cs), then delegates to `LentDAL`.
4. **Data Access Layer:** [LentDAL.cs](WinFormsApp/PersonalExpenseCreditTracker/DALayer/Lent/LentDAL.cs) (`ReturnLent`) calls the stored procedure `spReturnLentByReturnAmount` with `@LentID`, `@PaymentID`, `@ReturnedAmount`, and `@Description`.
5. **SQL Server Transaction:** [✔️spReturnLentByReturnAmount.sql](Database/Procedures/Lent/✔️spReturnLentByReturnAmount.sql) runs inside `BEGIN TRANSACTION ... COMMIT` (with `ROLLBACK` on validation failure or error):
   - Checks that `@LentID`, `@PaymentID`, and `@ReturnedAmount > 0` are valid and that the repayment does not exceed `RemainingAmount`.
   - Looks up the `Lent Returned` credit category/sub-category in `tblCreditSubCategory`.
   - Sets `StatusID` to `Paid` when the new remaining balance is `0`, otherwise `Partially Paid`.
   - Updates `RemainingAmount`, `ReturnedAmount`, and `StatusID` in `tblLent`.
   - Inserts a matching incoming credit row into `tblCredit` for `@ReturnedAmount`.

> **Implementation note:** `PayLentReturnAmountControls.cs` and `LentBLL.cs` validate a `returnDate`, and `LentDAL` defines a `returnDate` property, but `LentDAL.ReturnLent()` does not pass `returnDate` to `spReturnLentByReturnAmount` (and the procedure does not accept one). In addition, `MainForm_Load` triggers `spUpdateOverdueStatus` on a background thread after login to mark overdue `tblLent`, `tblBorrow`, and `tblTask` rows.

---

## Database Overview

The master schema and stored-procedure scripts define:

- **22 tables** ([✔️MasterSchema.sql](Database/Master/✔️MasterSchema.sql) and individual scripts in [Database/✔️Schema/](Database/✔️Schema/))
- **117 stored procedure scripts** in [Database/Procedures/](Database/Procedures/) (and 117 `CREATE [OR ALTER] PROCEDURE` definitions in [✔️MasterStoredProcedures.sql](Database/Master/✔️MasterStoredProcedures.sql))
- **Seed scripts** in [Database/✔️SeedData/](Database/✔️SeedData/) and [✔️NewMasterSeedData.sql](Database/Master/✔️NewMasterSeedData.sql)

| Area | Tables (from `✔️MasterSchema.sql`) |
| --- | --- |
| Users & Auth | `tblUsers`, `tblUserProfile`, `tblUserContact`, `tblUserAuthentication`, `tblGender` |
| Expense | `tblExpense`, `tblExpenseCategory`, `tblExpenseSubCategory` |
| Credit | `tblCredit`, `tblCreditCategory`, `tblCreditSubCategory` |
| Lent & Borrow | `tblLent`, `tblBorrow`, `tblPersons`, `tblLentBorrowStatus` |
| Task | `tblTask`, `tblTaskPriorities`, `tblTaskStatus` |
| Note | `tblNote`, `tblNotePriorities`, `tblNoteColor` |
| Shared | `tblPaymentType` |

---

## Quick Start

### 1. Prerequisites

Verified from the solution and project files (a build has **not** been verified as part of these docs updates):

- **Windows** with **legacy Microsoft .NET Framework 4.0** (the WinForms app targets `v4.0` Client Profile, `x86`; `BLLayer` and `DALayer` target `v4.0`).
- **A compatible older Visual Studio / MSBuild toolchain** with .NET Framework 4.0 targeting and build support (the `.sln` file format is Visual Studio 2010 / `Format Version 11.00`, `ToolsVersion="4.0"`). Modern Visual Studio releases such as Visual Studio 2022 may not build this target out of the box.
- **Microsoft SQL Server 2016 SP1 or newer** (Express edition is sufficient; **105** stored procedures in `✔️MasterStoredProcedures.sql` use `CREATE OR ALTER PROCEDURE`).
- **PowerShell 5.0+** if using `sync_db.ps1` (pre-installed on Windows 10/11).
- **Dependencies note:** There is no NuGet `packages.config` in the solution. `Cyotek.Windows.Forms.ImageBox.dll` is bundled under `WinFormsApp/PersonalExpenseCreditTracker/PersonalExpenseCreditTracker/Libraries/`. The WinForms `.csproj` also references `Microsoft.Office.Interop.Excel` (v14.0, embedded interop types).

### 2. Solution Path

```text
WinFormsApp/PersonalExpenseCreditTracker/PersonalExpenseCreditTracker.sln
```

### 3. Configure Local SQL Server (`App.config`)

Before running any database setup script, copy [App.config.example](WinFormsApp/PersonalExpenseCreditTracker/PersonalExpenseCreditTracker/App.config.example) to `App.config` in the same folder, then update the **`DBCS`** connection string in:

```text
WinFormsApp/PersonalExpenseCreditTracker/PersonalExpenseCreditTracker/App.config
```

Replace `YOUR_SERVER_NAME` with your local SQL Server instance (for example, `.\SQLEXPRESS` or `localhost`):

```xml
<?xml version="1.0" encoding="utf-8" ?>
<configuration>
  <connectionStrings>
    <add name="DBCS"
         connectionString="data source=YOUR_SERVER_NAME;database=dbPersonalExpenseCreditTracker;Integrated security=SSPI"
         providerName="System.Data.SqlClient"/>
  </connectionStrings>
</configuration>
```

> Do not commit personal machine names or real credentials to Git.

### 4. Set Up a Fresh Local Demo Database

#### Option A — PowerShell script (fresh local demo database only)

> **Warning:** [sync_db.ps1](Database/Master/sync_db.ps1) reads the `DBCS` connection string from `App.config`, creates the target database if missing, creates tables and seed data if no tables exist (or if `-ForceRecreate` is passed), and **always drops and recreates every stored procedure in `sys.procedures` in the target database**. Run it only against a **fresh local demo database** — never against a shared or production database.

```powershell
Set-Location "Database\Master"
.\sync_db.ps1
```

Inspect `sync_db.ps1` before running it. If your PowerShell environment restricts script execution, use Option B (manual SSMS setup) below instead.

#### Option B — Manual setup in SSMS

1. Run [✔️InitialDB.sql](Database/Master/✔️InitialDB.sql) to create and select `dbPersonalExpenseCreditTracker`.
2. Run [✔️MasterSchema.sql](Database/Master/✔️MasterSchema.sql) (creates all 22 tables).
3. Run [✔️NewMasterSeedData.sql](Database/Master/✔️NewMasterSeedData.sql) (inserts sample/reference data).
4. Run [✔️MasterStoredProcedures.sql](Database/Master/✔️MasterStoredProcedures.sql) (creates all 117 stored procedures).

### 5. Build and Run

1. Open [PersonalExpenseCreditTracker.sln](WinFormsApp/PersonalExpenseCreditTracker/PersonalExpenseCreditTracker.sln) in a compatible Visual Studio / MSBuild toolchain with .NET Framework 4.0 support.
2. Confirm `App.config` points to your local demo database.
3. Build the solution and run the desktop application. *(No build or runtime test was performed as part of this documentation cleanup.)*

> **Security note for local demos:** The current academic authentication procedures (`spRegisterUser`, `spLoginUser`) store and compare passwords directly without hashing. Use dummy accounts and dummy financial data only.

---

## Project Structure

```text
PersonalExpenseCreditTracker/
├── Database/
│   ├── Master/
│   │   ├── ✔️InitialDB.sql
│   │   ├── ✔️MasterSchema.sql              # 22 tables
│   │   ├── ✔️NewMasterSeedData.sql         # Seed/reference data
│   │   ├── ✔️MasterStoredProcedures.sql    # 117 stored procedures
│   │   └── sync_db.ps1                    # Local demo DB setup script
│   ├── Procedures/                        # 117 individual SP scripts by module
│   ├── ✔️Schema/                          # 22 individual table scripts
│   └── ✔️SeedData/                        # 22 individual seed scripts
├── Documentation/
│   ├── BLL_INPUT_VALIDATION_MAPPING.md    # Subset mapping (90 SPs) & planning rules
│   ├── DATABASE_SCHEMA.md                 # Table dictionary (20 of 22 tables)
│   ├── DEVELOPMENT_WORKFLOW.md            # Team Git/SQL workflow guide
│   ├── ERD.pdf                            # Entity Relationship Diagram
│   ├── LENT_MODULE_FLOW.md                # Lent module add/save flow guide
│   ├── Personal_Expenses_Tracker_SRS.md   # System Requirements Specification
│   ├── PROCEDURE_STATUS_REPORT.md         # Review tracker for 100-SP subset
│   ├── STORED_PROCEDURE_REQUIREMENTS.md   # SP requirements document
│   ├── TEAM_MODULE_ASSIGNMENT.md          # Initial team module assignment
│   └── UiDesignBluePrint.pdf              # UI Design Blueprint
└── WinFormsApp/
    └── PersonalExpenseCreditTracker/
        ├── PersonalExpenseCreditTracker.sln
        ├── BLLayer/                       # Business Logic Layer
        ├── DALayer/                       # Data Access Layer (ADO.NET)
        └── PersonalExpenseCreditTracker/  # WinForms Presentation Layer
```

---

## Team

This was a collaborative academic team project.

- **Kushal Jain** served as **Project Manager**. The team planned the project together and built the modules collaboratively. Kushal coordinated task allocation and how the team worked, made final project decisions after team discussion, and led the final integration. He also contributed to database schema design and stored procedures.

### Teammates

- **Sujit** — Developer (listed as Team Lead for Team A — User & Task in [TEAM_MODULE_ASSIGNMENT.md](Documentation/TEAM_MODULE_ASSIGNMENT.md); also contributed across UI, business logic, and data layer)
- **Arpita** — Developer (listed as Team Lead for Team B — Expense & Credit in [TEAM_MODULE_ASSIGNMENT.md](Documentation/TEAM_MODULE_ASSIGNMENT.md); contributed across UI and application logic)
- **Akhmal** — Developer (listed under Team C — Lent & Borrow in [TEAM_MODULE_ASSIGNMENT.md](Documentation/TEAM_MODULE_ASSIGNMENT.md); contributed to UI and backend implementation)
- **Sampriti** — Developer (listed under Team A — User & Task in [TEAM_MODULE_ASSIGNMENT.md](Documentation/TEAM_MODULE_ASSIGNMENT.md))
- **Debo** — Tester / Team C Lead (listed as Team Lead for Team C — Lent & Borrow in [TEAM_MODULE_ASSIGNMENT.md](Documentation/TEAM_MODULE_ASSIGNMENT.md) and as Tester in prior README notes)
- **Aniket** and **Bidisha** — Listed under Team B — Expense & Credit in [TEAM_MODULE_ASSIGNMENT.md](Documentation/TEAM_MODULE_ASSIGNMENT.md)

---

## Contributing & Notes

- When changing stored procedures, update both the individual `.sql` file under [Database/Procedures/](Database/Procedures/) and [✔️MasterStoredProcedures.sql](Database/Master/✔️MasterStoredProcedures.sql).
- No `LICENSE` file is currently included in this repository.
