# 🌸 The Sakura Sip Cafe: Cafe Management System

A cafe management app written in **C++** with a graphical interface built on **Raylib**. Customers browse a menu, build a cart and check out, while an admin screen lets the cafe edit the menu. The look is a soft pink sakura theme with animated falling petals.

Built as the **Object-Oriented Programming (OOP) lab final project** (Semester 2, FAST-NUCES, Karachi).

---

## 🎬 Demo and Documents

| What | File |
|------|------|
| Project video | [oop lab final project video.mp4](Cafe-Management-System/oop%20lab%20final%20project%20video.mp4) |
| Project report | [Sakura Sip Cafe - Project Report.docx](Cafe-Management-System/Sakura%20Sip%20Cafe%20-%20Project%20Report.docx) |
| Project proposal | [OOP_ProjectProposal.docx](Cafe-Management-System/OOP_ProjectProposal.docx) |
| Source code | [cafemanagementsystem.cpp](Cafe-Management-System/cafemanagementsystem.cpp) |

---

## ✨ Features

| Screen | What it does |
|--------|--------------|
| 🔐 **Login** | Username and password fields (password shown as `*`). Click a box to type in it. |
| 🏠 **Home** | Main hub with buttons for Menu, Cart, Admin, Rating and History. |
| ☕ **Menu** | Scrollable list of 21 items with prices. Scroll with the mouse wheel or drag the scrollbar, and press **ADD** to put an item in the cart. |
| 🛒 **Cart** | Shows each item and its quantity. **+** and **-** change the quantity, an item disappears when it reaches 0, and the running total updates live. |
| 🧾 **Checkout** | Saves the order (items, quantities and total) to `history.txt` and clears the cart. |
| 🛠️ **Admin** | Add a new menu item with a name and price, or delete any existing item with **DEL**. |
| ⭐ **Rating** | Give 1 to 5 stars and write a comment. It is saved to `ratings.txt`. |
| 📜 **History** | Reads `history.txt` and shows all past orders on screen. |
| 🌸 **Animated UI** | 60 pixel-style sakura petals fall and drift across every screen. |

---

## 🍽️ Default Menu

<details>
<summary>Click to see all 21 items</summary>

| Item | Price (Rs) |
|------|-----------|
| Espresso | 132.50 |
| Green Tea | 122.50 |
| Iced Latte | 200.50 |
| Burger | 172.98 |
| Pizza | 532.50 |
| Spanish Latte | 292.50 |
| Pina Colada | 124.50 |
| Black Coffee | 120.50 |
| Croissant | 322.60 |
| Chocolate Pastry | 192.70 |
| Chicken Sandwich | 122.80 |
| Orange Tart | 142.60 |
| Rice Bowl | 172.90 |
| Beef Chowmein | 352.20 |
| Fish & Chips | 432.40 |
| Loaded Fries | 151.70 |
| Cheese Burger | 173.90 |
| Pasta | 142.90 |
| Pizza Margherita | 532.50 |
| Buffalo Wings | 532.50 |
| Wrap | 162.50 |

</details>

---

## 🧠 OOP Concepts Used

| Concept | Where it appears |
|---------|------------------|
| **Classes and objects** | `UI` (reusable button) and `App` (the whole application) |
| **Encapsulation** | `App` keeps its data (menu, cart, rating, login fields) in `private` members and exposes only what is needed |
| **Composition** | `App` *has a* `UI` object and uses it to draw every button |
| **Structs** | `Item` (name and price) and `Petal` (position and speed) |
| **Enums** | `Screen` controls which page is shown |
| **STL containers** | `vector` for the menu, the cart and the petals |
| **Namespaces** | `Theme` groups all the colours in one place |
| **File handling** | `ofstream` and `ifstream` for order history and ratings |

---

## 🚀 Getting Started

### Requirements

- A C++ compiler (GCC / MinGW)
- [Raylib](https://www.raylib.com/) installed

### Build and Run

**Windows (MinGW):**

```bash
g++ cafemanagementsystem.cpp -o cafe.exe -lraylib -lopengl32 -lgdi32 -lwinmm
./cafe.exe
```

**Linux:**

```bash
g++ cafemanagementsystem.cpp -o cafe -lraylib -lGL -lm -lpthread -ldl -lrt -lX11
./cafe
```

Run it from the folder you want `history.txt` and `ratings.txt` to be saved in.

---

## 📁 Project Structure

```
Cafe-Management-System/
├── cafemanagementsystem.cpp        # full source code
├── history.txt                     # saved orders
├── ratings.txt                     # saved ratings and comments
├── oop lab final project video.mp4
├── Sakura Sip Cafe - Project Report.docx
└── OOP_ProjectProposal.docx
```

---

## 🗺️ Roadmap

- [ ] Verify the login against saved credentials
- [ ] Protect the Admin screen with a password
- [ ] Save menu changes to a file so they survive a restart
- [ ] Show ratings inside the app
- [ ] Printable receipt after checkout

---

## 👩‍💻 Author

**Varsha Nenwani**, AI student at FAST-NUCES, Karachi
GitHub: [@varshanenwani7-coder](https://github.com/varshanenwani7-coder)

---

Made for educational purposes with **C++** and **Raylib**. 🌸
