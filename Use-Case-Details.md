# System Use Cases

## Table of Contents
- [Register New User]
- [Log In]
- [Verify OTP]
- [Create Route]
- [View Booking History]
- [View Cost Report]
- [Download Cost Report]
- [Report Query]
- [Scan QR]
- [Buy Subscription]
- [Use Chatbot]

---

## Register New User

**Actor:** Admin / Passenger / Conductor

### Scenario
1. User selects "Register New User" option
2. System prompts for user details: name, email, phone number, password, and OTP
3. User enters all required details
4. System validates input data (unique email/phone number)
5. System creates and stores user account in database
6. Confirmation message is displayed

### Precondition
- User must have a valid email and phone number
- User is on the "Register" page of the system

### Postcondition
- **Successful:** Account created successfully, user redirected to login page
- **Unsuccessful:** Registration fails, stay on the same page showing error message

### Exception
- Invalid or duplicate email/phone number
- Required page not found
- No database connection

---

## Log In

**Actor:** Admin / Passenger / Conductor

### Scenario
1. User inputs login credentials
2. The system validates credentials
3. If valid, the system grants access to respective dashboard (Admin/Passenger/Conductor)

### Precondition
- The user must already be registered in the system

### Postcondition
- **Successful:** User logs in successfully
- **Unsuccessful:** Stay in same page showing "Invalid credentials"

### Exception
- Page not found
- No database connection

---

## Verify OTP

**Actor:** Admin / Passenger / Conductor

### Scenario
1. The system sends an OTP during registration or password reset
2. The user enters the OTP
3. The system verifies the OTP for correctness and validity period

### Precondition
- OTP must be generated and sent to user's phone or email

### Postcondition
- **Successful:** User proceeds to next step (e.g., registration or password reset)
- **Unsuccessful:** Fails to proceed to next step, shows error message

### Exception
- OTP expired or incorrect

---

## Create Route

**Actor:** Admin

### Scenario
1. Admin selects "Create Route" from the system menu
2. Admin inputs route details such as start point, destination, stops, and schedule
3. System validates and saves the route information
4. System validates and stores route details in the database

### Precondition
- Admin must be logged in

### Postcondition
- **Successful:** Route added successfully and visible to conductors/passengers
- **Unsuccessful:** Stay in same page with failure message

### Exception
- Route name already exists
- Missing required route details

---

## View Booking History

**Actor:** Passenger

### Scenario
1. Actor selects "View Booking History"
2. System retrieves past booking records from the database
3. System displays all previous bookings related to the user

### Precondition
- Actor must be logged in

### Postcondition
- **Successful:** Booking history successfully displayed
- **Unsuccessful:** Error message shown

### Exception
- No booking records found for the user

---

## View Cost Report

**Actor:** Passenger

### Scenario
1. User selects "View Cost Report"
2. System retrieves and displays fare or cost details for routes or trips

### Precondition
- User must be logged in

### Postcondition
- **Successful:** Cost report is displayed on screen
- **Unsuccessful:** Error message shown

### Exception
- Data not found or system error retrieving report

---

## Download Cost Report

**Actor:** Passenger

### Scenario
1. User views cost report
2. User clicks "Download"
3. System generates a downloadable PDF or Excel version of the report

### Precondition
- User must have access to cost report

### Postcondition
- **Successful:** Report is successfully downloaded
- **Unsuccessful:** Error message shown

### Exception
- File generation error
- Network interruption during download

---

## Report Query

**Actor:** Passenger

### Scenario
1. Passenger navigates to "Report Query"
2. Enters issue details or feedback
3. System stores and sends the query to admin for review

### Precondition
- Passenger must be logged in

### Postcondition
- **Successful:** Query successfully submitted
- **Unsuccessful:** Error message shown

### Exception
- Incomplete or invalid query submission

---

## Scan QR

**Actor:** Conductor

### Scenario
1. Conductor selects "Scan QR"
2. System activates camera or scanner input
3. QR code is scanned from passenger's ticket
4. System verifies booking details
5. System confirms successful validation

### Precondition
- Passenger must have a valid e-ticket with QR code

### Postcondition
- **Successful:** Ticket validated successfully
- **Unsuccessful:** Show "Invalid Ticket" message

### Exception
- Invalid or expired QR code
- Network error during verification

---

## Buy Subscription

**Actor:** Passenger

### Scenario
1. Passenger logs in and selects "Buy Subscription"
2. Chooses subscription type (weekly/monthly)
3. System processes payment and activates subscription

### Precondition
- Passenger must have valid payment information

### Postcondition
- **Successful:** Subscription activated and recorded
- **Unsuccessful:** Error message shown

### Exception
- Payment failed or declined
- Invalid subscription type selected

---

## Use Chatbot

**Actor:** Passenger

### Scenario
1. Passenger clicks "Use Chatbot"
2. Chatbot greets user and offers options (e.g., ticket help, refund, route info)
3. User interacts and receives responses

### Precondition
- Passenger must be logged in

### Postcondition
- **Successful:** Passenger receives requested information or assistance
- **Unsuccessful:** Error message shown

### Exception
- Chatbot service unavailable
- Unrecognized input by chatbot