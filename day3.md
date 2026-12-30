# Scenarios, test cases, design techniques

## Test scenarios and test cases

1. Write 10 scenarios for checkout.

2. Turn 3 of them into test cases: ID, title, precondition, steps, test data, expected result, actual result, status.

3. Include both positive and negative cases.

---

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
