# Scenarios, test cases, design techniques

## Test scenarios and test cases

1. Write 10 scenarios for checkout.
   1) Verify checkout with valid items in the cart                                                                           
   2) Verify adding and selecting delivery address                                                                                           
   3) Verify payment with each method (card, UPI, net banking, cash on delivery)                   
   4) Verify applying valid coupon                                                                                 
   5) Verify the total amount, including tax, delivery charge and discount                                                                      
   6) Verify order confirmation with an order ID after successful payment                                                                          7) Verify confirmation email or SMS after the order
   8) Verify checkout with an empty cart                                                                                                 
   9) Verify error message when required address fields are empty                                                                   
  10) Verify that clicking "Pay" twice doesn't charge twice                                                                                                                  
   

2. Turn 3 of them into test cases: ID, title, precondition, steps, test data, expected result.

 |  Test ID   |     Title         |       Precondition          |          Steps             |     Test data       |    Expected result
 |------------|-------------------|-----------------------------|----------------------------|---------------------|----------------------
   TC_CHK_01    Verify applying     User is logged in, the            1.Open the cart            Coupon: SAVE10      A discount of ₹100 is 
                a valid coupon      cart total is ₹1,000, and         2.Click "Checkout"                             applied, and the total     
                at checkout         coupon SAVE10 (10% off)           3.Enter the coupon code                        becomes ₹900                                                   is active                         4.Click "Apply"                                (assuming no tax or                                                                                                                             delivery charge)           -------------------------------------------------------------------------------------------------------------------------------------------
  TC_CHK_002   Verify error message  User is logged in, has an        1.Open the cart           Name: Test User,        "Enter PIN code"                                                                                                                                 message is shown, and 
                                                                                                                         the user stays on the                                                                                                                           address page
               when a required       item in the cart and             2.Click "Checkout"        Phone: 9999999999,                              
               address field is      has no saved address             3.Fill in all address     Address: 12 Test Street,                                                                                                fields except PIN       City: Pune,                    
                                                                        code empty              PIN code: blank
                                                                      4.Click "Continue"                                                        ----------------------------------------------------------------------------------------------------------------------------------------------    TC_CHK_003   Verify payment       User is logged in, has an         1.Open the cart and        Test card number from    A "Card expired"                                                                                                                                message is shown,
               fails with an        item in the cart and a saved        click "Checkout"         the payment gateway,     no money is deducted  
               expired card         address, and the site uses        2.Select the saved         expiry: 01/24, CVV: 123  and no order is   
                                    a test payment gateway              address                                           created
                                                                      3.Select "Card" as the 
                                                                        payment method
                                                                      4.Enter the card details
                                                                      5.Click "Pay"
----------------------------------------------------------------------------------------------------------------------------------------------



_______________________________________________________________________________________________________________________________________________

## Test design techniques

### 1. Equivalence partitioning

An age field accepts values from 18 to 60.

| Partition | Range      | Test value | Expected result |
|-----------|------------|------------|-----------------|
| Invalid   | Below 18   | 17         | Error message   |
| Valid     | 18 to 60   | 44         | Accepted        |
| Invalid   | Above 60   | 66         | Error message   |

### 2. Boundary value analysis

Write the boundary values for the same field.

| Boundary | Test value | Expected result |
|----------|------------|-----------------|
| Min - 1  | 17         | Error message   |
| Min      | 18         | Accepted        |
| Min + 1  | 19         | Accepted        |
| Max - 1  | 59         | Accepted        |
| Max      | 60         | Accepted        |
| Max + 1  | 61         | Error message   |

### 3. Decision table

Login with valid/invalid username and valid/invalid password.

| Conditions          | Rule 1 | Rule 2 | Rule 3 | Rule 4 |
|---------------------|--------|--------|--------|--------|
| Username valid?     | Yes    | No     | Yes    | No     |
| Password valid?     | Yes    | No     | No     | Yes    |
| Login successful    | Yes    | No     | No     | No     |
| Error message       | —      | Yes    | Yes    | Yes    |
