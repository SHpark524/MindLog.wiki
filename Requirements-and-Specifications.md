# 1. Document Revision History
| Version | Date | Description |
| --- | --- | --- |
| Rev 1.0 | 2025-10-05 | Initial version |

# 2. Project Abstract
__MindLog__ is a mobile diary application designed to help individuals not only record their daily lives but also gain deeper insights into their emotional well-being through AI-driven analysis.

Unlike traditional diary apps that focus on simple recording or basic emotion tracking, MindLog integrates advanced features such as emotion detection, keyword extraction, and AI-based summarization to provide users with meaningful interpretations of their experiences. Users can log daily routines, events, emotions while also adding photos or moments of gratitude to enrich their entries.

The system then analyzes them to detect emotional patterns, identify possible causes of moods, and visualize trends over time using intuitive graphs. To encourage self-reflection, MindLog generates personalized AI-driven questions that help users explore their identity and emotional state more deeply. Based on diary content and self-discovery responses, the app provides tailored recommendations such as movies, music, or books that align with the user’s emotional needs, ultimately supporting personal growth and overall well-being. In addition, AI-generated images can reflect the mood of entries, making journaling more engaging. 

By combining recording, analysis, visualization, and recommendation features, MindLog offers a comprehensive tool for fostering self-awareness and improving emotional health.

# 3. Customer
MindLog is designed for people who regularly write personal diaries or seek to track their daily routines, emotions, and overall well-being.

To be specific, we target to users who:
* face academic or social pressures and want to better understand their emotional responses.
* seek to manage stress, prevent burnout, and maintain a healthier work-life balance.
* already use journaling apps but are looking for AI-powered features which can give users some insights.

# 4. Competitive Landscape
|Feature|Reflectly|Daylio|MindLog|
|------------|:---:|:---:|:---:|
|Basic Diary & Mood Record|O|O|O|
|Emotion / Keyword Extraction|X|X|O|
|In-depth Cause Analysis|X|X|O|
|Personalized Recommendations|X|X|O|
|AI-generated Images matching mood|X|X|O|


# 5. Functional Requirements
## 5.1 User Stories
### 5.1.1 Authentication

|Case|User Story|UAC 1|UAC 2|
|------|------|------|------|
|Register|As a first-time user who wants to access our app, I can register by entering valid email and password so that I can access the features of the app.|__Given__ I am on the registration screen, __When__ I enter a valid email and a password and submit the form, __Then__ I should be registered, logged in, and directed to the app's main feature screen.|__Given__ I am on the registration screen, __When__ I enter an invalid email (e.g., missing '@') or a password that doesn't meet requirements, __Then__ I should receive an appropriate error message and remain on the registration screen.|
|Automatic Signin|As a user who likes convenience, I can sign in automatically if I set it up, so that I don’t have to sign in redundantly for a certain period.|__Given__ I successfully log in, __When__ I select the "Remember Me" or "Keep me signed in" option and close the app, __Then__ I should be automatically logged in without entering credentials when I open the app again within the specified period (e.g., 30 days).|__Given__ I successfully log in without selecting the auto-signin option, __When__ I close and re-open the app, __Then__ I should be presented with the login screen and required to enter my credentials.|
|Sign out|As a user who is aware of security, I can sign out of my account, so that I am sure that my account and data are safe while not using the app.|__Given__ I am logged into the app, __When__ I navigate to the profile settings and tap the "Sign Out" option, __Then__ I should be immediately logged out and returned to the app's initial launch or login screen.|__Given__ I have signed out, __When__ I attempt to access any feature requiring authentication (e.g., viewing journals), __Then__ the app should require me to log in again.|
|Delete Account|As a user who is about to leave, I can delete my account so that I am sure that all my data is deleted.|__Given__ I am logged in and on the account settings screen, __When__ I select the "Delete Account" option, confirm the deletion (e.g., by re-entering my password), and proceed, __Then__ my account should be permanently deleted, and all associated personal data and journals should be purged from the system.|__Given__ my account has been deleted, __When__ I try to log in using my previous credentials, __Then__ I should receive an "Account not found" or "Invalid credentials" error message.|

### 5.1.2 Journaling
|Case|User Story|UAC 1|UAC 2|
|------|------|------|------|
|Create journal|As a personal journalist, I can record a daily entry by selecting my overall mood/emotions and writing about daily events, including a note of gratitude, so that I can track my mental and emotional landscape.|__Given__ I am on the "Create New Journal" screen, __When__ I select at least one emotion, write text for the daily event, and complete the gratitude field (optional), __Then__ the entry is saved successfully with all three data points associated with today's date.|__Given__ I am on the "Create New Journal" screen, __When__ I only enter text for the daily event without selecting an emotion, __Then__ the app prompts me to select at least one emotion before allowing me to save.|
|Add photo|As a personal journalist, I can upload a photo related to my day into my journal entry, so that I can express my daily life visually.|__Given__ I am creating a journal entry, __When__ I tap the "Add Photo" option and successfully upload an image from my device gallery, __Then__ the photo is displayed within the entry and is saved upon completion.||
|AI image generation|As a personal journalist, if I do not add my own photo, I can use an AI image generation tool based on my journal text, so that I have a creative, visual representation of my day.|__Given__ I have completed the text fields in a journal entry but have not uploaded a photo, __When__ I select the "Generate AI Image" option and choose a style (e.g., watercolor, pixel art), __Then__ a visually relevant image is generated based on the text and attached to my entry.||
|Search journal|As a personal journalist, I can search my historical journals by date range or specific keywords, so that I can quickly review past experiences and memories.|__Given__ I am on the journal list screen, __When__ I select the dates from the calender on the journal feed screen, __Then__ only journals written in specified period are displayed.|__Given__ I am on the journal list screen, __When__ I enter the keyword "hiking" in the search bar, __Then__ only journals containing the word "hiking" in their event or gratitude fields are displayed.|

