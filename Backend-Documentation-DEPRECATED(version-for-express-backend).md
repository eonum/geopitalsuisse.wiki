# Backend Documentation
This page holds a quick overview of the backend inclusive the code structure.
## Purpose
The backend fulfills several purposes, they are listed here:
* Prepare and provide data to the frontend
* Upload and store data from a excel file
* Display database data
* User Interface for editing data

## User Interface
For editing data and uploading new data the backend gets an user interface.
### See Hospitals
Here the user can see all the hospitals in the database.
TODO: Show the address, the coordinates and the attributes connected to the hospital.
### Reload failed coordinates for hospitals
Link to reload coordinates for hospitals that the geocoder failed before.
### Upload xlsx data file
Here the user can upload an excel file with hospitals, addresses and attributes. The file should have only one sheet and the following structure:
* The data is listed in columns with the first row as the title
* The titles are: KT (Kanton), Inst (Hospital Name), Adr (Street and Number), Ort (Zip Code and City) and all the attributes. they can't be changed, beacuse the columns are identified by the title in code.
* To identify attributes the system looks them up in the database, meaning no new attributes can be introduced by uploading them, they have to be introduced in the database first.
Under the uploading feature is a list with all the uploaded files parsed in json. The user can choose a file to upload the data in the database.
## Code
![Overview Code](https://github.com/eonum/geopitalsuisse/blob/master/images/code.PNG)