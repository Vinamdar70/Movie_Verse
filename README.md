project:
  name: "🎬 Movie_Verse – Movie Ticket Booking System"
  description: |
    Movie_Verse is a Java-based ticket booking system designed to simulate
    movie ticket reservations. It demonstrates real-world object-oriented 
    programming principles such as classes, objects, encapsulation, and
    modular design using packages.

packages:
  - name: "com.model"
    description: "Contains core model classes representing the entities."
    classes:
      - Movie.java → Stores movie details (title, duration, language, genre)
      - Snack.java → Represents snacks available for purchase
      - User.java → Represents a user with personal details
  - name: "service"
    description: "Contains service classes for managing bookings."
    classes:
      - BookingDesk.java → Handles ticket booking operations
      - BookMyShow.java → Provides business logic for movie & snack booking
  - name: "user"
    description: "Contains the main runner class for the system."
    classes:
      - Test.java → Entry point to run and test the Movie_Verse application

features:
  - View available movies
  - Select showtime and book tickets
  - Choose and add snacks to the order
  - Manage user booking details
  - Prevent duplicate seat bookings
  - Modular design using packages

concepts_practiced:
  - Classes & Objects
  - Constructors
  - Encapsulation & Access Modifiers
  - Packages and Modularization
  - Service Layer Design
  - Basic Exception Handling

project_structure: |
  📦 Movie_Verse
   ┣ 📂 com.model
   ┃  ┣ 📜 Movie.java
   ┃  ┣ 📜 Snack.java
   ┃  ┗ 📜 User.java
   ┣ 📂 service
   ┃  ┣ 📜 BookingDesk.java
   ┃  ┗ 📜 BookMyShow.java
   ┣ 📂 user
   ┃  ┗ 📜 Test.java
   ┗ 📜 README.md

how_to_run:
  - step: "Clone repository"
    command: "git clone https://github.com/Vinamdar70/movie_verse.git"
  - step: "Open in IDE"
    tools: "Eclipse / IntelliJ IDEA / VS Code"
  - step: "Navigate to main class"
    class: "user.Test"
  - step: "Run program"
    command: "java user.Test"

future_scope:
  - Add database support for persistent bookings
  - Integrate payment gateway for online ticketing
  - Implement GUI using JavaFX or Swing
  - Extend functionality to web or mobile platforms

author:
  name: "Vaishnavi Inamdar"
  note: "Developed for practicing Java OOPs, packages, and real-world project design."
