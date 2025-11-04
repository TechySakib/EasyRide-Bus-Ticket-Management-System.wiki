# EasyRide-Bus Ticket Management System - User Interface(UI)

Complete UI documentation for the Bus Ticket Management System with screenshots and descriptions.

---

## Table of Contents
- [[Authentication](https://claude.ai/chat/61d84ff3-3753-440e-a026-99ca9a1662dd#authentication)](#authentication)
  - [[Login Page](https://claude.ai/chat/61d84ff3-3753-440e-a026-99ca9a1662dd#login-page)](#login-page)
  - [[Sign Up Page](https://claude.ai/chat/61d84ff3-3753-440e-a026-99ca9a1662dd#sign-up-page)](#sign-up-page)
- [[User Interface](https://claude.ai/chat/61d84ff3-3753-440e-a026-99ca9a1662dd#user-interface)](#user-interface)
  - [[Home Page](https://claude.ai/chat/61d84ff3-3753-440e-a026-99ca9a1662dd#home-page)](#home-page)
  - [[Ticket Booking](https://claude.ai/chat/61d84ff3-3753-440e-a026-99ca9a1662dd#ticket-booking)](#ticket-booking)
  - [[Booking History](https://claude.ai/chat/61d84ff3-3753-440e-a026-99ca9a1662dd#booking-history)](#booking-history)
  - [[Subscription Plans](https://claude.ai/chat/61d84ff3-3753-440e-a026-99ca9a1662dd#subscription-plans)](#subscription-plans)
  - [[Bus Tracking](https://claude.ai/chat/61d84ff3-3753-440e-a026-99ca9a1662dd#bus-tracking)](#bus-tracking)
  - [[Chatbot](https://claude.ai/chat/61d84ff3-3753-440e-a026-99ca9a1662dd#chatbot)](#chatbot)
  - [[Issue Reporting](https://claude.ai/chat/61d84ff3-3753-440e-a026-99ca9a1662dd#issue-reporting)](#issue-reporting)
- [[Admin Dashboard](https://claude.ai/chat/61d84ff3-3753-440e-a026-99ca9a1662dd#admin-dashboard)](#admin-dashboard)
  - [[Admin Overview](https://claude.ai/chat/61d84ff3-3753-440e-a026-99ca9a1662dd#admin-overview)](#admin-overview)
  - [[Add Bus](https://claude.ai/chat/61d84ff3-3753-440e-a026-99ca9a1662dd#add-bus)](#add-bus)
  - [[Manage Drivers](https://claude.ai/chat/61d84ff3-3753-440e-a026-99ca9a1662dd#manage-drivers)](#manage-drivers)
  - [[Add Route](https://claude.ai/chat/61d84ff3-3753-440e-a026-99ca9a1662dd#add-route)](#add-route)
  - [[Issue Resolving](https://claude.ai/chat/61d84ff3-3753-440e-a026-99ca9a1662dd#issue-resolving)](#issue-resolving)
- [[Driver/Conductor Dashboard](https://claude.ai/chat/61d84ff3-3753-440e-a026-99ca9a1662dd#driverconductor-dashboard)](#driverconductor-dashboard)

---

## Authentication

### Login Page
**Purpose:** Allow users to authenticate and access their accounts

<img width="444" height="377" alt="login" src="https://github.com/user-attachments/assets/ad6e391a-aaf4-449a-a8e4-860cb7e2176c" />


**Key Features:**
- Email/Phone number login
- Password field with show/hide toggle
- Forgot password link

**User Flow:**
```
Enter credentials → Validate → Redirect to Home Page
```

---

### Sign Up Page
**Purpose:** New user registration

<img width="449" height="438" alt="signup" src="https://github.com/user-attachments/assets/e5a89c69-ee55-4892-a92f-5ca7fcddd290" />


**Key Features:**
- Full name input
- Email/Phone number
- Confirm password


**User Flow:**
```
Fill registration form → Verify email → Account created → Login
```

---

## User Interface

### Home Page
**Purpose:** Main landing page after login with quick access to features


<img width="1539" height="935" alt="home page" src="https://github.com/user-attachments/assets/e9f1b24e-d2c6-4c48-8e66-4de9578d81f3" />


**Key Features:**
- Home page
- Quick booking search bar
- Recent bookings widget
- Special offers/promotions banner
- Quick access to subscription plans
- Navigation menu

**Navigation:**
- Ticket Booking
- My Bookings
- Subscriptions
- Track Bus
- Support/Chatbot


---

### Ticket Booking
**Purpose:** Search and book bus tickets

<img width="1539" height="936" alt="ticket booking" src="https://github.com/user-attachments/assets/ee7017d9-78c4-4a32-a09d-a250aaa58394" />


**Key Features:**
- Source and destination selection
- Date picker
- Number of passengers
- Bus type filter (AC/Non-AC, Sleeper/Seater)
- Available buses list with:
  - Bus name and number
  - Departure and arrival times
  - Duration
  - Available seats
  - Price
- Seat selection interface
- Payment gateway integration

**User Flow:**
```
Select route and date → Choose bus → Select seats → Enter passenger details → Payment → Confirmation
```

---

### Booking History
**Purpose:** View past and upcoming bookings
<img width="1542" height="942" alt="booking history" src="https://github.com/user-attachments/assets/839c7831-736e-492a-a38e-56463546cdea" />



**Key Features:**
- Filter by date range
- Filter by status (Upcoming, Completed, Cancelled)
- Booking cards showing:
  - Booking ID
  - Route details
  - Date and time
  - Seat numbers
  - Total amount paid
  - PNR number
- Download ticket option
- Cancel booking option (for upcoming trips)


---

### Subscription Plans
**Purpose:** Display available subscription plans and manage active subscriptions

<img width="1543" height="935" alt="subscription plan" src="https://github.com/user-attachments/assets/6c98d0a4-db3e-4b2b-9845-6b27fbfeca34" />


**Key Features:**
- Multiple plan tiers 
- Plan comparison table
- Benefits listing(if added):
  - Discount percentage
  - Priority booking
  - Free cancellations
  - Validity period
- Upgrade/Downgrade options
- Payment options


**Plan Types:**
- Weekly Pass
- Monthly Pass
- Semester Pass

---

### Bus Tracking
**Purpose:** Real-time bus location tracking

<img width="1543" height="932" alt="bus tracing" src="https://github.com/user-attachments/assets/32551b27-535f-4ce6-9f44-e14594c4657b" />


**Key Features:**
- Interactive map with bus location
- Search by PNR or booking ID
- Bus details panel:
  - Current location
  - Expected arrival time
  - Delay information (if any)
  - Next stops
  - Distance remaining
- Driver contact information

---

### Chatbot
**Purpose:** AI-powered customer support assistant


<img width="379" height="495" alt="chatbot" src="https://github.com/user-attachments/assets/6a35aada-53f2-4255-a975-68f934839cb4" />



**Key Features:**
- Chat interface with message history
- Quick reply buttons for common queries:
  - Check booking status
  - Cancellation policy
  - Payment issues
  - Route information
  - Lost and found
- Connect to live agent button
- Chat history

**Common Queries Handled:**
- Booking assistance
- Cancellation and refunds
- Payment issues
- Route and schedule information
- General FAQs

---

### Issue Reporting
**Purpose:** Allow users to report problems and complaints

<img width="513" height="853" alt="issue" src="https://github.com/user-attachments/assets/02726e59-63d2-4660-9761-b5dace5a8121" />


**Key Features:**
- Issue category dropdown:
  - Booking issue
  - Payment problem
  - Driver behavior
  - Bus condition
  - Route/timing issue
  - Other
- Booking ID reference
- Description text area
- Priority selection
- Submit button
- Status tracking

---

## Admin Dashboard

### Admin Overview
**Purpose:** Central control panel for system administration

<img width="1546" height="913" alt="admin dashboard" src="https://github.com/user-attachments/assets/a28664a2-9c69-45a2-be0e-3307731f0b2e" />


**Key Features:**
- Statistics cards:
  - Active buses
  - Total revenue
  - Pending issues
  - Active users
- Recent bookings list
- Revenue graphs 
- Quick action buttons:
  - Add Bus
  - Add Route
  - Manage Drivers
  - View Issues
- Alerts and notifications panel(if added)

**Sections:**
- Dashboard
- Bus Management
- Route Management
- Driver Management
- Booking Management
- Issue Resolution


---

### Add Bus
**Purpose:** Add new buses to the system

<img width="512" height="414" alt="admin-add bus" src="https://github.com/user-attachments/assets/0ef6caba-a155-4b7b-977d-c6c9e129839d" />

**Key Features:**
- Bus registration form:
  - Bus number (unique)
  - Bus name
  - Total seats 
  - Photos upload
- Assign route dropdown
- Assign driver/conductor
- Save and add another option

---

### Manage Drivers
**Purpose:** Driver and conductor management

<img width="513" height="754" alt="admin-manage drivers" src="https://github.com/user-attachments/assets/a99494e1-b80a-477b-b6fe-3ecd07a53d5f" />


**Key Features:**
- Drivers list table:
  - Name
  - ID number
  - License number
  - Contact number
  - Assigned bus
  - Status (Active/Inactive/On Leave)
  - Actions (Edit, View, Deactivate)
- Add new driver button
- Driver details modal:
  - Personal information
  - Experience
  - Assigned routes
  - Complaint history
- Schedule management
- Leave management

---

### Add Route
**Purpose:** Create and manage bus routes

<img width="513" height="346" alt="admin-add route" src="https://github.com/user-attachments/assets/f9b263f4-37e3-4051-8f96-ef5f4fe545ca" />


**Key Features:**
- Route creation form:
  - Route name
  - Source city
  - Destination city
  - Estimated duration
  - Route map integration
- Assign buses to route
- Route status (Active/Inactive)

---

### Issue Resolving
**Purpose:** Handle user complaints and issues

<img width="510" height="361" alt="admin-issue" src="https://github.com/user-attachments/assets/19acc2fd-42c4-4cb7-a11f-c7db095ae152" />


**Key Features:**
- Issues dashboard with filters:
  - Status (Open, In Progress, Resolved, Closed)
  - Priority (High, Medium, Low)
- Issue cards showing:
 
  - Category
  - Description
  - Date reported
  - Priority
  - Status
- Issue details view:
  - Full description
  - Related booking information
  - User contact details
  - Timeline of actions

- Action buttons:
  - Mark as resolved
  - Close issue

---

## Driver/Conductor Dashboard

### Driver/Conductor Interface
**Purpose:** Interface for drivers and conductors to manage their operations
<img width="1535" height="936" alt="driver or conductor panel" src="https://github.com/user-attachments/assets/e8bca057-96ca-478b-82f6-f4eaf8836bed" />


**Key Features:**
- Today's schedule:
  - Route details
  - Departure time
  - Next stop information
- Trip management:
  - Start trip button
  - End trip button
- Passenger list:
  - Boarding point
  - Destination
  - Ticket verification
- Real-time updates:
  - Expected delays
  - Traffic information
  - Weather alerts
- Breakdown/emergency reporting


**Notifications:(if added)
- New booking alerts
- Route changes
- Emergency messages
- Maintenance reminders

---


