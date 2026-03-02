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
### Sprint 2 presentation link:
https://docs.google.com/presentation/d/1hT8mJEnkLC1j5dCCyepVOvHdfYjbrdGrUBYAg2jTtyw/edit?usp=sharing