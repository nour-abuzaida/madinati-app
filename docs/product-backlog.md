# # Product Backlog & User Stories - Madinati
**Team Name:** Vertex Team
**Team Members:**
- Noor Abu Zaida (Product Owner)
- Alaa Al-Hobe (Scrum Master)
- Farah El-Hanjouri (Developer)
- Noor Qanitta (Developer)

## User Types
**1. Citizen (Primary)** - Resident who reports municipal problems (water, roads, waste) and follows their status.
**2. Municipal Employee / Field Team (Primary)** - Reviews reports, is assigned tasks, updates progress.
**3. Municipal Administrator (Secondary)** - Monitors reports and response progress.

## Backlog Summary
- Total User Stories: 18
- Must-Have: 12
- Should-Have: 3
- Nice-to-Have: 3

> Points are initial estimates (Fibonacci). The team must confirm them with Planning Poker in Sprint Planning.

---

# Must-Have Stories (Priority 1)

## Story #1: Citizen Registration [5 points] - Sprint 1
**As a** citizen
**I want to** create an account
**So that** I can submit and follow my own reports

**Labels:** enhancement, must-have, sprint-1, area: backend
**Acceptance Criteria:**
1. Given I'm on the registration screen
   When I enter valid details (name, email, password of 8+ characters)
   Then my account is created and I see a confirmation message
2. Given I'm on the registration screen
   When I enter a password shorter than 8 characters
   Then I see "Password must be at least 8 characters" and the form is not submitted
3. Given I'm on the registration screen
   When I enter an email that is already registered
   Then I see "An account with this email already exists"
4. Given I leave a required field empty
   When I press Register
   Then I see an error next to the empty field

**Dependencies:** Firebase project set up

---

## Story #2: User Login [3 points] - Sprint 1
**As a** registered user
**I want to** log in with my email and password
**So that** I can access my account securely

**Labels:** enhancement, must-have, sprint-1, area: backend
**Acceptance Criteria:**
1. Given I have an account
   When I enter correct credentials
   Then I am logged in and taken to my home screen
2. Given I'm on the login screen
   When I enter wrong credentials
   Then I see "Incorrect email or password"
3. Given I was logged in earlier
   When I reopen the app
   Then I stay logged in until I log out

**Dependencies:** Story #1

---

## Story #3: Role-Based Access [5 points] - Sprint 2
**As a** municipal administrator
**I want** each user to see only the screens allowed for their role
**So that** citizens cannot access employee functions

**Labels:** enhancement, must-have, sprint-2, area: backend
**Acceptance Criteria:**
1. Given I log in as a citizen
   Then I see the citizen home screen only
2. Given I log in as a field employee
   Then I see the employee task screen only
3. Given I log in as an administrator
   Then I see the administrator screen
4. Given I am a citizen
   When I try to open an employee-only screen
   Then access is denied

**Dependencies:** Story #2

---

## Story #4: Create a Report (Category and Description) [5 points] - Sprint 2
**As a** citizen
**I want to** choose a service category and describe the problem
**So that** the municipality understands what is wrong

**Labels:** enhancement, must-have, sprint-2, area: frontend
**Acceptance Criteria:**
1. Given I'm on the citizen home screen
   When I press "New Report"
   Then I see the list of service categories (e.g., water, roads, waste, sewage)
2. Given I selected a category
   When I enter a description and submit
   Then the report is saved
3. Given I did not select a category or description
   When I press Submit
   Then I see an error and the report is not saved
4. Given I enter a description that is too short or empty
   When I press Submit
   Then I see "Please describe the problem"

**Dependencies:** Story #2

---

## Story #5: Attach a Photo [3 points] - Sprint 3
**As a** citizen
**I want to** attach a photo to my report
**So that** the municipal team can see the problem clearly

**Labels:** enhancement, must-have, sprint-3, area: frontend
**Acceptance Criteria:**
1. Given I'm creating a report
   When I choose a photo from the camera or gallery
   Then I see a preview of the photo
