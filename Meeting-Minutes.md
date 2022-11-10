The primary channel for communication between teammates will be our Discord channel. However, all meetings and voice calls will have meeting minutes recorded here.

## 2022/01/27
* Contacted Trystan Beaulieu as a potential client for the project as well as Lucien Levreault in regards to accessing a macOS device.
* Discussed details of the application's functionality
* Outlined the project's initial requirements 

## 2022/02/02
* Replied to Monique Boucher about being a potential client.
* Spent lots of time discussing different ways to display the information about buildings and if there was a way we could provide some kind of support for indoor navigation (for the services Monique requested). Tried to come to an understanding between all 4 of us as to how we see this info displayed.

## 2022/02/04
* Divided up work to do User Stories, Use Cases, story boarding and research into architecture over the weekend
* Discussed goals for MVP
* Discussed ways for everybody to test/build the app
* Discussed options for two design questions to think about and revisit next meeting: How to start the tour if people are not at the starting point(ie. how to direct them there)? and When do we start showing items in AR (ie. we don't want to show everything all the time, might be hard on phone)?

## 2022/02/07
* Reviewed everybody's work on User Stories, Use Cases, story boarding and research into architecture
* The story boards led to some discussion over the design of the UI and its goals. Specifically, there was a discussion about whether to drop the 3D map of the campus in AR and replace it with a more standard 2D map on the bottom third of the device screen during navigation. The second option would require less work and allow us to focus on other more key parts of the app at the cost of some of the uniqueness of the UI.
* The architecture research led to lots of discussion about different alternatives for frameworks and libraries to use to build the directions and navigation portion of the app. Several options will be investigated: AR + GPS (a unity asset), ARCore Cloud Anchors (a google service) or just building our own system (other options are still new and we're not sure of how good they are). The plan is to test out these different options and compare them to determine the best one

## 2022/02/08
* Reviewed results of investigations into the different frameworks (mentioned in previous meeting minutes)
* Investigated how to integrate ARCore Cloud Anchors into Unity together since it is difficult to find anything on even which library/asset to use to do so even though the documentation says it should be possible (it just doesn't say how)
* Came up with alternatives to the libraries/frameworks already investigated since each of them had issues that we might be able to work around but would still present problems

## 2022/02/09
* Prepped for meeting with potential client

## 2022/02/14
* Worked together to get the Cloud Anchors Unity sample up and running so it can be tested
* Added all our tasks to GitHub Issues
* Assigned tasks for first Sprint

## 2022/02/18
* Met with Rahatara to discuss current progress

## 2022/02/22(21?)
* Alan showed his working 3D map and arrow model
* Other sprint updates from teammates and general check-in of tasks

## 2022/02/25
* Met up to respond to Jolianne's email and schedule meeting with her
* Angelica explained GitHub setup for CI with tests
* Spent a lot of time fixing Clouds Demo to try and figure out why it doesn't work on phones other than Loïc's
* Spent a lot of time trying to figure out why GitHub wasn't letting Haifa commit to it
* Finished Sprint 1 so we discussed where we are and what our next steps are
* Refined our current task list further and assigned tasks for Sprint 2

## 2022/03/01
* Met with Jolianne to discuss possibly being a client
* Met afterwards to set meeting time with Rahatara and discuss how to debug in Unity
* Debugged cloud anchors app not working on one teammate's computer but working fine on another's

## 2022/03/08
* Wrote reply to Joilanne to set up meeting
* Everybody provided updates on their progress towards Sprint goals
* Alan demoed his guidance to start of tour
* Angelica explained the PathManager and path guidance between tour stops
* Worked on fixing bug that prevents Git from pushing after Firebase is integrated into Unity

## 2022/03/11
* Set up meeting with Joilanne
* Alan demoed his updates to the start of app guidance
* Everyone gave updates on their progress

## 2022/03/13
* Discussed new Firebase issue
* Discussed everybody's progress and what's left to be done on the app since we've only got about 3 weeks

## 2022/03/14
* Loic fixed the Firebase issue! :)
* Sorted out who is doing what for sprint 3
* Dealt with Haifa's git merging issue

## 2022/03/16 - Client Meeting
* Gave Joilanne link to repo
* Went over requirements, mockups and our plan for what will be completed this semester vs next semester
* Alan and Loic demoed the university map and cloud anchors respectively
* Set up remaining meetings for the rest of the semester

## 2022/03/22
* Discussed whether team members want to spend some time working on the project over the summer --> Yes, but with reduced and irregular hours compared to currently
* Quickly discussed app icon ideas 
* Resolved conflict issues in Haifa's UI branch pull request to main
* Everyone gave updates on current progress of their assigned tasks
* Discussed issue Angelica has been having with path markers offset due to GPS inaccuracies

## 2022/03/25
* Gave updates on current work
* Angelica further explained drift issue with the GPS waypoints more (with videos) and options were discussed
* Alan gave a quick demo about possibly adding touch highlighting to the buildings on the map, due the amount of work that would be required it was decided that, at least for now, this would not be continued and added as a feature for the app

## 2022/03/29
* Set up next Sprint 
* Discussed what's left to do and how we're going to get it done
* Briefly discussed what's needed to fit everything together
* Everybody gave updates on current work

## 2022/04/01 - Client Meeting
* Discuss meeting over summer, will revisit in first week of May when everyone knows their work schedule
* Updated Jolianne on our current progress and invited her to our semester end presentation
* Requested resources for the final tour, Jolianne said she'd send them later
* Jolianne requested an iPhone version of the app sometime over the summer so that she can test it out herself
* Alan presented video of the 3D map to be used during the tour for a demo

## 2022/04/02
* Discuss updates on progress
* Alan demoed an update to the 3D map
* Planned out what needs to be done before Friday so we can be ready for the presentation on Monday

## 2022/04/07
* Discussed what's left to be done before the presentation
* Gave updates on the different tasks that people have been working on

## 2022/04/08
* Created the presentation slides for the final presentation/figured out what we wanted to talk about

## Break for Summer
(Over summer we had 4 client meetings: May 31, June 28, July 26 and Aug 23)

## 2022/09/12
* Synced back up after the break
* Tried to get MacBook from Prof working
* Assigned tasks to everybody for the first sprint

## 2022/09/29
* Covered changes to Google's Cloud Anchors API and what new things they have
* Discussed what we want to track for our presentation
* Set tasks for next sprint
* Discussed how we want the back/exit tour button to look on the app

## 2022/10/06 - Client Meeting
* Set up meetings for rest of semester
* Updated client on status of Google's API change, and building on iOS
* Client will review the tour script
* Talked about how to get a copy of the app to the client

## 2022/10/06
* Final review of script before sending it to client
* Tested updates to Google API to help decide whether to continue current method or switch to Google

## 2022/10/13
* Gave each other status updates
* Discussed possible solutions to the positioning issues
* Met with TA to give status update

## 2022/10/17
* Worked on Midterm presentation

## 2022/10/19
* Refined Midterm presentation and practiced it

## 2022/10/20 - Client Meeting
* Gave updates on progress: Text to audio recordings, updating UI, still moving to new API, adding automated tests, still fixing positioning
* Discussed and decided to drop the Roam mode from the app
* discussed how to get the app to them so they can test it

## 2022/11/3
* Went through all remaining tasks to develop plan for what needs to be done before end of semester
* Assigned tasks for Sprint 9
* Resolved issue where two teammates were working on the same part of the app(the Dialogues) but using different versions
* Decided to drop the settings menu (since it basically serves no purpose because we can't update GPS and Camera permissions via the app)

## 2022/11/10 - Client Meeting
* Worked out when we will come in to give them a copy of the app for testing next week
* provided updates on app development: changing positioning system again, redid most of the UI, removed the settings menu, added a simple tutorial to the beginning of the app, general polish behind the scenes

## 2022/11/10
* Alan demoed the arrows added to the AR map and some other UI improvements
* Decided on exact time and plan we would go to clients office to demo app
* Decided on time to meet with the TA
