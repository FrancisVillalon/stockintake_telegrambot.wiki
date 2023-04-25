# Welcome to the stockintake_telegrambot wiki!

## Main Concept of bot
This bot was conceived from the need of a convenient way to manage an inventory. 

This was created with the intention to replace the current way of inventory management adopted by the user group I am focusing on.The user group this is being designed for primarily used telegram in their day to day work for communication with peers and announcements. The current way in which this user group handles inventory management is through an excel spreadsheet that relies to much on the user for accountability, accuracy and consistency. 

Hence, the introduction of a telegram bot is aimed to provide more value to this user group by removing reliance on the user to perform these inventory management tasks and as a result improve the accountability, accuracy and consistency of the management of the inventory.

How the bot achieves this is elaborated upon in this wiki.

## Registration System
The are three main groups of users in the context of this bot.
They are the applicant, registered user and administrator.

The registration system is created to facilitate the management of user roles.

### Applicant
An applicant is what all users will be upon starting a chat with the bot through the use of the /start command.
At this point the bot retrieves the users telegram id and telegram username and stores it in the database.

Any further interaction with the bot by an applicant is limited to only the /start command and unless registered by an admin, they will be met with a message telling them that their application is still awaiting approval by admins.

Upon approval of an application by an admin, the applicant is notified of their updated role and the database entry of their application is deleted.

This is done to limit access to the bot as the bot is accessible to the public.

### Registered User
A registered user is an applicant that has been approved by an admin through the registration system. 
These users will have access to the other functions of the bot through a menu that shows up through the command /start.
They are the main role group.

### Administrator
An administrator has the same privileges as a registered user but has access to admin specific functions. 
An example of an admin specific function is "registration".

An administrator in the current state of the bot has to be 


