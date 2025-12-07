# 1. Document Revision History
| Version | Date | Description |
| --- | --- | --- |
| Rev 1.0 | 2025-10-05 | Initial version |
| Rev 1.1 | 2025-10-19 | Update functional requirements, user interface requirements |
| Rev 1.2 | 2025-11-02 | Update functional and non-functional requirements |
| Rev 1.3 | 2025-11-16 | Update user interface requirements |
| Rev 1.4 | 2025-11-30 | Update user interface requirements (latest version, UAT version)|
| Rev 1.5 | 2025-12-04 | Update Competitive Landscape |

# 2. Project Abstract
__MindLog__ is a mobile diary application designed to help individuals not only record their daily lives but also gain deeper insights into their emotional well-being through AI-driven analysis.

Unlike traditional diary apps that focus on simple recording or basic emotion tracking, MindLog integrates advanced features such as emotion detection, keyword extraction, and AI-based summarization to provide users with meaningful interpretations of their experiences. Users can log daily routines, events, emotions while also adding photos or moments of gratitude to enrich their entries.

The system then analyzes them to detect emotional patterns, identify possible causes of moods, and visualize trends over time using intuitive graphs. To encourage self-reflection, MindLog generates personalized AI-driven questions that help users explore their identity and emotional state more deeply. Based on diary content and self-discovery responses, the app provides analysis about user by visualizing user's value map and keywords. With the analysis, tailored recommendations such as movies, music, or books that align with the user’s emotional needs also be provided ultimately supporting personal growth and overall well-being. In addition, AI-generated images can reflect the event of journals, making journaling more engaging and exciting. 

By combining recording, self awaring, analysis, visualization, and recommendation features, MindLog offers a comprehensive tool for fostering self-awareness and improving emotional health.

# 3. Customer
MindLog is designed for people who regularly write personal diaries or seek to track their daily routines, emotions, and overall well-being.

To be specific, we target to users who:
* face academic or social pressures and want to better understand their emotional responses.
* seek to manage stress, prevent burnout, and maintain a healthier work-life balance.
* want to inspect more about themselves for well-being.
* already use journaling apps but are looking for AI-powered features which can give users some insights.

# 4. Competitive Landscape
|Feature|Reflectly|Daylio|MindLog|
|------------|:---:|:---:|:---:|
|Basic Diary & Emotion Record|O|O|O|
|Keyword Extraction & Search|X|X|O|
|Emotion Statistics & Cause Summary|△|△|O|
|AI-generated Journal Images|X|X|O|
|Self-Aware Questions & Value Map|△|X|O|
|Psychological Analysis & Personal Recommendation|X|X|O|


# 5. Functional Requirements
## 5.1 User Stories
### 5.1.1 Authentication

|Case|User Story|UAC 1|UAC 2|
|------|------|------|------|
|Sign up|As a first-time user who wants to access our app, I can sign up by entering my personal information so that I can access the features of the app.|__Given__ that the user is on the signup screen, __When__ the user enter a valid username, login id, password, gender and birthdate, __Then__ the user should be registered, logged in, and directed to the app's home(main features) screen.|__Given__ that the user is on the signup screen, __When__ the user enter an invalid login id (e.g., login id which already exists) or a password that doesn't meet requirements, __Then__ the user should receive an appropriate error message and remain on the signup screen.|
|Automatic Login|As a user who likes convenience, I can login automatically, so that I don’t have to log in redundantly for a certain period.|__Given__ that the user has previously sign up or login, __When__ the user open the MindLog application within a certain period(e.g., 30 days), __Then__ the user should be automatically logged in without entering credentials.|__Given__ that the user don't login duration a certain period, __When__ the user login after that period, __Then__ the user can't login automatically and should login with again with login id and password on the login screen.|
|Log out|As a user who is aware of security, I can sign out of my account, so that I am sure that my account and data are safe while not using the app.|__Given__ that the user is logged into the application, __When__ the user navigates to the profile and settings screen and tap the "Sign Out" option, __Then__ the user should be immediately logged out and returned to the app's initial launch or login screen.|__Given__ that the user have logged out, __When__ the user attempt to access any feature requiring authentication (e.g., viewing journals), __Then__ the application should require the user to log in again.|
|Delete Account|As a user who is about to stop using application after, I can delete my account so that I am sure that all my data is deleted.|__Given__ that the user is logged in and on profile and settings settings screen, __When__ the user select the "Delete Account" option, confirm the deletion (e.g., by re-entering my password), and proceed, __Then__ the user's account should be permanently deleted, and all associated personal data and journals should be purged from the system.|__Given__ that the user's account has been deleted, __When__ the user try to log in using previous credentials, __Then__ the user should receive an "Account not found" or "Invalid credentials" error message.|

