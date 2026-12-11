# Tech & Production Ministry Rotation Tracker

## Project Requirements and Feature Design --- Working Draft

**Document status:** Requirements-gathering draft\
**Version:** 0.1\
**Prepared:** December 2026\
**Project type:** Ministry scheduling and attendance management system
with Robotic Process Automation (RPA)

------------------------------------------------------------------------

## 1. Project Overview

The Tech & Production Ministry Rotation Tracker is a web-based system
supported by UiPath automation. It is intended to help the Technical
Director (TD) and Administrator manage ministry members, service-team
commitments, role qualifications, availability, Sunday schedules,
special events, attendance, rotation history, notifications, and
reports.

The system addresses the repetitive work of checking who served
previously, reviewing member availability, identifying qualified people
for each role, preparing service schedules, and updating attendance and
rotation records.

The application will be the central place where users and authorized
administrators manage ministry information. UiPath will automate
selected repetitive workflows through the application's backend/API
rather than acting as the primary data store.

### 1.1 Main objectives

-   Reduce the manual effort involved in preparing weekly Sunday service
    rotations.
-   Recommend eligible members based on their service commitment, role
    assignments, availability, and service history.
-   Allow the TD/Admin to review, modify, approve, and publish
    schedules.
-   Maintain accurate planned assignments separately from actual
    attendance.
-   Keep separate monthly rotation histories for each regular Sunday
    service team.
-   Support special events independently from regular Sunday rotations.
-   Provide a reliable record of overrides, changes, attendance, and
    automation activity.
-   Demonstrate practical web development, database design, API
    integration, and UiPath RPA skills.

### 1.2 Users and stakeholders

-   **Administrator:** Manages system-level access and ministry
    operations.
-   **Technical Director (TD):** Manages operational scheduling, member
    information, attendance, and reports.
-   **Ministry Member:** Maintains personal information, submits
    availability, views assignments, and requests schedule changes.

------------------------------------------------------------------------

## 2. Confirmed Scope and Business Rules

The following items reflect decisions confirmed during requirements
gathering. Items that still need clarification are listed in Section 13.

### 2.1 Regular Sunday service structure

The system must support five recurring Sunday services:

  Service team     Regular service time
  -------------- ----------------------
  Team 9AM                      9:00 AM
  Team 11AM                    11:00 AM
  Team 1PM                      1:00 PM
  Team 3PM                      3:00 PM
  Team 5PM                      5:00 PM

Each service schedule requires assignments for six ministry positions:

1.  Technical Director
2.  Front-Assist
3.  Mac Operator
4.  Camera 1
5.  Camera 2
6.  Camera Director

The five services are recurring Sunday schedules. The system should
allow the TD or Administrator to create, manage, and schedule additional
events outside this recurring setup.

### 2.2 Special events

The TD or Administrator can create one-time or additional events,
including examples such as:

-   Christmas parties held at the church.
-   Christmas Eve services, including weekday dates.
-   Other special church or ministry events.

A special event should have its own event details, date, time,
assignments, and attendance records. Special-event rotation history is
independent from the regular Sunday service rotations.

### 2.3 Team membership and service commitment

-   Each member has one **primary/committed Sunday service team**: 9AM,
    11AM, 1PM, 3PM, or 5PM.
-   A member may be considered for another service when they have
    availability for that service.
-   TD or Administrator can assign a member outside their primary
    service when another team needs support.
-   Cross-service assignments must be identifiable and auditable as
    overrides.
-   Team membership/commitment and role assignments are separate
    concepts. A member's primary team does not by itself determine which
    ministry roles they can perform.

### 2.4 Monthly rotation rules

Each regular Sunday service team has its own monthly rotation history.

-   The monthly rotation restriction is applied separately to each
    service team.
-   Serving in Team 9AM does not automatically prevent a member from
    serving with Team 11AM in the same month.
-   A member who has actually served with a particular team is excluded
    from that same team's recommendations for the remainder of that
    calendar month, subject to an authorized override.
-   A cross-service assignment is recorded against the team/service
    where the member actually served.
-   Only confirmed actual service counts toward rotation history. A
    planned assignment alone does not count.
-   Special events have independent rotation records and do not affect
    regular Sunday team eligibility.
-   The earlier agreed monthly restriction can be overridden by TD/Admin
    in exceptional staffing situations. The system must record the
    override and its reason.

### 2.5 Same-day multiple-service restriction

-   Default rule: a member may be assigned to only one regular Sunday
    service on the same date.
-   TD or Administrator may override this restriction when necessary.
-   The system must record the affected member, services, roles, reason,
    approving/performing user, and timestamp.
-   Role qualification and availability checks should still be
    performed. If either is overridden, that exception must be
    explicitly recorded.

### 2.6 Member availability

Members can submit availability separately for each of the five Sunday
services.

