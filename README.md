# Kemetora

Open‑source appointments & scheduling platform. Design‑first and apprentice‑friendly: clear domain model, explicit workflows, and simple contribution entry points.

**Overview**
- Focuses on booking, rescheduling, and cancelling appointments for service providers and clients.
- Design-first: the architecture lives in PlantUML diagrams before implementation.
- Targets a clean, testable backend (JPA‑ready domain shapes), pluggable notifications, and straightforward APIs.

**Architecture**
- Domain boundaries:
  - Organizations & Users: organizations, roles, users, and user-role assignment.
  - Services & Scheduling: catalog of services, provider availability, time slots, and pluggable scheduling strategies.
  - Appointments: lifecycle with statuses for pending/confirmed/cancelled/completed.
  - Notifications & Audit: email/SMS channels with status tracking and audit logs.
  - Appointment Reminders: automated reminders triggered before scheduled appointments.
  - Apprentice Mode: tasks and learning progress for onboarding and gamification.
  - Domain Events & Application Services: appointment events and services orchestrating workflows.
- Domain diagrams:
  - Full model: docs/architecture/uml/domain/kemetora-domain.puml
  - Compact map: docs/architecture/uml/domain/kemetora-domain-compact.puml
- Sequence diagrams:
  - Booking: docs/architecture/uml/sequence/appointment-booking.puml
  - Cancellation: docs/architecture/uml/sequence/appointment-cancel.puml
  - Reschedule: docs/architecture/uml/sequence/appointment-reschedule.puml
  - Reminders: docs/architecture/uml/sequence/appointment-reminder.puml
  - Availability create: docs/architecture/uml/sequence/availability-create.puml
  - Availability update: docs/architecture/uml/sequence/availability-update.puml
  - Notifications (email): docs/architecture/uml/sequence/notification-email.puml
  - Notifications (sms): docs/architecture/uml/sequence/notification-sms.puml

**Working with UML**
- IDE preview
  - VS Code: “PlantUML” extension, open a .puml file and preview.
  - JetBrains IDEs: “PlantUML Integration” plugin.
- CLI rendering
  - Prerequisites: Java and Graphviz installed; PlantUML available (package manager or plantuml.jar).
  - Generate images:

    ```bash
    # Render domain diagrams
    plantuml docs/architecture/uml/domain/*.puml

    # Render sequence diagrams
    plantuml docs/architecture/uml/sequence/*.puml
    ```

**Contributing**
- Propose changes via pull request from a feature branch (e.g., feat/scheduling‑policy, fix/sequence‑typo, docs/add‑diagram).
- Diagram conventions (match existing files):
  - left to right direction
  - hide empty members
  - skinparam shadowing false
  - skinparam classAttributeIconSize 0
  - Group by package and add a short, descriptive title
- File organization:
  - Class/domain diagrams → docs/architecture/uml/domain/
  - Sequence diagrams → docs/architecture/uml/sequence/
  - Use kebab‑case filenames and keep participant names consistent across sequences (API, AppointmentService, SchedulerService, Repository, EventPublisher, NotificationService, adapters/gateways).

**Repository Structure**

```
docs/
  architecture/
    uml/
      domain/
        kemetora-domain.puml
        kemetora-domain-compact.puml
      sequence/
        appointment-booking.puml
        appointment-cancel.puml
        appointment-reschedule.puml
        appointment-reminder.puml
        availability-create.puml
        availability-update.puml
        notification-email.puml
        notification-sms.puml
```
