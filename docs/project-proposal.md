# Project Proposal: Madinati – مدينتي

**Team Name:** Vertex Team
**Product Owner (contact):** nabuzaida1@smail.ucas.edu.ps
**Submission Date:** December 21, 2026
**GitHub Repository:** https://github.com/nour-abuzaida/madinati-app

## Team Members

| # | Full Name | Student ID | Scrum Role | Email | GitHub |
|---|-----------|-----------|-----------|-------|--------|
| 1 | نور خالد أحمد أبو زايده | 220222394 | Product Owner | nabuzaida1@smail.ucas.edu.ps | https://github.com/nourabuzaida |
| 2 | آلاء أحمد محمود الهوبي | 220232638 | Scrum Master | aalhobe@smail.ucas.edu.ps | https://github.com/aalhobedesign |
| 3 | نور محمد كمال قنيطة | 220230817 | Developer | nqanitta@smail.ucas.edu.ps | https://github.com/nqanitta-art |
| 4 | فرح محمد رجب الحنجوري | 220230527 | Developer | felhanjoury@smail.ucas.edu.ps | https://github.com/FarahElhanjouri |

---

## 1. Project Overview

Madinati is an Android application that provides a unified platform for citizens to report and track municipal service problems across the Gaza Strip, such as water shortages, damaged roads, and waste accumulation. It enables citizens to submit reports with photos and location details, while allowing authorized municipal employees to review reports, assign tasks to field teams, and monitor their progress. Its main purpose is to improve communication between citizens and municipalities and make municipal service reporting and follow-up more organized, transparent, and accessible, with offline report storage and automatic synchronization when internet connectivity is restored.

## 2. Problem Statement

Citizens in the Gaza Strip face difficulties reporting and following up on municipal problems such as water supply interruptions, damaged roads, sewage issues, waste accumulation, and damaged public facilities.

Currently, reports may be submitted through different channels, including phone calls, direct visits, messaging applications, and existing digital services. This can make it difficult to collect reports in one organized system, track their status, identify repeated problems, and coordinate the response between citizens and municipal teams.

These challenges can lead to delayed responses, duplicated reports, incomplete information, difficulty identifying problem locations, and limited visibility into the progress of reported issues. The problem becomes more serious during emergencies and periods of weak or unavailable internet connectivity. Citizens may be unable to submit reports at the time they occur, while municipal teams may struggle to maintain accurate and updated records.

Madinati aims to address these challenges through a unified mobile application that supports offline report storage, automatic synchronization when connectivity returns, location-based reporting, and a clear workflow for managing municipal service requests.

## 3. Target Users

**Primary User Type 1: Citizens and Residents**
- Description: People living in or temporarily staying in the Gaza Strip who need to report municipal service problems.
- Goals: Submit reports easily, provide accurate locations and photos, and track report status.
- Pain Points: Unclear reporting channels, difficulty describing locations, limited follow-up information, and unstable internet connectivity.

**Primary User Type 2: Municipal Employees and Field Teams**
- Description: Authorized employees responsible for reviewing reports, assigning tasks, and carrying out field operations.
- Goals: Review incoming reports, prioritize tasks, update progress, and document completed work.
- Pain Points: Scattered reports, duplicated requests, incomplete information, and difficulty coordinating field activities.

**Secondary User Type 3: Municipal Administrators**
- Description: Authorized municipal managers responsible for monitoring service requests and team performance.
- Goals: Monitor reports, review response progress, identify recurring problems, and improve service coordination.
- Pain Points: Limited centralized visibility, difficulty tracking unresolved requests, and lack of organized operational information.

## 4. Core Features (Must-Have for MVP)

1. **User Authentication and Role-Based Access**
   - Description: Allows users to register and log in, with different permissions for citizens, field employees, and administrators.
   - User Benefit: Protects user accounts and ensures that each user accesses only the functions permitted for their role.
2. **Location-Based Service Reporting**
   - Description: Allows citizens to submit municipal reports by selecting a service category, adding a description, attaching a photo, and specifying their location.
   - User Benefit: Makes reporting easier and provides municipal teams with clearer information about the problem.
3. **Offline Report Storage**
   - Description: Saves reports and their details locally on the device when an internet connection is unavailable.
   - User Benefit: Allows citizens to prepare and save reports even in areas with weak or unavailable connectivity.
4. **Automatic Data Synchronization**
   - Description: Automatically sends saved reports to the central system when an internet connection becomes available.
   - User Benefit: Reduces the risk of losing reports and avoids requiring users to submit them again manually.