Availability must support: - Monthly submission for multiple upcoming
Sundays. - Weekly updates for an individual Sunday. - A status such as
Available, Unavailable, or Unknown/Not Submitted. - TD/Admin correction
or override when a member communicates availability outside the
portal. - An audit history of changes, including the previous value, new
value, person making the change, timestamp, and optional reason/remarks.

The recommendation engine should use the latest applicable availability
record. A missing submission must not silently be treated as Available.

### 2.7 Member profile and role assignments

The confirmed member profile information is:

  -----------------------------------------------------------------------
  Field                               Requirement
  ----------------------------------- -----------------------------------
  Full name                           Required

  Email address                       Required; intended for account
                                      access and notifications

  Contact number                      Required

  Primary service commitment          Required; one of the five Sunday
                                      teams

  Current ministry roles              One or more roles assigned by
                                      TD/Admin

  Date joined                         Optional
  -----------------------------------------------------------------------

A role assigned to a member automatically means the member is considered
qualified for that role. There is no separate Qualified/Not Qualified
field or Beginner/Intermediate/Advanced level in the current design.

TD/Admin can add or remove a member's role assignments as their training
or responsibilities change. The recommendation engine may only recommend
a member for a position included in their current role assignments.

### 2.8 Accounts and access control

The system will use three roles:

**Administrator** - Full system access. - Manage user accounts and
permissions. - Add, edit, and deactivate members. - Manage member role
assignments and primary service commitments. - Manage regular services
and special events. - View and manage schedules, attendance, reports,
and system settings.

**Technical Director (TD)** - Manage ministry members and role
assignments. - Review and manage availability. - Generate and regenerate
recommendations. - Modify, approve, and publish schedules. - Perform
authorized rotation, availability, and cross-service overrides. - Submit
Sunday service records and confirm attendance. - View and export
operational reports.

**Ministry Member** - View and update permitted personal profile
information. - Submit monthly and weekly availability. - View personal
upcoming assignments and service history. - Submit schedule-change
requests. - Receive relevant notifications.

Members must only be able to access their own private profile,
availability, assignments, and history. They must not be able to manage
other members or alter schedules.

**Account provisioning decision:** Hybrid registration. - Administrator
creates TD accounts. - Ministry Members can self-register. - A
self-registered member account remains pending until approved by an
authorized approver. - The first Administrator account must be
established during initial system setup.

### 2.9 Recommendation and schedule generation

The system will support hybrid generation:

-   UiPath automatically prepares recommendations on a proposed weekly
    schedule (Monday was discussed as a possible run day, but the exact
    schedule is not yet confirmed).
-   TD/Admin can manually generate or regenerate recommendations at any
    time.
-   Recommendations must be generated across all six positions for a
    service together, not independently, to prevent assigning the same
    person to multiple roles within the same service.
-   The recommendation process should consider:
    1.  Active member/account status.
    2.  Role assignment matching the required position.
    3.  Latest availability for the specific service and date.
    4.  Primary service commitment.
    5.  Monthly actual-service history for that service team.
    6.  Existing assignments on the same Sunday.
    7.  Any explicitly authorized override.
-   The system should prioritize members committed to the service team,
    while allowing eligible members from other teams when needed.
-   Recommendation generation does not count as actual service and must
    not update attendance history.

TD/Admin reviews the recommendations and may modify, approve, or reject
them. Regeneration should preserve already approved assignments unless
the user explicitly chooses to replace them.

### 2.10 Schedule approval and publication

Approval and publication are separate actions.

1.  Generate recommendations.
2.  TD/Admin reviews and modifies the proposed assignments.
3.  TD/Admin approves the schedule.
4.  TD/Admin separately selects **Publish Schedule**.
5.  Published assignments become visible to assigned members and trigger
    the appropriate notifications.

If an approved schedule is changed before publication, the revised
schedule must be reviewed and approved again. Changes to a published
schedule must be recorded and communicated to affected members.

### 2.11 Schedule change requests

A hybrid schedule-change process is required:

-   Members can submit a change request when they become unavailable or
    need an adjustment.
-   TD/Admin can directly edit a published schedule when needed.
-   Member requests have at least Pending, Approved, and Rejected
    states.
-   A replacement must be recorded against the original assignment.
-   The system must retain the original assignment and the replacement
    history rather than silently overwriting the record.
-   Affected members should receive an update notification after an
    approved change is applied.

### 2.12 Attendance confirmation

TD/Admin can confirm attendance individually or in bulk, and
confirmation can happen flexibly after each service or later.

For each planned assignment, the attendance workflow must support: -
**Served** - **Absent** - **Replaced**

When a member is replaced: - The originally assigned member remains
associated with the planned assignment and is recorded as not having
served (normally Absent, subject to the final attendance policy). - The
replacement member is recorded as the actual person who served. - The
actual person who served receives the rotation-history credit for the
service team. - The replacement, role, reason, and audit details are
retained.

Attendance confirmation should be possible after each service or later.
The dashboard should identify services with attendance still awaiting
confirmation and remind TD/Admin as configured.

