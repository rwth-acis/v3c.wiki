To use the V3C Learning Platform independent from your user role you need to:

1. Create a Learning Layers account (descripted here: [General Project Setup](General Project Setup) )
     * create a account here https://api.learning-layers.eu/account/public/NewUser
     * login under  https://api.learning-layers.eu/o/oauth2/login
2. Goto `v3c.dev`
3. Sign in with your Learning Layers account

You can find here the user guide for users. If you are a developer, please have a look [here](User Guide for Developers)

# Using V3C as Learner
For video guide to using v3c please have a look [here](https://www.youtube.com/watch?v=1mAMnNiu8K4)
## Enter workspace
* Login as descripted above and you will see the starting page
![main page] (https://github.com/rwth-acis/v3c/blob/master/userguide_pictures/basic_numbered.png)
* Sign in (4) with your Learning Layers account
* Select the language (2) you want to use. This will be available an all sides
* You can always go back to the main page by clicking on home (3)
* Find your course:
      1. go to the course list at the bottom of the page (1)
      2. choose the topic you want to learn in and you will get to the course list
        ![course select page](https://github.com/rwth-acis/v3c/blob/master/userguide_pictures/courseselect.png)
      3. When clicking on the desired course unit in your desired language you will be redirected to the ROLE space of the chosen course unit

## Work in workspace
![ROLE space example](https://github.com/rwth-acis/v3c/blob/master/userguide_pictures/Rolespace.png)
In your ROLE space you can see all participants in this course unit on the left and chat with them (2).

* On the top left corner you will see all available parts of the course unit (1).
* When you select a part you will see all components (widgets) you will need for that part in the main part of the picture (3). Depending on your course you will see slides, videos, etc.
* Interact with the widgets by clicking on them. For example click on slides to open them, start videos or give answers to a quiz.




# Using V3C as Customer
* Login as descripted above and you will see the starting page
![main page] (https://github.com/rwth-acis/v3c/blob/master/userguide_pictures/basic_numbered.png)
* Sign in (4) with your Learning Layers account
* Select the language (2) you want to use. This will be available an all sides
* You can always go back to the main page by clicking on home (3)
* Find your course:
      * go to the course list at the bottom of the page (1)
      * choose the topic the course you want to add, change or delete is located at

## Add a course
![course select page](https://github.com/rwth-acis/v3c/blob/master/userguide_pictures/courseselect.png)

1. Click on "Add new course"
    ![adding course](https://github.com/rwth-acis/v3c/blob/master/userguide_pictures/addcourse02.PNG)  
2. Enter all you course data (1) and click save (2), your course is now known in the database 
    ![adding course](https://github.com/rwth-acis/v3c/blob/master/userguide_pictures/addcourse03.PNG)
3. You can now add course units by clicking on the button (1) or just leave it there by clicking on save (2)  
    ![adding course](https://github.com/rwth-acis/v3c/blob/master/userguide_pictures/addcourse04.PNG)
4. When adding course units you will now have to enter your course units data (1) and click save (2)
    ![adding course](https://github.com/rwth-acis/v3c/blob/master/userguide_pictures/addcourse05.PNG)
5. Your new course unit is added at the main page and you can do steps 3. and 4 for all 5 course units again

## Changing and deleting a course
![course select page](https://github.com/rwth-acis/v3c/blob/master/userguide_pictures/courseselect.png)
* Change a course:
      * click on "edit" and edit your course as descripted in the "add course" part above
* Delete a course:
      * click on "delete" beside your course


# Using V3C as Operator and Developer
If you are a developer trying to change code, have a look into our [guide to setup the system](General Project Setup)

If you are a developer follow these steps:
* Login as descripted above

## Widget arrangement
![Widget Arrangement](https://github.com/rwth-acis/v3c/blob/master/userguide_pictures/widgetarrangement.png)

This is still under construction. But in the future you can create a ROLE space in the v3c system like this:

1. Go to http://localhost/src/views/arrwidgetmockup.php
2. Drag and drop every widget you like from the tool box (1) on the left to your ROLE space (2) .
3. Position the widgets in your ROLE space (2) as you like.
4. Delete a widget by draging and dropping it from the ROLE space into the bin (3).

## Future Parts
This part is not yet done because the project does not include these steps yet. When done in the project you will find infos about:
* Pre-configure and deploying courses
* How to create a course template


