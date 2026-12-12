# 🏨 Hotel Management System

A console-based **Java** application that manages hotel room booking, availability, food ordering, billing, and checkout. Booking data is saved using **Java Serialization**, so it persists between program runs.

![Java](https://img.shields.io/badge/Java-8%2B-orange?logo=openjdk&logoColor=white)
![Type](https://img.shields.io/badge/Type-Console%20App-blue)
![Concepts](https://img.shields.io/badge/Concepts-OOP%20%7C%20Serialization%20%7C%20Multithreading-green)

---

## 📌 Overview

This project simulates the day-to-day front desk operations of a small hotel. A receptionist can check room details and availability, book a room for one or two guests, take food orders for a room, and check a guest out with an itemized bill.

All data is saved to a local file when the program exits normally, and reloaded automatically on the next start.

## ✨ Features

- **Room details:** view the bed type, AC availability, breakfast, and per-day charge of each room type
- **Availability check:** see how many rooms are free in each category
- **Room booking:** choose a free room number and enter guest details (one guest for single rooms, two for double rooms)
- **Food ordering:** order from a 4-item menu for any booked room, with multiple items per order
- **Billing and checkout:** generates an itemized bill (room charge plus food charges) and frees the room
- **Persistent storage:** hotel state is saved to a `backup` file using Java Serialization and restored on startup
- **Input and error handling:** invalid room numbers, unavailable rooms, and unbooked rooms are handled with a custom exception and try/catch blocks

## 🛏️ Room Categories

| Room Type | Room Numbers | Beds | AC | Free Breakfast | Charge / Day |
|---|---|---|---|---|---|
| Luxury Double | 1 – 10 | 1 double | Yes | Yes | ₹4000 |
| Deluxe Double | 11 – 30 | 1 double | No | Yes | ₹3000 |
| Luxury Single | 31 – 40 | 1 single | Yes | Yes | ₹2200 |
| Deluxe Single | 41 – 60 | 1 single | No | Yes | ₹1200 |

**Total capacity:** 60 rooms

## 🍽️ Food Menu

| Item No. | Item | Price |
|---|---|---|
| 1 | Sandwich | ₹50 |
| 2 | Pasta | ₹60 |
| 3 | Noodles | ₹70 |
| 4 | Coke | ₹30 |

## 🧠 Concepts Used

| Concept | Where it is used |
|---|---|
| **OOP, Inheritance** | `Doubleroom` extends `Singleroom` |
| **Encapsulation and classes** | `Food`, `Singleroom`, `Doubleroom`, `holder`, `Hotel` |
| **Collections** | `ArrayList<Food>` stores each room's food orders |
| **Serialization** | `holder`, `Singleroom`, `Doubleroom`, and `Food` implement `Serializable` |
| **File Handling** | `File`, `FileInputStream`, `FileOutputStream`, `ObjectInputStream`, `ObjectOutputStream` |
| **Exception Handling** | Custom `NotAvailable` exception plus try/catch blocks |
| **Multithreading** | The `write` class implements `Runnable` and saves data on a separate thread |

## 🗂️ Class Overview

| Class | Responsibility |
|---|---|
| `Main` | Entry point. Loads saved data, shows the menu loop, and starts the save thread on exit |
| `Hotel` | Core logic: booking, availability, room features, food orders, billing, checkout |
| `holder` | Container for all four room arrays (the object that gets serialized) |
| `Singleroom` | Guest details and food orders for a single room |
| `Doubleroom` | Extends `Singleroom` with details for a second guest |
| `Food` | A food order (item number, quantity, calculated price) |
| `NotAvailable` | Custom checked exception for already booked rooms |
| `write` | `Runnable` that writes the hotel data to the `backup` file |

## 🔄 How Persistence Works

```
Program start ──► backup file exists? ──► Yes ──► Deserialize holder object ──► Resume with saved bookings
                                       └─► No  ──► Start with an empty hotel

Program exit  ──► New Thread(write) ──► Serialize holder object ──► Save to "backup" file
```

## 🚀 Getting Started

### Prerequisites

- Java Development Kit (JDK) **8 or higher**
- Check your version: `java -version`

### Clone the repository

```bash
git clone https://github.com/<your-username>/hotel-management-system.git
cd hotel-management-system
```

### Compile

```bash
javac Main.java
```

### Run

```bash
java Main
```

## 🖥️ Usage

When the program starts, you will see this menu:

```
Enter your choice :
1.Display room details
2.Display room availability
3.Book
4.Order food
5.Checkout
6.Exit
```

Typical flow:

- **Book a room:** choose `3`, pick a room type, choose a free room number, then enter the guest details.
- **Order food:** choose `4`, enter the room number, then enter the item number and quantity. Repeat if needed.
- **Checkout:** choose `5`, enter the room number, and confirm with `y`. The bill is printed and the room is freed.
- **Exit:** choose `6` (or answer `n` at the "Continue" prompt) so that your data is saved.

> ⚠️ Exit through the menu so the data is saved to the `backup` file.

## 📁 Project Structure

```
hotel-management-system/
├── Main.java        # All classes (Main, Hotel, holder, Singleroom, Doubleroom, Food, NotAvailable, write)
├── README.md
├── .gitignore
└── backup           # Auto-generated on exit (ignored by Git)
```

## ⚠️ Known Limitations

- The room charge is a flat per-stay amount (the number of days is not calculated).
- Customer names are read with `Scanner.next()`, so names with spaces are not supported.
- Data is saved only on a normal exit. Invalid input at the main menu skips the save.
- All classes live in one file, which is fine for this scale but can be split for a larger project.

## 🔮 Future Improvements

- Calculate the bill by number of days stayed
- Add search and list features for guests and occupied rooms
- Close file streams using try-with-resources
- Split classes into separate files and packages
- Replace file storage with a database (MySQL or SQLite via JDBC)
- Add a GUI (JavaFX or Swing)

## 👤 Author

**Talluru Chandrakanth**
B.Tech CSE (AI & Data Science), Vel Tech Rangarajan Dr. Sagunthala R&D Institute of Science and Technology

- GitHub: [@your-username](https://github.com/your-username)
- LinkedIn: [your-linkedin-url](https://linkedin.com/in/your-profile)
- Email: talluruchandrakanth131105@gmail.com

---

⭐ If you found this project useful, consider giving it a star.