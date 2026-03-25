# User Testing Guide — Feature Walkthrough by Role

This guide walks through every feature of the application, organized by user role. Use this to test all functionality after setup.

---

## Demo Accounts

| Email | Password | Role |
|-------|----------|------|
| admin@medtech.com | admin123 | Admin |
| manager@medtech.com | manager123 | Manager |
| reviewer@medtech.com | reviewer123 | Reviewer |
| user@medtech.com | user123 | User |

---

## Test 1: Login & Authentication

### Steps
1. Open http://localhost:3000
2. You should be redirected to `/login`
3. Enter `admin@medtech.com` / `admin123`
4. Click Login

### Expected Result
- Redirected to `/dashboard`
- Sidebar shows user name "Ragul K V" and role "admin"
- Navigation links visible: Dashboard, Issues, Workflow Admin

### Test Token Refresh
- The access token expires in 30 minutes
- The app automatically refreshes it using the refresh token — no action needed
- To test manually: wait 30 minutes or modify `ACCESS_TOKEN_EXPIRE_MINUTES=1` in `.env`, rebuild, and observe the seamless refresh

### Test Logout
- Click Logout in the sidebar
- Should redirect to `/login`
- Trying to access `/dashboard` directly should redirect back to `/login`

---

## Test 2: Dashboard (All Roles)

### Steps
1. Login with any account
2. Navigate to Dashboard (sidebar)

### Expected Result
- **Metric cards**: Total Issues, Overdue Count, SLA Breach %, Avg Resolution Hours
- **Pie chart**: Issues grouped by status (draft, submitted, under_review, etc.)
- **Bar chart**: Issues grouped by category (compliance, safety, quality, etc.)

### What to Verify
- Numbers match the seeded data
- Charts render correctly with colored segments
- Data updates in real-time when issues change (open two browser tabs to test)

---

## Test 3: Issues List (All Roles)

### Steps
1. Navigate to Issues (sidebar)
2. View the paginated table

### Expected Result
- Table shows: Title, Status (colored badge), Priority, Category, Created Date
- Pagination controls at the bottom (20 per page)
- Status filter dropdown at the top

### Test Filtering
1. Select "draft" from the status filter
2. Only draft issues should appear
3. Select "All" to reset

---

## Test 4: Create an Issue (Admin, Manager, User)

### Steps
1. Login as `admin@medtech.com` (or manager or user)
2. Go to Issues page
3. Click "New Issue" button
4. Fill the form:
   - **Title**: "Equipment Calibration Overdue - Lab 3"
   - **Description**: "Annual calibration for pH meter in Lab 3 has not been completed. Last calibration was 14 months ago."
   - **Category**: compliance
   - **Priority**: high
   - **Due Date**: (pick a date 3 days from now)
5. Click Create

### Expected Result
- Toast notification: "Issue created successfully"
- New issue appears in the issues list with status "draft"
- Dashboard metrics update (total issues count increases)

### Test with Reviewer Role
1. Login as `reviewer@medtech.com`
2. The "New Issue" button should **not** be visible (reviewers cannot create issues)

---

## Test 5: Issue Detail & SLA Countdown

### Steps
1. Click on any issue in the issues list
2. View the detail page

### Expected Result
- **Header**: Issue title, status badge, priority badge
- **SLA Timer**: Shows remaining time (HH:MM:SS) or "OVERDUE" in red if past due date
- **Details tab**: All issue fields displayed
- **Transition buttons**: Available next states based on your role

### Test SLA Countdown
1. Create an issue with a due date 2 minutes from now
2. Watch the countdown timer tick down in real-time
3. After the due date passes, the timer should show "OVERDUE" in red

---

## Test 6: Workflow Transitions (Role-Gated)

This tests the full issue lifecycle through all states.

### As Admin (`admin@medtech.com`):
1. Create a new issue → status is "draft"
2. Open the issue → click "Submit" transition → status becomes "submitted"
3. Click "Under Review" transition → status becomes "under_review"
4. Click "Approve" transition → status becomes "approved"
5. Click "Close" transition → status becomes "closed"

### As User (`user@medtech.com`):
1. Create a new issue → status is "draft"
2. Open the issue → you should see a "Submit" button
3. Click "Submit" → status becomes "submitted"
4. **No more transition buttons should appear** (users cannot transition beyond "submitted")

### As Manager (`manager@medtech.com`):
1. Find an issue in "submitted" status
2. Click "Under Review" → status becomes "under_review"
3. **Manager cannot approve** — only Reviewer or Admin can

### As Reviewer (`reviewer@medtech.com`):
1. Find an issue in "under_review" status
2. You should see "Approve" and "Reject" buttons
3. Click "Approve" → status becomes "approved"
4. Or click "Reject" → status becomes "rejected"

### Expected Behavior
- Each role only sees transitions they are authorized to perform
- Unauthorized transitions are never shown as buttons
- After transition: audit log entry is created, WebSocket broadcasts update

