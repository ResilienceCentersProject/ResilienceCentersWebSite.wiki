# SDS - Software design specifications

## High Level Architecture
![HighLevelpic](https://user-images.githubusercontent.com/63553356/81382028-5fc0cb80-9116-11ea-9f18-3be258e59378.png)
<br/>
## Detailed Design
![lowLevelpic](https://user-images.githubusercontent.com/63553356/81382632-5e43d300-9117-11ea-8d30-887d26e6b093.jpeg)
<br/>
We will be building our site using Angular- which is structured using components, services and modules. As we are not familier with the invirement and had a hard time planning we desided to illustrate it using a class diagram, which we are familier with, and translate the outcome to the stucture we will be working with.\
<br/>
<b>Explaining the diagram:</b><br/>
The attributes of the class represent the elements of the page, the functions of the class represent the required actions on the page.\
There are 2 types of users: Authorized users (password holders) and unauthorized users (with no password). Therefore, the authorized users class inherits from the general user class and adds a password attribute.\
All the pages in the site will have the same frame, which includes logo, navbar and links.\
When switching from one page to another, only the main content of the page will change. We expressed the idea through the function routPage().\
Some pages of the site will have folders that contain files. Therefore, in the diagram, some of the classes are consisted of the class Files.
<br/>
<br/>
### Reconstructing:
<b>Goals:</b>
* The components and services will be defined in such a way that will be modular and reusable.
* Any change that will need to be made will occur in a minimal amount of places. 
* Functionalities that are reused will be specified as a service.
* Content that changes constantly will be stored in such a way that will be accessible to the programer next in line.
<br/>

<b>Components:</b>
* app- will contain the features listed in class Pages
* home-page 
* team-info
* public-info
* authorized-zone
* contact-us
* folders - a component that will be used by team-info, public-info and authorized-zone
* files - a component that will be accessed once a folder is clicked.
* center-by-location - a componant that will serve as a router to the correct center-info 
* center-info
* page-not-found - a component that will come alive once a path is not recognized.
<br/>

<b>Services:</b>
* data-base service - will contain all functions that interact with the database.
* local-data service - will contain all functions that interact with the localy stored data.
* email service - will contain all functions that send and verify the sending of the contact-us form.
<br/>

<b>Communications:</b>
<br/>
<br/>
![loading_pics_and_clips](https://user-images.githubusercontent.com/63553356/81735607-f89c7180-949d-11ea-87e9-365b3444af6f.png)
This sequence diagram is relevant for application: team-info, public-info, home-page and center-info components.
<br/>
<br/>
![load_center_text_info](https://user-images.githubusercontent.com/63553356/81735546-df93c080-949d-11ea-99ea-de205f16e6df.png)
This sequence diagram reviels the communication between application - center-by-location component to the different centers.
<br/>
<br/>
![load_folders_and_files](https://user-images.githubusercontent.com/63553356/81735584-ede1dc80-949d-11ea-8793-62b6d80c2e51.png)
This sequence diagram reviels the communication pattern of the application: team-info, public-info and authorized-zone components which all contain folders.
<br/>
<br/>
![authorization](https://user-images.githubusercontent.com/63553356/81735378-a4918d00-949d-11ea-8688-c7c45467cc0a.png)
This sequence diagram reviels the communication pattern of the application - authorized-zone component which displays folders if user enters currect password.
<br/>
<br/>
![contact_us](https://user-images.githubusercontent.com/63553356/81735502-ce4ab400-949d-11ea-811c-cf544bd9150a.png)
This sequence diagram display the information passage from the application- contact-us component once the user submits the form.

<!--* Center-by-location will route to center-info and will inform it which of the centers it must display.
* Folders will route to files and will inform it which of the files it must display.
* Team-info, public-info and authorized-zone will have the folders component nested in them and will need to pass informations to folders as to which folders it must display.
* The app component will allow the authorized component to be displayed once the pass word is given correctly. It will verify the password by connecting to the data-base service that will communicate the data-base that will allow the verifacation of the password by passing information back.
* Contact-us will communicate with the email service that will verify in turn that the form was successfully sent.
* Folders will communicate with the local-data service and display the names of the folders it must display.
* Center-by-location will communicate with the local-data service and display the names of the center it must display.
* Center-Info will communicate with the local-data service and display the text contnet JSON file relivent to the chosen center.
* Files will communicate with the data-base service that will communicate the database. In turn the service will retrieve the data and send it to the Files component.
* The team-info, public-info, home-page and center-info will communicate with the data-base service that will retrieve pictures and clips that are to be displayed in the components.--> 

### Data Base
The database we will use will be Firebase, and it will serve as a storage location and to execute authentication.
The database will be used to store files- pdf, pictures and some clips. There will be one password to store and one email.
As there are many resilieance centers and only one component to represent them (to keep the site generic) we will create a generic HTML structure for the diffrent centers and load the content from a JSON file. 
<br/>
<br/>
Generally speaking we will store the different files using their location, name of folder, name and a given sequential Id.
Each folder will have ids from 0-n.
<br/>
<br/>
<b>For illustration:<b/>  
| app-location | folder-name | file-name | id |
| --- | --- | --- | --- |
|public-info|folder x|file a|0|
|public-info|folder x|file b|1|
|team-info|folder x|file a|0|
|login|folder x|file a|0|
|login|folder x|file b|1|
|login|folder y|file a|0|
<br/>
A file will be retrieved using: app-location/folder-name/id

