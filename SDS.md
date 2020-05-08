# SDS - Software Design Specifications

## High Level Architecture
![HighLevelpic](https://user-images.githubusercontent.com/63553356/81382028-5fc0cb80-9116-11ea-9f18-3be258e59378.png)
<br/>
## Detailed Design
![lowLevelpic](https://user-images.githubusercontent.com/63553356/81382632-5e43d300-9117-11ea-8d30-887d26e6b093.jpeg)
<br/>
We represent the site structure by a class diagram.\
The attributes of the class represent the elements of the page, the functions of the class represent the required actions on the page.\
There are 2 types of users: Authorized users (password holders) and unauthorized users (passwordless). Therefore, the authorized users class inherits from the general user class and adds a password attribute.\
All the pages of the site will have the same frame, which includes logo, navbar and links.\
When switching from one page to another, only the content of the page will change. We expressed the idea through the function routPage().\
Some pages of the site will have folders that contain files. Therefore, in the diagram, some of the classes are consisted of the class Files.
<br/>
### Data Base
The database we will use will be Firebase, and it will serve as a storage location and to execute authentication.
The database will be used to store files- pdf, pictures and some clips. There will be one passWord to store and one email.
Since we havent yet got the data from the organization (one of the risks came true) and we have yet see the amounts and the actuall data we felt it onwise to plan a specific structure.
<br/>
<br/>
Generaly speeking we will store the differet files using their location, name of folder, name and a given sequential Id.
Each folder will have id's from 0-n.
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

