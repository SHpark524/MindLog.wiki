# Project: MindLog
<img src="https://github.com/snuhcs-course/swpp-2025-project-team-14/blob/main/docs/images/application_logo.png" height="250"><br>

# 1. Document Revision History
| Version | Date | Description |
| --- | --- | --- |
| Rev 1.0 | 2025-10-05 | Initial version |
| Rev 1.1 | 2025-10-19 | Updated app logo, android class diagram, implementation details |
| Rev 1.2 | 2025-11-02 | Update test plan |

# 2. System Design
## 2.1 System Architecture
### 2.1.1 high-level architecture
![High_Level_Architecture](https://github.com/snuhcs-course/swpp-2025-project-team-14/blob/940a231b824f6fe2411d8c4525df94f6004d4233/docs/images/High_Level_Architecture.png?raw=true)

 The Frontend consists of native Android applications developed using Kotlin and leveraging Retrofit for robust API communication. The robust Backend is built with FastAPI for high performance, virtualized using Poetry for dependency management, and utilizes SQLAlchemy to interface with a managed MySQL database on AWS RDS. The entire backend service is containerized with Docker and deployed on AWS EC2 instances. For file management, AWS S3 is used for secure and scalable image uploads. A key feature is the integrated AI system: image generation utilizes Stable Diffusion running on a dedicated NVIDIA GPU server, while various generative tasks are handled via the OpenAI API.  

## 2.2 Class Diagrams and and Data Models
### 2.2.1 Frontend Class Diagram
![android_class_diagram](https://github.com/snuhcs-course/swpp-2025-project-team-14/blob/main/docs/images/%5BSWPP%5D%20Class%20Diagram-android.png)

### 2.2.2 Backend Class Diagram
![backend_class_diagram](https://github.com/snuhcs-course/swpp-2025-project-team-14/blob/4e46f942af7fd7e6c7795e166da22b30c372dfc3/docs/images/%5BSWPP%5D%20Class%20Diagram-backend.drawio.png?raw=true)

### 2.2.3 DB Model
![er_diagram](https://github.com/snuhcs-course/swpp-2025-project-team-14/blob/4e46f942af7fd7e6c7795e166da22b30c372dfc3/docs/images/mermaid-erdiagram.png?raw=true)

## 2.3 Implementation Details: Frontend
| **Class** | **Method** | **Parameters** | **return** | **Description** |
| --- | --- | --- | --- | --- |
| MainActivity | checkAutoLogin() | | | Automatically log in if there is token history and that history is valid |
| LoginActivity | login() | loginId: String, password: String | | Log in with login id and password |
| SignupActivity | signup() | username: String, loginId: String, password: String |  | Sign up new account with user name, login id, and password |
| HomeActivity |  |  |  |  |
| JournalFragment | loadJournals() |  |  | Load recent journals when initialize view |
| JournalFragment | loadMoreJournals() | cursorId: int |  | Load more after last journals when you scroll down and reach end of the loaded journals |
| JournalFragment | showDetail() | journalId: int |  | Show detail content of specific journal entry by popping up Journal Detail view(JournalDetailFragment) |
| JournalFragment | deleteJournal() | journalId: int |  | Delete specific journal |
| JournalFragment | refresh() | |  | Refresh and reload journals when you create, update, or delete some journals |
| JournalFragment | search() | keywords: String, from: String, to: String |  | Search specific journals which satisfy search conditions |
| JournalDetailFragment | editJournal() | journalId: int |  | Show view same as WriteJournalFragment, but filled with original journal contents |
| JournalDetailFragment | deleteJournal() | journalId: int |  | Delete specific journal |
| SelfAwareFragment | loadQuestion() |  |  | Load and show one question which is helpful for self awaring |
| SelfAwareFragment | submitAnswer() |  |  | Submit answer to self aware question |
| SelfAwareFragment | showValueMap() |  |  | show value map created based by answer history |
| QAHistoryFragment | loadHistory() |  |  | Load recent question and answer pairs when initialize view |
| QAHistoryFragment | loadMoreHistory() |  |  | Load more after last journals when you scroll down and reach end of the loaded journals |
| WriteJournalFragment | uploadJournal() | title: String, content: String, gratitude: String?, emotions: Map<String, Int>, image_url: String |  | finish to write journal and upload to the server |
| WriteJournalFragment | generateImage() | content: String |  | Send request to generate image based on content of journal |
| StatisticFragment | showEmotionFrequency() | period_type: String |  | Load and show statistic about frequency of each emotion type during specific period (e.g. a week or a month) in bar graph or pie graph format |
| StatisticFragment | showEmotionTrend() | emotion: String, period_type: String |  | Load and show statistic about trend of specific emotion type during specific period (e.g. a week or a month) in line graph format |
| StatisticFragment | showWordCloud() | period_type: String |  | Load and show frequencies of keywords in journals during specific period (e.g. a week or a month) in word cloud format |
| AnalysisFragment | showEmotionCauseEvent() | emotion: String, period_type: String |  | Load and show top 5 events causing specific emotion |
| AnalysisFragment | showValueScore() |  |  | Load and show user's value score of each category |
| AnalysisFragment | showAdvice() |  |  | Show AI generated comment for user's self aware and improvement |
| SettingsFragment | logout() |  |  | Log out from current account |
| SettingsFragment | removeAccount() | | | Remove current account and all information |
| SettingsFragment | updateUsername() | | | Update account's user name |
| SettingsFragment | updatePassword() | | | Update account's password for security |


## 2.4 Implementation Details: Backend
### 2.4.1 API
| **Name** | **Domain** | **Method** | **URL** |
| --- | --- | --- | --- |
| Signup | Auth | POST | `/auth/signup` |
| Login | Auth | POST | `/auth/login` |
| Logout | Auth | POST | `/auth/logout` |
| Verify Access Token | Auth | POST | `/auth/verify` |
| Refresh Token | Auth | POST | `/auth/refresh` |
| Get my user information  | User | GET | `/user/me`|
| Update user name | User | PATCH | `/user/username`|
| Update password | User | PATCH | `/user/password`|
| Upload journal | Journal | POST | `/journal/` |
| Get list of journals | Journal | GET | `/journal/user/{user_id}` |
| Get list of journals which satisfy search conditions | Journal | GET | `/journal/search` |
| Get a specific journal | Journal | GET | `/journal/{journal_id}` |
| Update specific journal | Journal | PATCH | `/journal/{journal_id}` |
| Upload journal image | Journal | POST | `/journal/{journal_id}/image` |
| Request AI image generation based on content | Journal | POST | `/journal/{journal_id}/generate-image` |
| Get today's self aware question | SelfAware | GET | `/selfaware/question` |
| Sumbit answer responding to question | SelfAware | POST | `/selfaware/answer/{question_id}` |
| Get question answer pairs history | SelfAware | GET | `/selfaware/{user_id}` |
| Get value map which is created based on self aware answer history | SelfAware | GET | `/selfaware/valuemap` |
| Get emotion frequency data | Statistic | GET | `/statistic/emotion-frequency` |
| Get emotion change trend data | Statistic | GET | `/statistic/emotion-trend` |
| Get keywords data in journals | Statistic | GET | `/statistic/keywords` |
| Get top 5 events which caused specific emotion | Analaysis | GET | `/analysis/emotion-causing-events` |
| Get value scores analyzed from self aware answer | Analaysis | GET | `/analysis/valuescores` |
| Get AI generated advice based on analysis of user | Analaysis | GET | `/analysis/advice` |

- Auth
    - Signup
        - endpoint: `/auth/signup`
        - request
            
            ```json
            {
              "login_id": "string",
              "password": "string",
              "username": "string"
            }
            ```
            
        - response
            
            ```json
            {
              "ok": true,
              "data": {
                "access": "string",
                "refresh": "string"
              },
              "error": null
            }
            ```
            
    - Login
        - endpoint: `/auth/login`
        - request
            
            ```json
            {
              "login_id": "string",
              "password": "string"
            }
            ```
            
        - response
            
            ```json
            {
              "ok": true,
              "data": {
                "access": "string",
                "refresh": "string"
              },
              "error": null
            }
            ```
            
    - Logout
        - endpoint: `/auth/logout`
        - request
            
            ```json
            {
              "refresh": "string"
            }
            ```
            
        - response
            
            ```json
            {
              "ok": true,
              "data": {
            	  "status": "success"
            	}, 
              "error": null
            }
            ```
            
    - Verify Access Token
        - endpoint: `/auth/verify`
        - request
        - response
    - Refresh Token
        - endpoint: `/auth/refresh`
        - request
            
            ```json
            {
              "refresh": "string"
            }
            ```
            
        - response
            
            ```json
            {
              "ok": true,
              "data": {
                "access": "string",
                "refresh": "string"
              },
              "error": null
            }
            ```
            
- User
    - Get my user information
        - endpoint: `/user/me`
        - request
        - response
            
            ```json
            {
              "ok": true,
              "data": {
                "login_id": "string",
                "username": "string"
              },
              "error": null
            }
            ```

# 3. Testing Plan
## 3.1 Unit Testing & Integration Testing
### 3.1.1 Frameworks and Tools
__Backend__
|Framework / Tool|Purpose|
|---|---|
|Pytest|Primary test runner for Unit and Integration Tests.|
|`fastapi.testclient.TestClient`|For sending HTTP requests to FastAPI endpoints (Integration/API Tests).|
|`pytest-mock`|Mocking external dependencies (Databases, external APIs) in Unit Tests.|
|`coverage.py`|Measuring and reporting code coverage.|

__Frontend__
|Framework / Tool|Purpose|
|---|---|
|JUnit 5|Local Unit Testing (ViewModel, Model/Repository).|
|Mockito|Dependency Mocking in Local Unit Tests.|
|Espresso|UI and Interaction Testing (View layer, Integration Tests).|
|AndroidX Test Libraries|Instrumentation testing on device/emulator.|

### 3.1.2 Code Coverage Goals
__Overall Target: Minimum 80% Line Coverage__

The primary goal is to ensure a high quality of core logic while pragmatically managing the effort for UI-heavy code.

__Backend__
|Component|Test Type Focus|Target Coverage|Key Focus Areas|
|---|---|---|---|
|Service/Business Logic|Unit Testing|90%+|Core business rules, complex decision making, edge cases, and exception handling.|
|Routers/Endpoints|Integration/API Testing|85%+|HTTP request/response validation, status codes, input validation (Pydantic), and dependency injection.|
|Data Access Layer (DAL)|Unit Testing|85%+|CRUD operation logic, data mapping, correct function calls to DB libraries (DB calls should be mocked).|
|Pydantic Models|Unit Testing|100%|Schema definition accuracy, data integrity checks.|

__Frontend__
|MVVM Component|Test Type Focus|Target Coverage|Key Focus Areas|
|---|---|---|---|
|Model (Repository/Data)|Local Unit Testing|90%+|Data fetching, caching logic, data mapping/transformation, and error propagation.|
|ViewModel (VM)|Local Unit Testing|90%+|Crucial Business Logic, State management (LiveData/StateFlow), processing data from the Repository, command handling.|
|View (Activity/Fragment)|Instrumentation/UI Testing (Espresso)|70%+|User interaction flows, navigation, verifying UI elements correctly display ViewModel state changes, and handling Android lifecycle/framework calls.|

The MVVM pattern naturally isolates testable logic, allowing for distinct targets for each layer.

### 3.1.3 Test Organization & Directory Structure

__Backend__

```bash
backend/
 ├── app/
 │   ├── common/            # Common utility codes
 │   ├── core/              # Core business logic
 │   ├── database/          # DB access layer
 │   └── features/          # Backend logic for each feature (FastAPI)
 │       ├── auth
 │       ├── journal
 │       ├── selfaware
 │       ├── statistic
 │       └── analysis
 │
 └── tests/
     ├── unit/
     │   ├── test_services.py
     │   ├── test_models.py
     │   └── test_repositories.py
     └── integration/
         ├── test_auth_endpoints.py
         ├── test_journal_endpoints.py
         ├── test_selfaware_endpoints.py
         ├── test_statistic_endpoints.py
         └── test_analysis_endpoints.py

```

__Android__


```bash
android/
 ├── app/src/test/java/...           # Local Unit Tests (ViewModel, Repository)
 └──app/src/androidTest/java/...    # Instrumentation / UI Tests
```

## 3.2 Acceptance Testing
* __Given__ that the user is on the sign up screen, __When__ the user enter a valid username, login id and a password and submit the form, __Then__ the user should be signed up, logged in, and directed to the app's home screen.
* __Given__ that the user is on the "Create New Journal" screen, __When__ the user select at least one emotion, write text for the daily event, and complete the gratitude field (optional), __Then__ the entry is saved successfully with all three data points associated with today's date.
* __Given__ that the user is on the dashboard, __When__ the user tap the statistic button on navigator bar, __Then__ the user can see various kinds of statistic about journals like graph showing the ratio and change trend of specific emotion type over some period or summary of events which caused certain emotion type.
* __Given__ that the user is on the journal screen, __When__ the user select certain period or type specific keywords, __Then__ only journal entries which were created in that period or related to that keywords are shown to the user.
* __Given__ that the user has answered a sufficient number of self-aware questions, __When__ the application analyzes the answers, __Then__ the user can see a comprehensive analysis result based on psychological frameworks such as the Five-Factor Model of Personality and specific advice or guidance linked to their analysis on the analysis screen.
* __Given__ the user access the "Profile/Statistics" page, __When__ the page loads, __Then__ the following metrics are accurately displayed: Join Date, Total Number of Entries, Last Written Date, and the current Consecutive Writing Streak (e.g., 15 days).