### 5.1.2 Journaling
|Case|User Story|UAC 1|UAC 2|
|------|------|------|------|
|Create journal|As a personal journalist, I can record a daily entry by selecting today's emotions, writing about daily events including a note of gratitude and uploading related image, so that I can track my life.|__Given__ that the user clicks "Create New jouranl" button which is located in the middle of navigator bar, __When__ the user select various emotion level of today (e.g. happy 4, tired 1, etc.), write text for the daily event, and complete the gratitude field (optional), optionally upload image related, __Then__ the journal entry is saved successfully associated with today's date.|__Given__ that the user clicks "Create New jouranl" button which is located in the middle of navigator bar, __When__ the user only enter text for the daily event without selecting emotional level, __Then__ the app notifies user to select at least one emotion level before allowing to save.|
|AI image generation|As a personal journalist, if I do not add my own photo, I can use an AI image generation tool based on my daily event text, so that I have a creative, visual representation of my day.|__Given__ that the user have completed the text fields in a journal entry but have not uploaded a photo, __When__ the user select the "Generate AI Image" option and choose a style (e.g., watercolor, pixel art), __Then__ a visually relevant image is generated based on the daily event text and attached to my entry.|__Given__ that the user have not completed the text fields in a journal entry, __When__ the user try to generate image from AI service, __Then__ the user can receive an warning message like 'please write your today's event first!'. |
|Search journal|As a personal journalist, I can search my historical journals by date range or specific keywords, so that I can quickly review past experiences and memories.|__Given__ that the user is on the journal list screen, __When__ the user select the period from the calender on the journal feed screen, __Then__ only journals written in specified period are displayed.|__Given__ that the user is on the journal list screen, __When__ the user enter the keyword in "hiking" in the search bar, __Then__ only journals containing the title "hiking" in their titles are displayed.|

### 5.1.3 Statistics
|Case|User Story|UAC 1|UAC 2|
|------|------|------|------|
|Emotion Statistics|As a diligent user, I can access a compact, one-click emotion ratio and change trend graph, so that I can quickly review my emotional patterns over the certain period.|__Given__ that the user is on the dashboard, __When__ the user tap the "Statistics" button, __Then__ a line or pie graph is displayed showing the ratio and change trend of specific emotion type over some period.|__Given__ that the user is on the statistic screen, __When__ the user select certain period type or emotion type in emotion trend line graph, __Then__  emotion graphs show appropriate statistic for user's choice.|
|Journal Summary|As a reflective user, I can check the summary of 5 events which cause certain type of emotions, so that I can understand the my main reason of emotion. |__Given__ the user is shown summaries of events, __When__ the user select certain emotion, __Then__ application show 5 events' summary that caused selected emotion type.||
|Journal Keywords|As a reflective user, I can check the keywords of journal history, so that I can understand the my life's main content or my personality across a chosen period (e.g., a week or month).|__Given__ the user is shown word cloud, __When__ the user select certain period type, __Then__ application visualize keywords of journal history within selected period as word cloud format.||

