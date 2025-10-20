<html>
<body>
<!--StartFragment--><html><head></head><body><h1>EasyRide - Bus Ticket Management System</h1>
<p><strong>Prepared by</strong></p>
<ul>
<li>MD Nazmus Sakib - 2312575642</li>
<li>Tazfiha Sultana Nody - 2221135642</li>
<li>Kawser Sikder - 2221582642</li>
<li>Dewan Anisa Nahian - 2221826042</li>
<li>Shakirin Hoque Himi - 2211573042</li>
</ul>
<p><strong>North South University</strong><br>
<strong>Software Engineering (CSE - 327)</strong></p>
<p><strong>Date</strong>: 20 October 2025</p>
<hr>
<h2>Contents</h2>
<ol>
<li>Introduction
<ul>
<li>1.1 Purpose</li>
<li>1.2 Intended Audience</li>
<li>1.3 Intended Use</li>
<li>1.4 Product Scope</li>
<li>1.5 Risk Definition</li>
</ul>
</li>
<li>Overall Description
<ul>
<li>2.1 User Classes and Characteristics</li>
<li>2.2 User Needs</li>
<li>2.3 Operating Environment</li>
<li>2.4 Constraints</li>
<li>2.5 Assumptions</li>
</ul>
</li>
<li>Requirements
<ul>
<li>3.1 Functional Requirements</li>
<li>3.2 Non Functional Requirements</li>
</ul>
</li>
<li>Appendices
<ul>
<li>Appendix A - Glossary</li>
</ul>
</li>
</ol>
<hr>
<h2>Revision History</h2>

Revision | Date | Author(s) | Description
-- | -- | -- | --
1.0 | 14.10.2025 | MD Nazmus Sakib |  
2.0 | 15.10.2025 | Tazfiha Sultana Nody |  
3.0 | 16.10.2025 | Kawser Sikder |  
4.0 | 18.10.2025 | Dewan Anisa Nahian |  
5.0 | 20.10.2025 | Shakirin Hoque Himi |  