Only actual attendance marked Served counts toward regular service
rotation history. Attendance corrections must be auditable.

### 2.13 Dashboard, notifications, and reporting

The dashboard should provide a ministry-wide operational overview.

**Dashboard information** - Active member count. - Members who have
served and have not yet served in each service team's current monthly
rotation. - Number of Sunday services completed. - Upcoming service
schedules and their approval/publication status. - Availability
submissions and missing/unknown availability. - Recommendations awaiting
review. - Attendance confirmations pending. - Served, Absent, and
Replaced attendance status. - Member and role-assignment overview. -
Rotation analytics and override history. - UiPath automation execution
status and failures.

**Reports and analytics** - Monthly and yearly service reports. - Actual
service count per member, separated by service team. - Service history
by role. - Most and least frequently serving members, with clear
reporting period and team context. - Cross-service assignments and
override history. - Special-event assignments and attendance, reported
separately. - Export monthly reports to Excel and PDF.

**Dashboard notifications** - Pending availability submissions. -
Upcoming schedules awaiting approval. - Approved schedules not yet
published. - Attendance awaiting confirmation. - Members who have
already served in a team's monthly rotation. - UiPath automation success
or failure.

**Email notifications** - Availability reminders to members. - Published
assignment notifications to members. - Schedule-ready-for-approval
notifications to TD. - Attendance confirmation reminders to TD. -
Monthly rotation reports to TD/Admin.

Email should only be sent after the corresponding application/database
operation succeeds. Notification delivery status and failures should be
logged. Discord/Telegram notifications are not part of the initial
confirmed scope.

------------------------------------------------------------------------

## 3. Planned Functional Modules

The following modules organize the confirmed features into implementable
parts.

### 3.1 Authentication and Account Management

-   Login and logout.
-   Role-based authorization for Administrator, TD, and Member.
-   Administrator-created TD accounts.
-   Ministry Member self-registration.
-   Pending registration approval.
-   Account activation/deactivation.
-   Password reset and account recovery (exact method to be confirmed).
-   First Administrator setup.
-   Account and permission audit records.

### 3.2 Member Management

-   Create, view, update, and deactivate member profiles.
-   Store full name, email, contact number, primary service commitment,
    assigned ministry roles, and optional date joined.
-   Assign multiple ministry roles.
-   Change primary service commitment.
-   View each member's availability, planned assignments, and actual
    service history according to permission.
-   Retain history when a member becomes inactive.

### 3.3 Service Team and Role Configuration

-   Configure the five regular Sunday teams.
-   Configure the six required ministry positions.
-   Associate recurring service times with the correct team.
-   Maintain member-to-role assignments.
-   Prevent deletion or modification of roles that are referenced by
    historical records without a safe archival strategy.
-   Allow future configuration if ministry roles or service times
    change.

### 3.4 Availability Management

-   Monthly availability submission across upcoming Sundays and
    services.
-   Weekly availability updates.
-   Per-service availability status.
-   TD/Admin manual availability correction.
-   Availability change audit trail.
-   Dashboard view of missing, submitted, and changed availability.

### 3.5 Sunday Schedule Management

-   Generate five recurring Sunday service instances for each applicable
    Sunday.
-   Create a schedule for each service date.
-   Generate six-role recommendations for each service.
-   Review and edit proposed assignments.
-   Approve schedules.
-   Publish schedules separately from approval.
-   Regenerate recommendations while protecting approved assignments
    unless replacement is explicitly requested.
-   View schedule status and history.

### 3.6 Special Event Management

-   Create events on weekdays or other dates.
-   Set event name, date, start/end time, description, and other agreed
    event details.
-   Create event-specific role requirements and assignments.
-   Record event attendance.
-   Maintain independent event rotation/history.
-   Keep event attendance separate from regular Sunday service
    eligibility.

### 3.7 Rotation and Recommendation Engine

-   Calculate monthly service counts independently for each regular
    Sunday team.
-   Use actual attendance, not planned schedules, as the source for
    rotation eligibility.
-   Prioritize members whose primary commitment matches the service.
-   Consider role assignments, availability, active status, monthly
    history, and same-day assignments.
-   Support controlled overrides with reasons.
-   Generate assignments jointly across all required roles to avoid
    duplicate people within one service.
-   Provide a clear explanation of why a candidate is eligible or
    excluded, where practical.

### 3.8 Schedule Change and Replacement Management

-   Member schedule-change request submission.
-   TD/Admin request review and decision.
-   Direct TD/Admin schedule editing.
-   Replacement assignment workflow.
-   Preserve original and replacement records.
-   Notify affected members after changes.

### 3.9 Attendance Management

-   Individual attendance confirmation.
-   Bulk attendance confirmation.
-   Served, Absent, and Replaced statuses.
-   Record actual person who served.
-   Record attendance confirmer and confirmation timestamp.
-   Support later corrections with audit history.
-   Update rotation history only from confirmed actual service.

