# Stored Procedure Status Report

**Project:** Personal Expense Credit Tracker  
**Requirement File:** `Documentation/STORED_PROCEDURE_REQUIREMENTS.md`  
**Procedure Folder:** `Database/Procedures`

## Status Legend

| Mark | Meaning |
| ---- | ------- |
| `✅` | **PUSH KORLE:** Developer pushed the code, pending review by Project Manager. |
| `❌` | **FIX NEEDED:** Project Manager checked, changes/fixes are required. |
| `✔️` | **ALL OKAY:** Everything is perfect for the project, fully approved. |
| `[MISSING]` | Requirement exists but procedure file is not created yet. |

## Overall Summary (Allotted Subset)

> **Note:** This report tracks the **100-procedure allotted subset** (32 Team A + 37 Team B + 31 Team C). The `Database/Procedures/` folder currently contains **117** stored procedure scripts (17 additional scripts are outside this tracking table).

| Status | Count |
| ------ | ----: |
| Total Allotted Procedures (Subset) | 100 |
| Total Procedures Found (in Subset) | 100 |
| `✔️` (All Okay) | 100 |
| `✅` (Pending Review) | 0 |
| `❌` (Fix Needed) | 0 |

---

## 🟣 Team A — User, Task, Note
**Assigned Area:** Authentication, User Management, Task, Note, Task Reminder
**Total Allotted Procedures:** 32

### `✔️` ALL OKAY (32)
- `spChangePassword`
- `spDeleteNote`
- `spDeleteTask`
- `spDeleteUserProfilePhotoByUserId`
- `spFilterNotesByPriority`
- `spFilterTasksByStatus`
- `spForgetPassword`
- `spGetActiveUserDetails`
- `spGetAllNotes`
- `spGetAllTaskPriorities`
- `spGetAllTasks`
- `spGetCompletedTasks`
- `spGetNotesBetweenDates`
- `spGetPendingTasks`
- `spGetTasksBetweenDates`
- `spGetUpcomingTaskReminders`
- `spGetUserCurrentPassword`
- `spGetUserDashboard`
- `spInsertNote`
- `spInsertTask`
- `spLoginUser`
- `spLogoutUser`
- `spRegisterUser`
- `spUpdateNote`
- `spUpdateNotePriority`
- `spUpdateProfilePhoto`
- `spUpdateTask`
- `spUpdateTaskStatus`
- `spUpdateUserEmail`
- `spUpdateUserName`
- `spUpdateUserPhoneNumber`
- `spUpdateUserProfile`

### `✅` PENDING REVIEW (0)
- None

### `❌` FIX NEEDED (0)
- None

### `[MISSING]` (0)
- None

---

## 🟢 Team B — Expense, Credit, Settings
**Assigned Area:** Expense, Credit, Categories, Subcategories, Payment Type
**Total Allotted Procedures:** 37

### `✔️` ALL OKAY (37)
- `spDeleteCreditCategoryByUserID`
- `spDeleteCreditSubCategoryByUserID`
- `spDeleteExpenseCategoryByUserID`
- `spDeleteExpenseSubCategoryByUserID`
- `spFilterCreditByAmountRange`
- `spFilterCreditByCategory`
- `spFilterCreditByCategoryAndSubCategory`
- `spFilterCreditByDateRange`
- `spFilterExpenseByAmountRange`
- `spFilterExpenseByCategory`
- `spFilterExpenseByCategoryAndSubCategory`
- `spFilterExpenseByDateRange`
- `spGetAllCreditCategory`
- `spGetAllCreditsByID`
- `spGetAllExpensesByID`
- `spGetAllPaymentTypes`
- `spGetCategoryWiseCreditReport`
- `spGetCategoryWiseExpenseReport`
- `spGetCreditCategoriesByUserID`
- `spGetCreditSubCategoriesByUserID`
- `spGetCreditSubCategoryByCategoryID`
- `spGetExpenseCategoriesByUserID`
- `spGetExpenseSubCategoriesByUserID`
- `spGetMonthlyCreditSummary`
- `spGetMonthlyExpenseSummary`
- `spGetTodayCredit`
- `spGetTodayExpense`
- `spInsertCreditByUserID`
- `spInsertExpenseByUserID`
- `spInsertNewCreditCategoryByUserID`
- `spInsertNewCreditSubCategoryByUserID`
- `spInsertNewExpenseCategoryByUserID`
- `spInsertNewExpenseSubCategoryByUserID`
- `spUpdateCreditCategoryByUserID`
- `spUpdateCreditSubCategoryByUserID`
- `spUpdateExpenseCategoryByUserID`
- `spUpdateExpenseSubCategoryByUserID`

### `✅` PENDING REVIEW (0)
- None

### `❌` FIX NEEDED (0)
- None

### `[MISSING]` (0)
- None

---

## 🟠 Team C — Lent, Borrow
**Assigned Area:** Lent, Borrow, Persons, Status, Reminders
**Total Allotted Procedures:** 31

### `✔️` ALL OKAY (31)
- `spFilterBorrowByAmountRange`
- `spFilterBorrowByDateRange`
- `spFilterBorrowByPaymentMethod`
- `spFilterBorrowByPerson`
- `spFilterBorrowByStatus`
- `spFilterLentByAmountRange`
- `spFilterLentByDateRange`
- `spFilterLentByPaymentMethod`
- `spFilterLentByPerson`
- `spFilterLentByStatus`
- `spGetAllBorrow`
- `spGetAllLent`
- `spGetAllLentBorrowStatus`
- `spGetAllPersons`
- `spGetBorrowPersonHistory`
- `spGetCompletedBorrow`
- `SpGetCompletedLentByStatusName`
- `spGetLentPersonHistory`
- `spGetOverduedBorrow`
- `spGetPendingBorrow`
- `spGetPendingLentByStatusName`
- `spGetTotalBorrowByPerson`
- `spGetUpcomingBorrowReminders`
- `spGetUpcomingLentReminders`
- `spInsertBorrow`
- `spInsertLent`
- `spInsertPerson`
- `spPayBorrow`
- `spReturnLentByReturnAmount`
- `spUpdateOverdueStatus`
- `spUpdatePerson`

### `✅` PENDING REVIEW (0)
- None

### `❌` FIX NEEDED (0)
- None

### `[MISSING]` (0)
- None

