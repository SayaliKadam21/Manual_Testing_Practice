# Wed 30 Dec: scenarios, test cases, design techniques

## Test scenarios and test cases
1. Write 10 scenarios for checkout.
2. Turn 3 of them into test cases: ID, title, precondition, steps, test data, expected result, actual result, status.
3. Include both positive and negative cases.

## Test design techniques
1. An age field accepts 18 to 60. Write the equivalence partitions.
_________________________________________________________________________
   Partitions         Range       Test value           Expected result     
_________________________________________________________________________

   Invalid           Below 18        17                Error message

   Valid             18 to 60        44                Accepted
 
   Invalid           Above 60        66                Error message
____________________________________________________________________________

3. Write the boundary values for the same field.
4. Make a decision table: login with valid/invalid username and valid/invalid password.