### 3.10 Dashboard and Reports

-   Summary dashboard.
-   Service-team rotation overview.
-   Upcoming schedules.
-   Availability and attendance monitoring.
-   Member and role overview.
-   Monthly/yearly reports.
-   Special-event reports.
-   Override and audit reports.
-   Excel/PDF export.

### 3.11 Notifications

-   In-app/dashboard notifications.
-   Email notifications.
-   Notification history and delivery status.
-   Retry or error handling for failed email delivery.

### 3.12 Audit and System Administration

-   Audit sensitive changes to member data, roles, availability,
    schedules, overrides, attendance, and account access.
-   Record actor, action, target record, timestamp, and relevant
    before/after values.
-   Configure service schedules and system-level settings.
-   View UiPath execution logs and integration errors.

------------------------------------------------------------------------

## 4. Proposed Technology Stack

**Important:** The stack below is a recommended starting proposal, not a
final user-confirmed selection. It should be validated against the
user's UiPath access, preferred programming language, hosting
requirements, and project timeline.

  -----------------------------------------------------------------------
  Layer                   Proposed technology     Purpose
  ----------------------- ----------------------- -----------------------
  Frontend                React + TypeScript      Web dashboard and
                                                  member portal

  UI styling              Tailwind CSS            Responsive interface
                                                  and reusable styling

  Backend/API             Python + FastAPI        Business logic and REST
                                                  API for the web app and
                                                  UiPath

  Database                PostgreSQL              Relational storage for
                                                  members, services,
                                                  schedules,
                                                  availability,
                                                  attendance, and audit
                                                  records

  Database client         DBeaver                 Database administration
                                                  and query development

  RPA                     UiPath Studio           Build and test
                                                  automation workflows

  RPA orchestration       UiPath Orchestrator, if Schedule, monitor, and
                          available/appropriate   manage unattended
                                                  automations

  API communication       REST/JSON over HTTPS    Reliable communication
                                                  between web application
                                                  and UiPath

  Email                   SMTP or an approved     Member and TD
                          email provider          notifications

  Version control         Git + GitHub            Source control,
                                                  collaboration, and
                                                  project history

  API testing             Postman                 Test backend endpoints
                                                  and UiPath integration

  Diagramming             dbdiagram.io / Mermaid  ERD, process flows, and
                                                  architecture diagrams

  Deployment              To be selected          Host frontend, backend,
                                                  and database based on
                                                  budget and access needs
  -----------------------------------------------------------------------

### 4.1 Recommended responsibility split

**Web application and backend** - Own user interaction, member
management, availability submission, scheduling screens, approval,
publication, attendance confirmation, and reporting views. - Enforce
authentication, role-based authorization, validation, and core business
rules. - Store all authoritative application records in PostgreSQL. -
Expose documented API endpoints for UiPath.

**UiPath** - Run scheduled recommendation-preparation workflows. -
Process queued or requested automation jobs. - Validate and process
submitted service/attendance data where automation adds value. - Send or
coordinate notifications where selected. - Generate and distribute
periodic reports. - Record automation run status and errors. - Retry
recoverable failures without duplicating records.

**PostgreSQL** - Remain the system of record. - Store operational data
and audit history. - Avoid relying on local Excel files as the
authoritative database.

### 4.2 RPA integration design principles

-   UiPath should communicate with the backend through authenticated
    APIs rather than directly editing database tables as its normal
    integration method.
-   The backend should validate and persist a request before an
    automation job is processed, so a temporary UiPath failure does not
    lose the user's submission.
-   Use unique request/job identifiers and idempotent processing to
    prevent duplicate attendance, assignments, notifications, or reports
    when a workflow is retried.
-   Maintain job statuses such as Pending, Processing, Completed, and
    Failed, with error details and timestamps.
-   Include retry handling and a way for an authorized user to review or
    reprocess failed jobs.
-   Keep business-rule enforcement in the backend where possible, rather
    than duplicating conflicting rules in multiple UiPath workflows.

------------------------------------------------------------------------

## 5. Proposed UiPath Automation Workflows

These workflows are a proposed decomposition of the confirmed business
processes. Their exact triggers and whether each will be attended or
unattended remain to be decided.

  ----------------------------------------------------------------------------
  Workflow ID       Workflow              Proposed trigger   Main
                                                             responsibility
  ----------------- --------------------- ------------------ -----------------
  RPA-01            Weekly Recommendation Scheduled weekly   Prepare
                    Preparation           run                recommendations
                                                             for the upcoming
                                                             Sunday services

  RPA-02            Manual Recommendation TD/Admin request   Generate or
                    Request                                  regenerate
                                                             recommendations
                                                             on demand

  RPA-03            Schedule Publication  Schedule published Notify assigned
                    Notifications         event              members and
                                                             record delivery
                                                             status

  RPA-04            Availability Reminder Configured         Remind members
                                          schedule           with missing
                                                             availability
                                                             submissions

  RPA-05            Attendance Follow-up  Configured         Remind TD/Admin
                                          schedule / pending about unconfirmed
                                          records            attendance

  RPA-06            Attendance/Rotation   Attendance         Ensure actual
                    Synchronization       confirmed          service history
                                                             is updated
                                                             reliably

  RPA-07            Monthly/Yearly Report Scheduled          Generate
                    Generation            reporting period   Excel/PDF reports
                                          or manual request  

  RPA-08            Member Registration   Member             Perform any
                    Synchronization       approved/created   required account
                                                             or record
                                                             synchronization

  RPA-09            Automation Error      Job failure        Log failures,
                    Handling                                 notify authorized
                                                             users, and
                                                             support safe
                                                             retry
  ----------------------------------------------------------------------------

