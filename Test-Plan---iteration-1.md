## Test Scope

Testing activities for this iteration will focus on user story R1 and R2. Here are some information about these user stories.

<img alt="1" width="425" height="350" src="https://user-images.githubusercontent.com/59832457/138052439-2f70a3e1-ed81-4b0e-b5c4-49b3396633a2.png">
<img width="425" height="350" alt="2" src="https://user-images.githubusercontent.com/59832457/138052452-17011f09-2795-4229-81f9-528b32e90ed6.png">

## What to test

#### 1. Test end-point that provided by GOV
* Test whether or not end-point is fetch-able
* Test whether or not, information provided by GOV are contain at least

   - Name
   - SureName
   - BirthDate
   - Citizen ID
   - Occupation
   - Address
   - Registration TimeStamp
   - ReservationID

* Test whether or not, information provided by GOV are in the right format and type

   - ReservationID: integer
   - name: string
   - surname: string
   - birthdate: date
   - citizenID: string
   - occupation: string
   - address: string
   - register_timestamp: datetime

#### 2. Test end-point for fetching data from internal database

* Test param /people/all
* Test param /people/by_date/{dd-mm-yyyy}
* Test param /people/add_people

#### 3. Test priority assignment

* Test age calculation function
* Test priority assignment function
   - user who is doctor and nurse will be in priority level 1
   - user who older that 60 will be in priority level 2
   - off-by-one error
   - doctor and nurse who older than 60 year old will still classified as level 1
   - user who is not a doctor or nurse and younger than 60 will be in priority level 3
* Test update information function
   - after assign priority, JSON data suppose to have one more key which is priority level

### Test Schedule

### Entry/Exit Criteria

### Test Approach

### What is NOT tested