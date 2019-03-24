# Project Design

## Database Specification

![](https://github.com/victorjatoba/iknowyou/blob/develop/backend/userDocs/Entities.png)

## Backend Endpoints
The back-end is running on localhost:8080

* http://{base-url}/api/patients

Retrieves a list of all patients

`[
{
"id": 1,
"name": "Luigi Scarminio",
"age": 37,
"bloodType": "O-",
"address": "Cool Street 123",
"phone": "+55 12 12345678",
"emergencyContact": "Call Mom +55 12 987654321"
},
{
"id": 2,
"name": "Victor Jatoba",
"age": 31,
"bloodType": "AB+",
"address": "Lets Rock Street 321",
"phone": "+55 63 12345678",
"emergencyContact": "Call Wife +55 63 987654321"
}
]`


* http://{base-url}/api/patients/{id}

Retrieves the patient basic information of a defined patient by id.

`{
"id": 1,
"name": "Luigi Scarminio",
"age": 37,
"bloodType": "O-",
"address": "Cool Street 123",
"phone": "+55 12 12345678",
"emergencyContact": "Call Mom +55 12 987654321"
}`


* http://{base-url}/api/history/{id}

Retrieves all the medical history of a single patient. Id is the patient id.

`[
{
"id": 1,
"historyDate": "2019-03-24",
"note": "Headache at previous night. Took tylenol but the symptons still there.",
"patient_id": 1
},
{
"id": 2,
"historyDate": "2019-01-13",
"note": "Had nausea and headache previous night. Took 150mg Tylenol",
"patient_id": 1
},
{
"id": 3,
"historyDate": "2018-12-30",
"note": "The patients complains about continuous headache after being hit by a falling tree. Took on Aspirin.",
"patient_id": 1
}
]`

* http://{base-url}/api/patientdetail/{id}

Retrieves the patient details with the keywords filtered by Watson.

`{
"patient": {
"id": 1,
"name": "Luigi Scarminio",
"age": 37,
"bloodType": "O-",
"address": "Cool Street 123",
"phone": "+55 12 12345678",
"emergencyContact": "Call Mom +55 12 987654321"
},
"keywords": [
"150mg Tylenol",
"previous night",
"falling tree",
"continuous headache",
"Headache"
]
}`