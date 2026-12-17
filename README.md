# LVAMS Prototype — README and Testing Guide

**Project:** Library Visitor and Attendance Management System (LVAMS)  
**Institution:** Aklan State University — Ibajay Campus  
**Course:** CC106 — Application Development and Emerging Technologies

## 1. About the Prototype

LVAMS is a browser-based prototype for managing library users and recording library visits. It includes a Staff/Administrator dashboard and an attendance terminal.

The current prototype uses **HTML, CSS, JavaScript, and browser localStorage**. Sample records are stored in the browser profile where the prototype is opened. This is a demonstration prototype, not a centrally hosted or production library system.

## 2. Files Included

| File | Purpose |
|---|---|
| `LVAMS_code.html` | Staff and Administrator dashboard |
| `LVAMS_terminal.html` | Attendance terminal for students, visitors, faculty, and employees |

Keep both files in the same project folder. Open them using the same browser and project origin (for example, the same Live Server project) so they can use the same browser storage.

## 3. Attendance Terminal — Sample Accounts

Select the appropriate category on the terminal, then enter the matching ID and PIN.

**Important:** The accounts below are fictional demonstration accounts intended for instructor testing. They are not real institutional credentials.

### Students

| ID Number | Name | PIN |
|---|---|---|
| 2026-0001 | Juan Dela Cruz | 4821 |
| 2026-0002 | Maria Clara Reyes | 7350 |
| 2026-0003 | Jose Ramirez | 1964 |
| 2026-0004 | Angelica Flores | 8207 |
| 2026-0005 | Mark Anthony Villanueva | 3359 |
| 2026-0006 | Kristine Mae Garcia | 6718 |
| 2026-0007 | John Paul Navarro | 2493 |
| 2026-0008 | Jasmine Mendoza | 9086 |
| 2026-0009 | Carlo Bautista | 5172 |
| 2026-0010 | Althea Soriano | 4630 |

### Visitors

| Visitor ID | Name | PIN |
|---|---|---|
| VIS-0001 | Roberto Aquino | 3815 |
| VIS-0002 | Elena Castillo | 7042 |

### Faculty

| ID Number | Name | Category | PIN |
|---|---|---|---|
| 2026-0011 | Dr. Teresita Domingo | Faculty | 5927 |
| 2026-0012 | Prof. Eduardo Salazar | Faculty | 1384 |

### Employees

| ID Number | Name | Category | PIN |
|---|---|---|---|
| 2026-0013 | Rowena Pascual | Employee | 6409 |
| 2026-0014 | Benjie Ocampo | Employee | 2751 |
| 2026-0015 | Marites Cabrera | Employee | 8163 |

**Category note:** If the terminal combines Faculty and Employee under a single option such as "Faculty / Employee / Staff," select that combined option for both groups.

## 4. How to Test the Attendance Terminal

1. Open `LVAMS_terminal.html` using the same browser and project origin as the dashboard.
2. Select the correct category: Student, Visitor, or the Faculty/Employee/Staff option shown by the terminal.
3. Enter a sample ID number and its matching PIN.
4. Complete the confirmation step.
5. Verify that the terminal indicates a successful **Time In**.
6. Enter the same ID and PIN again to test **Time Out**.
7. Verify that the terminal indicates the user has checked out.
8. Open the dashboard's visit records and verify the recorded entry and exit.

Use one account at a time and check its displayed status before trying another attendance action.

## 5. Administrator Dashboard — Initial Setup

The Administrator credentials are **not listed in this README** because the first Administrator is created through the prototype's initial setup screen.

1. Open `LVAMS_code.html`.
2. If no valid active Administrator account exists, use the initial Administrator setup screen.
3. Create an Administrator username and password.
4. Keep those credentials secure and use them to sign in to the dashboard.
5. After signing in, use Staff Account Management to create a Library Staff account if needed.

There is no public student registration or student-facing dashboard login. The sample student, visitor, faculty, and employee credentials in Section 3 are for the attendance terminal.

### Administrator vs. Library Staff

- **Administrator:** Manages staff accounts and has access to Administrator-only dashboard functions.
- **Library Staff:** Uses permitted dashboard functions but cannot access Administrator-only management areas.

The dashboard username/password is separate from the attendance PIN used at the terminal.

## 6. Suggested Instructor Demonstration

| Demonstration | What to Show |
|---|---|
| Administrator setup | Create the first Administrator if setup has not yet been completed |
| Dashboard login | Sign in using the Administrator credentials created during setup |
| User management | View the registered sample users and their categories |
| Student attendance | Use a student ID and PIN to record Time In and Time Out |
| Visitor attendance | Use a visitor ID and PIN to record a visit |
| Faculty/employee attendance | Use the corresponding ID and PIN |
| Visit records | Verify the visit record and entry/exit times |
| Reports | Demonstrate available report filters and summaries |
| Backup/import | Demonstrate JSON export and import using a safe test copy |

## 7. Important Notes and Limitations

- The sample accounts and PINs are fictional demonstration credentials.
- The prototype stores data in browser localStorage. Data is tied to the browser profile and origin used to run the application.
- Data is not automatically synchronized across different computers or browsers.
- Do not clear browser site data or localStorage before the demonstration; doing so may remove saved prototype records.
- Keep a backup before testing import or other operations that change stored records.
- The prototype does not currently use SQLite or a central server database.
- The prototype has not been approved or deployed as the official Library attendance system.
- Do not place real student or employee personal information in a public repository or demonstration copy.

## 8. Quick Reference

**Main dashboard:** Open `LVAMS_code.html`. Create the first Administrator through initial setup if no active Administrator exists.

**Attendance terminal:** Open `LVAMS_terminal.html` and use the sample ID and PIN tables in Section 3.

**Attendance test:** Use the same ID/PIN once for Time In and again for Time Out, then verify the visit record in the dashboard.

---

*Prepared as an instructor guide for the LVAMS academic prototype.*
