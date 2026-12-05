<div align="center">

# Hotel Management System

**A menu-driven C++ console application for booking rooms, managing guest records, ordering room-service food and checking guests out.**

![Language](https://img.shields.io/badge/language-C%2B%2B-00599C?logo=cplusplus&logoColor=white)
![Type](https://img.shields.io/badge/type-console%20app-informational)
![Platform](https://img.shields.io/badge/platform-Windows-0078D6)
![First-year project](https://img.shields.io/badge/first--year-project-orange)

</div>

> **Context:** Built in the first year of my undergraduate degree to practise object-oriented C++ (classes, encapsulation, inheritance), binary file handling and menu-driven program design.

## Overview

Keeping hotel records by hand (customer details, room allocation, fees) is slow and error-prone. This program replaces that manual register with a small computerised system that tracks which rooms are booked, who is staying in them, and the running bill for each guest, including food ordered from the hotel restaurant.

All booking data is stored in a binary file (`Record.DAT`), so records persist between runs of the program.

## Features

- **Book a room** across 100 rooms in three categories, with the stay cost calculated from the number of days:

  | Rooms | Type | Rate per day |
  |---|---|---|
  | 1-50 | Deluxe | Rs. 10,000 |
  | 51-80 | Executive | Rs. 12,500 |
  | 81-100 | Presidential | Rs. 15,000 |

- **Double-booking check**: a room that already has a record cannot be booked again.
- **Customer information** lookup by room number.
- **Rooms allotted** report printed as a formatted table (room no., guest name, address, room type, contact no.).
- **Edit customer details**: modify name, address, phone number or number of days (cost is recalculated), updated in place in the data file.
- **Check-out**: shows the guest's details and total bill, asks for confirmation, then removes the record.
- **Restaurant / room service**: order breakfast, lunch or dinner for an occupied room from a 15-item menu; the order total is added to that room's bill and the order lines are written to `order.text`.
- **Login gate for the restaurant**: a login ID and a masked password (typed characters are shown as `*`) are required before ordering.

## Program Flow

```mermaid
flowchart TD
    A["Press any key"] --> M{"Main menu"}
    M -->|1| B["Book a room"]
    M -->|2| C["Customer info by room no."]
    M -->|3| D["List allotted rooms"]
    M -->|4| E{"Edit menu"}
    E -->|1| E1["Modify name / address / phone / days"]
    E -->|2| E2["Show bill and check out"]
    M -->|5| F["Breakfast / lunch / dinner"]
    F --> G["Enter room no."]
    G --> H["Login ID + masked password"]
    H --> I["Order from 15-item menu"]
    I --> J["Order total added to room bill"]
    M -->|6| X(["Exit"])
    B --> M
    C --> M
    D --> M
    E1 --> M
    E2 --> M
    J --> M
```

## Concepts Demonstrated

- **Classes and encapsulation**: a `HOTEL` class keeps guest data (room no., name, address, phone, days, cost, room type) and the meal helpers private, exposing only menu operations.
- **Inheritance**: the food-ordering module is built from a small class hierarchy (`one` prints the menu, `two` takes and saves the order, `three` adds the login check).
- **Binary file I/O with `fstream`**: whole records are written and read with `write()` / `read()` on `Record.DAT`.
- **Random-access file updates**: `tellg()` / `seekg()` are used to overwrite a single record in place when details are edited or a food bill is added.
- **Delete via temporary file**: check-out copies every other record to `temp.DAT` and then swaps the files.
- **Text file output**: each food order is written to `order.text` with `ofstream`.
- **Menu-driven control flow** with `while` loops and `switch` statements.
- **Formatted console output** using `<iomanip>` (`setw`, `setfill`) to draw an aligned table.
- **Masked password input** by reading characters one at a time with `getch()`.

## Getting Started

### Prerequisites

- A **Windows** machine with a GCC-based C++ compiler such as [MinGW-w64](https://www.mingw-w64.org/) (for example via MSYS2) or Code::Blocks' bundled MinGW.

### Build and run

```bash
g++ main.cpp -o hotel
./hotel        # or: hotel.exe from Command Prompt
```

The program creates `Record.DAT` (bookings) and `order.text` (latest food order) in the current working directory.

### Platform notes

The source relies on several Windows / GCC-specific pieces, so it will **not build or behave correctly on Linux or macOS** without changes:

- `<conio.h>`: `getch()` for "press any key" and the masked password input (Windows console only).
- `<windows.h>`: `Sleep()` for the "generating bill" animation.
- `system("cls")` and `system("PAUSE")`: Windows shell commands for clearing the screen and pausing.
- `<bits/stdc++.h>`: a GCC-internal header, so MSVC will not compile it as-is.

The restaurant login uses demo credentials hardcoded in `three::total()` in `main.cpp` (login ID `12345`, password `password`).

## Sample Session

Illustrative run based on the program's real prompts (input shown after each prompt, spacing trimmed):

```text
 * THE HOTEL *
 * MAIN MENU *

1. Book A Room
2. Customer Information
3. Rooms Allotted
4. Edit Customer Details
5. Order Food from Restaurant
6. Exit

Enter Your Choice: 1

 +-----------------------+
 | Rooms  |   Room Type  |
 +-----------------------+
 |   1-50 |    Deluxe    |
 |  51-80 |   Executive  |
 | 81-100 | Presidential |
 +-----------------------+

 ENTER CUSTOMER DETAILS
 ----------------------

 Room Number: 12
 Name: Ravi
 Address: Noida
 Phone Number: 9876543210
 Number of Days: 2

 Room has been booked.
 Press any key to continue.

...

 EDIT MENU
 ---------

 1. Modify Customer Information.
 2. Customer Check Out.
 Enter your choice: 2

 Enter Room Number: 12

 Name: Ravi
 Address: Noida
 Phone Number: 9876543210
 Room Type: Deluxe
 Your total bill is: Rs. 20000

 Do you want to check out this customer(y/n): y

 Customer Checked Out.
```

## Possible Improvements

- Replace raw object dumps (`write((char*)this, ...)`) with a readable, portable format such as CSV or JSON.
- Add stricter input validation: reject room numbers outside 1-100 even when the data file is empty, initialise all variables, and handle non-numeric input.
- Remove the hardcoded login credentials and swap the `goto`-based loops in the ordering module for regular loops and a data-driven menu table.
- Make it cross-platform by dropping `conio.h`, `windows.h` and `system()` calls, and use `std::string` with `getline` so names and addresses can contain spaces.

## Author

**Devin Shiv** - [@DevinSH436](https://github.com/DevinSH436)
