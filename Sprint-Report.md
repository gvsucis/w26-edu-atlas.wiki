# Sprint 1

## Sprint Definition
- Define system architecture
- Set up repositories, and skeleton of project
- Implement prototype of app
- Research AI agents and AI workflow

---

## Sprint 1 Report
**Prepared by: Kenan, Zander, Sidarth**

### Intended Progress
*Give a broad overview, then each team member should Describe the features/components you planned to complete by the end of this sprint (the sprint backlog summarized at a high level).*

**Kenan Velagic:** The sponsor had changed the objective of the project so we didn't have the architecture really set up up until shortly after the feasibility study. Once the team understood that we would be creating a desktop application, using a LLM and training it into an agent, and integrating a lesson planner for the teacher into wearable Meta glasses, it became clear what we needed to use. We decided on using Electron for the desktop application. The reason being is because it is cross platform across all three operating systems, and since it is being ran on computers instead of phones, the performance hit should be nowhere near as bad as using React Native on a non-native mobile phone. We decided to use the language Typescript for its explicit variable types, ESLinter for errors, and usage of Interfaces/Types to help structure objects. Off of that, we use the React library since I've been already familiar with it for just a little over a year now. It is the most used library for frontend development nowadays within he job ecosystem, and it is pretty easy to use once you understand useState, useEffect, components, controlled components (input that uses state), createContext, useContext, etc. It has an amazing ecosystem support and libraries which is no surprise. We will also be using Tailwind CSS as it makes frontend development easier with the usage of utility components.  As for the backend we did start off with Python Flask and created a small skeleton that should show how data moved through it, but instead we are deciding to use the FastAPI since it has more conventions to follow, and overall seems to be a more suitable framework for us. We plan to migrate this within the next sprint. What we've done so far was quite bit a work to be honest. For the first week or so we had to research into AI Agents and how a software engineer would approach training them and the process of doing so. Then, we had to create a skeleton of the application and present our findings to the sponsor. After that, the sponsor requested that we create a prototype of the application, and come with an architecture diagram. I set up the scaffolding of the project, then Zander and Sidarth wanted to work on features of the application (primarily the components for the main application). They had done the card, badge, button, alert, select, label, separator, input, dashboard, and control-panel components. I finished the sheet, tabs, slider, switch,and textarea components and took all the features to implement it within the starting file of the application so we can have these go from feature branch to development. Once we can confirm it is good, then it will go to main branch. Any software breaking bugs will then be moved into the bugs branch.

**Zander Barth:** While we didn't have a clear picture of what needed to be done until a bit into the sprint, I went in with a couple of goals: Research which tools would be right for the job, and how viable our plan was. I would then use what I learned to make a diagram for the backend

**Sidarth Sirimalla:** I plan on having a report ready that will contain the information regarding the rules and laws. These are the Michigan state laws that are related to privacy policy in schools.

### Progress Reflection
*Give a broad overview, then each team member should Reflect on the progress of the team to date. Where are things going particularly well? What lessons have been learned so far? What has been accomplished? It is particularly nice if you can include links to the major commits in github (e.g., "I wrote a cool feature (c06c6eb) that does the following…")*

**Kenan Velagic:** I believe that the the project itself is actually doing really well. Everyone communicates, does their work, and shows up on time for meetings. Everyone is responsible for what they do, so I really have no complaints about that aspect of the project. The only issue I have is that for a group of three, me included, I feel using Slack, Clockify,  Jira, and this many branches may be a little overwhelming. I appreciate that it does mimic how real life development would go, but at the same time this class takes a lot of effort and time out of my days. The team is definitely in a good spot, as we have the frontend for the most part down and needing to have a few changes such as integrating Bloom's Taxonomy more into the app. We also need to change the Control Panel into having less redundant options for the client to pick from, and start on migrating the backend into the FastAPI framework. We also need to start with an AI LLM and train it into an Agent so that it can parse requests and give lesson planners back as a response. The group has decided that we will use Google Gemini already. A problem we did have was honestly from the every changing project details since the client didn't exactly know what they wanted in the beginning. Also, they still haven't received the Meta glasses so we aren't able to test out the SDK yet and see if it is really possible to integrate visual lesson planner tips. I also kind of realized that the group isn't use to doing features without seeing a main entry point of the app. It was a bit hard since we all had to speak of what components are needed and implemented before we conjoin everything. I didn't really do any work until they had completed the control-panel and dashboard, so I know how to implement my components. Because of that, we kind of held onto our components and didn't really commit until the last days of the sprint. If there is anything I learned is in the world of development you wanna thoroughly plan out everything in advance, and get everything you need since that really set us back for a week or two.

