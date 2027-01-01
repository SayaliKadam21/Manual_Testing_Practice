# RTM, bugs, severity, retest, regression, Jira

##RTM
Use saucedemo.com
1.Write 5 requirements covering login, product sorting, cart and checkout.
2.Write test cases for each.
3.Make the RTM
4.Run the test cases and fill in the status and bug IDs.

[rtm.xlsx](https://github.com/user-attachments/files/37071631/rtm.xlsx)

____________________________________________________________________________________________________________________________________________

## Bug life cycle, severity and priority

1. Draw the bug life cycle, including rejected and reopened.
          
   <img width="540" height="495" alt="bug_life cycle" src="https://github.com/user-attachments/assets/2b5012e1-f621-40e0-b8b2-fb4885f8e420" />


2. Give one example for each: high/high, high/low, low/high, low/low (severity/priority).

   High Priority an High Severity : The "Pay Now" button crashes the app
                                    On an e-commerce site, completely blocking users from completing purchases and causing immediate revenue loss.
                                    
   Low Priority and Low Severity  : A minor typo in the "Terms and Conditions" page
                                    e.g., "teh" instead of "the", which neither affects app functionality nor impacts business reputation.
                                    
   High Priority and Low Severity : The company logo is misaligned or misspelled on the home page
                                    which does not break any system functionality but severely damages brand image and must be fixed immediately.
                                    
   Low Priority and High Severity : The application crashes when using a legacy browser (like Internet Explorer 8) or an obscure, rarely used settings menu
                                    which severely breaks the system for that specific edge case, but affects almost no active users.
 
      

3. Write one bug report: title, steps, expected, actual, severity, priority.

  <img width="1911" height="912" alt="bug report" src="https://github.com/user-attachments/assets/8fb61df2-ba09-43af-a9a8-056b8d1ee1cf" />

    
____________________________________________________________________________________________________________________________________________



## Retesting and regression

1. A login bug is fixed. What do you retest?
   First, I retest by running the failed test case with the same steps and data on the new build.
   If it passes, I run regression on related login scenarios: valid and invalid login, empty fields, password rules and session handling.
   I also check features that depend on login, such as logout, forgot password and the cart. If it still fails, I reopen the bug.


2. List 8 tests you would keep in a regression suite for an online shop, and why.
  
1	Login with valid credentials -To ensure registered users can log in successfully.
2	Search for a product -	To verify that users can find the correct products.
3	Add product to cart -	To ensure products are added to the shopping cart correctly.
4	Remove product from cart - To verify that users can remove unwanted products.
5	Update product quantity  -	To check whether the cart updates the quantity and price correctly.
6	Apply discount coupon  -	To ensure valid coupons apply the correct discount.
7	Checkout process  - To verify that users can complete the order successfully.
8	Payment functionality -	To ensure payment is processed correctly and confirmation is displayed.

I'd keep these eight because they cover the main customer journey from login to payment, where a failure directly affects sales. I'd run them after every fix or new feature and before release, including key negative cases. As the suite grows, I'd prioritise by risk and automate the stable tests.



3. Write one difference between smoke and sanity testing, with an example.

In Google Pay, when a new build arrives, I do smoke testing on the basic flow: login, home page and a payment. If this fails, the build is rejected. If a bug is fixed where the reward wasn't credited after a payment, I do sanity testing: I check that the reward is credited correctly and the balance updates, without testing the whole app.


