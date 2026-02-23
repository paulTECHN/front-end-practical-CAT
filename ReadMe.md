RPSafe – Student Emergency Reporting Interface
1. Project Overview

RPSafe is a mobile-first emergency reporting interface designed to help students who live off-campus quickly report dangerous or urgent situations to Student Affairs.

Many students face challenges when they are outside campus, especially during emergencies such as accidents, insecurity, or health problems. In such cases, it may be difficult to contact the right authority quickly.

This project proposes a simple mobile-style interface where students can:

- Select the seriousness of their problem
- Confirm their alert
- Send a report to Student Affairs
- View alert status

At the same time, staff members can view alerts through a dashboard interface.

This version is built using HTML and Tailwind CSS only, as required by the assignment.

2. Problem Statement

Students living off-campus may experience:

- Insecurity or threats
- Medical emergencies
- Harassment
- Environmental dangers (dark streets, broken lights, etc.)
- Urgent situations that require quick institutional response

Currently, communication may rely on:

- Phone calls
- Personal contacts
- Delayed reporting

This can slow down response time.

3. Proposed Solution

The proposed solution is a mobile-style emergency reporting system called RPSafe.

The system allows a student to:

- Log in or register
- Select the seriousness level:
  - Emergency (Life danger)
  - Moderate (Urgent support)
  - Normal (Report issue)
- Confirm before sending (to avoid accidental taps)
- View a "sent" confirmation screen
- Track alert status (UI prototype)

On the staff side:

- Staff can view alerts in a dashboard
- See student details
- See location (prototype placeholder)
- Mark the case as responded (UI only)

4. Features Implemented (UI Prototype)

Since the task required HTML and CSS only, this project focuses on the interface design.

Student Side

- Login page
- Registration page
- Home screen with three seriousness levels
- Confirmation screen
- Alert sent screen
- Profile page

Staff Side

- Staff dashboard
- Alert list cards
- Alert details page

All screens are mobile-first and designed to look like a real mobile application.

5. Technologies Used

- HTML5
- Tailwind CSS (for styling)
- Mobile-first responsive design approach
- No JavaScript or backend was used, according to the assignment requirement.

6. Design Approach

The interface was first designed in Figma as a prototype.

Key design decisions:

- Large circular emergency button (red) for visibility
- Color coding:
  - Red → Emergency
  - Orange → Moderate
  - Green → Normal
- Confirm step before sending alert
- Clean layout with soft shadows and rounded corners
- Simple navigation at bottom (like mobile apps)

The goal was to make the interface simple, fast, and easy to use in stressful situations.

7. Limitations

Because the system was built using only HTML and CSS:

- It does not send real alerts
- It does not access real GPS location
- It does not store data in a database
- Notifications are simulated

In a real implementation, this system would include:

- JavaScript for location access
- Backend (PHP or Django)
- Database for storing alerts
- Real-time notifications for staff

8. Future Improvements

If extended into a real system, RPSafe could include:

- Real-time GPS location sharing
- Push notifications to Student Affairs
- Emergency contact auto-calling
- Live tracking until help arrives
- Analytics dashboard for safety monitoring

9. Conclusion

RPSafe demonstrates how a simple, clear interface can improve communication between students and university authorities during emergency situations.

Even though this version is a UI prototype, it shows the structure and user flow of a real emergency reporting system.

The project highlights the importance of user-centered design, especially in situations where speed and clarity are critical.