### 5.1.4 Self-Awareness & Recommendations
|Case|User Story|UAC 1|UAC 2|
|------|------|------|------|
|Self-awareness Question|As a reflective user, I can deepen my self-understanding by regularly responding to questions about my values, inclinations, and preferences, which will be saved for self analysis.|__Given__ a today's self-aware question is available, __When__ the user open the self-aware screen, type answer and tap the submit button, __Then__ the answer are saved and used to update analysis about user itself.|__Given__ that the user already submit answer to the today's self-aware question, __When__ the user open the self-aware screen, __Then__ the application show 'answer complete' indicator on the place where the question and answer were located before. |
|Self Value Map|As a user who wants to know my essence, I can view a generated self value map based on answers of self-aware question, so that I can know more about myself.|__Given__ that the user have answered enough number of self-aware questions (e.g. more than 10 questions), __When__ the value map are generated based on answers, __Then__ the user can see value map of itself which indicates how much the user focuses on certain value categories.|__Given__ that the user have not answered enough number of questions, __When__ the value map are not generated yet, __Then__ the user can only see message like 'data for analyzing you is not enough yet'.|
|Self Value Keyword|As a user who wants to recognize 'what are the important values of my life', I can see top 5 values extracted from. the answers of self-aware questions, so that I can know more about my personality.|__Given__ that the user have answered enough number of self-aware questions, __When__ the key value extracted from answers, __Then__ the user can see top 5 values which the application analyzes as user's important values.|__Given__ that the user have not answered enough number of questions, __When__ not enough number of values are extracted from answers, __Then__ the user can only see user's important value less than 5 or can't see.|
|Comprehensive Analysis|As a user who wants to understand my overall personality and tendencies, I can receive a comprehensive analysis result based on psychological theories (e.g., the Five-Factor Model of Personality), so that I can gain deeper insights into my personality traits and behavioral patterns.|__Given__ that the user has answered a sufficient number of self-aware questions, __When__ the application analyzes the answers, __Then__ the user can see a comprehensive analysis result based on psychological frameworks such as the Five-Factor Model of Personality (e.g., openness, conscientiousness, extraversion, agreeableness, neuroticism).|__Given__ that the user has not provided enough responses, __When__ the analysis is attempted, __Then__ the user can see a notification indicating that more answers are needed to generate a reliable comprehensive analysis.|
|Personalized Advice|As a user who wants to apply my self-awareness insights to daily life, I can receive personalized advice based on psychological theories and therapy principles (e.g., Cognitive Behavioral Therapy), so that I can take practical actions for emotional well-being and personal growth.|__Given__ that the user has received a comprehensive analysis result, __When__ the system generates tailored insights, __Then__ the user can see specific advice or guidance linked to their personality (e.g., “Focus on accepting uncertainty” for high neuroticism).|__Given __that the user has not yet completed a comprehensive analysis, __When__ they access the analysis screen, __Then__ the user can see a message suggesting completion of the self-aware analysis first to unlock personalized advice.|

# 6. Non-functional Requirements
|Requirement|Description|
|-----------|-----------|
|AI Feature Latency|The total wall-clock time for the AI Image Generation or Analysis feature (including model inference, backend processing, and network delivery) must not exceed 60 seconds to prevent user frustration and feature abandonment. The frontend must display a loading spinner, shimmer, or progress indicator during data retrieval to provide feedback and maintain perceived responsiveness.|
|Access Control & Privacy|Only the authenticated user can access or modify their personal journal data. No administrative, developer, or operational personnel shall have direct access to user content without explicit consent. All access must be enforced through role-based access control (RBAC) and token authentication. Sensitive endpoints must require user-specific verification|
|Data Integrity & Reliability|The system must guarantee atomicity and consistency during journal creation, update, and deletion. Robust error-handling and transaction management must ensure zero data loss or corruption, even under concurrent access or network failure. Automatic retry or rollback mechanisms should be implemented for critical operations (e.g., S3 uploads, database commits).|
|Security & Authentication|The FastAPI backend must implement a JWT-based dual-token architecture—short-lived Access Tokens and long-lived Refresh Tokens—secured via strong password hashing (e.g., bcrypt) and rotating signing keys. The system must include CSRF protection, strict JWT validation and expiration checks.|

