# 🚂 Book My Train - Railway Ticket Booking System

A console-based railway ticket booking application built in Java, simulating the IRCTC (Indian Railway Catering and Tourism Corporation) booking system. This project demonstrates core Java concepts, OOP principles, and service-oriented architecture.

## 🚀 Features

### User Management
- **User Registration** - Create new user accounts
- **User Authentication** - Secure login system
- **Profile Management** - View and manage user details

### Train Management
- **Train Search** - Search available trains
- **Train Details** - View train information and schedules
- **Seat Availability** - Real-time seat checking

### Booking System
- **Ticket Booking** - Book train tickets with seat selection
- **Booking History** - View all past bookings
- **Ticket Cancellation** - Cancel existing bookings
- **Booking Confirmation** - Generate booking details

## 🛠️ Tech Stack

- **Language**: Java (Core Java)
- **Architecture**: Service-Oriented Architecture (SOA)
- **Design Pattern**: MVC (Model-View-Controller)
- **Data Structure**: ArrayList, HashMap
- **I/O**: Scanner for console input

## 📦 Project Structure

```
book-my-train/
│
├── src/
│   ├── IRCTCAPP.java          # Main application controller
│   ├── User.java              # User model
│   ├── Train.java             # Train model
│   ├── Ticket.java            # Ticket model
│   ├── UserService.java       # User management service
│   └── BookingService.java    # Booking management service
│
├── .gitignore
├── .idea/                     # IntelliJ IDEA configuration
└── README.md
```

## 🎯 Core Components

### 1. Models (POJO Classes)

#### User.java
```java
- userId: Unique identifier
- username: Login username
- password: Secure password
- fullName: User's full name
- email: Contact email
- phone: Contact number
```

#### Train.java
```java
- trainNumber: Unique train identifier
- trainName: Train name
- source: Starting station
- destination: End station
- availableSeats: Seat count
- price: Ticket price
```

#### Ticket.java
```java
- ticketId: Unique booking ID
- userId: Passenger user ID
- trainNumber: Booked train
- seatNumber: Assigned seat
- bookingDate: Booking timestamp
- status: Active/Cancelled
```

### 2. Services

#### UserService.java
- User registration with validation
- User login/logout
- User profile management
- Session management

#### BookingService.java
- Train search and filtering
- Seat availability checking
- Ticket booking with validation
- Booking cancellation
- Booking history retrieval

### 3. Controller

#### IRCTCAPP.java
- Main application entry point
- User interaction management
- Menu navigation
- Command routing to services

## 🚦 Getting Started

### Prerequisites
- Java Development Kit (JDK) 8 or higher
- IntelliJ IDEA / Eclipse / Any Java IDE
- Command Line / Terminal

### Installation

1. Clone the repository
```bash
git clone https://github.com/Riteshpatel-ai/book-my-train.git
cd book-my-train
```

2. Open in IDE
```bash
# IntelliJ IDEA
idea .

# Or Eclipse
eclipse -data .
```

3. Compile and Run
```bash
# Using command line
cd src
javac IRCTCAPP.java
java IRCTCAPP

# Or run from IDE
```

## 📝 How to Use

### 1. Application Start
```
-----Welcome to IRCTC APP-----
1. Register
2. Login
3. Exit
Enter Choice: _
```

### 2. User Registration
```
Enter username: ritesh123
Enter password: ****
Enter Full Name: Ritesh Patel
Enter Email: ritesh@example.com
Enter Phone: 9876543210
```

### 3. User Login
```
Enter username: ritesh123
Enter password: ****
Login Successful!
```

### 4. Main Menu (After Login)
```
-----User Menu-----
1. Search Trains
2. Book Ticket
3. View My Bookings
4. Cancel Booking
5. Logout
Enter Choice: _
```

### 5. Train Search
```
Enter Source Station: Mumbai
Enter Destination Station: Delhi
Available Trains:
1. 12951 - Mumbai Rajdhani (50 seats available) - ₹1500
2. 12953 - August Kranti (30 seats available) - ₹1200
```

### 6. Book Ticket
```
Enter Train Number: 12951
Enter Number of Seats: 2
Booking Confirmed!
Ticket ID: TKT12345
Seats: A1, A2
Total Amount: ₹3000
```

## 🎨 Key Features Implementation

### 1. User Authentication
```java
- Password validation
- Session management
- Login state tracking
- Secure logout
```

### 2. Booking Validation
```java
- Seat availability check
- User login verification
- Duplicate booking prevention
- Maximum booking limit
```

### 3. Data Management
```java
- In-memory storage using collections
- CRUD operations for users and bookings
- Data persistence during session
```

## 🧪 Testing

### Sample Test Cases

1. **User Registration**
   - Valid registration
   - Duplicate username handling
   - Invalid email format

2. **Train Booking**
   - Successful booking
   - Insufficient seats scenario
   - Invalid train number

3. **Booking Cancellation**
   - Valid cancellation
   - Non-existent booking
   - Already cancelled ticket

## 🚀 Future Enhancements

- [ ] Database integration (MySQL/PostgreSQL)
- [ ] Payment gateway integration
- [ ] Train schedule management
- [ ] Seat selection with berth preference
- [ ] Email/SMS notifications
- [ ] Waiting list management
- [ ] PNR status checking
- [ ] Chart preparation system
- [ ] Admin panel for train management
- [ ] GUI using Swing/JavaFX
- [ ] REST API development
- [ ] Spring Boot migration

## 🏗️ Architecture Highlights

### Design Patterns Used
- **Singleton**: UserService, BookingService
- **MVC**: Separation of concerns
- **Service Layer**: Business logic isolation
- **DAO Pattern**: Data access abstraction (ready for DB integration)

### OOP Concepts Applied
- **Encapsulation**: Private fields with getters/setters
- **Abstraction**: Service interfaces
- **Inheritance**: Model hierarchies
- **Polymorphism**: Method overloading

## 📚 Learning Outcomes

This project demonstrates:
- Core Java fundamentals
- Object-Oriented Programming
- Service-Oriented Architecture
- Data structure usage (ArrayList, HashMap)
- Console-based application development
- User input validation
- Session management
- Business logic implementation

## 🐛 Known Issues

- No data persistence (uses in-memory storage)
- No concurrent user handling
- Limited error handling
- No password encryption

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## 👨‍💻 Developer

**Ritesh Patel**
- GitHub: [@Riteshpatel-ai](https://github.com/Riteshpatel-ai)
- Email: riteshpatel.ai@gmail.com

## 🙏 Acknowledgments

- IRCTC for inspiration
- Java documentation
- Core Java concepts and best practices

---

⭐ Star this repository if you find it helpful!

## 📞 Contact

For queries or collaboration:
- Open an issue
- Submit a pull request
- Email: riteshpatel.ai@gmail.com

**Happy Coding! 🚂💻**
