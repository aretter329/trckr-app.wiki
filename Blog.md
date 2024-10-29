## Progress tracker

As of 9/20:
- Able to query db & make mutations to tables using Apollo & GraphQL 
- Very basic routing setup 
- Have Django, Vue, and SQLite talking to each other 
- Basic models for programs, tags, and profiles (may adjust profiles when implementing users) 

Next goals: 
- Learn about registering & authenticating users -- completed 9/25
- Implement user registration & authentication -- completed 9/25
- Connect programs to their authors (users who wrote the programs when logged in) -- completed 9/27

As of 9/27: 
- Implemented user account creation
- Created login/logout pages
- Implemented user authentication  
- Began work on program writing front-end 
- Improved program display front-end 
- Created ‘mutations’ file to organize API queries/mutations
- Programs are now 'connected' to their authors 

Next goals: 
**- enforce user authorization for all pages (except login) **
- update mutations for program creation - completed 9/30
- determine model structure for programs - completed 10/1
**- finalize program creation front-end  **
**- begin work on program editing functionality **

As of 10/6: 
- updated mutations for program creation (one mutation rather than multiple chained smaller ones) 
- updated the database to account for these program creation changes 
- programs can now be assigned to specific athletes
- exercises can now be split into boxes and rearranged with drag & drop front end functionality 

Next goals: 
- re-work program model to account for blocks - completed 10/23
- allow athletes to record workouts - completed 10/29
- display recorded workouts - completed 10/29

As of 10/29: 
- Model accounts for blocking exercises
- Athletes can record / see their completed workouts 

Next Goals: 
**- Allow coaches to see who has completed the workouts **
**- Add detail to programs/workouts to assign calendar dates  **
**- Allow athletes to edit workouts after completing them **
  **- only allow one 'attempt' at a workout for a given day of a program (you can only do day 1 workout 1 once)**


