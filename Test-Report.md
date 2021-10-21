### Total Test Cases - 40 test cases

* #### Test Pass - 24
* #### Test Fail - 16

### Code Coverage report

<img width="1434" alt="3" src="https://user-images.githubusercontent.com/59832457/138325005-91255129-6f97-45c9-83c3-2413183804ed.png">

### Bugs report

| Title  | Age calculation -> Function not throw any exception once get invalid input|
|:----------:|:-------:|
|    Step to reproduce    | pass invalid date to function calcAge such as 10-13-2000, 10-12-2030, 0-10-1000 and more|
|    Expected Result    | The function must throw an error message "you are using invalid date"|
|    Actual Result   | The function did not throw an error message|
|    Test Environment  | macOS Catalina version 10.15.7 |
|    Priority   | medium|
|    Type   | Functional |