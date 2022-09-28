# High Level Context Diagram

![RateNYU](https://user-images.githubusercontent.com/19339493/192059618-a99cac98-0737-4ab0-a376-d0f845796a8e.png)

***
## User Personas and Epics Description
### Registered User
A user with legitimate NYU credentials is considered to be a registered user in our system. Registered users are students who want to rate or review a course or a professor on RateNYU. Having an NYU credential is mandatory to rate or review anything on the application. Registered users can search a course or a professor by name and view the average rating and reviews written by other registered users. User registration reinforces robustness and increases the credibility of the reviews.

1. EPIC 1: Account Registration & Management

Creating an account is required if the user wishes to leave a review or rate any professor or subject. A user must sign up for an account on RateNYU by validating their NYU email address and entering a username and password. They can use their username and password to access the website. If users forget their username or password, they can reset their accounts. They can also edit their profile and post anonymously. 

2. EPIC 2 : Write/Edit/Delete Reviews

Registered users have the ability to find a professor or a course and can rate or review them. Other students can learn more about a course or professor with the aid of these reviews and ratings. A registered user can modify a review they have already published if they want to update it. A registered user can also delete their review.

3. EPIC 3 : Search Courses/Professors

Using the search bar, a user can look up a professor or course by course ID, course name, or professor name. When users search for a course, the reviews and ratings for that specific course in relation to the professors that teach it will be returned. Similar to this, a search for a professor will produce results with the professor's rating and reviews for the courses they have taught.
***
### Non-registered User
A non-registered user is someone who does not have a RateNYU account. These users can only see courses and professors, as well as ratings and reviews. Non-registered users may be students who wish to learn about the quality of courses and instructors before enrolling at NYU and get a taste of what it's like to study at NYU.
1. EPIC 1: Search Courses/Professors

Using the search bar, a user can look up a professor or course by course ID, course name, or professor name. When users search for a course, the reviews and ratings for that specific course in relation to the professors that teach it will be returned. Similar to this, a search for a professor will produce results with the professor's rating and reviews for the courses they have taught.
- As a user, I want to search a course by course id, so that I can see the reviews for this specific course.
- As a user, I want to search a course by course name, so that I can see the reviews for this course (the same course might be taught by many different professors).
- As a user, I want to search for a course by professor name, so that I can see the courses he/she has taught.
***
### Administrator
An administrator is a super user with the authority to remove other users' reviews and even to block their accounts. The administrator is in charge of upholding the application's decorum by monitoring reviews and promptly removing any that include offensive language. The administrator has the authority to permanently block an account if a registered user violates the application's rules.

1. EPIC 1: Content Moderation

If any registered user writes inappropriate reviews for any professor or a course, their review will be deleted by the administrator. 

2. EPIC 2: Block Accounts 

If any registered user posts abusive reviews even after being warned then the administrator has the ability to block their account.