5. **Report Tracking and Status Updates**
   - Description: Allows citizens to view their submitted reports and follow status changes such as Pending, Assigned, In Progress, and Completed.
   - User Benefit: Provides transparency and helps citizens understand what is happening with their requests.
6. **Municipal Task Management**
   - Description: Allows authorized employees and administrators to review reports, assign them to field teams, and update their progress and completion details.
   - User Benefit: Organizes municipal work and creates a clear process from receiving a report to resolving it.

## 5. Additional Features (Nice-to-Have)

1. **Smart Report Prioritization** - Suggests report priorities based on severity, number of affected people, location sensitivity, and waiting time.
2. **Community Verification** - Allows residents to confirm whether a reported problem still exists or has been resolved.
3. **Municipal Dashboard and Basic Analytics** - Provides summary statistics and visual indicators for report volumes, unresolved requests, and response progress.

*These will be implemented if time permits.*

## 6. Technical Stack

| Layer | Item | Choice | Notes / Justification |
|-------|------|--------|----------------------|
| Mobile UI | UI Framework | XML Layouts + Material Design Components | Modern, responsive, user-friendly Android interface |
| Mobile Application | Programming Language | Java | Android app development and business logic |
| Local Database | Database | Room Database (SQLite) | Stores reports, drafts, pending tasks, and local data for offline functionality |
| Backend | Backend Service | Firebase | Cloud backend services without a separately developed backend server |
| Authentication | Authentication Service | Firebase Authentication | User registration, login, and account authentication |
| Central Database | Database | Cloud Firestore | Stores reports, users, municipalities, service categories, task assignments, and report statuses |
| File Storage | Storage Service | Firebase Cloud Storage | Stores report photos and other attachments |
| Location Services | Location | Google Play Services Location API | Geographic coordinates for location-based reporting |
| Maps | Map Integration | Google Maps SDK for Android | Displays report locations and municipal service areas |
| API Communication | Communication | Firebase Android SDK | Connects the app directly to Firebase services |
| Background Tasks | Task Management | WorkManager | Pending image uploads and retrying failed tasks |
| Offline Synchronization | Data Synchronization | Room + Cloud Firestore | Room for controlled local storage; Firestore offline persistence for cached cloud data |
| Backend Logic | Cloud Functions | Firebase Cloud Functions (Optional) | Trusted server-side operations and automated processing when needed |
| Notifications | Push Notifications | Firebase Cloud Messaging (FCM) | Notifications about status changes and task assignments |
| Data Security | Access Control | Firebase Security Rules | Role-based and municipality-based access permissions |
| Data Visualization | Charts and Analytics | MPAndroidChart (Optional) | Basic report statistics and performance charts |
| Development Environment | IDE | Android Studio | Main environment for building and testing with Java |
| Dev Tools | Version Control | Git / GitHub | Source control, collaboration, and code review |
| Project Management | Project Management | GitHub Projects | Task organization, sprint planning, and progress |
| Testing | Testing | JUnit, Mockito, and Android UI Testing | Tests logic, data handling, and key workflows |
| CI/CD | Automation | GitHub Actions | Automates builds and tests if time permits |

## 7. System Architecture

Madinati follows a mobile-client and centralized-backend architecture. The Android application is the only user-facing product interface. Firebase provides the backend services for securely storing and synchronizing data between authorized users and municipal departments.

**Main Components:**
1. **Android Application (Java):** Provides different interfaces according to user roles (citizens, field employees, administrators).
2. **Local Database (Room):** Stores reports and related information locally to support offline operation.
3. **Firebase Authentication:** Handles user authentication and access to the application.
4. **Cloud Firestore:** Stores and synchronizes shared reports, user information, municipal data, and task records.
5. **Firebase Cloud Storage:** Stores report images and attachments.
6. **WorkManager:** Handles background tasks such as retrying failed uploads and processing pending operations.
7. **Firebase Security Rules:** Enforce access permissions and data separation between municipalities.

**Data Flow:**
- The citizen creates a report using the Android application.
- The report is saved locally in the Room database.
- If the device is online, the application sends the report to Firebase services.
- If the device is offline, the report remains stored locally until connectivity returns.
- When connectivity is restored, WorkManager helps retry sending pending reports stored in Room to Cloud Firestore.
- After successful synchronization, the local report status is updated to reflect that it has been uploaded.
- Report images are uploaded separately to Firebase Cloud Storage.
- Authorized municipal employees can review reports and assign tasks to field teams.
- Field employees update task statuses through the application.
- Updated information becomes available to authorized users through Firestore synchronization.

