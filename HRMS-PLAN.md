# TDARCS HRMS — Complete System Plan

> **Tech Stack:** Laravel 11 + PHP 8.2+ + MySQL 8.0 + Livewire 3 + Tailwind CSS 3 + Redis + Horizon
>
> **Roles:** Admin | Employee | Intern
>
> **Total Modules:** 20 | **Database Tables:** 41 | **Implementation:** 9 Weeks

---

## Table of Contents

- [1. System Overview](#1-system-overview)
- [2. Access Levels & Role Privileges](#2-access-levels--role-privileges)
- [3. Feature Modules](#3-feature-modules)
- [4. Database Schema & ER Diagram](#4-database-schema--er-diagram)
- [5. Data Flow Diagrams](#5-data-flow-diagrams)
- [6. Workflow Diagrams](#6-workflow-diagrams)
- [7. Architecture & Tech Stack](#7-architecture--tech-stack)
- [8. Project Directory Structure](#8-project-directory-structure)
- [9. API Route Map](#9-api-route-map)
- [10. Implementation Phases](#10-implementation-phases)
- [11. Configuration](#11-configuration)

---

## 1. System Overview

**TDARCS HRMS** is a full-featured Human Resource Management System built with Laravel 11, MySQL 8, Livewire 3, and Tailwind CSS. It manages employee lifecycles, daily attendance, task management with evidence-based submissions, leave, payroll, performance reviews, asset tracking, expense claims, internal messaging, meeting scheduling, and organizational analytics.

### Core Principles

- Role-based access control (RBAC) with three distinct privilege tiers: **Admin**, **Employee**, **Intern**
- Evidence-based task submission (files, screenshots, links to GitHub, Figma, etc.)
- Real-time dashboard metrics with Chart.js visualizations
- Audit logging for all critical actions
- Responsive design for desktop and mobile
- Internal messaging with real-time capabilities
- Performance review cycles with configurable criteria

---

## 2. Access Levels & Role Privileges

### 2.1 Role Matrix

| Feature | Admin | Employee | Intern |
|---|---|---|---|
| Dashboard | Full org metrics | Personal metrics | Personal metrics |
| 2FA | Enable/disable for self, force for all | Enable/disable for self | Enable/disable for self |
| User Management | CRUD all users | — | — |
| Attendance | View all + override | Check in/out + view own | Check in/out + view own |
| Task Assignment | Assign to anyone | View own tasks | View own tasks |
| Task Submission | Review submissions | Submit work | Submit work |
| Task Review/Feedback | Approve/reject/feedback | — | — |
| Leave Management | Approve/reject all | Apply + view own | Apply + view own |
| Payroll | Create + manage | View own payslips | View stipend |
| Announcements | Create + publish | View | View |
| Department Management | Full CRUD | — | — |
| Designation Management | Full CRUD | — | — |
| Reports & Analytics | All reports | — | — |
| Audit Log | View all | — | — |
| Performance Reviews | Create + manage reviews | View own reviews | View own reviews |
| Goals Tracking | Set + track employee goals | View own goals | View own goals |
| Asset Management | Assign + track all | View own assets | View own assets |
| Expense Claims | Approve/reject all | Submit + view own | Submit + view own |
| Internal Messaging | Message anyone | Message anyone | Message anyone |
| Meeting Scheduler | Create + manage all | Create + view own | View only |
| Employee Self-Service | — | Profile, docs, letters | Profile, docs, letters |
| Settings | System config | Profile only | Profile only |

### 2.2 Permission Enums

```php
<?php

declare(strict_types=1);

namespace App\Enums;

enum Role: string
{
    case Admin = 'admin';
    case Employee = 'employee';
    case Intern = 'intern';
}

enum Permission: string
{
    case ManageUsers = 'manage_users';
    case ManageDepartments = 'manage_departments';
    case ManageDesignations = 'manage_designations';
    case ViewAllAttendance = 'view_all_attendance';
    case OverrideAttendance = 'override_attendance';
    case AssignTasks = 'assign_tasks';
    case ReviewTasks = 'review_tasks';
    case ApproveLeave = 'approve_leave';
    case ManagePayroll = 'manage_payroll';
    case CreateAnnouncements = 'create_announcements';
    case ViewReports = 'view_reports';
    case ViewAuditLog = 'view_audit_log';
    case ManageSettings = 'manage_settings';
    case ManagePerformanceReviews = 'manage_performance_reviews';
    case ManageAssets = 'manage_assets';
    case ApproveExpenses = 'approve_expenses';
    case ManageMeetings = 'manage_meetings';
}
```

### 2.3 Role-Permission Mapping

```
Admin:
  - manage_users
  - manage_departments
  - manage_designations
  - view_all_attendance
  - override_attendance
  - assign_tasks
  - review_tasks
  - approve_leave
  - manage_payroll
  - create_announcements
  - view_reports
  - view_audit_log
  - manage_settings
  - manage_performance_reviews
  - manage_assets
  - approve_expenses
  - manage_meetings

Employee:
  - (none — uses standard authenticated access)

Intern:
  - (none — uses standard authenticated access)
```

---

## 3. Feature Modules

### 3.1 Authentication & User Management

| Capability | Details |
|---|---|
| Login / Logout | Session-based guards with "remember me" |
| Password Reset | Secure email-based token flow |
| User CRUD | Admin creates, edits, deactivates users |
| Role Assignment | Admin assigns Admin / Employee / Intern |
| User Status | Active, Inactive, Suspended |
| Profile Management | Name, phone, avatar, bio, emergency contact |
| Welcome Email | Sent on account creation |

### 3.2 Two-Factor Authentication (2FA)

| Capability | Details |
|---|---|
| TOTP-based | Google Authenticator compatible |
| Setup Flow | Admin/user enables 2FA → QR code shown → verified with 6-digit code |
| Recovery Codes | 8 single-use codes generated on setup |
| Admin Enforcement | Admin can force 2FA for all users system-wide |
| Status Display | 2FA enabled/disabled shown on user profile |
| Disable Flow | Requires current password + 2FA code to disable |

### 3.3 Daily Attendance Tracking

| Capability | Details |
|---|---|
| Check-in / Check-out | One-click with timestamp recording |
| IP + User-Agent | Logged automatically on each check-in/out |
| Late Detection | Configurable grace period (default 15 min) |
| Half/Full Day | Auto-calculated from hours worked (4h = half, 8h = full) |
| Manual Override | Admin can edit attendance with reason (audit logged) |
| Monthly Summary | Calendar view with color-coded status |
| Export | CSV / Excel download of attendance records |
| Holiday Management | Admin defines holidays, excluded from leave calc |

### 3.4 Task Management

| Capability | Details |
|---|---|
| Create Task | Admin: title, description, priority, assignees, deadline, category, estimated hours |
| Priority Levels | Low, Medium, High, Urgent |
| Kanban Board | Drag-and-drop columns: To Do → In Progress → In Review → Completed |
| Task Categories | Tag tasks with categories for filtering |
| Task Comments | Threaded comments between admin and assignees |
| Activity Log | Every status change, assignment, submission recorded with old/new values |
| Task History | Full audit trail of all task modifications |

### 3.5 Task Submission with Evidence

| Capability | Details |
|---|---|
| Text Description | Employee describes work completed |
| File Uploads | Screenshots, PDFs, zipped folders (max 25MB per file, max 10 files) |
| Link Submissions | GitHub PRs, Figma designs, Google Docs, etc. |
| Time Spent | Employee records hours worked |
| Multiple Submissions | Iteration allowed — re-submit after feedback |
| File Validation | Type, size, and count validation before storage |
| Storage | UUID-named files in `/storage/app/submissions/{task_id}/` |

### 3.6 Task Review & Feedback

| Capability | Details |
|---|---|
| Review Actions | Approve / Request Changes / Reject |
| Feedback | Written comments from admin |
| Rating | 1-5 star rating per submission |
| Re-submission | Rejected tasks can be re-submitted |
| Notification | Email + in-app on review completion |

### 3.7 Leave Management

| Capability | Details |
|---|---|
| Leave Types | Casual, Sick, Paid, Unpaid, Maternity/Paternity, Compensatory |
| Balance Tracking | Per user, per type, per year |
| Apply for Leave | Date range + reason, half-day support |
| Approval Workflow | Pending → Approved / Rejected |
| Conflict Detection | Prevents overlapping leave requests |
| Team Calendar | Admin sees team leave schedule |
| Advance Notice | Configurable notice period for leave requests |

### 3.8 Department & Designation Management

| Capability | Details |
|---|---|
| Department CRUD | Name, description, head assignment |
| Designation CRUD | Name, department association |
| Org Hierarchy | Department-wise employee listing |
| Soft Deletes | Departments/designations are soft-deleted |

### 3.9 Announcements

| Capability | Details |
|---|---|
| Scope | Company-wide or department-specific |
| Content | Rich text with attachments |
| Priority | Low, Normal, High, Urgent |
| Publishing | Draft / Published / Scheduled |
| Read Receipts | Track who has read each announcement |

### 3.10 Payroll

| Capability | Details |
|---|---|
| Salary Components | Basic, HRA, Allowances, Deductions, Bonus |
| Net Calculation | Auto-calculated from components |
| Payslip PDF | Downloadable per month |
| Intern Stipend | Tracked separately |
| Salary History | Revision history per employee |
| Monthly Generation | Admin generates payroll per month/year |

### 3.11 Reports & Analytics

| Capability | Details |
|---|---|
| Attendance Reports | Daily, weekly, monthly breakdowns |
| Task Reports | Completion rates per user/team |
| Leave Reports | Utilization by type, by department |
| Department Reports | Headcount, org structure |
| Dashboard Charts | Chart.js visualizations via Livewire |
| Export | PDF and CSV download for all reports |

### 3.12 Audit Log

| Capability | Details |
|---|---|
| Tracked Actions | User CRUD, task changes, attendance overrides, leave approvals, expense approvals |
| Data Captured | user_id, action, subject_type, subject_id, old_values, new_values, ip_address |
| Filtering | By user, action type, date range |
| Immutable | Records cannot be modified or deleted |

### 3.13 Notifications

| Capability | Details |
|---|---|
| In-App | Notification center with unread count |
| Email | Task assignment, review feedback, leave status, announcements, password reset |
| Preferences | Users can toggle notification types |
| Bulk Actions | Mark all as read |

### 3.14 Performance Reviews

| Capability | Details |
|---|---|
| Review Cycles | Admin creates quarterly/annual cycles |
| Review Criteria | Configurable per cycle (e.g., Code Quality, Communication, Punctuality) |
| Scoring | 1-10 scale per criterion with weighted average |
| Admin Ratings | Admin rates each employee on all criteria + overall feedback |
| Self-Assessment | Employees submit self-reviews during review period |
| Goals Tracking | Admin sets quarterly goals, employees update progress |
| Review History | Full timeline of past reviews per employee |
| Review Status | Draft → Submitted → Completed |
| PDF Export | Completed reviews exportable as PDF |
| Dashboard | Average scores, improvement trends, department comparisons |

### 3.15 Asset Management

| Capability | Details |
|---|---|
| Asset Catalog | Define types: Laptop, Monitor, Phone, Tablet, Keyboard, etc. |
| Asset Inventory | Track individual items: serial number, model, brand, purchase date, warranty, price |
| Assignment | Admin assigns asset → Employee acknowledges receipt |
| Return | Employee confirms return condition → Admin verifies |
| Statuses | Available, Assigned, Under Maintenance, Retired, Lost |
| Assignment History | Full log of who had what and when |
| Maintenance Tracking | Schedule and log maintenance/repairs |
| Return Checklist | Condition description on return |
| Reports | Total value, utilization rate, pending returns |

### 3.16 Expense Claims

| Capability | Details |
|---|---|
| Submit Claims | Category, amount, description, date |
| Categories | Travel, Food, Equipment, Software, Other (admin-managed) |
| Receipt Upload | Image/PDF proof (max 5MB per receipt) |
| Approval Workflow | Pending → Approved / Rejected with reason |
| Budget Tracking | Monthly budget per department |
| Reimbursement | Approved → Pending Payment → Paid |
| Reports | By category, department, employee, month |
| Export | CSV / PDF |

### 3.17 Internal Messaging

| Capability | Details |
|---|---|
| Direct Messaging | 1-on-1 chat between any two users |
| Group Messaging | Create named groups (e.g., "Development Team") |
| Message Types | Text, file attachments |
| Read Receipts | Delivered and read timestamps |
| Online Status | Active / Idle / Offline indicator |
| Search | Full-text search across conversations |
| Pinned Messages | Pin important messages in conversations |
| Typing Indicators | Real-time "typing..." display |
| Chat History | Full searchable message history |
| Real-Time | Laravel Broadcasting with WebSocket |

### 3.18 Meeting Scheduler

| Capability | Details |
|---|---|
| Create Meetings | Title, description, date/time, duration, location, virtual link |
| Invite Participants | Select employees/interns |
| Recurring Meetings | Daily, weekly, monthly options |
| RSVP | Accept / Decline / Tentative |
| Calendar View | Weekly/monthly calendar with all meetings |
| Reminders | Email + in-app notifications before meeting (configurable, default 15 min) |
| Meeting Notes | Collaborative notes during/after meeting |
| Action Items | Assign follow-up tasks from meetings with due dates |
| Meeting History | Past meetings with notes and attendance |
| Virtual Links | Zoom / Google Meet link support |

### 3.19 Employee Self-Service Portal

| Capability | Details |
|---|---|
| Profile Management | Update personal info, photo, emergency contact |
| Download Documents | Employment letter, experience letter, salary certificate |
| Employment Details | Designation, department, date of joining, reporting manager |
| Attendance History | Personal records with export |
| Leave Balance | View all leave types and remaining days |
| Payslip Download | Monthly payslips as PDF |
| Asset Inventory | View currently assigned company assets |
| Expense Claims | Submit and track own claims |
| Performance Reviews | View past reviews and goals |
| Password Change | Update own password |

### 3.20 Settings (Admin)

| Capability | Details |
|---|---|
| Company Info | Name, logo, address, contact |
| Attendance Config | Grace period, work hours, overtime rules |
| Leave Policy | Carry forward rules, advance notice |
| Expense Categories | Manage categories and max amounts |
| Email Settings | SMTP / Mailgun / SES configuration |
| File Storage | Local / S3 toggle |
| 2FA Enforcement | Force 2FA for all users |

---

## 4. Database Schema & ER Diagram

### 4.1 ER Diagram (Mermaid)

```mermaid
erDiagram
    USERS {
        bigint id PK
        string name
        string email UK
        string password
        enum role
        enum status
        string phone
        string avatar
        text bio
        boolean two_factor_enabled
        string two_factor_secret
        json recovery_codes
        datetime email_verified_at
        datetime deleted_at
        timestamps
    }

    DEPARTMENTS {
        bigint id PK
        string name UK
        text description
        bigint head_user_id FK
        timestamps
        softdeletes
    }

    DESIGNATIONS {
        bigint id PK
        string name
        bigint department_id FK
        text description
        timestamps
        softdeletes
    }

    USER_PROFILES {
        bigint id PK
        bigint user_id FK
        bigint designation_id FK
        bigint department_id FK
        date date_of_birth
        date date_of_joining
        string emergency_contact
        text address
        json documents
        timestamps
    }

    ATTENDANCES {
        bigint id PK
        bigint user_id FK
        date date
        datetime check_in
        datetime check_out
        enum status
        string ip_address
        string user_agent
        decimal hours_worked
        text notes
        boolean is_manual_override
        bigint overridden_by FK
        timestamps
    }

    LEAVE_TYPES {
        bigint id PK
        string name
        int days_per_year
        boolean is_carry_forward
        boolean is_active
        timestamps
    }

    LEAVE_BALANCES {
        bigint id PK
        bigint user_id FK
        bigint leave_type_id FK
        int total_days
        int used_days
        int remaining_days
        int year
        timestamps
    }

    LEAVES {
        bigint id PK
        bigint user_id FK
        bigint leave_type_id FK
        date start_date
        date end_date
        int total_days
        text reason
        enum status
        bigint approved_by FK
        text rejection_reason
        datetime approved_at
        timestamps
        softdeletes
    }

    CATEGORIES {
        bigint id PK
        string name
        string color
        timestamps
    }

    TASKS {
        bigint id PK
        string title
        text description
        bigint assigned_by FK
        enum priority
        enum status
        date deadline
        decimal estimated_hours
        int rating
        datetime completed_at
        timestamps
        softdeletes
    }

    TASK_ASSIGNEES {
        bigint id PK
        bigint task_id FK
        bigint user_id FK
        enum status
        timestamps
    }

    TASK_SUBMISSIONS {
        bigint id PK
        bigint task_id FK
        bigint user_id FK
        text description
        decimal hours_spent
        enum status
        text admin_feedback
        int rating
        timestamps
    }

    SUBMISSION_FILES {
        bigint id PK
        bigint submission_id FK
        string original_name
        string stored_name
        string path
        string mime_type
        bigint size
        enum file_type
        timestamps
    }

    SUBMISSION_LINKS {
        bigint id PK
        bigint submission_id FK
        string title
        string url
        enum link_type
        timestamps
    }

    TASK_COMMENTS {
        bigint id PK
        bigint task_id FK
        bigint user_id FK
        text body
        timestamps
    }

    TASK_ACTIVITY_LOG {
        bigint id PK
        bigint task_id FK
        bigint user_id FK
        string action
        json old_values
        json new_values
        timestamps
    }

    ANNOUNCEMENTS {
        bigint id PK
        string title
        text content
        enum priority
        enum status
        bigint department_id FK
        bigint created_by FK
        datetime published_at
        timestamps
        softdeletes
    }

    ANNOUNCEMENT_READS {
        bigint id PK
        bigint announcement_id FK
        bigint user_id FK
        datetime read_at
        timestamps
    }

    PAYROLL {
        bigint id PK
        bigint user_id FK
        int month
        int year
        decimal basic_salary
        decimal hra
        decimal allowances
        decimal deductions
        decimal bonus
        decimal net_salary
        enum status
        text notes
        timestamps
    }

    NOTIFICATIONS {
        bigint id PK
        bigint user_id FK
        string title
        text message
        string type
        json data
        datetime read_at
        timestamps
    }

    AUDIT_LOGS {
        bigint id PK
        bigint user_id FK
        string action
        string subject_type
        bigint subject_id
        json old_values
        json new_values
        string ip_address
        string user_agent
        timestamps
    }

    SETTINGS {
        bigint id PK
        string group
        string key
        text value
        string type
        timestamps
    }

    HOLIDAYS {
        bigint id PK
        string name
        date date
        text description
        boolean is_recurring
        timestamps
    }

    PERFORMANCE_REVIEW_CYCLES {
        bigint id PK
        string name
        text description
        enum frequency
        date start_date
        date end_date
        enum status
        bigint created_by FK
        timestamps
    }

    REVIEW_CRITERIA {
        bigint id PK
        bigint cycle_id FK
        string name
        text description
        int max_score
        int weight
        boolean is_active
        timestamps
    }

    PERFORMANCE_REVIEWS {
        bigint id PK
        bigint cycle_id FK
        bigint user_id FK
        bigint reviewer_id FK
        enum review_type
        enum status
        text overall_feedback
        decimal average_score
        datetime submitted_at
        timestamps
    }

    REVIEW_RATINGS {
        bigint id PK
        bigint review_id FK
        bigint criteria_id FK
        int score
        text comment
        timestamps
    }

    GOALS {
        bigint id PK
        bigint user_id FK
        bigint set_by FK
        string title
        text description
        enum status
        int progress
        date target_date
        text completion_notes
        timestamps
    }

    ASSET_TYPES {
        bigint id PK
        string name
        text description
        boolean is_active
        timestamps
    }

    ASSETS {
        bigint id PK
        bigint asset_type_id FK
        string name
        string serial_number
        string model
        string brand
        date purchase_date
        date warranty_until
        decimal purchase_price
        enum status
        text notes
        timestamps
    }

    ASSET_ASSIGNMENTS {
        bigint id PK
        bigint asset_id FK
        bigint user_id FK
        bigint assigned_by FK
        date assigned_date
        date returned_date
        enum return_status
        text return_condition
        bigint verified_by FK
        text notes
        timestamps
    }

    EXPENSE_CATEGORIES {
        bigint id PK
        string name
        text description
        decimal max_amount
        boolean is_active
        timestamps
    }

    EXPENSE_CLAIMS {
        bigint id PK
        bigint user_id FK
        bigint category_id FK
        decimal amount
        text description
        date expense_date
        enum status
        bigint approved_by FK
        text rejection_reason
        decimal reimbursed_amount
        enum reimbursement_status
        datetime approved_at
        timestamps
        softdeletes
    }

    EXPENSE_RECEIPTS {
        bigint id PK
        bigint claim_id FK
        string original_name
        string stored_name
        string path
        string mime_type
        bigint size
        timestamps
    }

    CONVERSATIONS {
        bigint id PK
        string name
        boolean is_group
        bigint created_by FK
        timestamps
    }

    CONVERSATION_PARTICIPANTS {
        bigint id PK
        bigint conversation_id FK
        bigint user_id FK
        datetime last_read_at
        boolean is_pinned
        timestamps
    }

    MESSAGES {
        bigint id PK
        bigint conversation_id FK
        bigint user_id FK
        text body
        enum message_type
        json attachments
        datetime read_at
        boolean is_pinned
        timestamps
    }

    MEETINGS {
        bigint id PK
        string title
        text description
        datetime starts_at
        datetime ends_at
        string location
        string virtual_link
        enum recurrence
        bigint created_by FK
        enum status
        text notes
        timestamps
        softdeletes
    }

    MEETING_PARTICIPANTS {
        bigint id PK
        bigint meeting_id FK
        bigint user_id FK
        enum rsvp_status
        boolean attended
        timestamps
    }

    MEETING_ACTION_ITEMS {
        bigint id PK
        bigint meeting_id FK
        string description
        bigint assigned_to FK
        enum status
        date due_date
        timestamps
    }

    DOCUMENTS {
        bigint id PK
        bigint user_id FK
        string title
        string type
        string path
        string mime_type
        bigint size
        timestamps
    }

    USERS ||--o| USER_PROFILES : "has profile"
    USERS ||--o{ ATTENDANCES : "records"
    USERS ||--o{ LEAVES : "applies"
    USERS ||--o{ TASKS : "assigns"
    USERS ||--o{ TASK_ASSIGNEES : "receives"
    USERS ||--o{ TASK_SUBMISSIONS : "submits"
    USERS ||--o{ AUDIT_LOGS : "generates"
    USERS ||--o{ PERFORMANCE_REVIEWS : "receives"
    USERS ||--o{ GOALS : "has goals"
    USERS ||--o{ ASSET_ASSIGNMENTS : "has assets"
    USERS ||--o{ EXPENSE_CLAIMS : "submits claims"
    USERS ||--o{ MESSAGES : "sends messages"
    USERS ||--o{ MEETINGS : "creates meetings"
    USERS ||--o{ DOCUMENTS : "has documents"

    DEPARTMENTS ||--o{ DESIGNATIONS : "has"
    DEPARTMENTS ||--o| USERS : "head"
    LEAVE_TYPES ||--o{ LEAVE_BALANCES : "balances"
    LEAVE_TYPES ||--o{ LEAVES : "requests"
    TASKS ||--o{ TASK_SUBMISSIONS : "submissions"
    TASKS ||--o{ TASK_COMMENTS : "comments"
    TASKS ||--o{ TASK_ACTIVITY_LOG : "activity"
    TASK_SUBMISSIONS ||--o{ SUBMISSION_FILES : "files"
    TASK_SUBMISSIONS ||--o{ SUBMISSION_LINKS : "links"
    ANNOUNCEMENTS ||--o{ ANNOUNCEMENT_READS : "reads"
    PERFORMANCE_REVIEW_CYCLES ||--o{ REVIEW_CRITERIA : "criteria"
    PERFORMANCE_REVIEW_CYCLES ||--o{ PERFORMANCE_REVIEWS : "reviews"
    PERFORMANCE_REVIEWS ||--o{ REVIEW_RATINGS : "ratings"
    ASSET_TYPES ||--o{ ASSETS : "assets"
    ASSETS ||--o{ ASSET_ASSIGNMENTS : "assignments"
    EXPENSE_CATEGORIES ||--o{ EXPENSE_CLAIMS : "claims"
    EXPENSE_CLAIMS ||--o{ EXPENSE_RECEIPTS : "receipts"
    CONVERSATIONS ||--o{ MESSAGES : "messages"
    CONVERSATIONS ||--o{ CONVERSATION_PARTICIPANTS : "participants"
    MEETINGS ||--o{ MEETING_PARTICIPANTS : "participants"
    MEETINGS ||--o{ MEETING_ACTION_ITEMS : "action items"
```

### 4.2 Migration Order

| # | Table | Description |
|---|---|---|
| 1 | `departments` | Organization departments |
| 2 | `designations` | Job titles per department |
| 3 | `users` | All user accounts |
| 4 | `user_profiles` | Extended profile data |
| 5 | `attendances` | Daily check-in/out records |
| 6 | `leave_types` | Types of leave available |
| 7 | `leave_balances` | Per-user leave balances per type per year |
| 8 | `leaves` | Leave requests |
| 9 | `categories` | Task categories |
| 10 | `tasks` | Task definitions |
| 11 | `task_assignees` | Task-to-user assignment pivot |
| 12 | `task_submissions` | Work submissions on tasks |
| 13 | `submission_files` | Files uploaded with submissions |
| 14 | `submission_links` | Links submitted with submissions |
| 15 | `task_comments` | Comments on tasks |
| 16 | `task_activity_log` | Audit trail for tasks |
| 17 | `announcements` | Company announcements |
| 18 | `announcement_reads` | Read receipt tracking |
| 19 | `payroll` | Monthly payroll records |
| 20 | `notifications` | In-app notifications |
| 21 | `audit_logs` | System-wide audit log |
| 22 | `settings` | Application settings |
| 23 | `holidays` | Company holidays |
| 24 | `performance_review_cycles` | Review cycle definitions |
| 25 | `review_criteria` | Criteria per review cycle |
| 26 | `performance_reviews` | Individual reviews |
| 27 | `review_ratings` | Ratings per criterion per review |
| 28 | `goals` | Employee goals |
| 29 | `asset_types` | Asset type catalog |
| 30 | `assets` | Individual asset records |
| 31 | `asset_assignments` | Asset assignment history |
| 32 | `expense_categories` | Expense category definitions |
| 33 | `expense_claims` | Employee expense claims |
| 34 | `expense_receipts` | Receipt files for claims |
| 35 | `conversations` | Chat conversations |
| 36 | `conversation_participants` | Conversation membership |
| 37 | `messages` | Chat messages |
| 38 | `meetings` | Meeting definitions |
| 39 | `meeting_participants` | Meeting attendees + RSVP |
| 40 | `meeting_action_items` | Follow-up tasks from meetings |
| 41 | `documents` | Employee documents (letters, certificates) |

---

## 5. Data Flow Diagrams

### 5.1 System Context Diagram (Level 0)

```
┌──────────────────────────────────────────────────────────────────────┐
│                        TDARCS HRMS                                   │
│                                                                      │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐            │
│  │   Auth   │  │ Attend.  │  │  Tasks   │  │  Leave   │            │
│  │  + 2FA   │  │  Module  │  │  Module  │  │  Module  │            │
│  └────┬─────┘  └────┬─────┘  └────┬─────┘  └────┬─────┘            │
│       │              │              │              │                   │
│  ┌────┴─────┐  ┌────┴─────┐  ┌────┴─────┐  ┌────┴─────┐            │
│  │ Payroll  │  │Announce- │  │ Reports  │  │  Audit   │            │
│  │  Module  │  │  ments   │  │  Module  │  │   Log    │            │
│  └──────────┘  └──────────┘  └──────────┘  └──────────┘            │
│                                                                      │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐            │
│  │   Perf.  │  │  Asset   │  │ Expense  │  │  Chat/   │            │
│  │  Reviews │  │  Mgmt    │  │  Claims  │  │ Messaging│            │
│  └──────────┘  └──────────┘  └──────────┘  └──────────┘            │
│                                                                      │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐                          │
│  │ Meetings │  │  Self-   │  │ Settings │                          │
│  │ Scheduler│  │ Service  │  │  Admin   │                          │
│  └──────────┘  └──────────┘  └──────────┘                          │
└───────────────────────────┬──────────────────────────────────────────┘
                            │
            ┌───────────────┼───────────────┐
            │               │               │
       ┌────┴────┐    ┌─────┴────┐    ┌─────┴────┐
       │  Admin  │    │ Employee │    │  Intern  │
       │  User   │    │   User   │    │   User   │
       └─────────┘    └──────────┘    └──────────┘
```

### 5.2 Attendance Data Flow

```
Employee/Intern                  System                    Admin
      │                            │                         │
      │  1. Click "Check In"       │                         │
      │───────────────────────────>│                         │
      │                            │ 2. Record timestamp      │
      │                            │    + IP + User-Agent     │
      │                            │                         │
      │                            │ 3. Determine status      │
      │                            │    (present/late/half)   │
      │                            │                         │
      │<── 4. Confirmation ────────│                         │
      │                            │                         │
      │  5. Click "Check Out"      │                         │
      │───────────────────────────>│                         │
      │                            │ 6. Calculate hours       │
      │                            │    worked                │
      │                            │                         │
      │<── 7. Summary shown ───────│                         │
      │                            │                         │
      │                            │ 8. Manual override ──────│
      │                            │<────────────────────────│
      │                            │ 9. Update + audit log    │
      │                            │─────────────────────>    │
```

### 5.3 Task Assignment & Submission Flow

```
Admin                      System                    Employee/Intern
  │                          │                          │
  │ 1. Create Task           │                          │
  │─────────────────────────>│                          │
  │   (title, description,   │                          │
  │    assignees, deadline,  │                          │
  │    priority, category)   │                          │
  │                          │                          │
  │                          │ 2. Notify assignees      │
  │                          │    (in-app + email)       │
  │                          │─────────────────────────>│
  │                          │                          │
  │                          │ 3. Employee updates       │
  │                          │    status: To Do → In     │
  │                          │    Progress               │
  │                          │<─────────────────────────│
  │                          │                          │
  │                          │ 4. Employee submits work  │
  │                          │<─────────────────────────│
  │                          │   (description, files,    │
  │                          │    links, hours)          │
  │                          │                          │
  │                          │ 5. Store files to disk    │
  │                          │    / S3                   │
  │                          │                          │
  │                          │ 6. Notify admin ─────────>│
  │<─────────────────────────│   of new submission       │
  │                          │                          │
  │ 7. Review submission     │                          │
  │─────────────────────────>│                          │
  │   (approve/reject/       │                          │
  │    feedback/rating)      │                          │
  │                          │                          │
  │                          │ 8. Notify employee        │
  │                          │    with feedback          │
  │                          │─────────────────────────>│
  │                          │                          │
  │                          │ 9. If rejected:           │
  │                          │     employee re-submits   │
  │                          │<─────────────────────────│
```

### 5.4 File Submission Data Flow

```
Employee/Intern              System                    Storage
      │                        │                         │
      │  1. Upload file        │                         │
      │───────────────────────>│                         │
      │                        │  2. Validate:            │
      │                        │     - Type (jpg,png,pdf, │
      │                        │       zip,doc,docx)      │
      │                        │     - Size (≤25MB)       │
      │                        │     - Count (≤10 files)  │
      │                        │                         │
      │                        │  3. Generate unique name │
      │                        │     (uuid + extension)   │
      │                        │                         │
      │                        │  4. Store to disk ──────>│
      │                        │     /storage/app/        │
      │                        │     submissions/{task_id}/│
      │                        │                         │
      │                        │  5. Create DB record     │
      │                        │     (original_name,      │
      │                        │      path, mime, size)   │
      │                        │                         │
      │<── 6. Confirmation ────│                         │
      │    (file preview)      │                         │
      │                        │                         │
      │  7. Submit link        │                         │
      │───────────────────────>│                         │
      │  (title, url, type)    │                         │
      │                        │  8. Validate URL format  │
      │                        │  9. Store link record    │
      │<── 10. Confirmation ───│                         │
```

### 5.5 Leave Request Flow

```
Employee/Intern              System                    Admin
      │                        │                         │
      │  1. Apply Leave        │                         │
      │───────────────────────>│                         │
      │  (type, dates, reason) │                         │
      │                        │                         │
      │                        │  2. Validate balance     │
      │                        │     Check conflicts      │
      │                        │                         │
      │                        │  3. Calculate days       │
      │                        │     (exclude holidays)   │
      │                        │                         │
      │<── 4. Pending status ──│                         │
      │                        │                         │
      │                        │  5. Notify admin ───────│
      │                        │                         │
      │                        │  6. Admin reviews ──────│
      │                        │<────────────────────────│
      │                        │                         │
      │                        │  7. Approve/Reject       │
      │<── 8. Status update ───│────────────────────────>│
      │                        │                         │
      │                        │  9. Update balance       │
      │                        │     if approved          │
      │                        │                         │
      │                        │  10. Audit log ─────────>│
```

### 5.6 Performance Review Flow

```
Admin                       System                  Employee
  │                           │                         │
  │ 1. Create Review Cycle    │                         │
  │   (name, frequency,       │                         │
  │    dates, criteria)       │                         │
  │──────────────────────────>│                         │
  │                           │ 2. Notify employees      │
  │                           │────────────────────────>│
  │                           │                         │
  │                           │ 3. Employee submits      │
  │                           │    self-assessment       │
  │                           │<────────────────────────│
  │                           │                         │
  │ 4. Admin rates employee   │                         │
  │   (criteria scores +      │                         │
  │    feedback)              │                         │
  │──────────────────────────>│                         │
  │                           │ 5. Calculate average     │
  │                           │    score                 │
  │                           │ 6. Status → Completed    │
  │                           │                         │
  │                           │ 7. Notify employee ─────>│
  │                           │    with review results   │
```

### 5.7 Expense Claim Flow

```
Employee/Intern              System                    Admin
      │                        │                         │
      │  1. Submit Expense     │                         │
      │     Claim              │                         │
      │  (category, amount,    │                         │
      │   description, receipt)│                         │
      │───────────────────────>│                         │
      │                        │  2. Validate amount vs   │
      │                        │     category max         │
      │                        │  3. Store receipt        │
      │<── 4. Pending status ──│                         │
      │                        │                         │
      │                        │  5. Notify admin ───────│
      │                        │<────────────────────────│
      │                        │  6. Approve/Reject       │
      │<── 7. Status update ───│────────────────────────>│
      │                        │                         │
      │                        │  8. If approved:         │
      │                        │     reimbursement_status │
      │                        │     → pending → paid     │
```

### 5.8 Internal Messaging Flow

```
Sender                     System                    Receiver
  │                          │                          │
  │ 1. Send Message          │                          │
  │   (text/attachment)      │                          │
  │──────────────────────────>│                          │
  │                          │ 2. Store message          │
  │                          │ 3. Create conversation    │
  │                          │    if new                 │
  │                          │                          │
  │                          │ 4. Real-time push ────────│
  │                          │    (Broadcasting)         │
  │                          │                          │
  │                          │ 5. In-app notification ───│
  │                          │                          │
  │<── 6. Read receipt ──────│<─────────────────────────│
  │                          │    (message read)         │
```

### 5.9 Meeting Scheduler Flow

```
Organizer                  System                  Participants
  │                          │                          │
  │ 1. Create Meeting        │                          │
  │   (title, datetime,      │                          │
  │    location, invitees)   │                          │
  │──────────────────────────>│                          │
  │                          │ 2. Create records         │
  │                          │ 3. Notify participants    │
  │                          │────────────────────────>│
  │                          │                          │
  │                          │ 4. RSVP ─────────────────│
  │                          │<─────────────────────────│
  │                          │   (Accept/Decline)        │
  │                          │                          │
  │                          │ 5. Reminder before ──────>│
  │                          │    meeting (15 min)       │
  │                          │                          │
  │ 6. Add meeting notes     │                          │
  │──────────────────────────>│                          │
  │ 7. Add action items ─────>│                          │
  │                          │ 8. Assign action items ──>│
```

### 5.10 Asset Management Flow

```
Admin                       System                  Employee
  │                           │                         │
  │ 1. Add Asset to Inventory │                         │
  │   (type, serial#, model,  │                         │
  │    purchase date, price)  │                         │
  │──────────────────────────>│                         │
  │                           │ 2. Asset status:         │
  │                           │    Available              │
  │                           │                         │
  │ 3. Assign Asset to User   │                         │
  │──────────────────────────>│                         │
  │                           │ 4. Status → Assigned     │
  │                           │ 5. Notify employee ─────>│
  │                           │                         │
  │                           │ 6. Employee acknowledges │
  │                           │<────────────────────────│
  │                           │                         │
  │                           │ 7. On return:            │
  │                           │<────────────────────────│
  │                           │    Employee confirms     │
  │                           │    condition              │
  │ 8. Admin verifies ────────│                         │
  │<──────────────────────────│                         │
  │                           │ 9. Status → Available    │
```

---

## 6. Workflow Diagrams

### 6.1 User Onboarding Workflow

```
┌──────────┐     ┌──────────┐     ┌──────────┐     ┌──────────┐
│  Admin   │────>│  Create  │────>│  Assign  │────>│  User    │
│  creates │     │  User    │     │  Role +  │     │  receives│
│  user    │     │  account │     │  Dept +  │     │  welcome │
│          │     │          │     │  Design. │     │  email   │
└──────────┘     └──────────┘     └──────────┘     └──────────┘
                                                              │
                     ┌──────────┐     ┌──────────┐           │
                     │  User    │<────│  Set     │<──────────┘
                     │  active  │     │  password│
                     │  in HRMS │     │  (email) │
                     └──────────┘     └──────────┘
```

### 6.2 Daily Work Day Workflow

```
┌──────────────────────────────────────────────────────────────┐
│                     DAILY WORKFLOW                            │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│  ┌──────────┐                                                │
│  │ Employee │                                                │
│  │ Logs In  │                                                │
│  └────┬─────┘                                                │
│       │                                                      │
│       ▼                                                      │
│  ┌──────────┐     ┌──────────┐                              │
│  │ Check In │────>│  View    │                              │
│  │ (record  │     │  Tasks   │                              │
│  │  time)   │     │  Assigned│                              │
│  └──────────┘     └────┬─────┘                              │
│                        │                                     │
│                        ▼                                     │
│               ┌──────────┐                                   │
│               │  Work on │                                   │
│               │  Tasks   │                                   │
│               │  Update  │                                   │
│               │  Status  │                                   │
│               └────┬─────┘                                   │
│                    │                                         │
│                    ▼                                         │
│               ┌──────────┐     ┌──────────┐                  │
│               │ Submit   │────>│  Upload  │                  │
│               │ Work     │     │  Files + │                  │
│               └──────────┘     │  Links   │                  │
│                                └──────────┘                  │
│       ┌──────────┐                                           │
│       │ Check Out│                                           │
│       │ (record  │                                           │
│       │  time)   │                                           │
│       └──────────┘                                           │
└──────────────────────────────────────────────────────────────┘
```

### 6.3 Task Lifecycle State Machine

```
                    ┌─────────────────────────────────┐
                    │                                 │
                    ▼                                 │
            ┌──────────────┐                          │
            │   CREATED    │ (by Admin)               │
            └──────┬───────┘                          │
                   │                                  │
                   ▼                                  │
            ┌──────────────┐                          │
            │   ASSIGNED   │ (auto on creation)       │
            └──────┬───────┘                          │
                   │                                  │
                   ▼                                  │
            ┌──────────────┐                          │
            │   TO DO      │ (acknowledged by worker) │
            └──────┬───────┘                          │
                   │                                  │
                   ▼                                  │
            ┌──────────────┐                          │
            │ IN PROGRESS  │──────────────────┐       │
            └──────┬───────┘                  │       │
                   │                          │       │
                   ▼                          │       │
            ┌──────────────┐                  │       │
            │  SUBMITTED   │ (work uploaded)  │       │
            └──────┬───────┘                  │       │
                   │                          │       │
                   ▼                          │       │
            ┌──────────────┐                  │       │
            │  IN REVIEW   │ (admin reviews)  │       │
            └──────┬───────┘                  │       │
                   │                          │       │
          ┌────────┼────────┐                 │       │
          ▼        ▼        ▼                 │       │
    ┌──────────┐ ┌──────┐ ┌──────────┐       │       │
    │APPROVED  │ │REJECT│ │ CHANGES  │───────┘       │
    └──────────┘ └──────┘ │ REQUESTED │               │
                          └──────────┘               │
                                                     │
                    ┌──────────────┐                  │
                    │  COMPLETED   │◄─────────────────┘
                    └──────────────┘  (admin approves)

    Status Enum Values:
    - created, assigned, todo, in_progress, submitted,
      in_review, approved, rejected, changes_requested, completed
```

### 6.4 Expense Claim Lifecycle

```
    ┌──────────────┐
    │   DRAFT      │ (employee starts)
    └──────┬───────┘
           │
           ▼
    ┌──────────────┐
    │  SUBMITTED   │ (with receipt)
    └──────┬───────┘
           │
     ┌─────┴─────┐
     ▼           ▼
┌──────────┐ ┌──────────┐
│ APPROVED │ │ REJECTED │
└────┬─────┘ └──────────┘
     │
     ▼
┌──────────────┐
│   PENDING    │ (reimbursement)
│   PAYMENT    │
└──────┬───────┘
       │
       ▼
┌──────────────┐
│     PAID     │
└──────────────┘
```

### 6.5 Meeting Lifecycle

```
    ┌──────────────┐
    │   SCHEDULED  │ (organizer creates)
    └──────┬───────┘
           │
           ▼
    ┌──────────────┐
    │ IN PROGRESS  │ (during meeting time)
    └──────┬───────┘
           │
           ▼
    ┌──────────────┐
    │  COMPLETED   │ (notes + action items added)
    └──────────────┘
```

---

## 7. Architecture & Tech Stack

### 7.1 Backend

| Component | Technology | Purpose |
|---|---|---|
| Framework | Laravel 11 | MVC + Eloquent ORM |
| PHP | 8.2+ | Language runtime |
| Database | MySQL 8.0 | Primary data store |
| Queue | Redis + Laravel Horizon | Background job processing |
| Cache | Redis | Query caching, sessions |
| File Storage | Local (default) / S3 (optional) | File uploads |
| Mail | SMTP / Mailgun / SES | Email notifications |
| Auth | Session-based (web) + Sanctum (API) | Authentication |
| Real-time | Laravel Broadcasting (WebSocket) | Chat, typing indicators |
| Search | MySQL FULLTEXT | Message search |

### 7.2 Frontend

| Component | Technology | Purpose |
|---|---|---|
| Template Engine | Blade + Livewire 3 | Reactive server-rendered UI |
| CSS Framework | Tailwind CSS 3 | Utility-first styling |
| JavaScript | Alpine.js (via Livewire) | Client-side interactivity |
| Icons | Heroicons | Icon system |
| Charts | Chart.js via Livewire | Dashboard visualizations |
| File Upload | Livewire FileUpload + Dropzone | Drag-and-drop uploads |
| Kanban Board | Livewire sortable | Drag-and-drop task board |
| Date Picker | Flatpickr | Date/time selection |
| Chat UI | Livewire + Alpine | Real-time messaging |

### 7.3 DevOps

| Component | Technology | Purpose |
|---|---|---|
| Version Control | Git | Source control |
| Package Manager | Composer + npm | Dependency management |
| Build Tool | Vite | Asset bundling |
| Testing | Pest PHP | Feature + unit tests |
| Linting | Laravel Pint | PSR-12 code style |
| CI | GitHub Actions | Continuous integration |

---

## 8. Project Directory Structure

```
hrms-tdarcs/
├── app/
│   ├── Enums/
│   │   ├── Role.php
│   │   ├── Permission.php
│   │   ├── AttendanceStatus.php
│   │   ├── TaskStatus.php
│   │   ├── TaskPriority.php
│   │   ├── LeaveStatus.php
│   │   ├── FileType.php
│   │   ├── LinkType.php
│   │   ├── AnnouncementPriority.php
│   │   ├── PayrollStatus.php
│   │   ├── ReviewType.php
│   │   ├── ReviewCycleStatus.php
│   │   ├── ReviewFrequency.php
│   │   ├── GoalStatus.php
│   │   ├── AssetStatus.php
│   │   ├── ReturnStatus.php
│   │   ├── ExpenseStatus.php
│   │   ├── ReimbursementStatus.php
│   │   ├── MessageType.php
│   │   ├── RSVPStatus.php
│   │   ├── MeetingRecurrence.php
│   │   └── MeetingStatus.php
│   ├── Http/
│   │   ├── Controllers/
│   │   │   ├── Admin/
│   │   │   │   ├── DashboardController.php
│   │   │   │   ├── UserController.php
│   │   │   │   ├── DepartmentController.php
│   │   │   │   ├── DesignationController.php
│   │   │   │   ├── TaskController.php
│   │   │   │   ├── AttendanceController.php
│   │   │   │   ├── LeaveController.php
│   │   │   │   ├── AnnouncementController.php
│   │   │   │   ├── PayrollController.php
│   │   │   │   ├── ReportController.php
│   │   │   │   ├── SettingController.php
│   │   │   │   ├── AuditLogController.php
│   │   │   │   ├── PerformanceReviewController.php
│   │   │   │   ├── AssetController.php
│   │   │   │   ├── ExpenseController.php
│   │   │   │   └── MeetingController.php
│   │   │   ├── Employee/
│   │   │   │   ├── DashboardController.php
│   │   │   │   ├── TaskController.php
│   │   │   │   ├── AttendanceController.php
│   │   │   │   ├── LeaveController.php
│   │   │   │   ├── ProfileController.php
│   │   │   │   ├── ExpenseController.php
│   │   │   │   ├── AssetController.php
│   │   │   │   ├── PerformanceController.php
│   │   │   │   ├── PayrollController.php
│   │   │   │   └── DocumentController.php
│   │   │   ├── Auth/
│   │   │   │   ├── LoginController.php
│   │   │   │   ├── ForgotPasswordController.php
│   │   │   │   └── TwoFactorController.php
│   │   │   ├── Chat/
│   │   │   │   ├── ConversationController.php
│   │   │   │   └── MessageController.php
│   │   │   ├── Meeting/
│   │   │   │   └── RsvpController.php
│   │   │   ├── FileController.php
│   │   │   └── NotificationController.php
│   │   ├── Livewire/
│   │   │   ├── Admin/
│   │   │   │   ├── Dashboard/
│   │   │   │   │   └── StatsOverview.php
│   │   │   │   ├── Users/
│   │   │   │   │   ├── UserTable.php
│   │   │   │   │   └── UserForm.php
│   │   │   │   ├── Tasks/
│   │   │   │   │   ├── TaskBoard.php
│   │   │   │   │   ├── TaskForm.php
│   │   │   │   │   └── TaskReview.php
│   │   │   │   ├── Attendance/
│   │   │   │   │   └── AttendanceTable.php
│   │   │   │   ├── Payroll/
│   │   │   │   │   └── PayrollForm.php
│   │   │   │   ├── Performance/
│   │   │   │   │   ├── ReviewCycleForm.php
│   │   │   │   │   ├── ReviewForm.php
│   │   │   │   │   └── GoalTracker.php
│   │   │   │   ├── Assets/
│   │   │   │   │   ├── AssetTable.php
│   │   │   │   │   ├── AssetForm.php
│   │   │   │   │   └── AssignmentForm.php
│   │   │   │   ├── Expenses/
│   │   │   │   │   └── ExpenseTable.php
│   │   │   │   ├── Meetings/
│   │   │   │   │   └── MeetingForm.php
│   │   │   │   └── Settings/
│   │   │   │       └── SettingsForm.php
│   │   │   ├── Employee/
│   │   │   │   ├── Dashboard/
│   │   │   │   │   └── PersonalStats.php
│   │   │   │   ├── Tasks/
│   │   │   │   │   ├── TaskList.php
│   │   │   │   │   └── TaskSubmission.php
│   │   │   │   ├── Attendance/
│   │   │   │   │   └── CheckInOut.php
│   │   │   │   ├── Expenses/
│   │   │   │   │   └── ExpenseForm.php
│   │   │   │   └── SelfService/
│   │   │   │       ├── ProfileEditor.php
│   │   │   │       └── DocumentViewer.php
│   │   │   └── Shared/
│   │   │       ├── Navigation.php
│   │   │       ├── Notifications.php
│   │   │       ├── FileUploader.php
│   │   │       ├── LinkInput.php
│   │   │       └── CalendarView.php
│   │   ├── Middleware/
│   │   │   ├── EnsureUserIsActive.php
│   │   │   ├── RoleMiddleware.php
│   │   │   └── AuditMiddleware.php
│   │   └── Requests/
│   │       ├── Auth/
│   │       │   ├── LoginRequest.php
│   │       │   └── TwoFactorRequest.php
│   │       ├── Task/
│   │       │   ├── StoreTaskRequest.php
│   │       │   ├── UpdateTaskRequest.php
│   │       │   └── SubmitTaskRequest.php
│   │       ├── Leave/
│   │       │   └── ApplyLeaveRequest.php
│   │       ├── Attendance/
│   │       │   └── OverrideAttendanceRequest.php
│   │       ├── Payroll/
│   │       │   └── StorePayrollRequest.php
│   │       ├── Expense/
│   │       │   ├── StoreExpenseRequest.php
│   │       │   └── ReviewExpenseRequest.php
│   │       ├── Asset/
│   │       │   ├── StoreAssetRequest.php
│   │       │   └── AssignAssetRequest.php
│   │       ├── Meeting/
│   │       │   └── StoreMeetingRequest.php
│   │       └── Profile/
│   │           ├── UpdateProfileRequest.php
│   │           └── UpdatePasswordRequest.php
│   ├── Models/
│   │   ├── User.php
│   │   ├── UserProfile.php
│   │   ├── Department.php
│   │   ├── Designation.php
│   │   ├── Attendance.php
│   │   ├── LeaveType.php
│   │   ├── LeaveBalance.php
│   │   ├── Leave.php
│   │   ├── Task.php
│   │   ├── TaskAssignee.php
│   │   ├── TaskSubmission.php
│   │   ├── SubmissionFile.php
│   │   ├── SubmissionLink.php
│   │   ├── TaskComment.php
│   │   ├── TaskActivityLog.php
│   │   ├── Category.php
│   │   ├── Announcement.php
│   │   ├── AnnouncementRead.php
│   │   ├── Payroll.php
│   │   ├── Notification.php
│   │   ├── AuditLog.php
│   │   ├── Setting.php
│   │   ├── Holiday.php
│   │   ├── PerformanceReviewCycle.php
│   │   ├── ReviewCriteria.php
│   │   ├── PerformanceReview.php
│   │   ├── ReviewRating.php
│   │   ├── Goal.php
│   │   ├── AssetType.php
│   │   ├── Asset.php
│   │   ├── AssetAssignment.php
│   │   ├── ExpenseCategory.php
│   │   ├── ExpenseClaim.php
│   │   ├── ExpenseReceipt.php
│   │   ├── Conversation.php
│   │   ├── ConversationParticipant.php
│   │   ├── Message.php
│   │   ├── Meeting.php
│   │   ├── MeetingParticipant.php
│   │   ├── MeetingActionItem.php
│   │   └── Document.php
│   ├── Observers/
│   │   ├── UserObserver.php
│   │   ├── TaskObserver.php
│   │   ├── AttendanceObserver.php
│   │   ├── LeaveObserver.php
│   │   ├── ExpenseClaimObserver.php
│   │   └── AssetAssignmentObserver.php
│   ├── Services/
│   │   ├── AttendanceService.php
│   │   ├── TaskService.php
│   │   ├── LeaveService.php
│   │   ├── PayrollService.php
│   │   ├── FileUploadService.php
│   │   ├── NotificationService.php
│   │   ├── AuditService.php
│   │   ├── PerformanceReviewService.php
│   │   ├── AssetService.php
│   │   ├── ExpenseService.php
│   │   ├── MessageService.php
│   │   ├── MeetingService.php
│   │   └── DocumentService.php
│   ├── Jobs/
│   │   ├── SendTaskAssignmentNotification.php
│   │   ├── SendLeaveStatusNotification.php
│   │   ├── SendAnnouncementNotification.php
│   │   ├── GeneratePayrollSlip.php
│   │   ├── SendDailyReminder.php
│   │   ├── SendMeetingReminder.php
│   │   ├── SendExpenseStatusNotification.php
│   │   └── SendReviewNotification.php
│   ├── Notifications/
│   │   ├── TaskAssignedNotification.php
│   │   ├── TaskReviewedNotification.php
│   │   ├── LeaveStatusNotification.php
│   │   ├── AnnouncementPublishedNotification.php
│   │   ├── ExpenseStatusNotification.php
│   │   ├── MeetingScheduledNotification.php
│   │   ├── MeetingReminderNotification.php
│   │   ├── ReviewCycleStartedNotification.php
│   │   ├── ReviewCompletedNotification.php
│   │   ├── AssetAssignedNotification.php
│   │   └── NewMessageNotification.php
│   ├── Broadcasting/
│   │   ├── ChatChannel.php
│   │   └── PresenceChannel.php
│   ├── Events/
│   │   ├── NewMessage.php
│   │   ├── UserTyping.php
│   │   ├── MessageRead.php
│   │   └── UserOnlineStatus.php
│   ├── Mail/
│   │   ├── WelcomeEmail.php
│   │   ├── PasswordResetEmail.php
│   │   ├── PayrollSlipEmail.php
│   │   └── ExpenseApprovedEmail.php
│   ├── Policies/
│   │   ├── TaskPolicy.php
│   │   ├── LeavePolicy.php
│   │   ├── AttendancePolicy.php
│   │   ├── UserPolicy.php
│   │   ├── ExpensePolicy.php
│   │   ├── AssetPolicy.php
│   │   ├── MeetingPolicy.php
│   │   └── DocumentPolicy.php
│   └── Providers/
│       ├── AppServiceProvider.php
│       ├── BroadcastServiceProvider.php
│       └── EventServiceProvider.php
│
├── database/
│   ├── migrations/
│   │   └── (41 migration files)
│   ├── factories/
│   │   ├── UserFactory.php
│   │   ├── DepartmentFactory.php
│   │   ├── TaskFactory.php
│   │   ├── AttendanceFactory.php
│   │   ├── LeaveFactory.php
│   │   ├── ExpenseClaimFactory.php
│   │   └── AssetFactory.php
│   └── seeders/
│       ├── DatabaseSeeder.php
│       ├── RoleSeeder.php
│       ├── DepartmentSeeder.php
│       ├── DesignationSeeder.php
│       ├── LeaveTypeSeeder.php
│       ├── HolidaySeeder.php
│       ├── AdminUserSeeder.php
│       ├── ExpenseCategorySeeder.php
│       └── AssetTypeSeeder.php
│
├── resources/
│   ├── views/
│   │   ├── layouts/
│   │   │   ├── app.blade.php
│   │   │   ├── admin.blade.php
│   │   │   ├── employee.blade.php
│   │   │   └── guest.blade.php
│   │   ├── components/
│   │   │   ├── badge.blade.php
│   │   │   ├── card.blade.php
│   │   │   ├── modal.blade.php
│   │   │   ├── file-upload.blade.php
│   │   │   ├── link-input.blade.php
│   │   │   ├── chat-message.blade.php
│   │   │   ├── meeting-card.blade.php
│   │   │   ├── stats-card.blade.php
│   │   │   └── progress-bar.blade.php
│   │   ├── livewire/
│   │   │   ├── admin/
│   │   │   │   ├── dashboard/
│   │   │   │   ├── users/
│   │   │   │   ├── tasks/
│   │   │   │   ├── attendance/
│   │   │   │   ├── performance/
│   │   │   │   ├── assets/
│   │   │   │   ├── expenses/
│   │   │   │   ├── meetings/
│   │   │   │   └── settings/
│   │   │   ├── employee/
│   │   │   │   ├── dashboard/
│   │   │   │   ├── tasks/
│   │   │   │   ├── attendance/
│   │   │   │   ├── expenses/
│   │   │   │   └── self-service/
│   │   │   └── shared/
│   │   ├── auth/
│   │   │   ├── login.blade.php
│   │   │   ├── two-factor.blade.php
│   │   │   ├── forgot-password.blade.php
│   │   │   └── reset-password.blade.php
│   │   ├── chat/
│   │   │   └── index.blade.php
│   │   ├── meetings/
│   │   │   └── calendar.blade.php
│   │   └── emails/
│   │       ├── welcome.blade.php
│   │       ├── password-reset.blade.php
│   │       └── payroll-slip.blade.php
│   └── css/
│       └── app.css
│
├── routes/
│   ├── web.php
│   ├── api.php
│   └── channels.php
│
├── config/
│   └── hrms.php
│
├── storage/
│   └── app/
│       ├── submissions/       (task submission files)
│       ├── receipts/          (expense receipts)
│       ├── assets/            (asset-related files)
│       └── documents/         (employee documents)
│
├── tests/
│   ├── Feature/
│   │   ├── Auth/
│   │   │   ├── LoginTest.php
│   │   │   ├── RegistrationTest.php
│   │   │   ├── PasswordResetTest.php
│   │   │   └── TwoFactorTest.php
│   │   ├── Attendance/
│   │   │   ├── CheckInOutTest.php
│   │   │   ├── AttendanceOverrideTest.php
│   │   │   └── AttendanceExportTest.php
│   │   ├── Task/
│   │   │   ├── TaskCrudTest.php
│   │   │   ├── TaskAssignmentTest.php
│   │   │   ├── TaskSubmissionTest.php
│   │   │   ├── TaskReviewTest.php
│   │   │   └── TaskKanbanTest.php
│   │   ├── Leave/
│   │   │   ├── LeaveApplicationTest.php
│   │   │   ├── LeaveApprovalTest.php
│   │   │   └── LeaveBalanceTest.php
│   │   ├── Payroll/
│   │   │   ├── PayrollGenerationTest.php
│   │   │   └── PayslipDownloadTest.php
│   │   ├── Performance/
│   │   │   ├── ReviewCycleTest.php
│   │   │   ├── ReviewRatingTest.php
│   │   │   └── GoalTrackingTest.php
│   │   ├── Expense/
│   │   │   ├── ExpenseClaimTest.php
│   │   │   ├── ExpenseApprovalTest.php
│   │   │   └── ExpenseReimbursementTest.php
│   │   ├── Asset/
│   │   │   ├── AssetCrudTest.php
│   │   │   ├── AssetAssignmentTest.php
│   │   │   └── AssetReturnTest.php
│   │   ├── Messaging/
│   │   │   ├── DirectMessageTest.php
│   │   │   ├── GroupMessageTest.php
│   │   │   └── MessageSearchTest.php
│   │   ├── Meeting/
│   │   │   ├── MeetingCrudTest.php
│   │   │   ├── MeetingRsvpTest.php
│   │   │   └── MeetingActionItemsTest.php
│   │   └── Announcement/
│   │       └── AnnouncementTest.php
│   └── Unit/
│       ├── Models/
│       │   ├── UserTest.php
│       │   ├── TaskTest.php
│       │   ├── AttendanceTest.php
│       │   └── LeaveTest.php
│       └── Services/
│           ├── AttendanceServiceTest.php
│           ├── TaskServiceTest.php
│           ├── LeaveServiceTest.php
│           └── ExpenseServiceTest.php
│
├── .env.example
├── composer.json
├── package.json
├── vite.config.js
├── tailwind.config.js
└── README.md
```

---

## 9. API Route Map

### 9.1 Web Routes — Authentication

```php
Route::get('/login', [LoginController::class, 'show'])->name('login');
Route::post('/login', [LoginController::class, 'authenticate']);
Route::post('/logout', [LoginController::class, 'logout'])->name('logout');

Route::get('/two-factor', [TwoFactorController::class, 'show'])->name('2fa.show');
Route::post('/two-factor', [TwoFactorController::class, 'verify'])->name('2fa.verify');
Route::post('/two-factor/enable', [TwoFactorController::class, 'enable'])->name('2fa.enable');
Route::post('/two-factor/disable', [TwoFactorController::class, 'disable'])->name('2fa.disable');

Route::post('/forgot-password', [ForgotPasswordController::class, 'store'])->name('password.email');
Route::get('/reset-password/{token}', [ResetPasswordController::class, 'show'])->name('password.reset');
Route::post('/reset-password', [ResetPasswordController::class, 'store'])->name('password.update');
```

### 9.2 Web Routes — Admin Panel

```php
Route::prefix('admin')->middleware(['auth', 'role:admin'])->name('admin.')->group(function () {

    // Dashboard
    Route::get('/dashboard', [Admin\DashboardController::class, 'index'])->name('dashboard');

    // User Management
    Route::get('/users', [UserTable::class, 'render'])->name('users.index');
    Route::post('/users', [Admin\UserController::class, 'store'])->name('users.store');
    Route::get('/users/{user}', [UserForm::class, 'render'])->name('users.edit');
    Route::put('/users/{user}', [Admin\UserController::class, 'update'])->name('users.update');
    Route::delete('/users/{user}', [Admin\UserController::class, 'destroy'])->name('users.destroy');

    // Department Management
    Route::get('/departments', [DepartmentTable::class, 'render'])->name('departments.index');
    Route::post('/departments', [Admin\DepartmentController::class, 'store'])->name('departments.store');
    Route::put('/departments/{department}', [Admin\DepartmentController::class, 'update'])->name('departments.update');
    Route::delete('/departments/{department}', [Admin\DepartmentController::class, 'destroy'])->name('departments.destroy');

    // Designation Management
    Route::get('/designations', [DesignationTable::class, 'render'])->name('designations.index');
    Route::post('/designations', [Admin\DesignationController::class, 'store'])->name('designations.store');

    // Task Management
    Route::get('/tasks', [TaskBoard::class, 'render'])->name('tasks.index');
    Route::post('/tasks', [Admin\TaskController::class, 'store'])->name('tasks.store');
    Route::get('/tasks/{task}', [Admin\TaskController::class, 'show'])->name('tasks.show');
    Route::put('/tasks/{task}', [Admin\TaskController::class, 'update'])->name('tasks.update');
    Route::delete('/tasks/{task}', [Admin\TaskController::class, 'destroy'])->name('tasks.destroy');
    Route::post('/tasks/{task}/review', [Admin\TaskController::class, 'review'])->name('tasks.review');

    // Attendance
    Route::get('/attendance', [AttendanceTable::class, 'render'])->name('attendance.index');
    Route::post('/attendance/override', [Admin\AttendanceController::class, 'override'])->name('attendance.override');
    Route::get('/attendance/export', [Admin\AttendanceController::class, 'export'])->name('attendance.export');

    // Leave Management
    Route::get('/leaves', [Admin\LeaveController::class, 'index'])->name('leaves.index');
    Route::put('/leaves/{leave}/approve', [Admin\LeaveController::class, 'approve'])->name('leaves.approve');
    Route::put('/leaves/{leave}/reject', [Admin\LeaveController::class, 'reject'])->name('leaves.reject');

    // Announcements
    Route::get('/announcements', [Admin\AnnouncementController::class, 'index'])->name('announcements.index');
    Route::post('/announcements', [Admin\AnnouncementController::class, 'store'])->name('announcements.store');
    Route::put('/announcements/{announcement}', [Admin\AnnouncementController::class, 'update'])->name('announcements.update');
    Route::delete('/announcements/{announcement}', [Admin\AnnouncementController::class, 'destroy'])->name('announcements.destroy');

    // Payroll
    Route::get('/payroll', [Admin\PayrollController::class, 'index'])->name('payroll.index');
    Route::post('/payroll', [Admin\PayrollController::class, 'store'])->name('payroll.store');
    Route::get('/payroll/{payroll}/pdf', [Admin\PayrollController::class, 'downloadPdf'])->name('payroll.pdf');

    // Reports
    Route::get('/reports/attendance', [Admin\ReportController::class, 'attendance'])->name('reports.attendance');
    Route::get('/reports/tasks', [Admin\ReportController::class, 'tasks'])->name('reports.tasks');
    Route::get('/reports/leave', [Admin\ReportController::class, 'leave'])->name('reports.leave');
    Route::get('/reports/expense', [Admin\ReportController::class, 'expense'])->name('reports.expense');

    // Performance Reviews
    Route::get('/performance', [Admin\PerformanceReviewController::class, 'index'])->name('performance.index');
    Route::post('/performance/cycles', [Admin\PerformanceReviewController::class, 'storeCycle'])->name('performance.cycles.store');
    Route::post('/performance/reviews', [Admin\PerformanceReviewController::class, 'storeReview'])->name('performance.reviews.store');
    Route::get('/performance/reviews/{review}', [Admin\PerformanceReviewController::class, 'show'])->name('performance.reviews.show');
    Route::put('/performance/reviews/{review}', [Admin\PerformanceReviewController::class, 'update'])->name('performance.reviews.update');
    Route::get('/performance/goals', [Admin\PerformanceReviewController::class, 'goals'])->name('performance.goals.index');
    Route::post('/performance/goals', [Admin\PerformanceReviewController::class, 'storeGoal'])->name('performance.goals.store');

    // Asset Management
    Route::get('/assets', [Admin\AssetController::class, 'index'])->name('assets.index');
    Route::post('/assets', [Admin\AssetController::class, 'store'])->name('assets.store');
    Route::put('/assets/{asset}', [Admin\AssetController::class, 'update'])->name('assets.update');
    Route::post('/assets/{asset}/assign', [Admin\AssetController::class, 'assign'])->name('assets.assign');
    Route::post('/assets/{asset}/return', [Admin\AssetController::class, 'return'])->name('assets.return');

    // Expense Claims
    Route::get('/expenses', [Admin\ExpenseController::class, 'index'])->name('expenses.index');
    Route::put('/expenses/{expense}/approve', [Admin\ExpenseController::class, 'approve'])->name('expenses.approve');
    Route::put('/expenses/{expense}/reject', [Admin\ExpenseController::class, 'reject'])->name('expenses.reject');
    Route::put('/expenses/{expense}/pay', [Admin\ExpenseController::class, 'markPaid'])->name('expenses.pay');

    // Meetings
    Route::get('/meetings', [Admin\MeetingController::class, 'index'])->name('meetings.index');
    Route::post('/meetings', [Admin\MeetingController::class, 'store'])->name('meetings.store');
    Route::put('/meetings/{meeting}', [Admin\MeetingController::class, 'update'])->name('meetings.update');
    Route::delete('/meetings/{meeting}', [Admin\MeetingController::class, 'destroy'])->name('meetings.destroy');

    // Settings
    Route::get('/settings', [Admin\SettingController::class, 'index'])->name('settings.index');
    Route::put('/settings', [Admin\SettingController::class, 'update'])->name('settings.update');

    // Audit Logs
    Route::get('/audit-logs', [Admin\AuditLogController::class, 'index'])->name('audit-logs.index');
});
```

### 9.3 Web Routes — Employee Panel

```php
Route::prefix('dashboard')->middleware('auth')->name('employee.')->group(function () {

    // Dashboard
    Route::get('/', [Employee\DashboardController::class, 'index'])->name('dashboard');

    // Attendance
    Route::post('/attendance/check-in', [Employee\AttendanceController::class, 'checkIn'])->name('attendance.check-in');
    Route::post('/attendance/check-out', [Employee\AttendanceController::class, 'checkOut'])->name('attendance.check-out');
    Route::get('/attendance/history', [Employee\AttendanceController::class, 'history'])->name('attendance.history');

    // Tasks
    Route::get('/tasks', [TaskList::class, 'render'])->name('tasks.index');
    Route::get('/tasks/{task}', [Employee\TaskController::class, 'show'])->name('tasks.show');
    Route::post('/tasks/{task}/submit', [Employee\TaskController::class, 'submit'])->name('tasks.submit');
    Route::post('/tasks/{task}/status', [Employee\TaskController::class, 'updateStatus'])->name('tasks.status');

    // Leave
    Route::get('/leaves', [Employee\LeaveController::class, 'index'])->name('leaves.index');
    Route::post('/leaves', [Employee\LeaveController::class, 'store'])->name('leaves.store');
    Route::get('/leaves/balance', [Employee\LeaveController::class, 'balance'])->name('leaves.balance');

    // Profile
    Route::get('/profile', [Employee\ProfileController::class, 'show'])->name('profile.show');
    Route::put('/profile', [Employee\ProfileController::class, 'update'])->name('profile.update');
    Route::put('/password', [Employee\ProfileController::class, 'updatePassword'])->name('profile.password');

    // Announcements
    Route::get('/announcements', [Employee\AnnouncementController::class, 'index'])->name('announcements.index');

    // Expenses
    Route::get('/expenses', [Employee\ExpenseController::class, 'index'])->name('expenses.index');
    Route::post('/expenses', [Employee\ExpenseController::class, 'store'])->name('expenses.store');

    // Assets
    Route::get('/assets', [Employee\AssetController::class, 'index'])->name('assets.index');

    // Payroll
    Route::get('/payroll', [Employee\PayrollController::class, 'index'])->name('payroll.index');
    Route::get('/payroll/{payroll}/pdf', [Employee\PayrollController::class, 'downloadPdf'])->name('payroll.pdf');

    // Performance
    Route::get('/performance', [Employee\PerformanceController::class, 'index'])->name('performance.index');
    Route::post('/performance/self-assess', [Employee\PerformanceController::class, 'selfAssess'])->name('performance.self-assess');

    // Documents
    Route::get('/documents', [Employee\DocumentController::class, 'index'])->name('documents.index');
    Route::get('/documents/{document}/download', [Employee\DocumentController::class, 'download'])->name('documents.download');

    // Notifications
    Route::get('/notifications', [Notifications::class, 'render'])->name('notifications.index');
    Route::post('/notifications/{notification}/read', [NotificationController::class, 'markRead'])->name('notifications.read');
    Route::post('/notifications/read-all', [NotificationController::class, 'markAllRead'])->name('notifications.read-all');
});
```

### 9.4 Web Routes — Chat

```php
Route::prefix('chat')->middleware('auth')->name('chat.')->group(function () {
    Route::get('/', [ConversationController::class, 'index'])->name('index');
    Route::get('/{conversation}', [ConversationController::class, 'show'])->name('show');
    Route::post('/conversations', [MessageController::class, 'createConversation'])->name('conversations.store');
    Route::post('/send', [MessageController::class, 'send'])->name('send');
    Route::get('/conversations', [MessageController::class, 'conversations'])->name('conversations');
});
```

### 9.5 Web Routes — Meetings

```php
Route::prefix('meetings')->middleware('auth')->name('meetings.')->group(function () {
    Route::get('/', [MeetingController::class, 'index'])->name('index');
    Route::get('/calendar', [MeetingController::class, 'calendar'])->name('calendar');
    Route::post('/{meeting}/rsvp', [RsvpController::class, 'update'])->name('rsvp');
});
```

### 9.6 Web Routes — File Downloads

```php
Route::get('/files/{file}', [FileController::class, 'download'])
    ->middleware('auth')
    ->name('files.download');
```

### 9.7 API Routes (Sanctum)

```php
Route::prefix('v1')->name('api.')->group(function () {

    // Public
    Route::post('/auth/login', [Api\AuthController::class, 'login']);
    Route::post('/auth/logout', [Api\AuthController::class, 'logout'])->middleware('auth:sanctum');

    // Protected
    Route::middleware('auth:sanctum')->group(function () {
        Route::get('/user/profile', [Api\ProfileController::class, 'show']);
        Route::put('/user/profile', [Api\ProfileController::class, 'update']);

        // Attendance
        Route::get('/attendance', [Api\AttendanceController::class, 'index']);
        Route::post('/attendance/check-in', [Api\AttendanceController::class, 'checkIn']);
        Route::post('/attendance/check-out', [Api\AttendanceController::class, 'checkOut']);

        // Tasks
        Route::get('/tasks', [Api\TaskController::class, 'index']);
        Route::get('/tasks/{task}', [Api\TaskController::class, 'show']);
        Route::post('/tasks/{task}/submit', [Api\TaskController::class, 'submit']);

        // Leaves
        Route::get('/leaves', [Api\LeaveController::class, 'index']);
        Route::post('/leaves', [Api\LeaveController::class, 'store']);
        Route::get('/leaves/balance', [Api\LeaveController::class, 'balance']);

        // Messages
        Route::get('/messages', [Api\MessageController::class, 'index']);
        Route::post('/messages', [Api\MessageController::class, 'store']);

        // Meetings
        Route::get('/meetings', [Api\MeetingController::class, 'index']);
        Route::post('/meetings', [Api\MeetingController::class, 'store']);
    });

    // Admin-only API
    Route::middleware(['auth:sanctum', 'role:admin'])->prefix('admin')->group(function () {
        Route::get('/users', [Api\Admin\UserController::class, 'index']);
        Route::get('/tasks', [Api\Admin\TaskController::class, 'index']);
        Route::get('/attendance', [Api\Admin\AttendanceController::class, 'index']);
        Route::get('/reports/{type}', [Api\Admin\ReportController::class, 'show']);
    });
});
```

### 9.8 Broadcasting Channels

```php
// routes/channels.php
Broadcast::channel('chat.{conversationId}', function ($user, $conversationId) {
    return $user->conversations()->where('conversation_id', $conversationId)->exists();
});

Broadcast::channel('presence', function ($user) {
    return ['id' => $user->id, 'name' => $user->name];
});
```

---

## 10. Implementation Phases

### Phase 1 — Foundation (Week 1)

| Task | Details |
|---|---|
| Laravel 11 project setup | `composer create-project laravel/laravel`, configure `.env` |
| MySQL database | Create `hrms_tdarcs` database |
| All 41 migrations | Write and run all migration files |
| Seeders | Admin user, departments, designations, leave types, holidays, expense categories, asset types |
| Authentication | Login/logout, password reset |
| Two-Factor Auth | TOTP setup, QR code, recovery codes |
| Role/Permission middleware | `RoleMiddleware`, permission checking |
| Layouts | Admin, employee, guest Blade layouts |
| Navigation | Shared navigation Livewire component |

### Phase 2 — Core Features (Week 2)

| Task | Details |
|---|---|
| User CRUD | Admin panel: create, edit, deactivate users |
| Department management | CRUD with head assignment |
| Designation management | CRUD with department association |
| Profile management | User profile editing |
| Attendance check-in/out | Employee can check in and out |
| Attendance admin view | Table view with filters and overrides |
| Attendance calendar | Monthly calendar heatmap |
| Attendance export | CSV/Excel download |

### Phase 3 — Task Management (Week 3)

| Task | Details |
|---|---|
| Task CRUD | Admin creates, edits, deletes tasks |
| Task assignment | Assign tasks to multiple users |
| Kanban board | Drag-and-drop board with status columns |
| Task status transitions | State machine implementation |
| Task submission form | Upload files + add links |
| File upload service | Validate, store, create records |
| Task review workflow | Approve/reject/feedback |
| Task comments | Threaded comments |
| Task activity log | Audit trail for all changes |

### Phase 4 — Leave & Payroll (Week 4)

| Task | Details |
|---|---|
| Leave type & balance | Management and tracking |
| Leave application | Employee applies for leave |
| Leave approval | Admin approves/rejects |
| Leave calendar | Team leave calendar view |
| Payroll generation | Monthly salary calculation |
| Payslip PDF | Generate and download PDF |
| Holiday management | Admin defines holidays |

### Phase 5 — Performance & Assets (Week 5)

| Task | Details |
|---|---|
| Review cycles | Admin creates cycles with criteria |
| Review ratings | Admin rates employees |
| Self-assessment | Employees submit self-reviews |
| Goals tracking | Set and track quarterly goals |
| Asset catalog | Asset types and inventory |
| Asset assignment | Assign/return workflow |
| Asset tracking | History and reports |

### Phase 6 — Expenses & Messaging (Week 6)

| Task | Details |
|---|---|
| Expense categories | Admin manages categories |
| Expense submission | Employee submits claims with receipts |
| Expense approval | Admin approves/rejects |
| Reimbursement tracking | Payment status tracking |
| Direct messaging | 1-on-1 chat |
| Group messaging | Create and manage groups |
| Read receipts | Track message delivery/read |
| Online status | Presence indicators |
| Typing indicators | Real-time typing display |

### Phase 7 — Meetings & Self-Service (Week 7)

| Task | Details |
|---|---|
| Meeting creation | Create meetings with details |
| Participant management | Invite and track RSVPs |
| Calendar view | Weekly/monthly calendar |
| Meeting reminders | Email + in-app notifications |
| Meeting notes | Collaborative notes |
| Action items | Follow-up tasks from meetings |
| Self-service portal | Profile, documents, payslips |
| Document management | Upload and download documents |

### Phase 8 — Reports & Polish (Week 8)

| Task | Details |
|---|---|
| Announcements | Create, publish, read receipts |
| Dashboard metrics | Admin + employee dashboards |
| Dashboard charts | Chart.js visualizations |
| Attendance reports | Detailed attendance analytics |
| Task reports | Completion rates and metrics |
| Expense reports | By category, department, employee |
| Audit logging | System-wide audit trail |
| Notification system | In-app + email |
| Settings panel | Company config, attendance rules |

### Phase 9 — Testing & Deployment (Week 9)

| Task | Details |
|---|---|
| Feature tests | Pest PHP (>85% coverage) |
| Unit tests | Models and services |
| PSR-12 linting | Laravel Pint |
| Performance | Eager loading, query optimization, caching |
| Queue setup | Horizon configuration |
| Broadcasting | WebSocket setup for chat |
| Deployment | Production config, CI/CD |
| Documentation | README, API docs |

---

## 11. Configuration

### 11.1 Environment Variables

```env
APP_NAME="TDARCS HRMS"
APP_ENV=local
APP_KEY=
APP_DEBUG=true
APP_URL=http://localhost:8000

DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=hrms_tdarcs
DB_USERNAME=root
DB_PASSWORD=

CACHE_DRIVER=redis
QUEUE_CONNECTION=redis
SESSION_DRIVER=redis

MAIL_MAILER=smtp
MAIL_HOST=smtp.mailtrap.io
MAIL_PORT=587
MAIL_USERNAME=null
MAIL_PASSWORD=null
MAIL_ENCRYPTION=tls
MAIL_FROM_ADDRESS="noreply@tdarcs.com"
MAIL_FROM_NAME="${APP_NAME}"

BROADCAST_CONNECTION=redis
FILESYSTEM_DISK=local
```

### 11.2 Custom Application Config (`config/hrms.php`)

```php
<?php

return [

    /*
    |--------------------------------------------------------------------------
    | File Upload Configuration
    |--------------------------------------------------------------------------
    */
    'upload' => [
        'max_file_size' => 25 * 1024 * 1024, // 25MB
        'max_files_per_submission' => 10,
        'allowed_task_mimes' => [
            'image/jpeg',
            'image/png',
            'image/gif',
            'image/webp',
            'application/pdf',
            'application/zip',
            'application/x-zip-compressed',
            'application/msword',
            'application/vnd.openxmlformats-officedocument.wordprocessingml.document',
            'text/plain',
            'text/csv',
        ],
        'max_receipt_size' => 5 * 1024 * 1024, // 5MB
        'allowed_receipt_mimes' => [
            'image/jpeg',
            'image/png',
            'application/pdf',
        ],
        'storage_path' => 'submissions',
    ],

    /*
    |--------------------------------------------------------------------------
    | Attendance Configuration
    |--------------------------------------------------------------------------
    */
    'attendance' => [
        'grace_period_minutes' => 15,
        'full_day_hours' => 8,
        'half_day_hours' => 4,
    ],

    /*
    |--------------------------------------------------------------------------
    | Leave Configuration
    |--------------------------------------------------------------------------
    */
    'leave' => [
        'max_consecutive_days' => 30,
        'advance_notice_days' => 7,
    ],

    /*
    |--------------------------------------------------------------------------
    | Expense Configuration
    |--------------------------------------------------------------------------
    */
    'expense' => [
        'max_claim_amount' => 100000,
    ],

    /*
    |--------------------------------------------------------------------------
    | Messaging Configuration
    |--------------------------------------------------------------------------
    */
    'messaging' => [
        'max_message_length' => 5000,
        'max_group_members' => 50,
    ],

    /*
    |--------------------------------------------------------------------------
    | Meeting Configuration
    |--------------------------------------------------------------------------
    */
    'meeting' => [
        'default_reminder_minutes' => 15,
        'max_recurrence_weeks' => 52,
    ],

];
```

---

> **Document generated for TDARCS HRMS**
> **Tech Stack:** Laravel 11 + PHP 8.2+ + MySQL 8.0 + Livewire 3 + Tailwind CSS 3 + Redis + Horizon
> **20 Modules | 41 Database Tables | 9-Week Implementation Plan**