### 5.1.3 Analytics & Visualization
|Case|User Story|UAC 1|UAC 2|
|------|------|------|------|
|Emotion Visualization|As a diligent user, I can access a compact, one-click emotion trend graph, so that I can quickly review my emotional patterns over time (e.g., the last 30 days).|__Given__ I am on the dashboard, __When__ I tap the "View Emotion Trend" button, __Then__ a line or bar graph is displayed showing the frequency or intensity of my top 5 emotions over the default period (e.g., 30 days).||
|Emotion Analytics|As a reflective user, I can identify the specific events that correlate with a particular emotion, so that I can understand the main drivers of my feelings across a chosen period (e.g., a week or month).|__Given__ I am viewing the emotion analysis for the last month, __When__ I tap on the most frequent emotion ("Stress"), __Then__ I am presented with a list of all journal entries from that month that were tagged with "Stress."||

### 5.1.4 Self-Awareness & Recommendations
|Case|User Story|UAC 1|UAC 2|
|------|------|------|------|
|Self-awareness Question|As a reflective user, I can deepen my self-understanding by regularly responding to questions about my values, inclinations, and preferences, which will be saved for profile generation.|__Given__ a new set of self-awareness questions is available, __When__ I open the dedicated "Self-Awareness" section and submit my answers, __Then__ the responses are saved and used to update my internal personality profile model.||
|Alarm for Self-awareness Question|As a busy user, I can receive timely, unscheduled notification prompts (alarms) for self-awareness questions, so that I don't overlook opportunities for introspection.|__Given__ I have enabled app notifications, __When__ the app's set time comes, __Then__ a push notification appears on my device prompting me to answer the question.||
|Profile Book|As a user who wants to share my essence, I can view a generated "Profile Book" based on my journal and question responses, so that I have a curated, personalized summary for self-introduction.|__Given__ I have answered at least 10 self-awareness questions, __When__ I access the "Profile Book" feature, __Then__ a dynamic, written summary of my personality, tendencies, and key interests is generated and displayed.||
|Recommendation|As a user looking for enriching activities, I can receive personalized recommendations (e.g., movies, music, books) based on my emotional data and profile, so that I can actively pursue things that improve my happiness.|__Given__ I am viewing the "Recommendations" screen, __When__ the app analyzes my recent mood data (e.g., a period of low mood), __Then__ a list of relevant, positive recommendations (e.g., a feel-good movie or uplifting playlist) is displayed.||

### 5.1.5 User Profile & Milestones
|Case|User Story|UAC 1|UAC 2|
|------|------|------|------|
|Milestones|As a registered user, I can view a dedicated statistics page showing my key milestones like join date, total entries, recent entry date, and consecutive writing streak, so that I can track my commitment.|__Given__ I access the "Profile/Statistics" page, __When__ the page loads, __Then__ the following metrics are accurately displayed: Join Date, Total Number of Entries, Last Written Date, and the current Consecutive Writing Streak (e.g., 15 days).||
|Update Profile|As a user who wants a personalized profile, I can upload a profile photo and update a short sentence to reflect my current life goals, so that I can customize my app experience.|__Given__ I am on the "Edit Profile" screen, __When__ I upload a new profile picture and update the "My Goals" text field to a new sentence, __Then__ the new photo and goal sentence are instantly reflected on my profile page.||

# 6. Non-functional Requirements
|Requirement|Description|
|-----------|-----------|
|AI Feature Latency|The total wall time for the AI Image Generation feature (including processing and delivery) must not exceed 10 seconds to prevent user frustration and feature abandonment. By displaying loading spinner or shimmer effect during data retrieval, we can convince users are informed about the ongoing process. |
|Access Control|The system must be designed so that only the authenticated user can access their private journal content. No administrative or operational personnel should be able to view personal data without the user's explicit consent.|
|Data Integrity|Robust error handling and transaction mechanisms must be in place to ensure zero data loss or corruption, even if network errors occur during the journal saving process.|
|Security|The FastAPI JWT-based login must prioritize a multi-layered defense to ensure both security and automated login usability. Implement a dual-token architecture—separating short-lived Access Tokens from Refresh Tokens—and secure them using strong hashing for passwords and rotating secret keys for signing/encryption. All traffic must enforce HTTPS. The system requires rigorous JWT validation, precise token renewal strategies, protection against CSRF attacks, and secure client-side storage to maintain integrity and prevent session compromise.|

# 7. User Interface Requirements
## 7.1 Workflow
![Digital Journaling app (Community)](https://github.com/user-attachments/assets/3a58deb1-78a3-4e58-aab2-9ca1e1069e82)

## 7.2 Views
TBD