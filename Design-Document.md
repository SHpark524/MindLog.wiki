# Project: MindLog
<img src="https://github.com/snuhcs-course/swpp-2025-project-team-14/blob/main/docs/images/application_logo.png" height="250"><br>

# 1. Document Revision History
| Version | Date | Description |
| --- | --- | --- |
| Rev 1.0 | 2025-10-05 | Initial version |
| Rev 1.1 | 2025-10-19 | Updated app logo, android class diagram, implementation details |
| Rev 1.2 | 2025-11-02 | Update test plan |
| Rev 1.3 | 2025-11-16 | Updated implementation details, acceptance testing |
| Rev 1.4 | 2025-11-30 | Updated implementation details, backend testing result |

# 2. System Design
## 2.1 System Architecture
### 2.1.1 high-level architecture
![High_Level_Architecture](https://github.com/snuhcs-course/swpp-2025-project-team-14/blob/c56ebfb586bd1fcbc8b43d6cdbda766cf17d74b8/docs/images/High_Level_Architecture.png?raw=true)

 The Frontend consists of native Android applications developed using Kotlin and leveraging Retrofit for robust API communication. The robust Backend is built with FastAPI for high performance, virtualized using Poetry for dependency management, and utilizes SQLAlchemy to interface with a managed MySQL database on AWS RDS. The entire backend service is containerized with Docker and deployed on AWS EC2 instances. For file management, AWS S3 is used for secure and scalable image uploads. A key feature is the AI system: various generative tasks including image generation are handled via the OpenAI API.  

## 2.2 Class Diagrams and and Data Models
### 2.2.1 Frontend Class Diagram
<img width="1200" alt="Untitled" src="https://github.com/user-attachments/assets/75216986-2e00-4df1-b0ce-a697dc5c0af7" />


### 2.2.2 Backend Class Diagram
![backend_class_diagram](https://github.com/snuhcs-course/swpp-2025-project-team-14/blob/c56ebfb586bd1fcbc8b43d6cdbda766cf17d74b8/docs/images/%5BSWPP%5D%20Class%20Diagram-backend.png?raw=true)

### 2.2.3 DB Model
![er_diagram](https://github.com/snuhcs-course/swpp-2025-project-team-14/blob/c56ebfb586bd1fcbc8b43d6cdbda766cf17d74b8/docs/images/mermaid-erdiagram.png?raw=true)

## 2.3 Implementation Details: Frontend
| **Class** | **Method** | **Parameters** | **return** | **Description** |
| --- | --- | --- | --- | --- |
| SignupViewModel | signup() | loginId: String, password: String, username: String, gender: String, birthDate: LocalDate |  | Executes the signup and updates the signup result and error message. |
| LoginViewModel | login() | loginId: String, password: String |  | Executes the login and updates the login result and error message. |
| JournalViewModel | startObservingSearchQuery() |  |  | Observes the debounced search query and triggers journal loading. |
| JournalViewModel | loadJournals() |  |  | Loads the first page of journals or search results. |
| JournalViewModel | loadMoreJournals() |  |  | Loads the next page of journals or search results and appends them to the journal list. |
| JournalViewModel | clearSearchAndReload() |  |  | Clears all search conditions and reloads the journal list. |
| JournalViewModel | updateOrRemoveJournalEntry() | updatedId: Int?, deletedId: Int? |  | Updates a single journal item or removes it from the list by ID. |
| JournalViewModel | setDateRange() | start: String?, end: String? |  | Sets the date range used for journal filtering. |
| JournalViewModel | clearSearchConditions() |  |  | Clears search query and date range without loading data. |
| JournalWriteViewModel | updateEmotionScore() | emotionName: String, score: Int |  | Updates and persists the score of the selected emotion. |
| JournalWriteViewModel | setGalleryImageUri() | uri: Uri? |  | Sets a gallery image and clears any AI-generated image. |
| JournalWriteViewModel | generateImage() | style: String |  | Generates an AI image from the current text and updates the bitmap state. |
| JournalWriteViewModel | clearSelectedImage() |  |  | Clears all selected and generated images. |
| JournalWriteViewModel | saveJournal() |  |  | Creates a journal entry, uploads an image if present, and emits the save result. |
| JournalEditViewModel | loadJournalDetails() | id: Int, forceRefresh: Boolean = false |  | Loads journal details and updates all editing fields. |
| JournalEditViewModel | setGalleryImageUri() | uri: Uri? |  | Sets a new gallery image and clears other image sources. |
| JournalEditViewModel | generateImage() | style: String |  | Generates an AI image and replaces existing image sources. |
| JournalEditViewModel | clearSelectedImage() |  |  | Clears all image states and emits a no-image event. |
| JournalEditViewModel | updateJournal() |  |  | Updates modified journal content and uploads a new image if needed. |
| JournalEditViewModel | deleteJournal() |  |  | Deletes the current journal. |
| JournalKeywordSearchViewModel | loadJournals() | keyword: String |  | Loads the first page of journals for the given keyword. |
| JournalKeywordSearchViewModel | loadMoreJournals() |  |  | Loads the next page of journals for the current keyword and appends them to the journal list. |
| SelfAwareViewModel | load() |  |  | Loads today's question, value map, and top value scores, and starts polling if the question is not yet available. |
| SelfAwareViewModel | updateAnswerText() | text: String |  | Updates the current answer text. |
| SelfAwareViewModel | submit() |  |  | Validates and submits today's answer. |
| SelfAwareHistoryViewModel | loadNext() |  |  | Loads the next page of Q&A history and appends it to the existing items. |
| SelfAwareHistoryViewModel | refresh() |  |  | Reloads the first page of Q&A history and replaces the current items. |
| StatisticsViewModel | load() |  |  | Loads emotion ratios and journal statistics for the selected date range and updates UI data. |
| StatisticsViewModel | setEmotion() | emotion: Emotion |  | Sets the selected emotion filter and updates trends, events. |
| StatisticsViewModel | clearEmotionFilter() |  |  | Clears the emotion filter and recomputes trends, events for all emotions. |
| StatisticsViewModel | setDateRange() | start: LocalDate, end: LocalDate |  | Updates the date range used for statistics queries. |
| AnalysisViewModel | load() |  |  | Loads user type, comprehensive analysis, and personalized advice in parallel. |
| SettingsViewModel | loadUserInfo() |  |  | Loads the current user profile information and updates the user info state. |
| SettingsViewModel | updateProfile() | username: String, gender: String?, birthdate: String?, appearance: String? |  | Updates the user profile information. |
| SettingsViewModel | updatePassword() | currentPassword: String, newPassword: String |  | Updates the user password. |
| SettingsViewModel | logout() |  |  | Logs out the user. |


## 2.4 Implementation Details: Backend
### 2.4.1 API
| **Name** | **Domain** | **Method** | **URL** |
| --- | --- | --- | --- |
| Signup | Auth | POST | `/auth/signup` |
| Login | Auth | POST | `/auth/login` |
| Logout | Auth | POST | `/auth/logout` |
| Verify Access Token | Auth | POST | `/auth/verify` |
| Refresh Token | Auth | POST | `/auth/refresh` |
| Get my user information | User | GET | `/user/me` |
| Update profile of user | User | PATCH | `/user/me` |
| Update password of user | User | PATCH | `/user/update-password` |
| Create Journal | Journal | POST | `/journal` |
| Get my journals (pagination) | Journal | GET | `/journal/me` |
| Search journals (date/title) | Journal | GET | `/journal/search` |
| Search journals by keyword | Journal | GET | `/journal/search-keyword` |
| Get specific journal | Journal | GET | `/journal/{journal_id}` |
| Update specific journal | Journal | PATCH | `/journal/{journal_id}` |
| Delete specific journal | Journal | DELETE | `/journal/{journal_id}` |
| Generate presigned upload URL | Journal | POST | `/journal/{journal_id}/image` |
| Complete image upload | Journal | POST | `/journal/{journal_id}/image/complete` |
| Request AI image generation | Journal | POST | `/journal/image/generate` |
| Extract keywords | Journal | POST | `/journal/{journal_id}/analyze` |
| Get today's question & answer | SelfAware | GET | `/self-aware/question` |
| Submit answer | SelfAware | POST | `/self-aware/answer` |
| Get question & answer history | SelfAware | GET | `/self-aware/QA-history` |
| Get value map | SelfAware | GET | `/self-aware/value-map` |
| Get top 5 values | SelfAware | GET | `/self-aware/top-value-scores` |
| Get personality insight | SelfAware | GET | `/self-aware/personality-insight` |
| Get user type | Analysis | GET | `/analysis/user-type` |
| Get comprehensive analysis | Analysis | GET | `/analysis/comprehensive-analysis` |
| Get personalized advice | Analysis | GET | `/analysis/personalized-advice` |
| Get emotion rate | Statistic | GET | `/statistics/emotion-rate` |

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

    - Update profile of user
        - endpoint: `PATCH /user/me`
        - authentication needed (Bearer Token)
        - request

                ```json
                {
                  "username": "string",
                  "gender": "string",
                  "birthdate": "string",
                  "appearance": "string"
                }
                ```
                
        - response
            
            ```json
            "Update Success"
            ```

    - Update password of user
        - endpoint: `PATCH /user/update-password`
        - authentication needed (Bearer Token)
        - request

                ```json
                {
                  "current_password": "string",
                  "new_password": "string"
                }
                ```
                
        - response
            
            ```json
            "Update Success"
            ```

- Journal
    - Create Journal
        - endpoint: `POST /journal`
        - authentication needed (Bearer Token)
        - request
            
            ```json
            {
              "title": "string",
              "content": "string",
              "emotions": {
                "additionalProp1": 0,
                "additionalProp2": 0,
                "additionalProp3": 0
              },
              "gratitude": "string"
            }
            ```
                        
            ```json
            "emotions": {
                "happy": 1,
                "sad": 3,
                "anxious": 1,
                "calm": 3,
                "lethargic": 4
            }
            ```
            
        - response
            
            ```json
            {
              "id": 0,
              "title": "string",
              "content": "string",
              "emotions": [
                {
                  "emotion": "string",
                  "intensity": 0
                }
              ],
              "keywords": [
                {
                  "keyword": "string",
                  "emotion": "string",
                  "summary": "string",
                  "weight": 1
                }
              ],
              "image_s3_keys": "string",
              "gratitude": "string",
              "created_at": "2025-10-29T13:02:33.239Z"
            }
            ```
            
    - Get Journals of me (Logged in user) (cursor based pagination)
        - endpoint: `GET /journal/me`
        - authentication needed (Bearer Token)
        - request
            - limit : int
            - cursor : int - Last seen Journal ID
        - response
            
            ```json
            {
              "items": [
                {
                  "id": 0,
                  "title": "string",
                  "content": "string",
                  "emotions": [
                    {
                      "emotion": "string",
                      "intensity": 0
                    }
                  ],
                  "keywords": [
                    {
                      "keyword": "string",
                      "emotion": "string",
                      "summary": "string",
                      "weight": 1
                    }
                  ],
                  "image_s3_keys": "string",
                  "gratitude": "string",
                  "created_at": "2025-10-29T13:03:09.426Z"
                }
              ],
              "next_cursor": 0
            }
            ```
            
    - Search journals
        - endpoint: `GET /journal/search`
        - authentication needed (Bearer Token)
        - request
            - start_date : date (YYYY-MM-DD)
            - end_date : date (YYYY-MM-DD)
            - title : str
            - limit : int
            - cursor : int - Last seen Journal ID
        - response
            
            ```json
            {
              "items": [
                {
                  "id": 0,
                  "title": "string",
                  "content": "string",
                  "emotions": [
                    {
                      "emotion": "string",
                      "intensity": 0
                    }
                  ],
                  "keywords": [
                    {
                      "keyword": "string",
                      "emotion": "string",
                      "summary": "string",
                      "weight": 1
                    }
                  ],
                  "image_s3_keys": "string",
                  "gratitude": "string",
                  "created_at": "2025-10-29T13:03:09.426Z"
                }
              ],
              "next_cursor": 0
            }
            ```
            
    - Get a journal by id
        - endpoint: `GET /journal/{journal_id}`
        - authentication needed (Bearer Token)
        - request
            - journal_id: int
        - response
            
            ```json
            {
              "id": 0,
              "title": "string",
              "content": "string",
              "emotions": [
                {
                  "emotion": "string",
                  "intensity": 0
                }
              ],
              "keywords": [
                {
                  "keyword": "string",
                  "emotion": "string",
                  "summary": "string",
                  "weight": 1
                }
              ],
              "image_s3_keys": "string",
              "gratitude": "string",
              "created_at": "2025-10-29T13:02:33.239Z"
            }
            ```
            
    - Update journal
        - endpoint: `PATCH /journal/{journal_id}`
        - authentication needed (Bearer Token)
        - request
            - journal_id: int
            - body
                
                ```json
                {
                  "title": "string",
                  "content": "string",
                  "gratitude": "string"
                }
                ```
                
        - response
            
            ```json
            "Update Success"
            ```
            
    - Delete journal
        - endpoint: `DELETE /journal/{journal_id}`
        - authentication needed (Bearer Token)
        - request
            - journal_id: int
        - response
            
            ```json
            "Delete Success"
            ```
            
    - Generate presigned url for uploading
        - endpoint: `POST /journal/{journal_id}/image`
        - authentication needed (Bearer Token)
        - request
            - journal_id: int
            - body
                
                ```json
                {
                  "filename": "string",
                  "content_type": "string"
                }
                ```
                
                allowed file ContentType
                
                ```json
                {
                  "ALLOWED_IMAGE_TYPES": [
                    "image/jpeg",
                    "image/png",
                    "image/gif",
                    "image/webp"
                  ]
                }
                ```
                
        - response
            
            ```json
            {
              "presigned_url": "string",
              "file_url": "string",
              "s3_key": "string"
            }
            ```
                        
    - Complete image upload
        - endpoint: `POST /journal/{journal_id}/image/complete`
        - authentication needed (Bearer Token)
        - request
            - journal_id: int
            - body
                
                ```json
                {
                  "s3_key": "string"
                }
                ```
                
        - response
            
            ```json
            {
              "id": 0,
              "journal_id": 0,
              "s3_key": "string",
              "created_at": "2025-10-24T16:04:44.945Z"
            }
            ```
                        
    - AI image generation
        - endpoint: `POST /journal/image/generate`
        - request
            - body
                
                ```json
                {
                  "style": "string",
                  "content": "string"
                }
                ```
                
        - response
            
            ```json
            {
              "image_base64": "string"
            }
            ```
                        
    - Extract Keywords
        - endpoint: `POST /journal/{journal_id}/analyze`
        - authentication needed (Bearer Token)
        - request
            - journal_id: int
        - response
            
            ```json
            {
              "data": [
                {
                  "keyword": "string",
                  "emotion": "string",
                  "summary": "string",
                  "weight": 1
                }
              ]
            }
            ```
            
    - Search journals by keyword
        - endpoint: `GET /journal/search-keyword`
        - authentication needed (Bearer Token)
        - request
            - keyword: str
            - limit : int
            - cursor : int - Last seen Journal ID
        - response
            
            ```json
            {
              "items": [
                {
                  "id": 0,
                  "title": "string",
                  "content": "string",
                  "emotions": [
                    {
                      "emotion": "string",
                      "intensity": 0
                    }
                  ],
                  "keywords": [
                    {
                      "keyword": "string",
                      "emotion": "string",
                      "summary": "string",
                      "weight": 1
                    }
                  ],
                  "image_s3_keys": "string",
                  "gratitude": "string",
                  "created_at": "2025-10-29T13:05:36.710Z"
                }
              ],
              "next_cursor": 0
            }
            ```

- Selfaware
    - Get or create today's question & answer
        - endpoint: `GET /self-aware/question`
        - request
            - date : date (YYYY-MM-DD)
        - response
        
            ```json
            {
              "question": {
                "id": 0,
                "question_type": "string",
                "text": "string",
                "created_at": "2025-11-05T17:53:21.002Z"
              },
              "answer": {
                "id": 0,
                "question_id": 0,
                "type": "string",
                "text": "string",
                "created_at": "2025-11-05T17:53:21.002Z",
                "updated_at": "2025-11-05T17:53:21.002Z"
              }
            }
            ```
        
    - Get question & answer history
        - endpoint: `GET /self-aware/QA-history`
        - request
            - limit : int < 50
            - cursor : int
        - response
        
            ```json
            {
              "items": [
                {
                  "question": {
                    "id": 0,
                    "question_type": "string",
                    "text": "string",
                    "created_at": "2025-11-05T17:53:58.422Z"
                  },
                  "answer": {
                    "id": 0,
                    "question_id": 0,
                    "type": "string",
                    "text": "string",
                    "created_at": "2025-11-05T17:53:58.422Z",
                    "updated_at": "2025-11-05T17:53:58.422Z"
                  }
                }
              ],
              "next_cursor": 0
            }
            ```
        
    - Submit answer
        - endpoint: `POST /self-aware/answer`
        - request
            - body
            
            ```json
            {
              "question_id": 0,
              "text": "string"
            }
            ```
            
        - response
        
            ```json
            {
              "id": 0,
              "question_id": 0,
              "type": "string",
              "text": "string",
              "created_at": "2025-11-05T17:54:20.632Z",
              "updated_at": "2025-11-05T17:54:20.632Z"
            }
            ```
        
    - Get value map
        - endpoint: `GET /self-aware/value-map`
        - request
        - response
        
            ```json
            {
              "category_scores": [
                {
                  "additionalProp1": {}
                }
              ],
              "updated_at": "2025-11-05T17:54:50.102Z"
            }
            ```
        
    - Get top 5 values
        - endpoint: `GET /self-aware/top-value-scores`
        - request
        - response
        
            ```json
            {
              "value_scores": [
                {
                  "additionalProp1": {}
                }
              ]
            }
            ```
        
    - Get personality-insight
        - endpoint: `GET /self-aware/personality-insight`
        - request
        - response
        
            ```json
            {
              "comment": "string",
              "personality_insight": "string",
              "updated_at": "2025-11-05T17:55:22.269Z"
            }
            ```

- Analysis
    - Get user type
        - endpoint: `/analysis/user-type`
        - request
        - behavior
            - Analysis does not exist (user has never submitted any answer) → Exception
            - Analysis exists but not yet computed → `user_type = null`, `description = null`
        - response
            ```json
            {
              "user_type": "Balanced Explorer",
              "description": "You tend to make well-balanced decisions across diverse situations and adapt without leaning strongly toward a single tendency.",
              "updated_at": "2025-10-23T10:06:00Z"
            }
            ```

    - Get comprehensive analysis
        - endpoint: `/analysis/comprehensive-analysis`
        - request
            - category: "EXTRAVERSION" | "AGREEABLENESS" | "CONSCIENTIOUSNESS" | "NEUROTICISM" | "OPENNESS"
        - response
            ```json
            {
              "conscientiousness": "",
              "neuroticism": "",
              "extraversion": "",
              "openness": "",
              "agreeableness": "",
              "updated_at": "2025-10-23T10:06:00Z"
            }
            ```

    - Get personalized advice (create or return existing — updated once per day)
        - endpoint: `/analysis/personalized-advice`
        - request
        - response
            ```json
            {
              "advice_type": "EQ",
              "personalized_advice": "It may be helpful to focus on your own needs before over-considering others. Prioritizing self-care leads to healthier and more sustainable relationships.",
              "updated_at": "2025-10-23T10:06:00Z"
            }
            ```

- Statistics
    - Get emotion rate
        - endpoint: `GET /statistics/emotion-rate`
        - request
            - start_date: date (YYYY-MM-DD)
            - end_date: date (YYYY-MM-DD)
        - response
            ```json
            {
              "emotions": [
                {
                  "emotion": "string",
                  "rate": 0.0
                }
              ],
              "start_date": "2025-10-01",
              "end_date": "2025-10-31"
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
 │       ├── auth/
 │       ├── journal/
 │       ├── selfaware/
 │       ├── statistic/
 │       └── analysis/
 │
 └── tests/
     ├── unit/
     │   ├── user/
     │   ├── auth/
     │   ├── journal/
     │   ├── selfaware/
     │   ├── statistics/
     │   └── analysis/
     └── integration/
         ├── test_journal_integration.py
         ├── test_selfaware_integration.py
         ├── test_statistic_integration.py
         └── test_analysis_integration.py

```

__Android__


```bash
android/
 ├── app/src/test/java/...           # Local Unit Tests (ViewModel, Repository)
 └──app/src/androidTest/java/...    # Instrumentation / UI Tests
```

### 3.1.4 Test Results
__Backend__
Unit/Integration test

<img width="558" height="1294" alt="image" src="https://github.com/user-attachments/assets/61170304-daac-4bff-9c06-fc3fe19a77d8" />

__Android__
Unit test

<img width="800" alt="Unit test results" src="https://github.com/user-attachments/assets/659ed8f4-d22c-4eba-ada6-d8e809c614ac" />

UI/Integration test

<img width="800" alt="Integration Test Result" src="https://github.com/user-attachments/assets/6f2ddfa1-d0b1-4e87-8bfb-941f95039213" />

## 3.2 Acceptance Testing
* __Given__ that the user is on the sign up screen, __When__ the user enter a valid username, login id and a password and submit the form, __Then__ the user should be signed up, logged in, and directed to the app's home screen.
* __Given__ that the user is on the "Create New Journal" screen, __When__ the user select at least one emotion, write text for the daily event, and complete the gratitude field (optional), __Then__ the entry is saved successfully with all three data points associated with today's date.
* __Given__ that the user is on the dashboard, __When__ the user tap the statistic button on navigator bar, __Then__ the user can see various kinds of statistic about journals like graph showing the ratio and change trend of specific emotion type over some period or summary of events which caused certain emotion type.
* __Given__ that the user is on the journal screen, __When__ the user select certain period or type specific keywords, __Then__ only journal entries which were created in that period or related to that keywords are shown to the user.
* __Given__ that the user has answered a sufficient number of self-aware questions, __When__ the application analyzes the answers, __Then__ the user can see a comprehensive analysis result based on psychological frameworks such as the Five-Factor Model of Personality and specific advice or guidance linked to their analysis on the analysis screen.