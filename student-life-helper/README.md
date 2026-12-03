Student Life Helper

A lightweight, local-first student planner with Dashboard, Tasks and Schedule.

 Run locally

In macOS, open the Terminal application in this folder and type:

```bash
python3 -m http.server 3000
```

Go to http://localhost:3000 in your browser. Press Ctrl+C to stop the server.

 Features
- Create, edit, complete and delete tasks
- Estimated time, difficulty, due dates and day filters
- Add tasks to expand and see the lecture and YouTube links.
A monthly calendar that includes task indicators.
- Weekly class schedule and next lesson
- Browser localStorage persistence

 Limitations
This version is not connected to Microsoft Teams, Teams URLs can be saved manually.
No back-end or accounts. Data will only be stored in the browser and will be lost if the site storage is cleared.
Lectures and videos are not automatically recommended, but are manually added.
Time estimates and difficulty is set by the student.

 Privacy
Task and timetable information remain in the browser localStorage. No personal information is transmitted to a project server. Third-party links lead to the respective websites and follow the privacy policies of those websites.