**Zander Barth:** I learned that our project would be much simpler without having teachers input existing lesson plans. Not only is it a bit counterintuitive to the whole idea of EduAtlas, but it simplifies things because we don't need to store teacher documents and parse through them to produce output. I also starting learning a bit of React where I created a few frontend elements

**Sidarth Sirimalla:** Now that we have a bit more clarity on where the project is going towards, the team. And with knowing what to do, the team has been great at communicating each others responsibilities and what part we will be working on, helping when there is question. 

### Problems Encountered
*Give a broad overview, then each team member should Comment on any significant problems with technical progress or group management. Have there been any substantial changes made to effort estimation and why?*

**Kenan Velagic:** There wasn't any problems with technical progress other than being kind of confused as to how to make our the features one by one without knowing how the app would look or need. We had to meet up quite a few times to describe what the app would need, and where. Like for example, we implemented components for inputs so they can follow a general style for wherever they are used throughout the application. What we were unsure about was where to use it or how the app would really look so we had trouble styling these components. I think once the dashboard and component came through, it became clear as to how we would make the rest of the components. Not having a main entry point of the file was a bit difficult is what I am saying. As for group management there is no problems here. The only problem in that aspect was getting late information from the client sponsor, since details were getting changed almost every week for the first 2-3 weeks.

**Zander Barth:** 

**Sidarth Sirimalla:** The only hiccup was when we did not have a clear picture of the goal of the project, but once we got a clear understanding we were able to work. 

### Projected Progress
*Give a broad overview, then each team member should reflect on any changes to the backlog (if any) for the next sprint. Once the team velocity is established (consult your velocity chart) this information should be used in planning sprint backlogs. Any major deviations from average velocity should be justified in the report.*

**Kenan Velagic:** There were changes within the sprint, but only because we got new information from the sponsor client as to what to really make. Like, at first we were supposed to make a full stack web application, then it was mobile, and finally they requested that we instead do a desktop application since teachers are more inclined to use that more than anything. For the next sprint we are going to:
- Transition Flask framework to FastAPI for the backend
- Implement Bloom's taxonomy more into the frontend
- Reduce control panel settings
- Integrate the LLM into the app
- Train this LLM into an AI Agent
- Research more about AI workflows
- Implement these AI workflows while we make the agent
- Finish up the backend to integrate this AI Agent to give responses about a lesson planner depending on the input of what the teacher is going to teach
- If possible, to have a rough draft of the entire app by the end of this sprint and complete it within the next one, so we may start working on the Meta glasses

**Zander Barth:** We should be able to get more into the project itself this upcoming sprint, now that we are dialed into what to do and how to do it. So, there should be more project items being completed and less planning

**Sidarth Sirimalla:** Now that there is  clarity, we can get more things done for the project and have a smooth work and sprint.  

### Update of burn down chart
*Update your burn down chart according to the progress made and new effort estimates that you can make after the most recent experiences.*

### Teamwork Reflections
*Team reflections specifically detailing what is working well for the team, and areas in which the team needs to improve.*

**Kenan:** The team doesn't need any areas of improvement in my eyes. What is working really well is our communication. Professors and software engineers have stressed out to me plenty of times that communication is key. With communication, we will be able to know deadlines and what to do and when. WIthout it, the whole project can fall apart quickly. Because of the communication we are all doing our work on time, and helping each other if a question arises. 

### Conclusion
*Brief overview of the status of the group and project overall.*

**Kenan:** I believe I described this within the past answers, but I'll do it again. The status of the group is healthy and what I mean by that is we're all ready for the next sprint since we finished everything needed within the last sprint. The client sponsor really liked our prototype, and we have a clear plan for the next sprint. What is more of an issue is trying to upkeep the Jira, Clockify, and everything else since this group likes to primarily communicate through SMS messages for what is needed, but I'll make sure regardless to keep the Jira updated as well. Very good so far.

---
# Sprint 2 presentation link:
https://docs.google.com/presentation/d/1hT8mJEnkLC1j5dCCyepVOvHdfYjbrdGrUBYAg2jTtyw/edit?usp=sharing

