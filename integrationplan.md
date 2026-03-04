# RadianceSIS Integration Architecture Plan

This document outlines the proposed integration strategy between the CRM, RadianceSIS, and the Moodle Learning Management Systems (EU and NA).

## 1. System Roles & Architecture

*   **CRM**: The core relationship and onboarding platform. It manages the approval process, the unique 3-8 character Education Partner (EP) Shortcode, and the provisioning of chosen services (LMS, CRM, SIS, Digital Library).
*   **RadianceSIS** (If Opted-In): The central hub for all academic data. It is the system of record for EP configurations, academic programs, terms, courses, user roles, student enrollments, and final master transcripts.
*   **Moodle LMS (EU & NA)**: The curriculum delivery and learning assessment platforms. They track course progress, activities, and current grades.

**Architecture Recommendation**: We recommend a **Service-Oriented Provisioning Model**. Because not all EPs will choose the SIS (many only need the LMS), the CRM must be the primary orchestrator of the initial organization creation. The CRM will use a unique 3-8 character **EP Shortcode** as the primary key connecting an EP across all provisioned systems.

## 2. Integration Workflows

### Phase 1: EP Approval & Provisioning (CRM -> Selected Systems)
**Trigger**: An organization is officially approved as an EP in the CRM (regardless of grant status), and the specific services they will receive are flagged (1. LMS, 2. CRM, 3. SIS, 4. Digital Library).

1.  **Identifier Generation**: The CRM defines and assigns a unique 3-8 character `EP Shortcode` that will uniquely identify the EP across all platforms.
    > [!IMPORTANT]
    > **Immutability**: The EP Shortcode must be permanent. Once provisioned in the SIS and LMS, changing this identifier is highly complex and risks breaking integrations. Any future process to update the shortcode would require a carefully orchestrated migration script.
2.  **Service Provisioning**: The CRM will independently call the APIs of the selected services to provision the EP organization.
    *   **If SIS is selected**: The CRM calls the RadianceSIS API to create a new `EP Organization` record. The payload should include the `EP Shortcode`, the EP's full `Name`, and their `Domain` (to assist with slug generation or SSO).
    *   **If LMS is selected**: The CRM calls the Moodle API (EU or NA) to create the top-level Course Category using the EP Shortcode.
3.  **Initial User Sync**: The CRM sends *only* the designated EP Implementation Team members (e.g., primary administrative contacts) to the selected systems to create their basic user accounts.
    *   *Implementation Note*: The CRM should avoid syncing broad faculty or student lists. The detailed assignment of specific academic roles and the bulk import of faculty/students will happen during the implementation phase inside RadianceSIS or Moodle directly, avoiding CRM schema pollution.

### Phase 2: System Configuration (System Internal)
*   **For EPs with SIS**: The implementation team works within RadianceSIS to configure academic programs, terms, course catalogs, and specify properties like which LMS instance (EU/NA) the EP uses.
*   **Full Rosters**: Full faculty and student rosters are loaded/created directly in the SIS (or manually in the LMS if they lack an SIS).

### Phase 3: Course & Enrollment Provisioning (SIS -> Moodle)
*Applies only to EPs utilizing both the SIS and LMS.*

Automated sync jobs in RadianceSIS handle Moodle provisioning:
1.  **Terms**: RadianceSIS creates Subcategories for academic terms under the EP's top-level category in Moodle.
    *   **Category Name**: The human-readable name of the term (e.g., "Fall 2026").
    *   **Category ID Number**: Formatted as `[EP Shortcode]-[Term Short Name]` (e.g., `GAS-FA26`).
2.  **Courses**: Before a term starts, RadianceSIS provisions courses into the corresponding term category, populating `Start Date`, `End Date`, `Full Name`, `Short Name`, and `Description`.
3.  **Users**: RadianceSIS syncs users to Moodle.
    *   **Mapped fields**: Username (Email), First Name, Last Name.
    *   **Mapping Key**: A unique ID from RadianceSIS is saved into Moodle's `idnumber` field.
    *   **Primary Org**: The EP Shortcode is mapped to a Moodle Custom User Profile Field named **`local_school`**.
4.  **Enrollments**:
    *   **Faculty**: Sent to Moodle immediately upon course setup in the SIS (Role: Teacher).
    *   **Students**: Held back until exactly 7 days before the SIS course start date (or based on a customizable value managed by an admin in the SIS), at which point the API pushes their enrollments (Role: Student).

### Phase 4: Final Grade Sync (Moodle -> SIS)

**Recommendation**: A custom **`local_radiancesis` Moodle Plugin** (to be developed internally by Horizon Education Network / Trevor) for manual review and direct pushing to the RadianceSIS API.

**Why Manual Review & Push?**
*   It allows faculty to operate entirely within Moodle without needing to log into the SIS. They visually verify calculated final grades before locking the gradebook.
*   **Pushing** the grades directly provides immediate on-screen feedback to the faculty (e.g., "Success" or an error to retry), avoiding the uncertainty of background cron polling.

**Authentication & Authorization:**
*   RadianceSIS will need to expose a secure grading API webhook.
*   The `local_radiancesis` plugin must include a Site Administration settings page where Moodle administrators can safeguard an **API Key** provided by RadianceSIS for that specific LMS environment.
*   When submitting grades, the plugin will pass this API Key (e.g., via a Bearer Token in the `Authorization` header) to authenticate the payload with RadianceSIS.

**Proposed Plugin Workflow**:
1.  **Submission**: The `local_radiancesis` plugin provides a "Submit Final Grades" button on the course page for faculty.
2.  **Review**: Faculty reviews a confirmation screen inside Moodle showing all students and their calculated final grades.
3.  **Transmission & Locking**: Upon confirmation, the plugin securely POSTs the approved final grades (authenticated via the configured API Key) directly to the RadianceSIS API. Upon a successful HTTP 200 response, the plugin locks the Moodle gradebook for that course.
4.  **Corrections (MVP+)**: If a change is needed *after* submission, the plugin can offer a "Submit Grade Change Request" tool that routes a request to the Registrar for approval in the SIS, preserving a strict audit trail.