### 5.1 Workflow design notes

-   Weekly automatic recommendation preparation was discussed for
    Monday, but the exact day/time and target Sunday window need
    confirmation.
-   Manual generation should be available from the dashboard through a
    backend job request.
-   Attendance synchronization must use confirmed actual attendance and
    must be safe to retry.
-   Monthly reports should use actual attendance records and separate
    regular Sunday teams from special events.
-   UiPath should not be the only place where business decisions or
    records exist; the web application/backend and PostgreSQL remain
    authoritative.

------------------------------------------------------------------------

## 6. High-Level Data Model --- Initial Entity Candidates

This is an initial logical data-model outline, not a finalized ERD or
database schema. Attributes, constraints, cardinalities, and
normalization still need detailed design.

  -----------------------------------------------------------------------
  Entity candidate                    Purpose
  ----------------------------------- -----------------------------------
  Users                               Login identity,
                                      credentials/authentication
                                      reference, account status

  Roles / Permissions                 Administrator, TD, Member access
                                      control

  Members                             Ministry member profile

  Service Teams                       The five regular Sunday service
                                      teams

  Ministry Positions                  Technical Director, Front-Assist,
                                      Mac Operator, Camera 1, Camera 2,
                                      Camera Director

  Member Positions                    Many-to-many relationship between
                                      members and assigned ministry
                                      positions

  Member Service Commitments          Primary committed service team and
                                      its history if changes must be
                                      tracked

  Service Definitions                 Recurring service configuration,
                                      such as service time and team

  Service Instances                   A specific dated occurrence of a
                                      Sunday service

  Events                              Special event details

  Event Service Instances             Specific scheduled occurrence of an
                                      event, if recurring events are
                                      later required

  Availability                        Member availability for a specific
                                      date and service

  Availability Audit                  Previous/new availability values
                                      and who changed them

  Schedules                           Schedule header and workflow status

  Planned Assignments                 Member planned for a position in a
                                      service/event

  Assignment Change Requests          Member requests to change or
                                      relinquish an assignment

  Assignment Replacements             Original assignment and replacement
                                      member details

  Attendance Records                  Actual attendance and actual person
                                      who served

  Rotation Overrides                  Exceptions to rotation restrictions
                                      and their reasons

  Assignment Overrides                Cross-service and same-day
                                      multiple-service exceptions

  Notifications                       In-app/email notification records
                                      and delivery status

  Automation Jobs                     UiPath job requests, statuses,
                                      retry identifiers, and results

  Audit Logs                          Security-sensitive and operational
                                      change history
  -----------------------------------------------------------------------

### 6.1 Key modeling distinction

The database design must keep these concepts separate:

-   **Primary service commitment:** The team a member normally commits
    to.
-   **Role assignment:** The ministry positions the member is authorized
    to perform.
-   **Availability:** Whether the member can serve at a particular
    service/date.
-   **Planned assignment:** Who was scheduled to serve.
-   **Actual attendance:** Who really served.
-   **Rotation history:** Derived from actual service records for the
    applicable team/month.
-   **Override:** An authorized exception with a reason and audit trail.

Do not store a planned assignment as if it were proof that the member
served.

------------------------------------------------------------------------

## 7. Proposed Core Business Processes

### 7.1 Member onboarding

1.  Ministry Member submits self-registration, or Administrator creates
    a member/TD account.
2.  Self-registration is marked Pending.
3.  Authorized approver reviews the registration.
4.  Upon approval, the member account becomes active.
5.  TD/Admin assigns the member's primary service commitment and
    ministry roles.
6.  Member can submit availability and access permitted portal
    functions.

### 7.2 Availability submission

1.  Member opens availability.
2.  Member selects a month or a specific Sunday.
3.  Member submits availability separately for each service.
4.  Backend validates and stores the latest availability.
5.  TD/Admin can correct availability if the member communicates a
    change outside the portal.
6.  The system retains the change history.

### 7.3 Weekly schedule preparation

1.  A scheduled UiPath workflow or TD/Admin manual action requests
    recommendation generation.
2.  Backend loads active members, role assignments, availability,
    primary commitments, rotation history, and existing assignments.
