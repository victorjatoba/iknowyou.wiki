# Project Design

## Database Specification

![](https://github.com/victorjatoba/iknowyou/blob/develop/backend/userDocs/Entities.png)

## Backend Endpoints
The back-end is running on localhost:8080

* http://{base-url}/api/patients

Retrieves a list of all patients

* http://{base-url}/api/patients/{id}

Retrieves the patient basic information of a defined patient by id.

* http://{base-url}/api/history/{id}

Retrieves all the medical history of a single patient. Id is the patient id.

* http://{base-url}/api/patientdetail/{id}

Retrieves the patient details with the keywords filtered by Watson.