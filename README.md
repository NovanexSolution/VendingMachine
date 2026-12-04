# Smart Vending Machine (Java + Arduino RFID)

A full desktop vending machine application built with **Java Swing**, a **MySQL** database and an **Arduino RFID card reader**. Customers tap an RFID card to start a session, browse and buy products, and an admin panel manages products, stock, users, offers and sales reports.

> Group project for the SAD (Software Application Development) module, developed under the Novanex Solution team.

---

## Demo

- **Video walkthrough:** [add YouTube link]
- **Screenshots:** add images to `docs/screenshots/` and link them here

| Welcome screen | Product view | Cart |
|---|---|---|
| ![welcome](docs/screenshots/welcome.png) | ![products](docs/screenshots/products.png) | ![cart](docs/screenshots/cart.png) |

| Admin dashboard | Stock management | Purchase history |
|---|---|---|
| ![admin](docs/screenshots/admin.png) | ![stock](docs/screenshots/stock.png) | ![history](docs/screenshots/history.png) |

---

## Features

### Customer side (kiosk)
- RFID card scan (via Arduino) to start a session and open the product screen
- Animated welcome and loading screens
- Product browsing with category filter and flavour options
- Cart and side cart with item add/remove
- Automatic purchase panel
- Restricted item handling and balance limit panel
- Account / member card details and personal info
- Purchase history
- QR "scan to pay" screen (UI prototype)
- Thank-you screen after a purchase

### Admin side
- Admin login
- Add and manage products (with images)
- Add and manage users
- Stock management and stock updates after each sale
- Offer management for products
- Purchase history view
- Earnings and analysis dashboard with cards

---

## How it works

```
RFID card ──► Arduino + RFID reader ──serial (9600 baud)──► Java app (jSerialComm)
                                                                  │
                                                      card detected ("REG")
                                                                  ▼
                                                  Product window opens (Swing UI)
                                                                  │
                                                  JDBC queries ◄──► MySQL database
```

1. The Arduino reads the RFID card and sends a text line over the serial port.
2. `CheckCard.java` listens on the serial port in a background thread using **jSerialComm**.
3. When a valid card message (`REG`) arrives, the product window is loaded into the main frame.
4. Product, stock, offer, card and user data are read and updated in MySQL through `MySQL.java` (JDBC).

---

## Tech stack

| Area | Technology |
|---|---|
| Language | Java |
| UI | Java Swing, FlatLaf 3.x (modern look and feel), AbsoluteLayout, JCalendar |
| Database | MySQL 8 (Connector/J 8.4.0) |
| Hardware | Arduino board + RFID reader module |
| Serial communication | jSerialComm 2.11.0 |
| IDE / build | Apache NetBeans, Ant |

---

## Project structure

```
VendingMachine/
├── VendingMachineApplication/
│   ├── lib/                      # Required .jar libraries
│   ├── src/
│   │   ├── Animations/           # Welcome, loading and card GIFs
│   │   ├── img/                  # Icons and product images
│   │   └── lk/novanex/vendingMachine/
│   │       ├── Admin/            # Admin screens (products, stock, users, offers, analysis)
│   │       ├── component/        # Custom UI components
│   │       ├── gui/              # Main frames (FrontView, start)
│   │       ├── model/            # MySQL.java, CheckCard.java (serial/RFID)
│   │       └── panel/            # Customer screens (cart, filter, history, login...)
│   └── build.xml
├── arduino/                      # Arduino RFID sketch (add here)
├── database/                     # SQL schema/dump (add here)
├── docs/                         # Screenshots and diagrams
└── README.md
```

---

## Database

The app uses a MySQL database named `mydb` with tables including `product`, `stock`, `category`, `flavor`, `offer`, `user`, `account`, `card`, `cardtype` and `cardstatus`.

Import the schema from `database/vending_machine.sql` (add your exported dump here) before running the app.

---

## Hardware setup

| Component | Notes |
|---|---|
| Arduino (Uno/Nano) | Connected to PC by USB |
| RFID reader module (e.g. MFRC522) | Connected to Arduino SPI pins |
| RFID cards/tags | Registered in the `card` table |

Add your wiring diagram to `docs/wiring.png` and the sketch to `arduino/`. The sketch should print one line over serial at **9600 baud** when a card is read (the Java app currently looks for the text `REG`).

---

## Getting started

### Prerequisites
- JDK 17 or later
- Apache NetBeans (recommended) or any IDE that supports Ant projects
- MySQL Server 8+
- Arduino IDE (to upload the sketch)

### Run the project
1. Clone the repo
   ```bash
   git clone https://github.com/NovanexSolution/VendingMachine.git
   ```
2. Create the database and import the SQL file from `database/`.
3. Open `VendingMachineApplication` in NetBeans.
4. Set your own database user and password in `model/MySQL.java` (see Security note below).
5. Upload the Arduino sketch and connect the board by USB.
6. Check the serial port. The app currently uses the first available port (`ports[0]`). Change it in `model/CheckCard.java` if your board is on a different port.
7. Run `gui/start.java` or `gui/FrontView.java`.

---

## Testing

Test documentation is planned in `/tests`:
- `TEST_CASES.md`: manual test cases (invalid card, out-of-stock product, empty cart, admin login with wrong password, stock update after purchase)
- `BUG_REPORTS.md`: defects found and fixes
- JUnit tests for stock and cart logic

---

## Security note

Database credentials are currently set in `MySQL.java`. Before using this beyond a demo:
- Move credentials to a config file or environment variables and keep it out of Git
- Use `PreparedStatement` instead of building SQL strings, to prevent SQL injection
- Hash admin passwords

---

## Known limitations and future work

- Card reader currently accepts a single card message type
- QR payment screen is a UI prototype (no payment gateway)
- Serial port is selected automatically (first port) with no settings screen
- Add unit and UI automation tests
- Add input validation and error handling for all forms

---

## Team

Developed by the Novanex Solution group:
- Ishara Madhushankha: Project Mangement and Core Development: Java app, Arduino integration
- Minupama Yuhansi: UI Designer & Developer

## License

Add a license (for example MIT) or state that the project is for academic use.
