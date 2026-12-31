[test-cases.xlsx](https://github.com/user-attachments/files/37058479/test-cases.xlsx)
# Exploratory testing, 30 test cases

## Manual, UI and exploratory testing
1. Write 10 UI checks for a login page.
   1) Verify the login page loads when the website opens
   2) Verify username field is visible
   3) Verify password field is visible
   4) Verify the 'Forgot password' link is visible and readable
   5) Verify clicking login button with valid username and valid password redirects to the dashboard 
   6) Verify the alignment of text and fields on login page
   7) Verify there are no spelling mistakes and text is readable
   8) verify responsiveness of the page on mobile, tablet and laptop
   9) Verify the Login button is visible, labelled and clickable
   10) Verify the error message appears near the fields and is clear




2. Explore the cart on saucedemo.com for 30 minutes. Note the goal, what you tried, what you saw.

   Goal - Check that a user can add items to the cart and complete checkout.
   Tried - Logged in as [problem_user], added [items], opened the cart, clicked Checkout, typed [Priya] and [Sharma].
   Saw - The item was added and the cart count showed 1. The checkout form opened. When I typed in the Last Name field, the text did not appear          there. It changed the First Name field instead. When I clicked Continue, an error said the last name is required.


3. What evidence will you attach to a failed test?
   I attach proof that lets the developer see and repeat the failure:
      Screenshot of the wrong result, with the problem highlighted
      Screen recording when the bug needs several steps to happen
      Steps to reproduce, with the test data used
      Expected and actual results
      Environment: browser and version, operating system, device, build and username
      Error message copied exactly
      Logs if available, such as browser console errors or failed network requests (press F12)


# Project work
Write 30 test cases for login, cart and checkout on saucedemo.com. Save as `test-cases.xlsx`.