2. Given I attached a photo
   When I remove it
   Then the report has no photo
3. Given I submit with a photo
   Then the photo is saved with the report

**Dependencies:** Story #4

---

## Story #6: Add Report Location [5 points] - Sprint 3
**As a** citizen
**I want to** set the location of the problem
**So that** the team can find it easily

**Labels:** enhancement, must-have, sprint-3, area: frontend
**Acceptance Criteria:**
1. Given I'm creating a report and allowed location access
   When I press "Use my location"
   Then my coordinates are attached to the report
2. Given I'm creating a report
   When I pick a point on the map
   Then that point becomes the report location
3. Given I denied location permission
   When I try to submit
   Then I am asked to choose the location manually on the map
4. Given no location is set
   When I submit
   Then I see "Please set the location" and the report is not saved

**Dependencies:** Story #4

---

## Story #7: Save Reports Offline [8 points] - Sprint 3
**As a** citizen with weak or no internet
**I want to** save my report on my phone
**So that** I don't lose it when I can't send it

**Labels:** enhancement, must-have, sprint-3, area: database
**Acceptance Criteria:**
1. Given I have no internet connection
   When I submit a report
   Then it is saved on my device with status "Pending upload"
2. Given I have saved reports on my device
   When I open "My Reports"
   Then I see them marked as not yet uploaded
3. Given I close and reopen the app
   Then my saved reports are still there
4. Given a report is saved offline
   Then it keeps a unique identifier that does not change

**Dependencies:** Stories #4, #5, #6

---

## Story #8: Automatic Synchronization [8 points] - Sprint 4
**As a** citizen
**I want** my saved reports to be sent automatically when internet returns
**So that** I don't have to submit them again

**Labels:** enhancement, must-have, sprint-4, area: backend
**Acceptance Criteria:**
1. Given I have pending reports
   When the internet connection returns
   Then they are sent automatically
2. Given a report was sent successfully
   Then its status on my device changes to "Uploaded"
3. Given the upload fails
   When connectivity is available again
   Then the app retries without losing the report
4. Given a report was already uploaded
   When synchronization runs again
   Then no duplicate report is created

**Dependencies:** Story #7

---

## Story #9: Track My Reports [5 points] - Sprint 4
**As a** citizen
**I want to** see my reports and their status
**So that** I know what is happening with my requests

**Labels:** enhancement, must-have, sprint-4, area: frontend
**Acceptance Criteria:**
1. Given I'm logged in
   When I open "My Reports"
   Then I see only my own reports
2. Given a report exists
   Then its status is one of: Pending, Assigned, In Progress, Completed
3. Given an employee changes my report status
   When I open the app with internet
   Then I see the updated status
4. Given I have no reports
   When I open "My Reports"
   Then I see "You have no reports yet"

**Dependencies:** Story #8

---

## Story #10: Review Incoming Reports [5 points] - Sprint 5
**As a** municipal employee
**I want to** see the incoming reports of my municipality
**So that** I can review and prioritize them

**Labels:** enhancement, must-have, sprint-5, area: frontend
**Acceptance Criteria:**
1. Given I'm logged in as an employee
   When I open the reports list
   Then I see reports of my municipality only
2. Given I open a report
   Then I see category, description, photo, location, and status
3. Given there are many reports
   When I filter by status or category
   Then only matching reports are shown

**Dependencies:** Stories #3, #8

---

## Story #11: Assign a Report to a Field Team [5 points] - Sprint 5
**As a** municipal employee
**I want to** assign a report to a field team
**So that** the work is organized and someone is responsible

**Labels:** enhancement, must-have, sprint-5, area: backend
**Acceptance Criteria:**
1. Given I'm viewing a Pending report
   When I assign it to a field team
   Then its status becomes "Assigned"
2. Given a report is assigned
   Then the assigned team can see it in their task list
