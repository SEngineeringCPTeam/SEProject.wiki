# Sign up

<img width="186" alt="sign up" src="https://user-images.githubusercontent.com/66165068/85198346-e2969200-b322-11ea-8203-138c809971b6.png">


This picture is the sign up screen of the app.

There is a section for ID, password, password confirm, name, date of birth, address, gender, and phone number, and there is a button for ID duplication checking.

If the ID already exists when you press the ID Duplicate Confirmation button, if the ID exist, the phrase “ID already exist” appears, if the ID does not exist, the phrase "I can use ID" appears. 

If you try to join without clicking ID Duplicate Confirmation while entering information, the phrase "ID Duplicate Verification is required" appears. 

Password must be at least 8 digits. If the password is not 8 digits long, the phrase "Password must be at least 8 digits" pops up.

If you enter different passwords for password verification, the phrase "password verification does not match" appears.

The date of birth must be eight digits, and the year must be above the 1800s. If you do not comply with the above conditions or enter the wrong number on the month or day, the phrase "Please enter the correct date of birth" appears.

You must enter 11 digits of the phone number in the window where you enter the phone number. Otherwise, the phrase "Please check your phone number" appears.

The gender is radio button, but if you don't choose, the phrase "Please enter your gender" appears.

When all information is entered, the ID is generated as the information is stored in the database when the submission button is pressed.

When all the information is entered correctly and the sign up is completed, the phrase "Success sign up" appears.

In the event of failure to sign up for membership, the phrase "Error: Failed to sign up" appears.