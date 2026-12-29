# Testing models, Agile and Scrum, types and levels

## Testing models

1. Draw the **Waterfall** model. Write 2 good points and 2 problems.

  <img width="630" height="405" alt="waterfall" src="https://github.com/user-attachments/assets/3f4ddec5-90ed-454d-802f-c616b79ad27b" />
   Good: simple to manage; clear documents for each phase.
   Problems: testing starts late; changes are hard and costly.

2. Draw the **V-Model**. Connect each development phase to its testing level.
 <img width="820" height="380" alt="v-model" src="https://github.com/user-attachments/assets/0ff0244a-6314-4770-bb76-34c38e19aaf1" />

3. Which model will you pick, and why?
   - A government form system with fixed rules [Waterfall, because the rules are fixed.]
   - A food delivery app that changes every two weeks [Agile, because it changes every two weeks.]
   - Software for a medical machine [V-Model, because every requirement needs planned testing and proof.]

4. A requirement mistake is found after release. Why does it cost more than finding it on day one?
   By then the design, code and tests are all built on it, so each must be changed and retested. Users may already be affected.

___________________________________________________________________________________________________________________________________________________________

## Agile and Scrum

1. Write the job of the Product Owner, Scrum Master and Developers (testers are part of this group) in one line each.
   Product Owner: decides what to build and orders the backlog.
   Scrum Master: helps the team follow Scrum and removes blockers.
   Developers: build and test a working increment each sprint.

2. For each event, write when it happens, who attends and what comes out: Sprint Planning, Daily Scrum, Sprint Review, Retrospective.
_______________________________________________________________________________________________________________________ 
   Event                  	When	                    Who attends	                    Outcome
________________________________________________________________________________________________________________________ 
   Sprint Planning	      Start of sprint	        Scrum Team	                    Sprint goal and sprint backlog
   
   Daily Scrum	            Every day, 15 minutes	  Developers	                    Plan for the day, blockers raised
   
   Sprint Review	         Near the end of sprint	  Scrum Team and stakeholders	     Feedback, updated backlog
   
   Retrospective	         Last event of sprint	     Scrum Team	                    Improvements for next sprint


3. Write 5 user stories for an online shop: "As a ___, I want ___, so that ___."
   1)As a customer, I want to search products, so that I can find items quickly.
   2)As a customer, I want to add items to a cart, so that I can buy them together.
   3)As a customer, I want to pay by UPI, so that I can pay easily.
   4)As a customer, I want to track my order, so that I know when it will arrive.
   5)As an admin, I want to update stock, so that customers cannot buy unavailable items.

4. For 2 of those stories, write 3 acceptance criteria each.
   2)As a customer, I want to add items to a cart, so that I can buy them together.
      - The cart count goes up when an item is added.
      - The cart shows name, price and quantity.
      - A removed item no longer counts in the total.
   3)As a customer, I want to pay by UPI, so that I can pay easily.
      - A successful payment creates an order.
      - A failed payment does not create an order.
      - The amount charged matches the bill total.

5. A story reaches you on the last day of the sprint. What do you do?
   I test the highest-risk parts first and tell the team early what may not be covered. If it does not meet the Definition of Done,
   it is not counted as done and goes back to the Product Backlog.

6. Write your own daily scrum update: yesterday, today, blockers.
   Yesterday: studied SDLC and STLC.
   Today: testing models and Scrum.
   Blockers: none.

__________________________________________________________________________________________________________________________________________________________

## Testing levels and types

1. Name the testing level:
   - Checking one function that calculates tax  [Unit]
   - Checking that the cart sends the correct amount to the payment module  [Integration]
   - Testing the whole app before giving it to the client  [System]
   - The client checking it matches their business need  [Acceptance]

2. Mark as **functional** or **non-functional**: login with correct password; page opens in 2 seconds; password is hidden while typing; app works on Android and      iPhone; "Forgot password" sends an email.

    Check	                           Type
_________________________________________________________________________
    Login with correct password	      Functional
    Page opens in 2 seconds	         Non-functional (performance)
    Password hidden while typing	      Non-functional (security)
    Works on Android and iPhone	      Non-functional (compatibility)
    "Forgot password" sends email	   Functional

3. For a food delivery app, write 5 functional and 5 non-functional checks.
   Functional: search restaurants; add food to cart; apply coupon; pay online; track order.
   Non-functional: home page loads in 3 seconds; handles dinner-time traffic; payment data is encrypted; works on Android and iPhone; easy for a first-time user.

4. Who usually does each of the 4 levels?
   Unit: developers. Integration: developers or testers. System: testers. Acceptance: client or end users.
________________________________________________________________________________________________________________________________________________________________

### Do after these lessons are finished
- [✓] Smoke vs sanity: write 5 smoke checks for an online shop, and 1 sanity situation.
       Smoke checks:
              1. app opens
              2. login works
              3. search shows products
              4. item can be added to cart
              5. checkout page opens
       Sanity situation:
              after a coupon calculation fix, quickly check coupons and the bill total.
  
- [✓] Retesting vs regression: a "coupon" bug is fixed. What do you retest? What goes into regression?
       Retesting: apply the same coupon with the same steps that failed.
       Regression: other coupons, cart total, tax, delivery charge, payment amount.

- [✓] Non-functional types: give one example of each type you learn.
       Non-functional examples: performance (page loads in 3 seconds), security (locked after repeated wrong passwords), usability (clear error messages),                compatibility (works on Chrome and Edge).

- [✓] White, black and grey box: give one example of each using a login page.
       Box testing on a login page
       Black box: enter a wrong password and check the error message, without seeing code.
       White box: read the login code and test every if/else path.
       Grey box: log in, then check in the database that the last login time is updated.



________________________________________________________________________________________________________________________________________________________________

# P1. Testing map for a shopping site

**Site:** https://www.saucedemo.com (practice login is shown on the page)

**Goal:** Use what you learned on a real screen.

1. Use the site for 20 minutes: login, add to cart, checkout, logout.
2. Write 10 requirements you think the team had.
   Saucedemo: assumed requirements
   A valid user can log in.
   An invalid login shows an error.
   A locked user cannot log in.
   Products show image, name, description and price.
   Products can be sorted by name and price.
   A user can add and remove cart items.
   The cart icon shows the correct item count.
   Checkout requires first name, last name and postal code.
   The order overview shows item total, tax and final total.
   A user can log out, and protected pages then need login again.

3. For each STLC phase, write what you would do for this site.
_________________________________________________________________________________________ 
   Phase	                         What I would do
_________________________________________________________________________________________
   Requirement analysis	          Study the site and write assumed requirements
  
   Test planning	                Scope: login, products, cart, checkout
   
   Test case design	             Write positive and negative cases
   
   Environment setup	             Chrome on laptop, practice users
   
   Test execution	                Run cases and log bugs with screenshots
   
   Test closure	                Summarise results



4. Make a table: feature, testing level, functional checks, non-functional checks.
__________________________________________________________________________________
   Feature	     Level	     Functional check	           Non-functional check
___________________________________________________________________________________
   Login	        System	     Valid and invalid login	     Password is masked
 
   Products	     System	     Sorting works	              Pages load quickly
  
   Cart	        System	     Add and remove items	        Layout works on mobile
  
   Checkout	     System	     Totals are correct	           Error messages are clear




5. Pick a model (Waterfall, V or Agile) for building this site and give reasons.
   Agile: a shopping site changes often, so small releases with regular testing suit it.


6. Note anything that looks wrong, with a screenshot. Try the other practice users too.





