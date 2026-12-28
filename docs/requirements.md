PulseNote App – User Requirements

User Story 1: User Login and Registration

As a user, I want to register and log in so that I can securely access my notes.

Acceptance Criteria

Scenario 1: Successful Registration

- Given the user is on the registration page
- When the user enters valid account details
- Then the system creates a new account.

Scenario 2: Successful Login

- Given the user has an existing account
- When the user enters valid login credentials
- Then the system grants access to the user's account.

User Story 2: Creating a Note

As a user, I want to create and save notes so that I can organize important information.

Acceptance Criteria

Scenario 1: Create a Note

- Given the user is logged in
- When the user enters a note and taps Save
- Then the system saves the note.

Scenario 2: Empty Note

- Given the user is on the note creation page
- When the user tries to save an empty note
- Then the system displays a validation message.

User Story 3: AI Action-Item Extraction

As a user, I want AI to extract action items from my notes so that I can identify important tasks.

Acceptance Criteria

Scenario 1: Successful Extraction

- Given the user has created a note
- When the user requests AI action-item extraction
- Then the AI analyzes the note and returns identified action items.

Scenario 2: No Action Items

- Given the note contains no actionable tasks
- When the AI analyzes the note
- Then the system displays a message indicating that no action items were found.

User Story 4: Searching and Filtering Notes

As a user, I want to search and filter my notes so that I can quickly find specific information.

Acceptance Criteria

Scenario 1: Search Notes

- Given the user has saved multiple notes
- When the user enters a keyword in the search bar
- Then the system displays matching notes.

Scenario 2: Filter Notes

- Given the user has saved notes
- When the user selects a filter
- Then the system displays notes matching the selected filter.