
## Software testing fundamentals

1. Explain **verification** and **validation** using the example of cooking a dish.

   Verification (are we building the product right?): checking the ingredients, quantities and steps against the recipe while cooking.
   Validation (are we building the right product?): the person tastes the dish and says whether it's what they wanted.
     
     
2. Write 3 activities done by **QA** and 3 done by **QC**.

   QA (Quality Assurance) is a process-based activity while QC (Quality Control) is the product-based activity.
   QA (process, prevents defects) - 
            1. Defining the testing process
            2. Reviewing requirements and processes
            3. Training the team
   QC (product, finds defects) -
            1. Executing test cases
            2. Retesting fixes
            3. Reporting bugs        
        
   

3. List the 7 testing principles. Give one real-life example for each.
   
   1) Testing shows presence of defects - It can't prove there are none
      Example - All tests pass, yet a user finds a coupon bug

   2) Testing starts early - Early defects are cheaper to fix
      Example - A wrong discount rule is caught in the requirement review 

   3) Exhaustive testing is impossible - We can't try every input, so prioritise by risk
      Example - You can't try every possible password

   4) Pesticide paradox - Repeated tests stop finding new bugs
      Example - Add new cases to an old login test set

   5) Defect clustering - A few modules have most bugs
      Example - Most bugs come from payment

   6) Testing is context dependent - Different products need different testing
      Example - A banking app needs more security testing than a blog

    7) Absence of error fallacy - Bug-free can still be useless
       Example - The app has no bugs but lacks the UPI option customers need
  
       
4. A developer types `-` instead of `+` in a bill calculation. The bill shows the wrong total. Name the **error**, the **defect** and the **failure**.
   Error: the developer's mistake of typing - instead of +.
   Defect: the wrong - sign in the code.
   Failure: the bill shows the wrong total.
   

5. Your manager says, "Test everything, every possible input." Reply in 3 lines.
   Testing every possible input isn't practical, because even one password field has countless combinations.
   I'll test high-risk features first, using equivalence partitioning and boundary value analysis.
   Could you confirm which areas matter most to the business?

___________________________________________________________________________________________________________________________________________________

## SDLC and STLC

1. Your college wants an app for library book issue. For each SDLC phase, write one thing that happens.
   Requirement analysis: the librarian says students must be able to search, issue and return books.
   Design: the team plans the screens and database (students, books, issue records).
   Development: developers code the login, search and issue features.
   Testing: testers check that an already issued book can't be issued again.
   Deployment: the app is installed for the college to use.
   Maintenance: bugs are fixed and new features, such as fine reminders, are added. 


2. Make a table of STLC phases with 4 columns: phase, what the tester does, output document, who is involved.
   Phase	                  What the tester does	             Output document	                Who is involved
   Requirement analysis	    Studies requirements, 	           Questions list, RTM draft	      Tester, business analyst
                            raises doubts
   
   Test planning	          Decides scope, effort, schedule	   Test plan	                      Test lead,  manager
   
   Test case design	        Writes test cases and data	       Test cases, RTM	                Testers

   Environment setup	      Prepares and checks the setup	     Smoke test result	              Testers, DevOps
 
   Test execution	          Runs tests, logs bugs	             Results, bug reports	            Testers, developers

   Test closure	            Summarise results and lessons	   Test summary report	            Test lead, testers

   

4. Write 3 entry criteria and 3 exit criteria for **test execution**.
   Entry criteria: test cases are reviewed, the environment is ready, and the build is deployed and passes smoke testing.
   Exit criteria: all planned tests are run, no critical bugs are open, and results are reported.


5. The requirement says "Login should be fast." Why is this a bad requirement? Write 3 questions you would ask.
   It's bad because "fast" can't be measured, so we can't say pass or fail.
   Questions:
   Within how many seconds should login finish?
   For how many users at the same time?
   On which network and devices?


7. In which SDLC phase should a tester first join? Why?

   In requirement analysis, so unclear or missing requirements are caught early, when they're cheapest to fix.
 