<hr>
<h2>1. Introduction</h2>
<p>The EasyRide-Bus Ticket Management System aims to simplify the process of bus ticket purchase, management, and reporting for passengers, administrators, and bus staff, leveraging seamless digital workflows for greater operational efficiency and user convenience.</p>
<h3>1.1 Purpose</h3>
<p>The purpose of the EasyRide Bus Ticket Management System is to develop a web-based platform that automates bus ticket booking, route management, and passenger verification. The system aims to replace traditional manual processes with a secure, efficient, and user-friendly solution. Passengers can easily book tickets, view booking history, receive OTP confirmations, and verify tickets through QR codes. Administrators can manage routes, assign buses, generate reports, and handle user issues. This project seeks to reduce operational workload, minimize human errors, and improve service quality. By integrating real-time tracking and chatbot support, EasyRide ensures a seamless travel experience and enhances communication between passengers and bus service providers.</p>
<h3>1.2 Intended Audience</h3>
<ul>
<li>Developers</li>
<li>Project Testers</li>
<li>Project managers</li>
<li>Users (Students, Admin, Drivers)</li>
</ul>
<h3>1.3 Intended Use</h3>
<p>The EasyRide Bus Ticket Management System will be used by multiple groups for different purposes.</p>
<ul>
<li><strong>Developers</strong> will use the system requirements to design, code, and maintain the software.</li>
<li><strong>Project Testers</strong> will use it to verify that all features, such as ticket booking, OTP verification, and route management, work as intended.</li>
<li><strong>Project Managers</strong> will use it to monitor progress, allocate tasks, and ensure successful project delivery.</li>
<li><strong>Users</strong>, including Students, Admins, and Drivers, will use the system for practical operations — students to book tickets, admins to manage buses and routes, and drivers to access schedules and passenger details.</li>
</ul>
<h3>1.4 Product Scope</h3>
<p>Basically, this web-based application is for bus passengers, students, and administrators who want an easy and efficient way to manage bus ticketing and travel information. This is a completely new system that will be built from scratch and will include several modern features to make the ticket booking and bus management process faster, more secure, and more convenient.</p>
<p><strong>Benefits of this web application:</strong></p>
<ol>
<li>Users can easily book bus tickets online from anywhere.</li>
<li>Users can view booking history and track upcoming trips.</li>
<li>Admins can create routes and assign buses to specific routes.</li>
<li>The system supports OTP verification for secure login and confirmation.</li>
<li>Passengers and conductors can use QR codes for ticket verification.</li>
<li>Users can subscribe for monthly passes and manage renewals.</li>
<li>A chatbot helps users with queries and provides real-time bus tracking.</li>
<li>Users can report issues directly through a 3-step issue form.</li>
<li>Admins can generate automatic reports for daily and weekly analysis.</li>
</ol>
<p><strong>Objectives of EasyRide:</strong></p>
<ol>
<li>To provide a fully automated online ticket booking system.</li>
<li>To make bus management easier for admins and drivers.</li>
<li>To ensure secure and transparent travel operations using OTP and QR systems.</li>
</ol>
<p><strong>Goals:</strong></p>
<ol>
<li>To reduce manual work and errors in the ticketing process.</li>
<li>To ensure passengers can book tickets anytime, anywhere.</li>
<li>To improve communication between users and bus operators through chatbot and tracking features.</li>
</ol>
<h3>1.5 Risk Definition</h3>
<ol>
<li>Unstable network may disrupt ticket booking or bus tracking.</li>
<li>Excessive server requests can overload the system causing slowdowns.</li>
<li>High user traffic at peak times risks server crashes or delays.</li>
<li>Data breaches could expose sensitive passenger and payment info.</li>
<li>Faults in QR scanners or GPS disrupt ticket validation and tracking.</li>
</ol>
<hr>
<h2>2. Overall Description</h2>
<p>We are going to build a web-based application called EasyRide that will provide an efficient and secure system for managing bus ticket bookings and travel information. This platform will serve multiple user groups including passengers, students, administrators, and drivers. It will allow users to easily book tickets, manage their subscriptions, track buses in real-time, and verify bookings through QR codes. Administrators will have tools to create routes, assign buses, generate reports, and handle user issues. This is a completely new system built from scratch to replace manual ticketing processes, aiming to improve convenience, reduce errors, and enhance communication between passengers and bus services.</p>
<h3>2.1 User Classes and Characteristics</h3>
<p>This web-based application assists bus passengers and transit staff in managing tickets and travel efficiently. It aims to provide a user-friendly experience for all involved in the bus transportation ecosystem.</p>
<ol>
<li>The user can be a passenger who wants to book tickets, track routes, or manage subscriptions.</li>
<li>The user can be a student who regularly uses buses for commuting and requires easy access to ticketing.</li>
<li>The user can be an administrator responsible for creating routes, assigning buses, and generating reports.</li>
<li>The user can be a driver or conductor who needs to verify tickets and access trip schedules.</li>
</ol>
<p>This classification ensures all relevant user groups are supported with functional features tailored to their needs, improving usability and operational efficiency.</p>
<h3>2.2 User Needs</h3>
<p>Passengers using EasyRide need a fast, secure way to book tickets and manage subscriptions. They want to track buses in real-time and have their tickets verified easily via QR codes. Administrators need tools to create and modify routes, assign buses, generate reports, and handle issues efficiently. Drivers require access to schedules and passenger ticket verification features. Overall, users want a simple, intuitive system that saves time, reduces errors, and improves communication among all stakeholders involved in bus travel.</p>
<h3>2.3 Operating Environment</h3>
<p>The operating environment for the EasyRide Bus Ticket Management System is as listed below:</p>
<ul>
<li><strong>Operating System</strong>: Any operating system that supports modern web browsers (Windows, macOS, Linux, Android).</li>
<li><strong>Database</strong>: MySQL (for storing user, bus, route, and booking data).</li>
<li><strong>Platform</strong>: Web-based application developed using Next.js for the frontend and Node.js with Express for the backend.</li>
<li><strong>Web Server</strong>: Node.js runtime environment with Express framework for server-side operations.</li>
<li><strong>Browser Compatibility</strong>: Google Chrome, Microsoft Edge, Mozilla Firefox, and Safari.</li>
<li><strong>Hosting Environment</strong>: Can be deployed on AWS, or Render for cloud hosting.</li>
<li><strong>Hardware Requirements</strong>: Any desktop, laptop, or smartphone with a stable internet connection.</li>
</ul>
<h3>2.4 Constraints</h3>
<ul>
<li>The developed system must work in the client's operating environment, which is Windows.</li>
<li>We have to finish the project within 2 months.</li>
</ul>
<h3>2.5 Assumptions</h3>
<ul>
<li>Users can read and write English.</li>
<li>Users have devices that support internet service.</li>
<li>Users have internet connection.</li>
<li>Users are familiar with web browsing and can interact with website.</li>
</ul>
<hr>
<h2>3. Requirements</h2>
<h3>3.1 Functional Requirements</h3>
<h4>1. As an administrator</h4>
<p><strong>I want to</strong> create routes and assign buses to specific routes<br>
<strong>so that</strong> the bus services are efficiently managed and passengers have accurate bus schedules.</p>
<p><strong>Confirmation:</strong></p>
<ul>
<li>Admin can create, update, or delete bus routes.</li>
<li>Admin can assign available buses to each route.</li>
<li>System prevents assigning the same bus to multiple routes at overlapping times.</li>
<li>Admin can view and manage route and bus assignments easily.</li>
</ul>
<h4>2. As a passenger</h4>
<p><strong>I want to</strong> report issues with my ticket or journey through a guided process<br>
<strong>so that</strong> my problem is addressed efficiently by the support team.</p>
<p><strong>Confirmation:</strong></p>
<ul>
<li>User initiates an issue report through a 3-step form.</li>
<li>Step 1 collects issue type and description.</li>
<li>Step 2 allows uploading related documents or screenshots.</li>
<li>Step 3 confirms submission and provides a ticket/issue ID.</li>
<li>User can track issue status until resolution.</li>
</ul>
<h4>3. As a user (Passenger or Administrator)</h4>
<p><strong>I want to</strong> securely register and log in<br>
<strong>so that</strong> I can access the system according to my role.</p>
<p><strong>Confirmation:</strong></p>
<ul>
<li>Passenger can register an account using email and phone number to book bus tickets.</li>
<li>Passenger can log in using email/phone and password to access their account.</li>
<li>Passenger input (email, phone, password) is validated for correctness and security.</li>
<li>User can reset password if forgotten to regain account access.</li>
<li>Admin can log in using credentials to manage bus schedules, tickets, and user accounts.</li>
<li>Admin has role-based access so that only authorized personnel can perform sensitive operations.</li>
</ul>
<h4>4. As a user (Passenger or Administrator)</h4>
<p><strong>I want</strong> OTP verification to confirm my identity<br>
<strong>so that</strong> accounts and sensitive actions are secure.</p>
<p><strong>Confirmation:</strong></p>
<ul>
<li>OTP is sent via email or phone during registration, login, or sensitive operations.</li>
<li>Users must enter the OTP to complete registration, login, or perform critical actions.</li>
<li>Users can resend OTP if not received, with limits to prevent abuse.</li>
<li>OTP is validated for correctness and expiration to maintain security.</li>
</ul>
<h4>5. As a registered user</h4>
<p><strong>I want to</strong> view my ticket booking records<br>
<strong>so that</strong> I can track my travel History.</p>
<p><strong>Confirmation:</strong></p>
<ul>
<li>User can access 'booking history' from dashboard</li>
<li>User can see list of all booked tickets</li>
<li>Each booking entry should show date, time, bus number, destination</li>
<li>User may be allowed to search or filter booking history by date</li>
</ul>
<h4>6. As a user</h4>
<p><strong>I want to</strong> generate a summary report of my total cost according to my bookings<br>
<strong>so that</strong> I can track my daily/weekly/monthly cost.</p>
<p><strong>Confirmation:</strong></p>
<ul>
<li>User can select a time range (such as month, last 6 months, a semester or custom range)</li>
<li>Use can see the list of total number of ticket booked within selected period and total cost</li>
<li>User can download the report as pdf.</li>
</ul>
<h4>7. As a registered user</h4>
<p><strong>I want to</strong> buy and manage bus subscriptions (weekly/monthly/semester)<br>
<strong>so that</strong> don't have to purchase tickets every day and can easily renew when needed.</p>
<p><strong>Confirmation:</strong></p>
<ul>
<li>User can view all available subscription plans from the dashboard.</li>
<li>User can purchase or renew a subscription using a secure payment method.</li>
<li>System automatically updates subscription status after successful payment.</li>
<li>User receives expiry notifications through email or in-app alerts.</li>
<li>Admin can add, edit, or delete available subscription plans.</li>
</ul>
<h4>8. As a registered user</h4>
<p><strong>I want to</strong> view my ticket booking records<br>
<strong>so that</strong> I can track my travel history.</p>
<p><strong>Confirmation:</strong></p>
<ul>
<li>User can access the 'Booking History' section from the dashboard..</li>
<li>User can view a list of all previously booked tickets.</li>
<li>Each booking entry displays date, time, bus number, and destination.</li>
<li>User can search or filter booking history by date.</li>
</ul>
<h4>9. As a user (Passenger)</h4>
<p><strong>I want to</strong> Use a chatbot to check real-time<br>
<strong>so that</strong> I can track bus ticket availability for specific routes and dates, and get answers to my travel-related questions.</p>
<p><strong>Confirmation:</strong></p>
<ul>
<li>User can ask for what are empty seats available between intervals.</li>
<li>User can ask for making best budget route combination.</li>
<li>User can ask for his data statistics.</li>
</ul>
<h4>10. As a Bus Conductor</h4>
<p><strong>I want to</strong> quick verify the ticket with QR<br>
<strong>so that</strong> I can understand if the passenger is assigned to my bus or not.</p>
<p><strong>Confirmation:</strong></p>
<ul>
<li>Bus Conductor can Scan QR code of User Booking for verification.</li>
<li>An error message appears if the QR code is invalid.</li>
<li>Scanning the QR code displays the passenger's emergency contact number.</li>
</ul>
<h3>3.2 Non Functional Requirements</h3>
<h4>Performance Requirements:</h4>
<ul>
<li>The system must handle a large number of users simultaneously without failure.</li>
<li>Responses to any user action (like booking or route search) must appear within 3 seconds.</li>
<li>The system should update bus availability and ticket status in real-time.</li>
<li>Server uptime must be maintained at 99% for continuous access.</li>
</ul>
<h4>Security Requirements:</h4>
<ul>
<li>The system must use a secure and encrypted database to protect user and ticket data.</li>
<li>Normal users (passengers) can view or book tickets but cannot modify or delete existing data.</li>
<li>User authentication will be performed using OTP verification and password encryption.</li>
<li>All communication between client and server must occur over HTTPS protocol.</li>
</ul>
<h4>Error Handling:</h4>
<ul>
<li>The system must detect and handle unexpected errors gracefully without losing important data.</li>
<li>In case of system failure, users should receive a meaningful error message and retry option.</li>
<li>Server logs should automatically record all system and user errors for debugging.</li>
</ul>
<h4>Safety Requirements:</h4>
<ul>
<li>Use of the EasyRide system must not cause any harm or data loss to users or administrators.</li>
<li>The system should have automatic backup to prevent loss of critical information.</li>
<li>User information must be protected from misuse, leaks, or unauthorized exposure.</li>
</ul>
<hr>
<h2>Appendices</h2>
<h3>Appendix A - Glossary</h3>
<p><strong>SRS:</strong><br>
A Software Requirements Specification (SRS) is a document that describes what the software will do and how it will be expected to perform. It includes both functional and non-functional requirements, serving as a guideline for developers, testers, and stakeholders.</p>
<p><strong>OTP:</strong><br>
One-Time Password (OTP) is a security feature that sends a temporary verification code to a user's phone or email during login or transaction to confirm their identity.</p>
<p><strong>QR Code:</strong><br>
A Quick Response (QR) Code is a two-dimensional barcode that stores information. In this system, QR codes are used for verifying and validating bus tickets quickly and accurately.</p>
<p><strong>Admin:</strong><br>
An Admin is the system operator responsible for managing buses, routes, ticket records, and generating reports in the EasyRide system.</p>
<p><strong>Passenger/User:</strong><br>
A Passenger or User is the person who uses the EasyRide web application to book, cancel, or manage bus tickets online.</p>
<p><strong>Bus Route:</strong><br>
A Bus Route defines the travel path that a bus follows, including starting and ending destinations, and scheduled stops in between.</p>
<p><strong>Chat-bot:</strong><br>
A Chat-bot is an automated virtual assistant integrated into the system to help users by answering common questions and providing real-time support.</p>
<p><strong>Subscription System:</strong><br>
A Subscription System allows users to pay for a monthly or weekly plan that gives them access to regular travel without needing to book individual tickets every time.</p>
<p><strong>Database:</strong><br>
A Database is a structured collection of data used to store and manage all user, ticket, and route information within the EasyRide application.</p></body></html><!--EndFragment-->
</body>
</html>