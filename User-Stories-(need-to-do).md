# USER STORIES

## 1. SIGN UP --------------------------------------------------------------------
### As an anonymous user, I would like to create a new user account so that I can access all of the sites functionality
#### ACCEPTANCE CRITERIA:
* I would like to click a button that takes me to the sign up page
* I want to enter:
* * my email
* * username
* * preferred password (and confirm password)
* * a required button that can be checked to verify that I am at least 16 y/o
* * captcha to verify that I am not a robot

* I want to click a 'continue' button to take me to another page so I can enter in:
* * a bio
* * personal website
* * (bonus) genres that I'm interested in
* Once I finish set up, I want to be redirected to my new profile page
* If I enter invalid data on the sign-up form:
* * I would like to be informed of the validations I failed to pass
* * have the form repopulated with my valid entries (except my password).

### As a logged in user, I would like to be able to look at my new profile information so that I can see all the information regarding my account
#### ACCEPTANCE CRITERIA:
* I should be able to see my:
* * username
* * display name
* * what day I joined on
* * song discussions that I have posted
* * bio
* * personal website
* * genre preferences
* * the most recent song discussions I have commented on
* * (bonus) songs I've up-voted
* * (bonus) my daily streak for visiting the website
* I would like to click a button anywhere on the site that can take me to my profile page

### As a logged in user, I would like to edit my profile page/settings so that I can keep my account up to date
#### ACCEPTANCE CRITERIA:
* I want to be able to click a button that can take me to a page to edit my profile
* I want to be able to edit my:
* * display name
* * email
* * website
* * profile picture
* Once I'm done editing I want to be able to click a button to save my changes and get redirected back to my profile page

### As a logged in user, I would like to be able to change my account status to inactive so that I can take a break from Audio Hunt
#### ACCEPTANCE CRITERIA:
* I want to be able to click a button that will pop up a message for me to confirm deactivation of my account
* Once I click the 'OK' button, my account status should change to inactive and I should be logged out and redirected to the home page as an anonymous user


## 2. Profile Page --------------------------------------------------------------------
### As a user logged in user I want to be able to
* Create a new song discussion post from my user profile page.
Acceptance Criteria
    * Will have a button that when clicked will take me to a form to fill out
        * That form will accept the
            * Song in discussion
            * Title of the post
            * Context of the post
            * Genre Tag of the post (Bonus)
        * The form will have a button that when clicked

### As a logged in user I want to be able to
* Read my profile information so that I can see all the information regarding my account
Acceptance Criteria

* I should be able to read my:
        * username
        * display name
        * what day I joined on
        * song discussions that I have posted
        * bio
        * personal website link
        * genre preferences
        * the most recent song discussions I have commented on
        * I would like to click a button anywhere on the site that can take me to my profile page
        * (bonus) songs I've up-voted
        * (bonus) my daily streak for visiting the website

### As a logged in or anonymous user I want to be able to
* Read another users profile information so that I can see all the information regarding my account
Acceptance Criteria

* I should be able to read another users
        * username
        * display name
        * what day they joined on
        * song discussions they have posted
        * bio
        * personal website link
        * genre preferences
        * the most recent song discussions they have commented on
        * (bonus) songs they have up-voted
        * (bonus) their daily streak for visiting the website

### As a logged in user I would like to be able to
* Update my profile settings, song discussion posts and comments on posts so that I can keep my account and content up to date.
Acceptance Criteria

* I want to be able to click a button that can take me to a page to edit my profile
* Upon being redirected to my settings page I want to be able to update my
        * display name
        * email
        * website
        * profile picture
* Once I am done updating my settings I want to be able to click a button to save my changes and redirect me back to my profile page upon clicking.
        * I want to be able to click a button that will take me to a page to update my post
* Upon clicking on that button I want to be able to update the context of my post.
* Once I am finished updating my post I would like a button that would save my updated post and redirect me back to my profile page upon clicking.
        * I want to be able to click a button that will take me to a page to update my comment
* Upon clicking on that button I want to be able to update the context of my comment.
* Once I am finished updating my comment I would like a button that would save my updated comment and redirect me back to my profile page upon clicking.

### As logged in user, I would like to
* (Delete) be able to change my account status to inactive so that I can take a break from Audio Hunt
Acceptance Criteria

    * I want to be able to click a button that will pop up a message for me to confirm deactivation of my account
    * Once I click the 'OK' button, my account status should change to inactive and I should be logged out and redirected to the home page as an anonymous user.

## 3. Search --------------------------------------------------------------------
### As a logged in or anonymous user I want to be able to use a search bar in order to search for a user or song discussion that I am interested in.
Acceptance Criteria
* I should be able to click inside of a search bar that is located on any page of this application
* upon clicking on this search bar I should be able to type a relevant query of something that I am interested in.
* once I am finished typing I would like to either press enter or click a button that will redirect me to a search results page 
* that search result page should READ relevant song discussions or profiles to what I searched.


## 4. SONG DISCUSSION --------------------------------------------------------------------
### As a logged in user, I would like to create a new comment so that I can discuss songs that I feel strongly about
#### ACCEPTANCE CRITERIA:
* I would like to have a text input on a song page that allows me to type my comment before submitting it
* I want to be able to click a button to post my comment on the song page
* Once my comment is posted, it should show up in the discussion section and be highlighted so I know which one is mine
* If I want to reply to someone elses comment, I want to click a 'reply' button so that a text input pops up for me to type my reply into, and have that reply already reference/tag whoever I am replying to
* Once I hit the reply button, the input box should go away and the reply should pop up last in the replies section of that comment

### As a logged in user, I would like to look at my/other user's comments so that I can participate in discussions
#### ACCEPTANCE CRITERIA:
* I would like to see all comments that I've made on my profile page, and also be able to find my comments in their respective song discussions
* I would to see the user's name, profile picture, header, time since posted, and message to be seen on every comment
* I would like the up-vote and reply buttons to be on the as well, including a dropdown menu with buttons to edit, delete, and report the comment

### As a logged in user, I would like to edit my comments so that I can fix typos or change my mind about what I've said
#### ACCEPTANCE CRITERIA:
* I would like to click an 'edit' button on my comment that will pop up a text input with my previous comment in it so that I can edit it
* Once I'm done editing my comment, I should click an 'update' button that will close the text input and change my comment that was there before to the new edited version

### As a logged in user, I would like to delete my comments so that I can make sure no one sees my mistakes
#### ACCEPTANCE CRITERIA:
* I would like to click a 'delete' button on my comment that will visibly remove my comment from the song discussion, as well as my profile page
