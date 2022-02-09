## Below are the preliminary Use Cases for uOttawa Live Tour  

### Use Case: Start Tour
Summary: User starts a live tour of uOttawa

Preconditions: GPS and Camera permissions are enabled

Postconditions: 

Basic flow:
1. User selects Guided Tour
1. Instructions are displayed on screen
1. User selects Start
1. Tabaret Hall is detected
1. Proceeds to Building Detected Use Case

Alternate paths:

4.1 a) User is not on campus

4.1 b) Error message is displayed

4.2 a) Tabaret hall is not detected

4.2 b) Directions to Tabaret Hall are displayed
		
### Use Case: Change Language
Summary: User selects preferred language for the application

Preconditions:

Postconditions: language is updated
Basic flow:
1. User selects settings icon
1. User selects Languages
1. English/French toggle is selected

Alternate paths:

### Use Case: Building Detected
Summary: A supported uOttawa building is detected and appropriate information is displayed

Preconditions: Building is identified by back facing camera

Postconditions: Building information is displayed

Basic flow:
1. Information regarding building information is requested to server
1. Server sends corresponding building information to user
1. Information is displayed in AR environment
1. Building is highlighted in AR map

Alternate paths:

1.2 a) Server cannot be contacted

1.2 b) Error message is displayed with retry button

### Use Case: Next building
Summary: User continues tour by proceeding to next building

Preconditions: Current building information is displayed

Postconditions: User is directed to next building

Basic flow:
1. User closes building information
1. User selects Next button
1. Directions to the next building are displayed
1. AR map is updated with next building

Alternate paths:

2.1 a) User is on last building of tour

2.1 b) Proceeds to Finish Tour Use Case

### Use Case: Off Route
Summary: User is no longer on the uOttawa campus

Preconditions: Tour/Free Roam has begun

Postconditions: 

Basic flow:
1. User deviates from campus grounds
1. Error message is displayed to user
1. Option to Retry or Terminate session are given

Alternate paths:

### Use Case: Finish Tour
Summary: User finishes the live tour of uOttawa

Preconditions: Information of final building is displayed

Postconditions: User is returned to main menu

Basic flow:
1. User closes building information
1. Completion message is displayed to the user
1. Application returns to main menu

Alternate paths:

### Use Case: In Range of Building
Summary: User approaches a building and visual indication is displayed

Preconditions: Tour/Free Roam has begun

Postconditions: Building location is marked

Basic flow:
1. User approaches within X meters of a uOttawa building
1. Pinmarker is placed at building location
1. Building name is displayed

Alternate paths: