Today we had a code review together with Joost, we both entered the conversation with a different question.

**Sjors’ question:**  
_“For our application we use a lot of different routes which quickly becomes a mess in our server.js file. How can we improve this to a much cleaner file and better structure?”_

**Wessel’s question:**  
_“We are looking for additional technologies that we can use to expand our project. (Our current ideas are: Service Worker (push-notifications and caching), real-time notifications and localStorage)”_

**Feedback from Joost:**  
* Use Nuxt or Express Router for the routing
* Use Vue to render components

**Our approach on the feedback from Joost**  
* We went for the Express Routing because considering the size of our application Vue/Nuxt would be a little bit overkill.
* Use Vanilla Web Components (Custom Elements, HTML templating and Shadow DOM)
* Implementing a Service Worker to handle push-notifications, caching and offline.
* Implementing Socket.io for real-time announcements
* Implementing LocalStorage to keep track of personal preferences and read announcements.

**We also want to ensure that the portal:**  
* is responsive
* usable in every modern browser
* includes Progressive Enhancements