**Architecture Diagram:**

![Madinati Architecture Diagram](architecture.png)

**Important Scope Note:** The application is designed to support multiple municipalities across the Gaza Strip through separated data and access permissions. Each municipality manages its own reports, employees, and tasks, and users can access only the data permitted for their role and municipality. For the semester MVP, the team will implement and demonstrate the main workflow using a limited test environment with selected municipal data. Full deployment across all municipalities in the Gaza Strip is a future expansion, not a promise of the semester deliverable.

## 8. Project Timeline

| Sprint | Weeks | Planned Focus / Features |
|--------|-------|--------------------------|
| Sprint 1 | 3 – 4 | Project setup, GitHub repository, requirements analysis, system planning, UI/UX design (wireframes and screen layouts), database design, Android project structure, Firebase setup, and user authentication |
| Sprint 2 | 5 – 6 | Main application interfaces, user roles and permissions, citizen home screen, municipal service categories, and basic report submission |
| Sprint 3 | 7 – 8 | Location-based reporting, photo attachment, Room local database, offline report storage, and report validation |
| Sprint 4 | 9 – 10 | Cloud Firestore integration, Firebase Storage, automatic synchronization, report tracking, status updates, and push notifications |
| Sprint 5 | 11 – 12 | Municipal employee interface, report review, task assignment, field progress updates, basic administrative functions, and additional features if time permits |
| Sprint 6 | 13 – 14 | Final testing and presentation prep |

## 9. Success Criteria

The project will be considered successful if:
- [ ] All core features are implemented and working
- [ ] Users can complete primary workflows without errors
- [ ] Code is well-documented and maintainable
- [ ] Test coverage is at least 70%
- [ ] Application is responsive and user-friendly
- [ ] Security best practices are followed
- [ ] Project-specific: Citizens can create and save reports without an internet connection
- [ ] Project-specific: Pending reports are synchronized successfully when internet connectivity returns, without creating duplicate reports
- [ ] Project-specific: Authorized municipal employees can review, assign, and update reports, and citizens can view the latest synchronized status

## 10. Risks and Mitigation

| # | Risk | Likelihood | Impact | Mitigation Plan |
|---|------|-----------|--------|-----------------|
| 1 | Limited internet connectivity may affect testing and synchronization | H | H | Implement offline storage from the beginning, test synchronization under different network conditions, and use simulated connectivity interruptions during development |
| 2 | The team may have limited experience with Firebase, Room, or offline data synchronization | M | H | Divide technical learning between team members, build small prototypes early, and use official documentation and tutorials |
| 3 | The project scope may become too large for the semester | M | H | Prioritize the six core features, postpone optional features, and review the backlog at the beginning of every sprint |
| 4 | Data synchronization may cause duplicate or conflicting reports | H | H | Assign a unique and stable identifier to each report, reuse it during synchronization attempts to prevent duplicate records, and define clear conflict-resolution rules for updates. Enforce user and municipality access permissions through Firebase Security Rules |

## 11. Team Roles and Responsibilities

| Member Name | Role / Primary Focus | Main Responsibilities |
|-------------|---------------------|----------------------|
| Nour Kh. A. AbuZayda | Product Owner | Manages product backlog, defines priorities, accepts completed work |
| Alaa A. M. Alhobe | Scrum Master | Facilitates Scrum ceremonies, removes blockers, tracks progress |
| Farah M. R. El-hanjoury | Developer – Android and UI | Contributes to Android development using Java and XML, implements application screens, integrates local storage, and supports UI testing |
| Nour M. K. Qanitta | Developer – Firebase and Database | Contributes to Firebase integration, Cloud Firestore database structure, synchronization logic, access control, and backend-related testing |

*All members contribute to all areas; these are primary focuses.*

## 12. Deliverables

- Working Android Application
- Source code on GitHub
- Documentation
- Test Documentation and Results
- Presentation slides
- Demo video

---

**Approved by Team:**
- نور خالد أحمد أبو زايده - November 25, 2026
- آلاء أحمد محمود الهوبي - November 25, 2026
- نور محمد كمال قنيطة - November 25, 2026
- فرح محمد رجب الحنجوري - November 25, 2026

**Instructor Approval:** ________________ Date: _______