---

## Test 7: Audit Trail

### Steps
1. Open any issue that has been transitioned multiple times
2. Click the "Audit Trail" tab

### Expected Result
- Chronological table showing every action:
  - **Created**: Shows who created the issue and when
  - **Transitioned**: Shows old state → new state, who did it, timestamp
  - **Updated**: Shows which field changed, old value → new value
- Each entry has: Action, Field, Old Value, New Value, User, Timestamp
- Entries are ordered by timestamp (newest first or oldest first)

### What to Verify
- Every transition you performed in Test 6 should appear here
- The user who performed each action is correctly recorded
- Old and new values are accurate

---

## Test 8: AI Summary Generation (Admin, Manager, Reviewer)

### Prerequisites
- `OPENAI_API_KEY` must be set in backend `.env`
- Your OpenAI account must have API credits

### Steps
1. Login as `admin@medtech.com`
2. Open any issue
3. Click the "AI Summary" tab
4. Click "Generate AI Summary"

### Expected Result
- Loading state while waiting for OpenAI response
- AI-generated root cause analysis appears with:
  - Root cause identification
  - Contributing factors
  - Recommended corrective actions
  - Preventive measures
- Summary shows version number (v1)
- Model used (gpt-4) and timestamp displayed

### Test Versioning
1. Click "Generate AI Summary" again
2. A new version (v2) should appear
3. Both v1 and v2 should be visible — old versions are never deleted

### Test with User Role
1. Login as `user@medtech.com`
2. Open an issue → AI Summary tab should **not** show the generate button (users don't have `ai:generate` permission)

---

## Test 9: Workflow Admin (Admin Only)

### Steps
1. Login as `admin@medtech.com`
2. Click "Workflow Admin" in the sidebar

### Expected Result
- **States Table**: Lists all workflow states (Draft, Submitted, Under Review, Approved, Rejected, Closed) with their properties
- **Transitions Table**: Lists all transitions with from→to states and allowed roles

### Test Add State
1. Click "Add State"
2. Fill: Name="On Hold", Slug="on_hold", Order=3, Initial=No, Terminal=No
3. Click Create
4. New state should appear in the table

### Test Add Transition
1. Click "Add Transition"
2. Fill: From="under_review", To="on_hold", Roles="manager,admin"
3. Click Create
4. New transition should appear in the table
5. Now when a Manager views an issue in "Under Review", they should see an "On Hold" transition button

### Test Delete
1. Click Delete on the "On Hold" state (or the transition you just created)
2. Should be removed from the table
3. Toast notification confirms deletion

### Test with Non-Admin
1. Login as `manager@medtech.com`
2. The "Workflow Admin" link should **not** appear in the sidebar
3. Navigating directly to `/admin/workflow` should show no access or redirect

---

## Test 10: Real-Time Updates (WebSocket)

### Setup
Open two browser windows side by side:
- **Window 1**: Login as `admin@medtech.com`
- **Window 2**: Login as `manager@medtech.com`

### Test Issue Creation
1. In Window 1: Create a new issue
2. In Window 2: The issues list should update automatically (new issue appears without page refresh)

### Test Issue Transition
1. In Window 1: Open an issue and transition it to "submitted"
2. In Window 2: If viewing the same issue, the status badge should update. If viewing the issues list, the status should change

### Test Dashboard Update
1. In Window 1: Create or transition an issue
2. In Window 2: Dashboard metrics and charts should refresh automatically

---

## Test 11: Pagination & Filtering

### Steps
1. Login as admin
2. Navigate to Issues page
3. If there are more than 20 issues, pagination controls should appear

### Test Pagination
1. Click "Next" to go to page 2
2. Issues should change
3. Click "Previous" to go back

### Test Status Filter
1. Select "submitted" from the dropdown
2. Only submitted issues should show
3. Page count should reflect filtered results
4. Select "All" to reset

---

## Test Summary — Feature × Role Matrix

| Feature | Admin | Manager | Reviewer | User |
|---------|:-----:|:-------:|:--------:|:----:|
| Login | ✅ | ✅ | ✅ | ✅ |
| View Dashboard | ✅ | ✅ | ✅ | ✅ |
| View Issues List | ✅ | ✅ | ✅ | ✅ |
| Create Issue | ✅ | ✅ | ❌ | ✅ |
| View Issue Detail | ✅ | ✅ | ✅ | ✅ |
| Transition Issue | ✅ | ✅ | ✅ | ❌ |
| View Audit Trail | ✅ | ✅ | ✅ | ❌ |
| Generate AI Summary | ✅ | ✅ | ✅ | ❌ |
| Manage Workflow States | ✅ | ❌ | ❌ | ❌ |
| Manage Workflow Transitions | ✅ | ❌ | ❌ | ❌ |
| Real-Time Updates | ✅ | ✅ | ✅ | ✅ |
| SLA Countdown | ✅ | ✅ | ✅ | ✅ |