---

# Sprint 3 Report
**Prepared by: Kenan Velagic, Zander Barth, Sidarth Sirimalla**

## Sprint Definition
- Complete backend migration to FastAPI
- Integrate frontend with backend
- Train AI Agent
- Implement AI Agent with backend
- Explore Meta Glasses capabilities
- Polish Frontend

---

## Intended Progress

This sprint was centered around getting the AI pipeline operational and connecting the two halves of the application together. The team also finally received the Meta glasses after waiting since Sprint 1, so exploring that integration became an additional goal.

**Kenan Velagic:** My goals this sprint were to finish converting the backend environment to FastAPI, which also carried over from a merge conflict at the end of Sprint 2. Lastly, I'd also like to polish the frontend into its final state and to begin integrating the frontend with the backend so data can flow between them.

**Zander Barth:** This sprint I aimed to create a validation pipeline for the AI response so that we can be confident in our results. I also wanted to structure the material generation so that it followed a format. I also hoped to connect the AI to the frontend once the backend and frontend were mature enough.

**Sidarth Sirimalla:** For this sprint, I focused on the glasses and its functions, and the next steps to integrate it into our system, along with the web application and the AI model.

---

## Progress Reflection

Sprint 3 marks a meaningful turning point for the project. The backend is now fully on FastAPI, the frontend has been polished and connected to the backend, and the AI agent work is almost finished. All is left is syncing it with the backend.

**Kenan Velagic:** This sprint I feel like I made solid progress for the team. I started on the frontend, keeping user experience at the forefront of what I was doing. I added a profile system so teachers can enter their name and the school they teach at, which gets displayed in the app. I also plan to extend this with email so that AI-generated materials can automatically be saved to a Google Drive folder shared with them. From there, I synced the control panel metrics with whatever settings the user has selected. If a teacher bumps up the reading level, the language and word complexity statistics update to reflect that in real time, making the control panel feel actually useful rather than just decorative. I also removed redundant options, cleaned up the selection inputs, and polished the label text. After, I implemented save configuration and reset configuration so teachers can preserve their preferred settings or wipe them and start fresh. For the dashboard, I simplified Bloom's Taxonomy down to the three lower-order pillars (Remember, Understand, and Apply). On the backend, I completed the migration from Flask to FastAPI, which is a better fit for this project given its structure, conventions, and efficiency. I also made the first endpoint, /health, which the frontend sends a GET request to power an AI System status indicator in the footer. Next sprint I'll be focused on furthering that integration so that lesson plan generation requests flow from the UI all the way through to the AI agent and back.

**Zander Barth:** This sprint I didn't get as much done as I'd hoped due to me going home to see my family for spring break. However, I did set up a validation pipeline for the AI response that I will likely fine tune more next sprint. I also began the framework for the structured output, but that will have to be completed in the next sprint. 

**Sidarth Sirimalla:** As we finally got a confirmation of the glasses that we will be using for the project, I began to look into its functionalities. I switched to look into the Meta Glasses Gen 2 with Neural band, from the beginning where I was looking into the Gen 1. I did not get much further as I had some health issues to deal with and then I left for spring break, I was able to work a bit during those weeks but not a lot. 

---

## Problems Encountered

**Kenan Velagic:** No major blockers this sprint beyond resolving the leftover merge conflict. When I went onto the feature branch and merged with main, it came with a lot of merge conflicts. It was weird because after I merged with main, I thought it would update itself to match the current stable version. I solved it by rebasing and going into the merge conflict and clicking keep what I currently have for each. After that, I updated the backend and integrated it with the backend, but upon committing I hit even more errors. After about 10 minutes of looking for a solution, I realized because my git was tracking a directory that no longer exists. I unstaged those files and pushed the new updated backend. I also didn't spend as much time as I'd like over break since I wanted to relax a little after mid-term exams.

**Zander Barth:** I didn't encounter too many problems out of the ordinary, I just found myself short on time with spring break as I was busy doing stuff with family most of the time. There was a lot of trial and error and tinkering while setting up the validation, but that is expected when programming.

**Sidarth Sirimalla:** The difficulties that I encountered is that since the glasses for our project are new, they are not too developer friendly and also there is not much information on the glasses. 

---

## Projected Progress

