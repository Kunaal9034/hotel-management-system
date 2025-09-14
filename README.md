# hotel-management-system
A simple Java + MySQL console application to manage hotel room reservations. It allows you to create, view, update, and delete reservations through a text-based menu.
✨ Features

✅ Reserve a new room for a guest

✅ View all current reservations in a table format

✅ Get the room number for a specific reservation ID & guest name

✅ Update an existing reservation’s details

✅ Delete a reservation

✅ Safe exit with a countdown animation

🛠️ Technologies Used

Java (JDK 8 or higher)

JDBC (MySQL Connector/J)

MySQL database

⚙️ Prerequisites

Install Java (JDK 8+)

Install MySQL Server and create a database named hospital

Add the MySQL Connector/J (JDBC driver) to your project classpath

Download: MySQL Connector/J

🗂️ Database Setup

Run the following SQL commands to create the table:

CREATE DATABASE hospital;

USE hospital;

CREATE TABLE reservation (
    reservation_id INT AUTO_INCREMENT PRIMARY KEY,
    Guest_name     VARCHAR(100) NOT NULL,
    Room_No        INT NOT NULL,
    Contact_no     VARCHAR(20),
    Reservation_Date TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);


⚡ Note: Make sure the table name is reservation (singular)
and use the same column names as above.

💻 Configuration

Open the Java file and update the database credentials if needed:

private static final String url = "jdbc:mysql://localhost:3306/hospital";
private static final String username = "root";
private static final String password = "YOUR_PASSWORD";

▶️ How to Run

Compile the program:

javac HotelReservationSystem.java


Run the program:

java HotelReservationSystem


Follow the on-screen menu:

HOTEL MANAGEMENT SYSTEM
1. Reserve a room
2. View Reservations
3. Get Room Number
4. Update Reservations
5. Delete Reservations
0. Exit

🧑‍💻 Code Structure
Method	Description
reserveRoom()	Inserts a new reservation into the database
viewReservations()	Displays all reservations in a formatted table
getRoomNumber()	Fetches room number by reservation ID & guest name
updateReservation()	Updates guest name, room number, or contact info
deleteReservation()	Deletes a reservation by ID
reservationExists()	Checks if a reservation exists
exit()	Prints a countdown and exits
⚡ Notes & Improvements

Use PreparedStatement instead of string concatenation to prevent SQL injection.

Store database credentials in an environment variable or config file instead of hardcoding.

Add validation (e.g., check if room number is already reserved).

Extend the system with features like billing, check-in/out status, or GUI.

📜 License

This project is free to use and modify for learning purposes.