3.  Recommendation logic evaluates candidates across all six roles for
    each service.
4.  Recommendations are stored as proposed/planned assignments.
5.  TD/Admin reviews, modifies, and approves.
6.  TD/Admin separately publishes the schedule.
7.  Members receive dashboard and email notifications.

### 7.4 Special event scheduling

1.  TD/Admin creates a special event with date/time and event details.
2.  TD/Admin defines the positions/roles required for the event.
3.  The system identifies eligible members using event-specific rules to
    be finalized.
4.  TD/Admin assigns, reviews, approves, and publishes the event
    schedule.
5.  Event attendance is confirmed separately.
6.  Event history does not affect regular Sunday rotation eligibility.

### 7.5 Attendance and rotation update

1.  TD/Admin opens the service/event attendance record.
2.  TD/Admin confirms attendance individually or in bulk.
3.  For each planned assignment, mark Served, Absent, or Replaced.
4.  If Replaced, identify the actual replacement who served.
5.  Backend validates and saves actual attendance.
6.  Actual service history is updated idempotently.
7.  Dashboard analytics and reports reflect the confirmed records.
8.  Corrections are recorded in the audit history.

------------------------------------------------------------------------

## 8. Non-Functional Requirements to Design For

These are recommended engineering requirements; measurable targets
should be confirmed during implementation planning.

### Security and privacy

-   Enforce role-based access control on the backend, not only by hiding
    frontend controls.
-   Protect passwords using a suitable password-hashing mechanism or use
    a trusted identity provider.
-   Use HTTPS in deployed environments.
-   Validate and sanitize user input.
-   Restrict members to their own personal information and records.
-   Protect contact details and other personal information from
    unauthorized access.
-   Log sensitive administrative actions without recording passwords or
    secrets.

### Reliability and data integrity

-   Use database transactions for multi-record changes.
-   Enforce foreign keys, unique constraints, and appropriate check
    constraints.
-   Make automation processing idempotent.
-   Retain original assignment and attendance history when changes
    occur.
-   Provide safe retry and failure visibility for UiPath jobs.
-   Back up the database and define a recovery procedure.

### Usability and accessibility

-   Provide responsive pages for desktop and mobile use.
-   Make service/team/date context clear in schedule and attendance
    screens.
-   Show why a recommendation is eligible or excluded where practical.
-   Make pending approvals, unpublished schedules, missing availability,
    and unconfirmed attendance easy to identify.

### Maintainability and testability

-   Separate frontend, backend, database, and RPA responsibilities.
-   Use Git branches/commits and environment configuration.
-   Document API endpoints and UiPath workflows.
-   Test business rules, access controls, scheduling edge cases, and
    automation retry behavior.
-   Avoid hardcoding service teams, roles, and schedules where
    configuration is more appropriate.

------------------------------------------------------------------------

## 9. Suggested Implementation Phases

### Phase 1 --- Requirements and process design

-   Resolve open questions in Section 13.
-   Document use cases and acceptance criteria.
-   Draw current/future process flows.
-   Finalize business rules and system boundaries.

### Phase 2 --- Database and backend foundation

-   Design ERD and normalized relational schema.
-   Create PostgreSQL tables, constraints, and indexes.
-   Build authentication and authorization.
-   Implement member, team, role, and availability APIs.

### Phase 3 --- Core web application

-   Build Administrator/TD dashboard.
-   Build member portal.
-   Implement member management and role assignments.
-   Implement monthly and weekly availability submission.

### Phase 4 --- Scheduling and rotation engine

-   Implement recurring Sunday service instances.
-   Implement recommendation logic across six roles.
-   Implement team-specific monthly rotation.
-   Implement cross-service and same-day overrides.
-   Implement schedule review, approval, and publication.

### Phase 5 --- Special events and schedule changes

-   Implement event creation and independent event records.
-   Implement member change requests and TD/Admin direct edits.
-   Implement replacement tracking.

### Phase 6 --- Attendance and reporting

-   Implement individual and bulk attendance confirmation.
-   Update actual service history reliably.
-   Build dashboards and monthly/yearly reports.
-   Add Excel/PDF export.

### Phase 7 --- UiPath integration

-   Connect UiPath to documented backend APIs.
-   Implement scheduled and on-demand workflows.
-   Add notification, report, and synchronization automations.
-   Add retries, job logs, and duplicate-processing protection.

### Phase 8 --- Testing and deployment

-   Perform unit, integration, security, and user-acceptance testing.
-   Test missing availability, insufficient qualified members, duplicate
    assignments, overrides, replacements, and automation failures.
-   Deploy frontend, backend, and database.
-   Configure UiPath execution environment and monitoring.
-   Prepare user documentation and demonstration scenarios.

------------------------------------------------------------------------

## 10. Important Edge Cases to Test

-   A service does not have enough qualified and available members to
    fill all six positions.
-   A member has not submitted availability.
-   A member changes availability after recommendations have been
    generated.
