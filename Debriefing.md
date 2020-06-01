## The assignment

The information that students need during their education is spread over different platforms and this can sometimes become confusing. Design a platform with user-friendly navigation & look and feel so that students can easily find all information in a central location.

### Main question

How do you present a large amount of information in a clear way that users can navigate through intuitively?

### Side questions

What options can you offer to let users personalise the app?
What influences on the interface do the personalisation have?
How do you maintain an overview with large amounts of data?
What is the best way to navigate through large amounts of data?
How do you maintain a intuitive navigation?

## Goals

### Main goal

Present the large amount of data in a clear manner

### Achievability

Allow users to indicate wha their preferences are
Interface should reflect personal preferences
The app uses the HvA design

### Not feasible

...

## Resources

### Github 

We'll publish the documentation and code for this project in this wiki.

### Socket.io

Using socket.io we can establish a real-time connection between the server and client. This also allows us to notify the user in the app without having to reload the page. We use this instead of XML/SOAP.

## Deliverables

Design Rational (debriefing, explanation about the problem and the code)
Product biography (process, workflow, planning, sketches/design en tests)
A working prototype with real data

What the user can do with our prototype:
The user is able to indicate what data is important to them and can (re)arrange the dashboard/homepage order to their liking. These preferences are saved in localStorage and form the new good-default interface. The user also has the option to navigate to detailpages which contain additional information and explanations about the app and it's linked external websites.

The application includes:
* A page where the user can specify their preferences 
* An overview of the most important information based on preferences (dashboard)
* Detail-pages:
    - Course overview
    - Timetables
    - Studie results
    - Studie progress
    - Staff information
    - Overview teamsites
    - Announcements
    - Mail
* A clear and intuitive navigation which allows users to navigate the app and find important information easily.