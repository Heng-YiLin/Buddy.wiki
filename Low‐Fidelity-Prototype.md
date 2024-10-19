# Mobile Application Screens

1. ## Splash Screen
    - *Components*:
        - App logo.
        - Upon launching the app, users see the logo with a welcoming tagline - Connecting Communities, Bridging Cultures.
2. ## Onboarding Screens
    - *Components*:
        - Illustrations or images explaining app features (Buddy-Up, Calendar, Forum).
        - Brief descriptions.
        - "Next" and "Skip" buttons.
        - Series of screens introducing app features to new users _(at the end if we want)._
3. ## Language Selection Screen
    - *Components*:
        - List of supported languages with (ideally) corresponding flags/icons.
        - "Continue" button.
4. ## Sign-Up / Login Screen
    - *Components*:
        - Fields for email/username and password.
        - "Sign Up" and "Login" buttons.
        - Option to log in with social accounts (e.g., Google, Facebook).
        - Clean layout with fields centered; links for "Forgot Password" and "Create an Account."
5. ## User Registration Screen
    - *Components*:
        - Fields for name, email, password, confirm password (all mandatory fields)
        - Dropdowns for languages spoken, cultural background, and interests (all mandatory fields)
        - Profile picture upload. (all mandatory fields)
        - Radio box to turn on location services.
        - Radio box to turn on visibility to other schools.
        - Radio box to turn on the visibility of their cultural background in an interactive map (name will be anonymous).
        - "Complete Registration" button.
6. ## Home Screen
    - *Components*:
        - Bottom navigation bar with icons for Home, Buddy-Up, Calendar, Forum, Profile 
        - Dashboard-like layout; main features are prominently displayed with quick links (upcoming events and buddy updates) 
        - If the user does not have location services, have a banner prompting to include it. 
![image](https://github.com/user-attachments/assets/264939e6-e978-45b8-9cbc-50dec4ed5fe0)
7. ## Buddy-Up System Screens
    - ### Buddy Match Overview Screen
        - *Components*:
            - List of suggested buddies with profile pictures and names.
            - List of current requests to 'buddy-up'.
            - List of current buddies.
            - Users can scroll through potential buddies by looking at the categories of the same cultural background and the same interest
            - If the user has location services on, then a category of nearby buddy will be included. The user will be prompted to turn it on if they do not have it on to expand their reach. 
            - If the user has visibility services, each category will have profiles from other schools. If they do not have it on, the user will be prompted to turn it on to expand their reach. 
![image](https://github.com/user-attachments/assets/5481c4c4-b36b-4a0c-b150-b42acacd07fc)
![image](https://github.com/user-attachments/assets/24b1b18b-8156-4103-9af5-3b49e4161d1d)
![image](https://github.com/user-attachments/assets/87c19e60-ce22-4961-b216-80e27ee73401)
    - ### Buddy Profile Screen
        - *Components*:
            - Detailed profile with photo, cultural background, interests, and languages.
            - "Request" button (If the user has no 'buddy-up' with the user yet.
            - "Remove buddy" and "Send Message" button (If the user is currently a buddy with that user)
![image](https://github.com/user-attachments/assets/eb49974e-c94c-4e63-9233-e1bdf56f608b)
    - ### Messaging Screen
        - *Components*:
            - Chat interface with message bubbles. A translation button at the end of each message bubble (translate to the primary language the user has selected) 
            - Text input field.
            - Icons for attachments and translation of their message (translated to the user's primary language).
8. ## Calendar System Screens
    - ### Calendar Overview Screen
        - *Components*:
            - Search events.
            - Filter events such as support groups, child-linked events, social groups, or educational sessions.
            - Buttons to switch between month
            - Swipe to switch weeks 
            - Tap to see the event on that day.  
            - "Add Event" button.
            - Users can see upcoming events at a glance; dates with events are clickable.
![image](https://github.com/user-attachments/assets/548bf37e-e281-4a13-8c76-eaa20d60731f)
     - ### Event Details Screen
         - *Components*:
             - Event title, date, time, location.
             - Description and agenda.
             - "View Group Chat" button.
             - "Join Event" button. (If the user has joined the event, the button should be "Can't attend")
![image](https://github.com/user-attachments/assets/ef43abbf-7a8a-40e1-a910-9ee2f84847f4)
    - ### Add event
        - *Components*:
            - Input fields for Photo, Event name, Start date, Start time, End date, End time, Who can see it? (options: School name, buddy name, everyone), description, agenda, filter selection (All the filter choices in the Calendar Overview Screen screen. 
            - "Create Event" button.
![image](https://github.com/user-attachments/assets/386762f8-b368-462f-8ec3-f9c227b4eb83)
    - ### Group Chat Screen for Events
        - *Components*:
            - The chat interface is similar to the messaging screen mentioned above.
            - Amount of participants
            - Enables communication among event attendees.
![image](https://github.com/user-attachments/assets/659e5699-403f-4644-8935-9a46971ffe9f)

9. ## Forum System Screens
    - ### Forum Categories Screen
        - *Components*:
            - List of topic categories with icons (e.g., Popular, Upcoming Event, Education, Healthcare, Culture).
            - Preview of posts with the date and category they relate to. 
            - "Add post" button. 
![image](https://github.com/user-attachments/assets/b1d39644-47ce-4017-bf32-102daaa83931)
    - ### Post
        - *Components*:
            - Number of post title
            - Original post at the top.
            - Report a post
            - Relate to a post (by liking it) 
            - Text input field to reply.
            - Allow user to be anonymous when responding
            - Allow user to browse the existing discussion
![image](https://github.com/user-attachments/assets/832e449f-606b-4e53-8871-70d41611fe42)
10. ## Profile Screen
    - *Components*:
        - User's profile picture, name, brief bio.
        - Editable sections for personal information, interests, settings.
11. ## Settings Screen
    - *Components*:
        - Language preferences.
        - Notification settings.
        - Privacy options.
        - Help and support.
        - Logout button.

# Physical Screens

1. ## Homescreen 
 - *Components*:
        - Qr code linking to app store page.
2. ## Wordcloud 
 - *Components*:
        - Wordcloud with real update from database from forums highlighting popular words.
3. ## Map page
 - *Components*:
        - pins indicating other Buddy users' origins and numbers of users in that city.
4. ## Calendar
 - *Components*:
        - Combination of monthly view and weekly view of events happening in the school or added by other parents from the Buddy app. 
5. ## Event page
 - *Components*:
        - Further detail information of the selected event page.

<img width="1004" alt="Screenshot 2024-10-19 at 7 21 26 pm" src="https://github.com/user-attachments/assets/a536f228-af4a-4465-93cf-54fc20be62e8">