-   A member becomes unavailable after schedule publication.
-   A member is assigned outside their primary service team.
-   A member is assigned to multiple Sunday services through an
    override.
-   A member has already served in the same team's monthly rotation.
-   TD/Admin overrides a monthly rotation restriction.
-   A member is removed from a role after being assigned to an upcoming
    schedule.
-   A member becomes inactive while having future assignments.
-   A replacement member is already assigned to another service at the
    same time.
-   Attendance is submitted twice or a UiPath job is retried.
-   Attendance is corrected after rotation reports have been generated.
-   A schedule is approved but not published.
-   Email delivery fails after a schedule has been successfully
    published.
-   A special event occurs on a weekday and must not affect Sunday
    rotation eligibility.
-   A recurring Sunday service is cancelled or its time changes for a
    particular date.

------------------------------------------------------------------------

## 11. Initial Acceptance Criteria

The system should not be considered functionally complete until the
following can be demonstrated:

1.  An Administrator can create TD accounts and approve member
    self-registrations.
2.  TD/Admin can create and update member profiles, primary service
    commitments, and multiple role assignments.
3.  Members can submit monthly and weekly availability for each Sunday
    service.
4.  TD/Admin can correct availability and the system retains an audit
    trail.
5.  The system can create the five Sunday service instances for a
    selected Sunday.
6.  The recommendation engine can fill six distinct roles without
    assigning one member to multiple roles within the same service.
7.  Recommendations account for role assignments, availability, primary
    commitment, monthly rotation history, and same-day assignment
    restrictions.
8.  TD/Admin can record authorized overrides with reasons.
9.  TD/Admin can approve a schedule and publish it as a separate action.
10. Members can view their published assignments.
11. Members can submit schedule-change requests and TD/Admin can
    approve/reject them.
12. TD/Admin can directly modify published assignments and record
    replacements.
13. TD/Admin can confirm attendance individually and in bulk.
14. Only actual members marked Served are credited with service history.
15. Each regular Sunday service has its own monthly rotation history.
16. Special events have independent schedules, attendance, and rotation
    history.
17. Dashboard and reports reflect actual attendance and distinguish
    planned from actual service.
18. UiPath can process API-based jobs, log results, and safely retry
    without creating duplicates.

------------------------------------------------------------------------

## 12. Current Design Decisions at a Glance

  -----------------------------------------------------------------------
  Topic                               Confirmed decision
  ----------------------------------- -----------------------------------
  User roles                          Administrator, TD, Member

  Account provisioning                TD accounts created by Admin;
                                      members self-register and await
                                      approval

  Sunday services                     Five recurring services: 9AM, 11AM,
                                      1PM, 3PM, 5PM

  Special events                      TD/Admin can create events on any
                                      date, including weekdays

  Required Sunday roles               Six specified ministry positions

  Member service commitment           One primary committed Sunday
                                      service team

  Cross-service membership/assignment Members may help other teams;
                                      TD/Admin can override

  Rotation                            Separate monthly rotation per
                                      regular Sunday team

  Special-event rotation              Independent from Sunday rotations

  Availability                        Monthly and weekly, separately for
                                      each service

  Availability override               TD/Admin can correct member
                                      availability

  Member roles                        Assigned roles indicate
                                      qualification; multiple roles
                                      allowed

  Multiple services same Sunday       One by default; TD/Admin override
                                      allowed

  Recommendation generation           Hybrid: scheduled UiPath
                                      preparation and manual generation

  Recommendation approval             TD/Admin reviews and approves

  Publication                         Separate action after approval

  Schedule changes                    Member requests plus direct
                                      TD/Admin edits

  Attendance                          Individual and bulk confirmation

  Attendance timing                   Flexible after each service or
                                      later

  Rotation credit                     Actual Served attendance only

  Notifications                       Dashboard and email

  Reports                             Monthly/yearly analytics and
                                      Excel/PDF export

  RPA approach                        UiPath integrated through backend
                                      APIs

  Proposed stack                      React, TypeScript, Tailwind CSS,
                                      Python/FastAPI, PostgreSQL, UiPath,
                                      Git/GitHub; subject to confirmation
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## 13. Questions Requiring Further Clarification

These questions are intentionally left open. They should be answered
before finalizing the SRS, ERD, API contracts, and implementation
backlog.

### A. Scheduling and service rules

1.  **Service duration and overlap:** Are the listed times the start
    times only? What are the expected end times, and can one service
    overlap with another?
2.  **Recurring schedule exceptions:** Should all five Sunday services
    be generated automatically for every Sunday, or should TD/Admin
    confirm which services will occur on a particular date (for example,
    when a service is cancelled)?
3.  **Special-event roles:** Must special events use the same six
    ministry positions, or should TD/Admin be able to define a custom
    list of required roles for each event?
4.  **Special-event eligibility:** Should special events have no monthly
    restriction at all, or should each event have its own event-specific
    rotation rule to avoid repeatedly assigning the same people to
    multiple special events?
