# Requirements
These are some of the requirements for Matcher.  
These requirements are created out of the Job stories I've created.  
They're in no specific order and mostly focus on the core-functionalities.  
More scenarios will be added when more functionalities seem reasonable, when functionalities need to be split up into smaller scenarios, or when functionalities are implemented and things like error- and loading states need to be added.  

**Scenario:** User wants to sign up to Matcher  
*Given:* the user is not yet registered on Matcher  
*When:* the user enters his chosen username  
*And* and enters a password  
*Then* he should be registered and redirected to his profile  

**Scenario:** User wants to log in  
*Given:* the user is registered on Matcher   
*When:* the user enters his username  
*And* and enters the correct password as his password  
*Then* he should be logged-in and redirected to the homepage  

**Scenario:** User wants to log out of their account  
*Given:* the user is logged in on Matcher  
*When:* the user clicks the log-out button  
*Then* he should be logged-out and redirected to the homepage  

**Scenario:** User wants to update their profile information  
*Given:* the user is logged in on Matcher    
*When:* the user clicks to edit their profile  
*Then* he should be able to edit fields on their profile  

**Scenario:** User wants to find other users   
*Given:* the user is logged in on Matcher    
*When:* the user looks for matches  
*Then* he should see a list of other users fitting his criteria  

**Scenario:** User wants information on a specific user    
*Given:* the user is logged in on Matcher  
*When:* the user choses a user from the list of matches  
*Then* he should see the profile of the chosen user with detailed information  