3. Given a report is already assigned
   When I reassign it
   Then the new team replaces the old one

**Dependencies:** Story #10

---

## Story #12: Update Task Progress [5 points] - Sprint 5
**As a** field employee
**I want to** update the progress of my assigned task
**So that** the municipality and the citizen know the current state

**Labels:** enhancement, must-have, sprint-5, area: frontend
**Acceptance Criteria:**
1. Given a task is assigned to me
   When I start working
   Then I can set its status to "In Progress"
2. Given I finished the work
   When I mark it "Completed" and add completion details
   Then the status is saved
3. Given I update a task
   Then the citizen who created the report can see the new status

**Dependencies:** Story #11

---

# Should-Have Stories (Priority 2)

## Story #13: Push Notifications for Status Changes [5 points] - Sprint 4
**As a** citizen
**I want to** get a notification when my report status changes
**So that** I don't need to keep checking the app

**Labels:** enhancement, should-have, sprint-4, area: backend
**Acceptance Criteria:**
1. Given my report status changes
   Then I receive a notification
2. Given I tap the notification
   Then the report details open
3. Given a task is assigned to a field employee
   Then the employee receives a notification

**Dependencies:** Stories #9, #11

---

## Story #14: View Reports on a Map [5 points] - Sprint 5
**As a** municipal employee
**I want to** see report locations on a map
**So that** I can plan field visits and spot problem areas

**Labels:** enhancement, should-have, sprint-5, area: frontend
**Acceptance Criteria:**
1. Given I open the map screen
   Then I see markers for reports of my municipality
2. Given I tap a marker
   Then I see a summary of the report

**Dependencies:** Stories #6, #10

---

## Story #15: Monitor Unresolved Reports [5 points] - Sprint 5
**As a** municipal administrator
**I want to** see all unresolved reports and their progress
**So that** I can follow up on delays

**Labels:** enhancement, should-have, sprint-5, area: frontend
**Acceptance Criteria:**
1. Given I'm logged in as an administrator
   When I open the monitoring screen
   Then I see the number of reports per status
2. Given I choose "Unresolved"
   Then I see reports that are not Completed
3. Given I belong to one municipality
   Then I do not see other municipalities' reports

**Dependencies:** Story #10

---

# Nice-to-Have Stories (Priority 3)

## Story #16: Smart Report Prioritization [8 points]
**As a** municipal employee
**I want** the app to suggest a priority for each report
**So that** urgent problems are handled first

**Labels:** enhancement, nice-to-have
**Acceptance Criteria:**
1. Given a new report is submitted
   When the employee opens the report
   Then a suggested priority is displayed based on severity, number of affected people, location sensitivity, and waiting time

2. Given a report has a high severity level
   When the system evaluates its priority
   Then it is marked as High Priority

## Story #17: Community Verification [5 points]
**As a** resident
**I want to** confirm whether a reported problem still exists or was resolved
**So that** the municipality gets reliable information

**Labels:** enhancement, nice-to-have
**Acceptance Criteria:**
1. Given I view a nearby report
   When I confirm that the problem still exists or has been resolved
   Then my confirmation is recorded

2. Given I already confirmed a report
   When I try to confirm it again
   Then the app prevents duplicate confirmation

## Story #18: Municipal Dashboard and Basic Analytics [8 points]
**As a** municipal administrator
**I want** summary statistics and charts
**So that** I can identify recurring problems and improve service

**Labels:** enhancement, nice-to-have
**Acceptance Criteria:**
1. Given I am logged in as an administrator
   When I open the dashboard
   Then I see the total number of reports

2. Given reports have different statuses
   When I view the dashboard
   Then I see the number of reports for each status

3. Given there are unresolved reports
   When I view the dashboard
   Then I can see the number of unresolved reports and the overall response progress

---

## Icebox (Future Considerations)
- Full deployment across all municipalities in the Gaza Strip (stated as future expansion in the proposal)
