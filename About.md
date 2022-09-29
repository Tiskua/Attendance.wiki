# Description

This is program is meant to help taking attendance easier. This can used on any size of class, but is mainly meant for larger classes where it takes a while to take attendance. I made this project for my school, so **DO NOT THINK THIS PROJECT WILL WORK FOR YOU**. The way it gets the attendance is by having students submit a google form and reading from the absent sheet (A PDF file). If the student submits a google form they will be considered present, and if their name is on the absent sheet they will be marked absent. Other color codes are below.

# How to Use
All you have to do to get the attendance is select the period you want, what day it is, and the attendance sheet. The attendance sheet only needs to be changed/selected once per day. You can do that by clicking the **Select Absent Sheet** Button.

![Screenshot (6)](https://user-images.githubusercontent.com/93836379/192177433-135de6dd-91aa-41d5-b318-24061632b058.jpg)

Once the day, period, and absent sheet are selected, click the ** Get Attendance** Button. This will show a menu that takes the attendance for you. Note that the program is only meant to help take attendance. There might be some special cases. **Each student are is color coded:**
* **Green**: The student is currently present (They have submitted a google form)
* **Red**: The student is absent (They are on the absent sheet)
* **Blue**: The student not present and are not on the absent sheet (They are probably skipping or forgot to submit a form)
* **Purple**: The student is present but have also signed in (They are absent and have submitted a google form)
* **Wrong**: The student is not meant to be in the class (According to the students.txt file)

This is what the menu will look like.
![Screenshot (8)](https://user-images.githubusercontent.com/93836379/192177400-30a31025-91eb-4b7b-b323-29587fc36e23.png)

#Clear Form
After each day you will have to clear the Google Form responses. To do this go to the **Responses** section and then click the three dots (Next to the Google Sheets icon). Click **Delete all responses** and then press **on**. The Google Sheet should automatically clear after each day.



