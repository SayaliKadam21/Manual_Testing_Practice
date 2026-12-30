# Scenarios, test cases, design techniques

## Test scenarios and test cases

1. Write 10 scenarios for checkout.
   1) Verify checkout with valid items in the cart                                                                            
   2) Verify adding and selecting delivery address                                                                                            
   3) Verify payment with each method (card, UPI, net banking, cash on delivery)                   
   4) Verify applying valid coupon                                                                                 
   5) Verify the total amount, including tax, delivery charge and discount                                                                      
   6) Verify order confirmation with an order ID after successful payment                                                                          
   7) Verify confirmation email or SMS after the order
   8) Verify checkout with an empty cart                                                                                                 
   9) Verify error message when required address fields are empty                                                                    
  10) Verify that clicking "Pay" twice doesn't charge twice                                                                                                                  
   

2. Turn 3 of them into test cases: ID, title, precondition, steps, test data, expected result.

| Test ID | Title | Precondition | Steps | Test data | Expected result |
|:--------|:------|:-------------|:------|:----------|:----------------|
| TC_CHK_001 | Verify applying a valid coupon at checkout | User is logged in, the cart total is ₹1,000, and coupon SAVE10 (10% off) is active. | 1. Open the cart.<br>2. Click **Checkout**.<br>3. Enter coupon code SAVE10.<br>4. Click **Apply**. | Coupon: `SAVE10` | A discount of ₹100 is applied, and the total becomes ₹900 (assuming no tax or delivery charge). |
| TC_CHK_002 | Verify error message when a required address field is empty | User is logged in, has an item in the cart, and has no saved address. | 1. Open the cart.<br>2. Click **Checkout**.<br>3. Fill in all address fields except PIN code.<br>4. Click **Continue**. | Name: Test User<br>Phone: 9999999999<br>Address: 12 Test Street<br>City: Pune<br>PIN code: blank | "Enter PIN code" is shown, and the user stays on the address page. |
| TC_CHK_003 | Verify payment fails with an expired card | User is logged in, has an item in the cart and a saved address, and the site uses a test payment gateway. | 1. Open the cart and click **Checkout**.<br>2. Select the saved address.<br>3. Select **Card** as the payment method.<br>4. Enter the card details.<br>5. Click **Pay**. | Test card number from the payment gateway<br>Expiry: 01/24<br>CVV: 123 | A "Card expired" message is shown, no money is deducted, and no order is created. |

_______________________________________________________________________________________________________________________________________________

## Test design techniques

### 1. Equivalence partitioning

An age field accepts values from 18 to 60.

| Partition | Range      | Test value | Expected result |
|:----------|:-----------|:-----------|:----------------|
| Invalid   | Below 18   | 17         | Error message   |
| Valid     | 18 to 60   | 44         | Accepted        |
| Invalid   | Above 60   | 66         | Error message   |

### 2. Boundary value analysis

Write the boundary values for the same field.

| Boundary | Test value | Expected result |
|:---------|:-----------|:----------------|
| Min - 1  | 17         | Error message   |
| Min      | 18         | Accepted        |
| Min + 1  | 19         | Accepted        |
| Max - 1  | 59         | Accepted        |
| Max      | 60         | Accepted        |
| Max + 1  | 61         | Error message   |

### 3. Decision table

Login with valid/invalid username and valid/invalid password.

| Conditions          | Rule 1 | Rule 2 | Rule 3 | Rule 4 |
|:--------------------|:-------|:-------|:-------|:-------|
| Username valid?     | Yes    | No     | Yes    | No     |
| Password valid?     | Yes    | No     | No     | Yes    |
| Login successful    | Yes    | No     | No     | No     |
| Error message       | —      | Yes    | Yes    | Yes    |
