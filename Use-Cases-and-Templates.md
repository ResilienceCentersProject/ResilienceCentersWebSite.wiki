## Use Cases:
![use cases](https://user-images.githubusercontent.com/63553356/79895856-39a9e480-8410-11ea-9d8d-b5335888d8cd.JPG)

***

## Templates:

| Name  | Access files for downloading |
| -- | -- |
|Brief Description| This use case allows authorized users to access files uploaded by the Resilience Centers|
|Actors | Authorized Users  |
|Pre-conditions| User has entry code, and is now browsing any of the pages on site |
|Basic Flow |   1. login button clicked<br/>   2. entry code is submitted<br/>   3. code verified as correct<br/>   4. access to files is permitted<br/>   5. user can access any of the folders and download the files inside|
|Post-condition |Folders containing files by subject appear on screen. User can navigate between tags and is still loged in. User can log-out manually or when exiting site.|
|Exception Flow| 1. login button clicked<br/>2. entry code is submitted<br/>3. code is incorrect<br>4. warning message appears|
|Exception post-condition | User stays on current page|

***

| Name  | Display Resilience Center|
| ------------- | ------------- |
| Brief Description |This use case allows the general public to view information about any given Resilience Center |
| Actors  | General Public|
| Pre-conditions | NON|
| Basic Flow  |   1. Resilience Center by geographical area tag is clicked<br/>   2. dropdown containing all various centers appears<br/>   3. user selects wanted Resilience Center<br/>   4. information relevant to the selected center appears on screen|
| Post-condition  | User can see specific details of the chosen center |
| Exception Flow  | NON |
| Exception post-condition  | NON |

***

| Name  | Contact Us|
| ------------- | ------------- |
| Brief Description | This use case allows the general public to fill a form, which will be sent to the Coalition secretary's email|
| Actors  | General Public|
| Pre-conditions | User is now browsing any of the pages on site |
| Basic Flow<br/>|   1. Contact-Us tag is clicked<br/>   2. Dropdown, text-boxes and send-button  appear on page<br/> 3. User fills in name<br/> 4. User fills in phone-number<br/> 5. User fills in email address<br/>  3. User selects subject using dropdown<br/>   4.User fills in message content<br/>5. User clicks "SEND"|
| Post condition<br/> | Message is sent to Coalition secretary's email. Confirmation message appears on the screen |
| Exception Flow  | NON |
| Exception post-condition  | NON |