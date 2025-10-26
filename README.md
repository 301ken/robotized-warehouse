# Robotized Warehouse Management System (RWMS)

## Project Overview
This project simulates a **Robotized Warehouse Management System**.  
It coordinates autonomous mobile robots (AMRs), inventory, orders, and operators inside a warehouse.  
The system handles:

- Order management and prioritization
- Task assignment to robots
- Robot monitoring and charging
- Inventory management
- Operator overrides
- Event logging and reporting

---

## Repository Contents

| File | Description |
|------|-------------|
| `Robotized_Warehouse.docx` | Full documentation: functional & non-functional requirements, use cases, CRC cards, UML class diagram |
| `RWMS.java` | Main system class managing robots, orders, and inventory |
| `Robot.java` | Robot class: attributes, status, task assignment |
| `Task.java` | Task class: represents robot tasks linked to orders |
| `Order.java` | Order class: order details, items, priority |
| `Item.java` | Item class: inventory items |
| `Inventory.java` | Inventory class: manages items |
| `Operator.java` | Operator class: can monitor robots and override tasks |
| `Main.java` | Example usage: demonstrates task assignment, robot status, charging, and operator overrides |
| `README.md` | Project description and instructions |

---

## How to Run

1. Open the project in **IntelliJ IDEA** or another Java IDE.
2. Ensure all `.java` files are in the **`out` package**.
3. Compile all files.
4. Run `Main.java` to see example workflow:
    - Assign tasks to robots
    - Display robot statuses
    - Schedule charging for low-battery robots
    - Operator overrides a task

---

## UML Class Diagram
- The UML class diagram is included as picture.
- Optional: export as PNG from PlantUML (code provided in Robotized_Warehouse.docx).

---

## Notes
- All code uses standard **Java collections** (`List` and `ArrayList`) and **object-oriented principles**.
- Designed for clarity and **easy expansion** for more robots, orders, and tasks.
- Fully functional example included in `Main.java`.

---

## Author
ELchi Kelsinbekov
