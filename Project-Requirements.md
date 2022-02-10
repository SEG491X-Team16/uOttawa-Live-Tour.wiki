These are our preliminary requirements.

## Functional Requirements

**FR-01:** The app shall display the user’s current location on campus on a map in the AR environment.

**FR-02:** The app shall allow users to select a tour to take.

**FR-03:** The app shall provide directions to the next stop on the tour by displaying symbols inside the AR environment.

**FR-04:** The app shall warn the user if they are headed in the wrong direction.

**FR-05:** The app shall identify buildings on campus and display relevant information about them.

**FR-06:** The app shall use the device’s back facing camera and GPS services to identify buildings on campus.

**FR-07:** The app shall provide information about the buildings in the form of images and text in the AR environment.

**FR-08:** The app shall provide a simplified a 3D map to guide the user on the tour.

**FR-09:** The app shall not include Lees campus on the walking tour.

**FR-10:** The app shall retrieve tour information from the database.

**FR-11:** The app may provide users the option to have the info read off to them.

**FR-12:** The app may provide a second mode known as Roam. 

**FR-12-A:** In Roam mode, the app shall allow users to follow no set path and identify buildings in any order.

**FR-13:** In cases where the tour route is not accessible for people with mobility issues, the app will provide alternative directions for an accessible path that does not use stairs.

***


## Non-Functional Requirements

### Usability

**NFR-01:** The app shall have full language support in both French and English.

**NFR-02:** The app shall be available in both Android and iOS formats.

### Privacy

**NFR-03:** The app shall not record any personal info from the user.

**NFR-04:** The app shall request user permission before accessing the device’s camera or location services.


***


## Preliminary Mock-Ups

(We will clean these up and expand them once we have a more concrete idea of our app and how we want it to function. 
We want to play will AR in Unity first to get a full idea of what we can do.)

![Home Page of App](https://github.com/SEG491X-Team16/uOttawa-Live-Tour/wiki/images/mock_3_home_page.png "Home Page of App")

Figure 1. Home Page of App will have two buttons. One to start the Guided Tour. The other will start Roam mode. There will also be a button to access app settings.

![App Guidance 1](https://github.com/SEG491X-Team16/uOttawa-Live-Tour/wiki/images/mock_1_guidance.png "App Guidance 1")

Figure 2. An example of the guidance of the app during a guided tour. The arrows will be projected in the AR world. The trapezoid represents the in AR world map that will display the user's current location on campus.

![App Guidance 2](https://github.com/SEG491X-Team16/uOttawa-Live-Tour/wiki/images/mock_4_guidance_2.png "App Guidance 2")

Figure 3. Another example of the guidance in app during a guided tour. The destination will be marked in AR. 

![At a Building](https://github.com/SEG491X-Team16/uOttawa-Live-Tour/wiki/images/mock_2_at_building.png "At a Building")

Figure 4. When at a destination on the tour, images and info about the point on the tour will be displayed.