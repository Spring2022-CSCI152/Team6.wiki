# 1.1 Introduction
The Bulldog Roadmap is a web page that allows users to create a roadmap for their graduation. Users will be able to create an account. They can pick the number of years they want to graduate in, the courses they will like to take, and the times they prefer to take classes during a specific semester. They can save their roadmap and view it later. Bulldog Roadmap will also have a calendar page, that will provide the users with information about each semester including holidays, start and end date of the semester, final exam dates, consultation days, and other important information. There will be a course information page where users can search for classes that are offered in a specific semester. 
 
# 1.2 Test Cases


## Login 
**Test Case 1: Check the outcome of login with the right email and password**
1. Test Steps: 
>  * Go to site
>  * Enter user email
>  * Enter password 
> * Click Submit button
2.  Test Data
> * User email 
> * Password
3. Expected result
> * The user should log in successfully

**Test Case 2: Check the outcome of login with incorrect email or password**
1. Test Steps: 
>  * Go to site
>  * Enter invalid user email or password
> * Click Submit button
2.  Test Data
> * User email 
> * Password
3. Expected result
> * User should not be able to log in 

**Test Case 2.1: Check outcome when the user email and/or password is empty and the login button is pressed**
1. Test Steps: 
>  * Go to site
> * Click Submit button
2.  Test Data
> * User email 
> * Password
3. Expected result
> * User should not be able to log in 

## Create a new account
**Test Case 1: Check the response when a user enters a valid email address, password, and first and last name.**
1. Test Steps: 
>  * Enter a valid email address
> * Enter a password that meets minimum requirements
> * Enter user information such as first and last name. 
2.  Test Data 
> * Password
> * Email address
> * First name
> * Last name
3. Expected result
> * It should successfully create an account for the user

**Test Case 2: Check the response when the user is already registered**
1. Test Steps
>  * Enter existing email address
> * Enter a password that meets the requirement
> * Enter user information of first and last name
2.  Test Data
> * Password
> * Email address
> * First name
> * Last name
3. Expected result
> * It should return with an error message. 

## View Profile/Edit Proflie
**Test Case 1: Check the result of the model with no major selected**
1. Test Steps: 
>  * Go to site
>  * Ensure no major is selected
>  * Select option to view the main menu
> * Click Submit button
2.  Test Data
> * N/A
3. Expected result
> * Not to update major section

**Test Case 2: Check the result of the model to update the first and last name**
1. Test Steps: 
>  * Go to site
>  * Select update button
>  * Enter new first name and last name
> * Click Submit button
2.  Test Data
> * First name 
> * Last name 
3. Expected result
> * The system should be able to update the first and last name.

**Test Case 3: Check the result of the model to update year of school of user**
1. Test Steps: 
>  * Go to site
>  * Select update button
>  * Enter updated year button
> * Click Submit button
2.  Test Data
> * Year 
3. Expected result
> * The system should be able to update the year of user
 

**Test Case 4: Check the result of the model to update expected graduation year**
1. Test Steps: 
>  * Go to site
>  * Select update button
>  * Enter updated expected gradution year
> * Click Submit button
2.  Test Data
> * Expected Graduation Year 
3. Expected result
> * The system should be able to update the expected graduation year of user 


## Search Class
**Test Case 1: Check results of entering a valid class number**
1. Test Steps: 
>  * Enter the valid class number 
>  * Click submit button
2.  Test Data
> * Class Number
3. Expected result
> * User should be able to view class

**Test Case 2: Check results of entering an invalid class number**
1. Test Steps: 
>  * Enter the valid class number 
>  * Click submit button
2.  Test Data
> * Class Number
3. Expected result
> * User should be able to view class


## View Class Information
**Test Case 1: Check class name if it matched with the provided information**
1. Test Steps: 
>  * Enter class name 
>  * Enter information of the class
>  * Click Submit button
2.  Test Data
> * Information inputted by the user
3. Expected result
> * Input data should match with systems class names

**Test Case 2: Check the class schedule if it matched with the provided information**
1. Test Steps: 
> * Submit class schedule 
2. Test Data: 
> * Class schedule 
3. Expected Results 
> * Professor should match to information user entered

**Test Case 3: Check term available if it matched with the provided information**
1. Test Steps: 
> * Submit class schedule 
2. Test Data: 
> * Term Month and Year
3. Expected Results 
> * Information on term data should be displayed with the information provided by the user.

## Create Roadmap 
**Test Case 1: Check the response when valid classes are selected**
1. Test Steps:
> * Select classes(electives that you want to take)
> * Pick the number of years you want to finish your degree in 
2. Test data:
> * Major
> * Electives
> * number of years
3. Expected results:
> * Returns a number year roadmap for selected major with selected electives

**Test Case 2: Check the response when invalid classes for the selected semester are selected**
1. Test Steps:
> * Pick a major
> * Select classes for each semester
> * Select class not offered during the semester 
> * Click submit button
2. Test Data
> * Classes of offered semester 
3. Expected Results:
> * User is given the warning to add class to the schedule 

# 1.3 WireFrame
## Login 
<img width="769" alt="Login" src="https://user-images.githubusercontent.com/90004132/167319009-65b7faca-1c65-43c0-9c04-437659e228d1.png">

## Sign In
<img width="768" alt="Sign In" src="https://user-images.githubusercontent.com/90004132/167319013-f1912d2d-8b41-41ae-94ec-cc63f64d24d9.png">

## Home Page
<img width="818" alt="Home" src="https://user-images.githubusercontent.com/90004132/167502134-2d643e40-dc05-486e-8901-1711e9aaccca.png">

## Calendar
<img width="770" alt="Calendar" src="https://user-images.githubusercontent.com/90004132/167319020-90bbc296-ec1c-49f1-a735-5c76106e5fbd.png">

## Profile
<img width="729" alt="Proflie" src="https://user-images.githubusercontent.com/90004132/167319023-dba631ce-8f01-4aae-bf78-aeacfeebc407.png">
<img width="767" alt="Edit Profile" src="https://user-images.githubusercontent.com/90004132/167319027-e8378993-7ace-4040-bddb-b047a49f588d.png">

## Roadmap 
<img width="769" alt="Roadmap" src="https://user-images.githubusercontent.com/90004132/167319031-6af8c1d0-4c31-4573-add7-9c331e362ec3.png">

## Courses 
<img width="768" alt="Courses" src="https://user-images.githubusercontent.com/90004132/167319037-f9dfe6f7-906a-4d50-9e53-6c1585f0b54d.png">
<img width="770" alt="Course Info" src="https://user-images.githubusercontent.com/90004132/167319041-3aab8f09-c0c7-49ef-bbc1-865de5d807ea.png">







