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
| Rev 1.5 | 2025-12-07 | Updated overall contents | 

# 2. System Design
## 2.1 System Architecture
### 2.1.1 high-level architecture
![High_Level_Architecture](https://github.com/snuhcs-course/swpp-2025-project-team-14/blob/c56ebfb586bd1fcbc8b43d6cdbda766cf17d74b8/docs/images/High_Level_Architecture.png?raw=true)

 The Frontend consists of native Android applications developed using Kotlin and leveraging Retrofit for robust API communication. The robust Backend is built with FastAPI for high performance, virtualized using Poetry for dependency management, and utilizes SQLAlchemy to interface with a managed MySQL database on AWS RDS. The entire backend service is containerized with Docker and deployed on AWS EC2 instances. For file management, AWS S3 is used for secure and scalable image uploads. A key feature is the AI system: various generative tasks including image generation are handled via the OpenAI API.  

## 2.2 Class Diagrams and and Data Models
### 2.2.1 Frontend Class Diagram
<img width="1200" alt="Android Class Diagram" src="https://github.com/user-attachments/assets/dbfb6235-27cd-4347-b36b-f6b75aab7cb2" />


### 2.2.2 Backend Class Diagram
![backend_class_diagram](https://github.com/snuhcs-course/swpp-2025-project-team-14/blob/497b233ddc1f5c05544315f3b32c4fc6ba4838e5/docs/images/%5BSWPP%5D%20Class%20Diagram-backend.png?raw=true)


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
|`pytest-cov`|Measuring and reporting code coverage.|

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
|Service/Business Logic|Unit Testing|80%+|Core business rules, complex decision making, edge cases, and exception handling.|
|Routers/Endpoints|Integration/API Testing|80%+|HTTP request/response validation, status codes, input validation (Pydantic), and dependency injection.|
|Data Access Layer (DAL)|Unit Testing|80%+|CRUD operation logic, data mapping, correct function calls to DB libraries (DB calls should be mocked).|
|Pydantic Models|Unit Testing|80%+|Schema definition accuracy, data integrity checks.|

__Frontend__
| Test Type | Main Targets | Target Coverage | Key Focus Areas |
|-----------|--------------|------------------|------------------|
| **Unit Test** | ViewModel, UseCase, Repository, Mapper | **90%+** | Validation of business logic, state management (LiveData/StateFlow), data transformation (Mapper), repository logic, error handling, and correctness of UseCase-level logic |
| **UI Test** | Fragment, Activity, UI Components | **70%+** | User interaction flows, navigation between screens, verification of UI updates based on ViewModel state changes, input/click event handling, and Android lifecycle behavior |
| **Integration Test** | ViewModel–UseCase–Repository–DataSource Pipeline | **60%+** | End-to-end validation of internal application logic, real data flow testing, interaction between network, database, and business logic, and verification of dependency injection (DI) configuration |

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

```
================================ tests coverage ================================
_______________ coverage: platform linux, python 3.11.14-final-0 _______________

Name                                                              Stmts   Miss  Cover   
--------------------------------------------------------------------------------------
app/common/authorization.py                                          15      1    93% 
app/common/errors.py                                                  7      1    86%
app/common/schemas.py                                                 9      0   100%
app/common/utilities.py                                               4      0   100%
app/core/config.py                                                   31      0   100%
app/database/__init__.py                                              5      0   100%
app/database/base.py                                                  3      0   100%
app/database/session.py                                              16      8    50%
app/features/analysis/comprehensive_analysis/data/en/prompts.py      13      0   100%
app/features/analysis/comprehensive_analysis/evaluator.py           192     36    81%
app/features/analysis/comprehensive_analysis/score.py                21      1    95%
app/features/analysis/di.py                                           8      0   100%
app/features/analysis/models.py                                      23      0   100%
app/features/analysis/prompt.py                                       7      0   100%
app/features/analysis/repository.py                                  43      5    88%
app/features/analysis/router.py                                      55     33    40%
app/features/analysis/schemas/responses.py                           28      3    89%
app/features/analysis/service.py                                    110     34    69%
app/features/auth/models.py                                           8      0   100%
app/features/auth/repository.py                                      17      0   100%
app/features/auth/router.py                                          37      2    95%
app/features/auth/schemas/requests.py                                64      8    88%
app/features/auth/schemas/responses.py                                7      0   100%
app/features/auth/security.py                                        38      4    89%
app/features/auth/service.py                                         51      2    96%
app/features/journal/errors.py                                       19      3    84%
app/features/journal/facade.py                                       40      3    92%
app/features/journal/models.py                                       44      0   100%
app/features/journal/repository.py                                  120     11    91%
app/features/journal/router.py                                       66      2    97%
app/features/journal/schemas/requests.py                             69     17    75%
app/features/journal/schemas/responses.py                            61      2    97%
app/features/journal/service.py                                     136     53    61%
app/features/journal/strategies.py                                   51     20    61%
app/features/selfaware/di.py                                         14      0   100%
app/features/selfaware/models.py                                     66      1    98%
app/features/selfaware/prompt.py                                     40      0   100%
app/features/selfaware/repository.py                                114     18    84%
app/features/selfaware/router.py                                    108     53    51%
app/features/selfaware/schemas/requests.py                            4      0   100%
app/features/selfaware/schemas/responses.py                          57     14    75%
app/features/selfaware/service.py                                   101      7    93%
app/features/selfaware/strategy.py                                   72      2    97%
app/features/statistics/repository.py                                17      0   100%
app/features/statistics/router.py                                    11      0   100%
app/features/statistics/schema/responses.py                           8      0   100%
app/features/statistics/service.py                                   16      0   100%
app/features/***/errors.py                                           4      0   100%
app/features/***/models.py                                          24      0   100%
app/features/***/repository.py                                      29      0   100%
app/features/***/router.py                                          23      0   100%
app/features/***/schemas/requests.py                                13      0   100%
app/features/***/schemas/responses.py                               13      0   100%
app/features/***/service.py                                         22      0   100%
app/main.py                                                          17      1    94%
-----------------------------------------------------------------------------------------------
TOTAL                                                              2191    345    84%
================== 135 passed, 1 warning in 650.96s (0:10:50) ==================
```

__Android__

Unit test

<img width="800" alt="Unit Test Results" src="https://github.com/user-attachments/assets/d9cb80ac-8353-4fce-a9c4-6fae593d3d78" />

UI/Integration test

Run UI tests on **Pixel 6 device**.

<img width="800" alt="UI/Integration Test Results" src="https://github.com/user-attachments/assets/0ac54214-a7af-4fdd-acde-8b48c7a7def0" />




## 3.2 Acceptance Testing

- **Given** that the user is on the sign up screen,  
  **When** the user enters a valid username, login ID, password, gender, and birth date and submits the form,  
  **Then** the user should be successfully signed up, logged in automatically, and redirected to the app’s home screen.

- **Given** that the user is a first-time user who has just signed in and is on the tutorial screen,  
  **When** the user follows the tutorial steps and completes the tutorial,  
  **Then** the user should understand how the application works and be redirected to the home screen to start using the app.

- **Given** that the user is on the "Create New Journal" screen,  
  **When** the user selects at least one emotion, writes text for the daily event, and optionally completes the gratitude field,  
  **Then** the journal entry should be saved successfully with all entered data associated with today's date.

- **Given** that the user is on the "Journal List" screen,  
  **When** the user scrolls down the list,  
  **Then** previously written journals should be continuously loaded and displayed to the user.

- **Given** that the user is on the "Create New Journal" screen,  
  **When** the user chooses to attach an image by either uploading from the device or generating an AI-powered image in various styles (e.g., sketch, watercolor, realistic),  
  **Then** the selected or generated image should be successfully attached to the journal entry and displayed in the journal preview before saving.

- **Given** that the user is on the "Journal List" screen,  
  **When** the user selects a specific period or enters a keyword, title, or date for searching,  
  **Then** only the journal entries created within the selected period or matching the search condition should be displayed.

- **Given** that the user is on the "Journal List" screen,  
  **When** the user taps the "Journal Statistics" button on the bottom navigation bar,  
  **Then** the user should be navigated to the statistics screen and see various statistics such as emotion ratio, emotion trend graph, emotion-related events summary, and keyword-based word cloud.

- **Given** that the user is on any screen except for "Self Aware" screen,  
  **When** the user navigates to the "Self Aware" screen through the bottom navigation bar,  
  **Then** the user should be able to answer the daily AI-generated self-awareness question and can see value map and key values about their personal characteristics based on the Five-Factor Model.

- **Given** that the user has answered more than 10 self-awareness questions,  
  **When** the application analyzes the answers,  
  **Then** the user should be able to see a detailed personality analysis based on Big Five Personality Model(Five Factor Model) by the NEO-PI testing on the analysis screen, along with personalized explanations for each personality factor and daily updated advice for self-improvement.