# Scenarios, test cases, design techniques

## Test scenarios and test cases
1. Write 10 scenarios for checkout.
   

2. Turn 3 of them into test cases: ID, title, precondition, steps, test data, expected result, actual result, status.


3. Include both positive and negative cases.

_________________________________________________________________________________________________________________________________

## Test design techniques
1. An age field accepts 18 to 60. Write the equivalence partitions.
_________________________________________________________________________
   Partitions         Range       Test value           Expected result     
_________________________________________________________________________

   Invalid           Below 18        17                Error message

   Valid             18 to 60        44                Accepted
 
   Invalid           Above 60        66                Error message
____________________________________________________________________________


2. Write the boundary values for the same field.
____________________________________________________________________________
   Boundary            Test Value                Expected result  
____________________________________________________________________________
  
   Min-1                  17                      Error message
   Min                    18                      Accepted                      
   Min+1                  19                      Accepted                             
   Max-1                  59                      Accepted                             
   Max                    60                      Accepted                            
   Max+1                  61                      Error message                           
____________________________________________________________________________



   
3. Make a decision table: login with valid/invalid username and valid/invalid password.

____________________________________________________________________________________
  Conditions                Rule 1           Rule 2         Rule 3         Rule 4
____________________________________________________________________________________

  Username valid?         yes                  no            yes             no                            
 
  Password valid?         yes                  no             no             yes              
  
  Login successful         ✔                                                            
  
  Error message                                ✔              ✔              ✔                    
____________________________________________________________________________________

