### Things we need to do:

- Map out database
    - Create Database
        - Table for users
            - Col:
                - id
                - username
        - Table for user profiles
            - Col:
                - id
                - name
                - email
                - github
                - linkedIn
                - slack
                
        
- To accomplish the MVP we will need to:


- Pages:

  1. Registration - One Process (UI needs to be built out)
  2. Main
      a. Sidebar w/ list of users
      b. center w/ UI to be determined
      c. Weeks in class - Drop down? right hand nav? UI to be determined
  3. Users page / Ability to to update thier profile?
  4. Login
 
  
      

    - have a functioning registration page
        - User must enter:
          
          Email
          Password
          
          OR

          They are able to log in using a 3rd party service such as Google or oAuth. (see passport documentation)
        
        
        
        Tools we can use for login and registration
          - sequalize 
          - passport - https://www.npmjs.com/package/passport
          
          
          Articles
          https://scotch.io/tutorials/learn-to-use-the-new-router-in-expressjs-4