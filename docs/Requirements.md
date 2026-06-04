# 📄 Elevator System Requirements

## 📌 Overview

This document defines the functional requirements for the Elevator Control System.

The system models a multi-elevator building environment where passengers can request elevators, select destination floors, and receive real-time status information through display screens.

These requirements serve as the foundation for the system design, architectural decisions, UML diagrams, and component decomposition.

---

# 🏢 Building Constraints

### R1. Multiple Elevators and Floors

The system shall support multiple elevator cars operating within the same building.

The system shall also support multiple floors served by those elevators.

---

### R2. Building Capacity Constraints

The building supports:

- Maximum **15 floors**
- Maximum **3 elevator cars**

These limits define the scope of the current system simulation.

---

# 🛗 Elevator Behavior

### R3. Elevator States

Each elevator car shall operate in one of the following states:

- **UP**
- **DOWN**
- **IDLE**

The current state reflects the elevator's movement direction or inactivity.

---

### R4. Door Operation Constraint

Elevator doors can only be opened when the elevator is in the **IDLE** state.

The system must prevent door opening while the elevator is moving.

---

### R5. Floor Accessibility

Every elevator car shall be capable of reaching every floor in the building.

No floor-specific elevator restrictions are assumed.

---

# 🎛️ Control Panels

### R6. External Floor Panel

Each floor shall contain an external panel that allows passengers to:

- Request an elevator
- Specify the desired direction:
  - UP
  - DOWN

These requests are used by the dispatching system to assign an appropriate elevator.

---

### R7. Internal Elevator Panel

Each elevator car shall contain an internal control panel that allows passengers to:

- Select a destination floor
- Open the elevator door
- Close the elevator door

The panel provides all controls required during a trip.

---

# 📺 Display System

### R8. Elevator Status Displays

The system shall provide displays both:

- Inside elevator cars
- Outside elevator cars

Displays shall show:

- Current floor number
- Current elevator direction

This allows passengers to monitor elevator movement.

---

### R9. Capacity Information

Displays located inside elevator cars shall additionally show:

- Current elevator capacity information

This allows passengers to monitor elevator occupancy.

---

### R10. Floor Display Layout

Each floor shall contain:

- A dedicated control panel
- A display for every elevator car in the building

This enables passengers to monitor the status of all elevators before making requests.

---

# 👥 Passenger Support

### R11. Multiple Passenger Requests

The system shall support multiple passengers simultaneously.

Passengers may:

- Travel to the same floor
- Travel to different floors
- Travel in the same direction
- Travel in opposite directions

The scheduling mechanism must accommodate these scenarios.

---

### R12. Elevator Monitoring and Control

The system shall be responsible for:

- Controlling elevator movement
- Managing elevator door operations
- Monitoring elevator status

These responsibilities form the core functionality of the control system.

---

# 🚦 Elevator Dispatching

### R13. Elevator Assignment

When a passenger requests an elevator, the system shall determine and dispatch the most appropriate elevator car.

The dispatching mechanism should consider elevator state and availability when assigning requests.

---

# 👤 Capacity Constraints

### R14. Maximum Passenger Capacity

Each elevator car shall support a maximum capacity of:

**8 passengers**

The system must prevent the elevator from exceeding this limit.