5.  **Cross-service override scope:** When a member from another team
    serves a service, should that count against the destination team's
    monthly rotation only, the member's primary team's rotation too, or
    both? The current working interpretation is destination team only.
6.  **Rotation reset and period:** Confirm that the rotation resets on
    the first day of each calendar month, based on the service date and
    actual attendance.

### B. Member and availability rules

7.  **Member role changes:** If a role is removed from a member after
    they have already been scheduled, should the system keep the
    existing assignment but flag it for review, or automatically
    invalidate it?
8.  **Primary service changes:** Can a member change their primary
    service commitment at any time, and should the change take effect
    immediately or from a selected future date?
9.  **Availability deadline:** What day/time should monthly availability
    be submitted by, and what is the weekly update deadline?
10. **Availability statuses:** Is Available / Unavailable / Unknown
    sufficient, or do you also need Tentative/Maybe?
11. **Availability default:** Should a member's primary service be
    Unknown until they submit availability, or should the system assume
    they are available for their committed service unless they say
    otherwise?
12. **Member approval authority:** Should only Administrator approve new
    member registrations, or can TD approve them too?

### C. Scheduling and approval rules

13. **Insufficient staffing:** If the system cannot fill all six
    positions, should it produce a partial recommendation and flag
    vacant roles, or block schedule approval until all roles are filled?
14. **Recommendation priority:** Besides primary team commitment and
    monthly rotation, should the system balance service counts over a
    longer period (for example, favor members who have served less often
    over the last 3 months)?
15. **Manual assignment validation:** Should TD/Admin be allowed to
    assign a member who is unavailable or lacks the assigned role, with
    a warning and explicit override reason, or should role qualification
    never be overridable?
16. **Approval authority:** Can both TD and Administrator approve and
    publish schedules, or should publication require a specific role?
17. **Schedule lock:** After publication, should changes always be
    allowed, or should a schedule become locked within a defined period
    before the service?

### D. Attendance and replacement rules

18. **Attendance status semantics:** When someone is marked Replaced,
    should the original person's status be Replaced (rather than
    Absent), with a separate actual-attendance record for the
    replacement?
19. **Attendance deadline:** Should attendance remain open indefinitely
    until confirmed, or should it be finalized by a configurable
    deadline?
20. **Attendance correction:** Who can correct attendance after it has
    been confirmed and rotation history updated?
21. **Replacement eligibility:** Must a replacement be available and
    assigned to the required role, or can TD/Admin override either
    condition?

### E. Accounts, notifications, and reports

22. **Login method:** Should the system use email and password, Google
    sign-in, or another authentication provider?
23. **Email provider:** Is there an existing ministry email
    account/provider to use, or should the project use a
    development/testing email service initially?
24. **Notification preferences:** Can members opt out of non-essential
    emails, or are schedule and availability notifications mandatory?
25. **Report recipients:** Should monthly reports be sent only to
    TD/Admin, or also to ministry members?
26. **Profile editing:** Which profile fields may members edit
    themselves? Should primary service commitment and ministry roles
    remain TD/Admin-controlled?

### F. RPA, deployment, and project constraints

27. **UiPath execution:** Will the project run on a computer with UiPath
    Studio/Assistant manually available, or do you have access to
    Orchestrator and unattended automation?
28. **Automation schedule:** Is Monday the desired automatic
    recommendation-preparation day? If yes, at what time and for which
    upcoming Sunday?
29. **Automation responsibilities:** Which tasks must genuinely be
    automated by UiPath for the portfolio demonstration, and which
    should remain ordinary backend application functions?
30. **Hosting:** Should the system be accessible only on a local
    network/computer for the initial version, or accessible online by
    members using their own devices?
31. **Budget and licensing:** Are there limits on paid hosting, database
    services, email services, and UiPath licensing?
32. **Target delivery:** Is there a target date or preferred development
    timeframe for the first usable version?

------------------------------------------------------------------------

## 14. Recommended Next Deliverables

After the open questions are answered, the next engineering artifacts
should be produced in this order:

1.  Final Software Requirements Specification (SRS), including
    functional and non-functional requirements.
2.  User stories and acceptance criteria for Administrator, TD, and
    Member.
3.  Business process flowcharts for onboarding, availability,
    scheduling, publication, special events, and attendance.
4.  System architecture diagram showing web app, backend API,
    PostgreSQL, and UiPath.
5.  Normalized PostgreSQL ERD and data dictionary.
6.  API endpoint specification and authentication/authorization matrix.
7.  UiPath workflow diagrams, triggers, API contracts, retry strategy,
    and logging design.
8.  Implementation backlog divided into milestones.
9.  Test plan covering business rules, edge cases, security, and RPA
    reliability.

**Engineering note:** This document is a working design baseline, not
yet a final implementation specification. The unresolved questions above
should be settled before committing to the final database schema, API
design, and UiPath workflow details.