With a stable backend and connected frontend, Sprint 4 will focus on delivering a working lesson plan generation app. Meta glasses exploration will begin running in parallel now that the hardware is in hand.

**Kenan Velagic:** Next sprint I plan to deepen the frontend-backend integration so that lesson plan generation requests are sent, processed by the AI agent, and rendered back in the UI correctly. I will possibly explore the Meta glasses if the sponsor lets us have the chance do to do so.

**Zander Barth:** Next sprint I will finalize the structured output, and hopefully connect the AI to the frontend. It would also be very good if I can set up Google authentication so that generated materials can be saved to drive, and authentication can be done without the need to pass a key around.

**Sidarth Sirimalla:** For the next sprint I plan to get a plan on integration of glasses to the web app, find the limitations of this part and then work to find work arounds for the plans that we have.

---

## Update of Burn Down Chart

<img width="1181" height="603" alt="Screenshot 2026-03-16 at 1 36 17 PM" src="https://github.com/user-attachments/assets/5bff4658-41dd-42a9-a344-8ebb8ad5127b" />

**Kenan Velagic:** While the burndown chart doesn't look ideal, the team got through most of what was needed before Sprint 3 wrapped up. The two things we didn't land were integrating the AI agent into the backend and wiring that into the frontend for lesson plan generation, as those will carry into Sprint 4. On my end, since I was the sole developer on the frontend this sprint, I kept my changes local until I was satisfied with them and ended up committing late in the sprint. I had planned to review and push everything Friday and Saturday but had some family things come up that pushed it (as well as checking Jira tasks "Done"). That's on me and something I'll be more mindful of going into the next sprint.

---

## Teamwork Reflections

**Kenan Velagic:** The team did well this sprint. Communication as always was on point. Everyone knew what they were responsible for and did their part. We've got a good dynamic where if someone has a question or runs into any problems, it gets brought up and worked through. It was also break so I understand we weren't in contact with the sponsor until school came back up, but we had plenty of work for this sprint. This sprint was also a little different compared to the ones before as we separated the work and gave a responsible engineer to finish. I believe this worked better to reduce merge conflicts, and improve efficiency of development.

**Zander Barth:** We have made good progress on this sprint and are on track. We have found a good rhythm and will continue to split up work and ask questions when needed.

**Sidarth Sirimalla:** The team is working great, and we have great communication, each member is very helpful to find solutions for any problem in the sprint steps. 

---

## Conclusion

Sprint 3 was a solid step forward. The backend is fully on FastAPI, the frontend is connected and polished, and the AI agent work is in progress. The project is entering its most critical phase: end-to-end integration. Once the AI agent is wired into the backend and the frontend can send requests and render responses, EduAtlas will essentially be functional as a product. That's the finish line we're pushing toward in Sprint 4. The team is in a good spot heading into it.

---
# Sprint 4 presentation link:
https://docs.google.com/presentation/d/1rBRtzN7FFyZwubNl1Ynkzjbb9s2GiK5Y-UkD9LOeSA8/edit?usp=sharing

---

# Sprint 5

## Sprint Definition
- Speed up AI Generation
- Fine tune Evaluator for AI Response
- Implement Google Service Drive & History Log
- Bilingual Support for AI Generation

---

## Sprint 5 Report
**Prepared by: Kenan, Zander, Sidarth**

### Intended Progress
*Give a broad overview, then each team member should Describe the features/components you planned to complete by the end of this sprint (the sprint backlog summarized at a high level).*

**Kenan Velagic:** This sprint I was supposed to complete the history log, formatting of generated materials, and evaluate the AI responses. I started the history log early, but I waited for my teammates to implement Google Service, so I didn’t work on it for long. Before the meeting with our project sponsor, the team had created an evaluator using the same model to review its responses and give them a score. However, the sponsor didn’t like that and instead wanted us to review the AI responses ourselves and document the data. I did this 10 times a week for the past two weeks. I didn’t do the formatting of generated materials because, being the last sprint, there were better areas to spend my time on. I can also format it after this sprint.

**Zander Barth:** My plan for this sprint was to focus on implementing the Google OAuth login on the frontend, and add the ability to upload generated materials to the user's Google Docs

**Sidarth Sirimalla:** This Sprint my target was to refine the Frontend and Backend of the code from my side, Along with that I worked on creating a Google Drive where all the created files will be saved for the teachers to access and make changes and download the created files like the homework, tests or quizzes. 