# 7. User Interface Requirements
## 7.1 Workflow
<img width="1200" alt="workflow-2" src="https://github.com/user-attachments/assets/d31a86ec-ec81-4288-93e6-73aad00cc9d1" />


## 7.2 Views
<img alt="Log in" src="https://github.com/user-attachments/assets/20bec7d2-6a1c-4ba1-850e-b77129d20c30" height="500"/>

### 7.2.1 Login / Signup 
* User can log in with login id and password
* If the user previously log in within certain period, automatically log in and skip this screen.
* User can sign up new account with username, login id, password, gender and birth date.
* After the user complete sign up, the user will log in automatically.


<img alt="Update" src="https://github.com/user-attachments/assets/952dc412-3be7-48a3-b764-d314e8001911"  height="450"/>

### 7.2.2 Journals
* User can see list of journal entries by the order of the recently created.
* If user wants details of each journal entry, just click journal entry and application show detail page.
* In detail page of specific journal, user can delete or update journal content.


<img src="https://github.com/user-attachments/assets/788fa0de-8538-4b71-900b-7f8be6d7082a" height="500" />

### 7.2.3 Write Journal
* User can start writing today’s journal by pushing center write button(+) in bottom navigator bar and to go emotion select screen.
* First, user can select emotion level of each emotion type and then push next button to go journal writing screen.
* Then, user type title, today’s event, gratitude(optional) and can upload photo related to today’s event.
* If user don’t want to upload photo, the user can also generate image related to content of journal using AI.
* Finally, by pushing finish button, user upload today’s journal entry.

<img alt="Component 52-3" src="https://github.com/user-attachments/assets/81d95b87-421d-41a3-b961-9f2d2c44fb21" height="500" />

### 7.2.4 Search Journals
* User can search specific journals by created days, title or keyword in journal content.
* If user click calendar icon and select certain period, the user only see journals which were wrote within that period.
* If user type some word in the search bar, the user only see journals which contain query word in title. 
* If user click journal keyword in detail page, the user see journals which has that keywords.


<img alt="Self Aware throught Daily Question" src="https://github.com/user-attachments/assets/31bdf451-3878-49d8-9628-cd4b7bc08df9" height="500"/>

### 7.2.5 Self Aware
* In self aware screen, user can see daily self aware question generated by AI.
* User type answer to the question and submit answer by pushing complete answer button.
* User can see value map of itself which is created based on answers to self aware questions and journals.
* User also see core value keywords based on answers.
* If user push show answer history button, the user can see its questions and answers history in past.


<img alt="Journal Statistics" src="https://github.com/user-attachments/assets/5629448a-2fd7-444c-9ded-b0f431f0bbc1" height="500"/>

### 7.2.6 Journal Statistics
* See various kinds of statistics about user's journal history.
* Percentage of each emotion type in selected period (with one week or one month, or user selected period)
* Trend of emotion level changes with respect to all kinds of emotions or selected emotion.
* Randomly selected 10 events' summaries which cause various emotions or 5 event's summaries which cause selected emotion.
* Keywords in the journals are visualized as word cloud. 


<img alt="Analysis for myself" src="https://github.com/user-attachments/assets/89f28cdc-c238-4d20-819e-fa739e9f7261" height="500"/>

### 7.2.7 Analysis for Personality
* User type according to NEO-PI scores calculated from self-aware answers.
* Comprehensive analysis through the Big5 factors which is based on psychological personality theory (Five Factors Model) .
* Daily personal advices based on various psychological theories.


<img alt="Setting" src="https://github.com/user-attachments/assets/4fc26f82-11ad-49fc-a2cd-dbe50232eb1f" height="500"/>

### 7.2.8 Setting
* Show user name, login id, birth date, and gender.
* Can change user name, gender, birth date, and user appearance for high quality image generation.
* Also can change password.
* If user log out, automatic log in is off from next time that user execute application.
* User can see application usage tutorial.