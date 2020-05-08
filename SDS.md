# SDS - Software Design Specifications

## High Level Architecture
![HighLevelpic](https://user-images.githubusercontent.com/63553356/81382028-5fc0cb80-9116-11ea-9f18-3be258e59378.png)
<br/>
## Detailed Design
![lowLevelpic](https://user-images.githubusercontent.com/63553356/81382632-5e43d300-9117-11ea-8d30-887d26e6b093.jpeg)
<br/>
We will be building our site using Angular- which is structured using components, services and modules. As we are not familier with the invirement and had a hard time planning we desided to illustrate it using OOD wich we are familier with and translate the outcome to the stucture we will be working with.\
<br/>
<b>Explaining the diagram</b>
The attributes of the class represent the elements of the page, the functions of the class represent the required actions on the page.\
There are 2 types of users: Authorized users (password holders) and unauthorized users (with no password). Therefore, the authorized users class inherits from the general user class and adds a password attribute.\
All the pages in the site will have the same frame, which includes logo, navbar and links.\
When switching from one page to another, only the main content of the page will change. We expressed the idea through the function routPage().\
Some pages of the site will have folders that contain files. Therefore, in the diagram, some of the classes are consisted of the class Files.
<br/>
<br/>
### Reconstructing:
<b>Goals</b>
* The components and services will be defined in such a way that will be modular and reusable.
* Any change that will need to be made will occur in a minimal amount of places. 
* Functionalities that are reused will be specified as a service.
* Content that changes constantly will be stored in such a way that will be accessible to the pro gamer next in line.
<br/>
<b>Components:</b>
* * app- will contain the features listed in class Pages.
* * home-page
* * team-info
* * public-info
* * login
* * contact-us
* * folders
* * files
* * center-by-location
* * center-info
* * page-not-found
<br/>
<b>Services:</b>
* * data-base service
* * local-data service
<br/>
<b>Communication:</b>
* *  center-by-location will route to center-info and will inform it which of the centers it must display.
* *  folders will route to files and will inform it which of the which of the files it must display.
* *  Team-info, public-info and login will have the folders component nested in them and will need to pass informations to folders as to what infomation it must display.
* *  login will have to pass global information of withere or not a user is loged in (global but not accesable to random user).

### Data Base
The database we will use will be Firebase, and it will serve as a storage location and to execute authentication.
The database will be used to store files- pdf, pictures and some clips. There will be one passWord to store and one email.
As there our many resilieance centers and only one component to represent them (to keep the site generic) we will create a generic HTML structure for the diffrent centers and load the content from localy (in order to allow accessibility) stored JSON file. 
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