### Progress Reflection
*Give a broad overview, then each team member should Reflect on the progress of the team to date. Where are things going particularly well? What lessons have been learned so far? What has been accomplished? It is particularly nice if you can include links to the major commits in github (e.g., "I wrote a cool feature (c06c6eb) that does the following…")*

**Kenan Velagic:** The project is in a completed state at this point, although there are still a few areas that could be further improved. One of the main things I would focus on going forward is expanding our evaluation dataset. We currently have around 20 evaluations, that sample size is still fairly limited, and additional testing would provide more insights into the AI’s consistency. I'd also like to polish up how the UI is presented. These improvements would help make the application feel more complete. Lastly I would want the AI Agent to generate faster than it currently is. This is something we should work on even when the sprint has ended.

**Zander Barth:** I was able to accomplish my must-haves for this sprint. With all of the main functionality now implemented, it is time to just polish things up and do a bit more output evaluation. Other than that, we should get all of our documentation in order for the final paper.

**Sidarth Sirimalla:** The project is currently in a working state with all of our planned task that have been implemented and can be used for testing. The UI can be further improved based on user recommendation to further edit any places that the teachers want changes or improvements. 

### Problems Encountered
*Give a broad overview, then each team member should Comment on any significant problems with technical progress or group management. Have there been any substantial changes made to effort estimation and why?*

**Kenan Velagic:** There were no accidents this sprint.

**Zander Barth:** Google login was smooth, but when the upload was introduced, it came with some issues. I eventually just came to the conclusion that I would have to include a couple of keys that would have been nice to not need to use, but for the sake of having that main part of functionality, I settled.

**Sidarth Sirimalla:** On my end I was having some troubles with my laptop. At one point the changes I had made for the Google Drive were not effective, but in the end I was able to get them working in a clean format.

### Projected Progress
*Give a broad overview, then each team member should reflect on any changes to the backlog (if any) for the next sprint. Once the team velocity is established (consult your velocity chart) this information should be used in planning sprint backlogs. Any major deviations from average velocity should be justified in the report.*

**Kenan Velagic:** Overall, the group stayed on task and completed their work on time. The only area we did not fully test was the bilingual AI capability. Though, given the capabilities of the underlying model, it is expected that it supports multiple languages.

For this next upcoming sprint, I plan to:
- Evaluate more AI responses
- Add a favorites section to the History Log
- Add Email input for "logging in" if they choose not to use GoogleAuth
- Polish the UI

**Zander Barth:** Our progress was good, despite the large number of items that were left unfinished. We completed all of our high-weight topics.

**Sidarth Sirimalla:** The group has been great to work with, both Kenan and Zander were very helpful in any quesitions I had during the project and we communicated through out to ensure we stayed on track

### Update of burn down chart
*Update your burn down chart according to the progress made and new effort estimates that you can make after the most recent experiences.*

[Sprint 5 Burndown Chart](https://github.com/user-attachments/assets/f8e4472e-c45b-45f0-9d78-bc4811eea861)

### Teamwork Reflections
*Team reflections specifically detailing what is working well for the team, and areas in which the team needs to improve.*

**Kenan:** The team doesn't need any improvement from my perspective. The strongest aspect of the group has been our communication. Also, because we are doing a pull request based workflow instead of directly pushing changes, it has helped us avoid git branches breaking. Sadly, we did this for the last sprint instead of earlier.

**Zander Barth:** 

**Sidarth Sirimalla:** The group has been great and the best part was our communication because of which we were able to stay on track, we did encounter some issues with git, but we worked together to resolve it and move forward.

### Conclusion
*Brief overview of the status of the group and project overall.*

**Kenan:** Sprint 5 marks the final stage of our project, and overall the team has successfully delivered on the core objectives we set out to complete. Most of the system is fully functional, with the AI pipeline, frontend, and backend all working together as intended. While there are still minor areas that could be improved such as optimizing AI speed, and polishing the UI, it is in a strong and stable state.

**Zander Barth:** Like I said before, the project is in a good, functional spot. We have implemented everything we have been aiming for.

**Sidarth Sirimalla:** This Sprint is the Final stage for us in the project, we have met our goals for what we had inteded to complete on the project, with the frontend, the backend and the AI working smoothly, there is always room to optimize the interface and UI speed up the processing and small betterments 