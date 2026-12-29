# Tue 29 Dec: models, Agile and Scrum, types and levels

## Testing models

1. Draw the **Waterfall** model. Write 2 good points and 2 problems.
2. Draw the **V-Model**. Connect each development phase to its testing level.
3. Which model will you pick, and why?
   - A government form system with fixed rules
   - A food delivery app that changes every two weeks
   - Software for a medical machine
4. A requirement mistake is found after release. Why does it cost more than finding it on day one?

**I am done when:** I can draw the V-Model without looking.

## Agile and Scrum

1. Write the job of the Product Owner, Scrum Master and Developers (testers are part of this group) in one line each.
2. For each event, write when it happens, who attends and what comes out: Sprint Planning, Daily Scrum, Sprint Review, Retrospective.
3. Write 5 user stories for an online shop: "As a ___, I want ___, so that ___."
4. For 2 of those stories, write 3 acceptance criteria each.
5. A story reaches you on the last day of the sprint. What do you do?
6. Write your own daily scrum update: yesterday, today, blockers.

**I am done when:** I can explain one full sprint in 2 minutes.

## Testing levels and types

1. Name the testing level:
   - Checking one function that calculates tax
   - Checking that the cart sends the correct amount to the payment module
   - Testing the whole app before giving it to the client
   - The client checking it matches their business need
2. Mark as **functional** or **non-functional**: login with correct password; page opens in 2 seconds; password is hidden while typing; app works on Android and iPhone; "Forgot password" sends an email.
3. For a food delivery app, write 5 functional and 5 non-functional checks.
4. Who usually does each of the 4 levels?

### Do after these lessons are finished
- [ ] Smoke vs sanity: write 5 smoke checks for an online shop, and 1 sanity situation.
- [ ] Retesting vs regression: a "coupon" bug is fixed. What do you retest? What goes into regression?
- [ ] Non-functional types: give one example of each type you learn.
- [ ] White, black and grey box: give one example of each using a login page.

# P1. Testing map for a shopping site

**Site:** https://www.saucedemo.com (practice login is shown on the page)

**Goal:** Use what you learned on a real screen.

1. Use the site for 20 minutes: login, add to cart, checkout, logout.
2. Write 10 requirements you think the team had.
3. For each STLC phase, write what you would do for this site.
4. Make a table: feature, testing level, functional checks, non-functional checks.
5. Pick a model (Waterfall, V or Agile) for building this site and give reasons.
6. Note anything that looks wrong, with a screenshot. Try the other practice users too.

**Files to push:** `project/requirements.md`, `project/testing-map.md`, `project/screenshots/`
