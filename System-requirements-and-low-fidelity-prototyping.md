# Mobile Application Screens*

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
5. *User Registration Screen*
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
7. ## Buddy-Up System Screens
    - *Buddy Match Overview Screen*
        - *Components*:
            - List of suggested buddies with profile pictures and names.
            - List of current requests to 'buddy-up'.
            - List of current buddies.
            - Users can scroll through potential buddies by looking at the categories of the same cultural background and the same interest
            - If the user has location services on, then a category of nearby buddy will be included. The user will be prompted to turn it on if they do not have it on to expand their reach. 
            - If the user has visibility services, each category will have profiles from other schools. If they do not have it on, the user will be prompted to turn it on to expand their reach. 
    - *Buddy Profile Screen*
        - *Components*:
            - Detailed profile with photo, cultural background, interests, and languages.
            - "Request" button (If the user has no 'buddy-up' with the user yet.
            - "Remove buddy" and "Send Message" button (If the user is currently a buddy with that user)

    - *Messaging Screen*
        - *Components*:
            - Chat interface with message bubbles. A translation button at the end of each message bubble (translate to the primary language the user has selected) 
            - Text input field.
            - Icons for attachments and translation of their message (translated to the user's primary language).
8. ## Calendar System Screens
    - *Calendar Overview Screen*
        - *Components*:
            - Search events.
            - Filter events such as support groups, child-linked events, social groups, or educational sessions.
            - Buttons to switch between month
            - Swipe to switch weeks 
            - Tap to see the event on that day.  
            - "Add Event" button.
            - Users can see upcoming events at a glance; dates with events are clickable.
    - *Event Details Screen*
        - *Components*:
            - Event title, date, time, location.
            - Description and agenda.
            - "Join Event" button.
            - "Join Group Chat" button.
    - *Add event*
        - *Components*:
            - Input fields for Photo, Event name, Start date, Start time, End date, End time, Who can see it? (options: School name, buddy name, everyone), description, agenda, filter selection (All the filter choices in the Calendar Overview Screen screen. 
            - "Create Event" button.
    - *Group Chat Screen for Events*
        - *Components*:
            - The chat interface is similar to the messaging screen mentioned above.
            - Amount of participants
            - Enables communication among event attendees.
9. ## Forum System Screens
    - *Forum Categories Screen*
        - *Components*:
            - List of topic categories with icons (e.g., Education, Healthcare, Culture).
            - Search bar.
    - *Topic Thread Screen*
        - *Components*:
            - List of threads under a category.
            - Thread title, snippet, number of replies.
            - "Start New Thread" button.
            - Users can browse existing discussions or start new ones. This could instead be like articles and forum posts similar to that of health apps etc.
    - *Discussion Screen*
        - *Components*:
            - Original post at the top.
            - Replies in chronological order.
            - Text input field to reply.
            - Like, share buttons.
10. ## Interactive Map Screen
    - *Components*:
        - World map with pins or highlighted regions representing users' origins.
        - Zoom and pan functionality.
        - Legend explaining colours/pins.
        - Option to filter by specific criteria.
        - Users can explore community diversity; clicking on regions shows related user profiles.
        - List view or Map view (could be a connection to buddy up page)
11. ## Profile Screen
    - *Components*:
        - User's profile picture, name, brief bio.
        - Editable sections for personal information, interests, settings.
        - "My Buddies," "My Events," "My Posts" sections.
12. ## Settings Screen
    - *Components*:
        - Language preferences.
        - Notification settings.
        - Privacy options.
        - Help and support.
        - Logout button.