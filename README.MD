# 🛗 Elevator System Design — README

## 📌 Overview

This project is an **Elevator Control System Design** created as a software design and architecture exercise.

The primary goal of this project is to demonstrate strong **Object-Oriented Design (OOD)** skills through a clean, maintainable, and extensible architecture before moving into implementation.

Rather than focusing on code, this project focuses on the design phase of the system, including requirements analysis, architectural decisions, UML modeling, design patterns, and component decomposition.

The designed system models real-world elevator operations including:

- Elevator dispatching
- Passenger transportation
- Floor requests
- Door management
- Display synchronization
- Elevator movement control
- Passenger capacity monitoring

The current version of the project is intentionally design-oriented and contains the complete architectural blueprint of the system.

Future iterations of the project will transform this design into a fully implemented Java application while preserving the architectural decisions documented here.

The project focuses heavily on:

- Object-Oriented Design (OOD)
- System Design
- UML Modeling
- Design Patterns
- Architectural Decision Making
- Clean Software Design Principles

---

## 📄 Requirements

The system follows a set of functional requirements defined in:

👉 [/docs/Requirements.md](/docs/Requirements.md)

Key constraints:

- Maximum of 15 floors
- Maximum of 3 elevator cars
- Elevator capacity of 8 passengers
- Internal and external floor requests
- Elevator monitoring and control
- Dynamic elevator dispatching

---

## 🎯 Key Design Goals

- Build a realistic elevator system simulation
- Apply real-world Object-Oriented Design principles
- Keep the design maintainable and extensible
- Avoid unnecessary complexity and overengineering
- Separate responsibilities clearly across modules
- Model elevator behavior as close as possible to real elevator systems

---

## 🧠 Object-Oriented Principles Applied

This project was designed following **SOLID principles**:

- **SRP (Single Responsibility Principle)** → Responsibilities are distributed across dedicated components
- **OCP (Open/Closed Principle)** → New commands, screens, and behaviors can be added without modifying existing code
- **LSP (Liskov Substitution Principle)** → State and display implementations are fully interchangeable
- **ISP (Interface Segregation Principle)** → Small focused contracts are preferred over large interfaces
- **DIP (Dependency Inversion Principle)** → Components depend on abstractions rather than concrete implementations

---

## 🧩 Additional Design Principles

The system also follows important clean architecture principles:

- **KISS (Keep It Simple, Stupid)** → Avoid unnecessary abstractions
- **YAGNI (You Aren’t Gonna Need It)** → Features are introduced only when justified by requirements
- **Low Coupling** → Components remain independent
- **High Cohesion** → Each component owns one clear responsibility
- **Composition Over Inheritance** → Preferred whenever possible
- **Law of Demeter** → Objects communicate only with direct collaborators

---

## 🎨 Design Patterns Used

### 1. Command Pattern (Panel Buttons)

Used to decouple buttons from business logic.

Supported commands:

- RequestElevatorCommand
- SelectFloorRequestCommand
- OpenDoorCommand
- CloseDoorCommand

Benefits:

- Eliminates button-specific logic
- Makes panels independent from elevator behavior
- Supports future extension without modifying existing buttons

---

### 2. Observer Pattern (Display Synchronization)

Used to synchronize elevator displays automatically.

Observers include:

- ElevatorCarDisplayScreen
- HallDisplayScreen

Benefits:

- Real-time updates
- Loose coupling between elevators and displays
- Easy addition of new display types

---

### 3. State Pattern (Elevator Movement)

Used to manage elevator movement behavior.

Supported states:

- IdleState
- MovingUpState
- MovingDownState

Benefits:

- Removes complex conditional logic
- Encapsulates movement behavior
- Supports dynamic state transitions

---

## 🏢 System Architecture

The system is divided into specialized components.

### Core Domain

- ElevatorSystem
- ElevatorCar
- ElevatorDoor
- Floor
- Panel
- Button

### Control Layer

- ElevatorDispatcher
- ElevatorRequestScheduler
- ElevatorMovementController

### Observer Layer

- Observer
- ObserverManager
- DisplayScreen
- ElevatorCarDisplayScreen
- HallDisplayScreen

### State Layer

- ElevatorCarState
- IdleState
- MovingUpState
- MovingDownState

### Command Layer

- Command
- RequestElevatorCommand
- SelectFloorRequestCommand
- OpenDoorCommand
- CloseDoorCommand

### Supporting Components

- PassengerManager

---

## 🧱 Diagrams

### Use Case Diagram

![Image](/diagrams/Elevator System-Elevator System Usecase Diagram.drawio.png)

---

### Class Diagram

![Image](/diagrams/Elevator%20System-Elevator%20System%20Class%20Diagram.drawio.png)

### Sequence Diagram

### (Call Elevator Request)

![Image](/diagrams/Elevator%20System-CallElevatorRequest%20Sequence%20Diagram.drawio.png)

### (Elevator Movement Change State)

![Image](/diagrams/Elevator%20System-Elevator%20Movement%20Change%20State%20Sequance%20Diagram.drawio.png)

### (Floor Selection)

![Image](/diagrams/Elevator%20System-FloorSelection%20Sequence%20Diagram.drawio.png)

---

### Activity Diagram

### (Elevator System)

![Image](/diagrams/Elevator%20System-Elevator%20System%20Activity%20Diagram.drawio.png)

---

### State Machine Diagram

### (Elevator Car State)

![Image](/diagrams/Elevator%20System-Elevator%20Car%20State%20Machine.drawio.png)

---

## ⚙️ Key System Decisions & Design Rationale

### ✔ Elevator Door Behavior Decision

The requirements did not explicitly define how elevator doors should behave.

### Problem

If doors only close manually:

1. Passengers leave the elevator
2. Nobody presses the close button
3. Elevator remains blocked indefinitely

### Final Decision

Doors automatically open when the elevator reaches a destination floor and automatically close after a short delay.

The close button remains available so passengers can close the door earlier.

👉 This reflects real-world elevator behavior while avoiding blocked elevators.

---

### ✔ Button Design (Command Pattern)

The system contains multiple button types:

- Request Elevator
- Select Floor
- Open Door
- Close Door

### Problem

Creating a dedicated button implementation for every action introduces duplication and unnecessary coupling.

### Final Solution

A single generic Button class was introduced.

Each button delegates behavior through a Command object.

👉 Buttons remain simple while behavior remains fully extensible.

---

### ✔ Panel Design Decision

The system contains:

- Internal elevator panels
- External floor panels

### Initial Idea

Create separate panel hierarchies.

### Problem

Both panels share identical behavior:

```java
executeCommand()
```

The only difference is which buttons they contain.

### Final Decision

A single Panel abstraction was introduced.

Buttons are managed dynamically using:

```java
Map<ButtonName, Button>
```

👉 This avoids duplication and follows DRY principles.

---

### ✔ Display System Design Challenge

Requirements state that:

- Every elevator car contains a display
- Every floor contains displays for elevator cars

### Initial Idea

Create a centralized:

```java
DisplayService
```

responsible for updating all displays.

### Problem

As the number of elevators and displays grows, relationships become increasingly difficult to maintain.

### Final Solution

Observer Pattern.

Each ElevatorCar acts as an observable object.

Displays subscribe and receive updates automatically.

👉 This significantly reduces coupling and scales naturally.

---

### ✔ DisplayScreen Design Decision

Both display types share common update behavior.

However:

#### Hall Display

Shows:

- Current floor
- Direction

#### Elevator Display

Shows:

- Current floor
- Direction
- Capacity information

### Considered Solution

Decorator Pattern.

### Why Rejected?

The variation is relatively small.

Decorator would introduce unnecessary complexity.

### Final Solution

Abstract base class:

```java
DisplayScreen
```

with specialized implementations:

```java
HallDisplayScreen
ElevatorCarDisplayScreen
```

👉 Simpler and easier to maintain.

---

### ✔ DisplayScreen Coupling Problem

After introducing Observer Pattern another challenge appeared.

### Incorrect Approach

```java
class DisplayScreen {
    ElevatorCar elevatorCar;
}
```

### Problems

- Tight coupling
- Violates OCP
- Stores more information than necessary

### Final Solution

Displays receive ElevatorCar only during updates.

```java
update(ElevatorCar elevatorCar){
    display(elevatorCar);
}
```

👉 Displays depend only on the information they need.

---

### ✔ ElevatorCar Responsibility Problem

Initially ElevatorCar accumulated many responsibilities:

- Movement
- Scheduling
- Passenger tracking
- Observer management

### Problem

Violates SRP and creates a God Object.

### Final Solution

Responsibilities were extracted into dedicated components:

- ElevatorMovementController
- ElevatorRequestScheduler
- PassengerManager
- ObserverManager

ElevatorCar became a coordinator instead of a monolithic implementation.

👉 Higher cohesion and lower coupling.

---

### ✔ Elevator Movement Design

The elevator can be in one of three states:

- UP
- DOWN
- IDLE

### Problem

Movement behavior changes depending on the current state.

Using conditional logic everywhere would increase complexity over time.

### Final Solution

State Pattern.

Each state owns its movement behavior independently.

👉 Cleaner implementation and easier future extension.

---

### ✔ Elevator Controller Decision

A design question appeared:

> Should ElevatorCar handle scheduling and dispatching by itself?

### Decision

No.

Dedicated components were introduced:

- ElevatorDispatcher
- ElevatorRequestScheduler
- ElevatorMovementController

### Benefits

- Better separation of concerns
- Reduced coupling
- Easier maintenance

👉 ElevatorCar should not understand how the entire system dispatches requests.

---

### ✔ Request Scheduling Structure Decision

The scheduler needed a structure for storing requests.

### Considered Options

- Queue
- Priority Queue
- TreeSet

### Final Decision

```java
TreeSet<Integer>
```

for both directions:

```java
upRequests
downRequests
```

### Benefits

- Automatic sorting
- Fast nearest-floor lookup
- Duplicate prevention
- Natural direction-based scheduling

👉 TreeSet matches elevator movement requirements very well.

---

### ✔ Why No Dedicated Request Object?

A dedicated Request entity was intentionally omitted.

### Reasoning

Current constraints:

- Maximum 15 floors
- Maximum 3 elevators

Introducing Request objects would require:

- Lifecycle management
- Tracking completed requests
- Cleanup responsibilities

without providing significant value.

### Final Decision

Store requests directly using lightweight floor collections.

👉 Simpler design with lower complexity.

---

### ✔ ElevatorCar as a Delegator

After splitting responsibilities, another question appeared:

> Should external components communicate directly with all managers?

### Decision

No.

Clients communicate only with:

```java
ElevatorCar
```

Internally, ElevatorCar delegates work to specialized components.

### Benefits

- Better encapsulation
- Cleaner public API
- Reduced knowledge of internal structure

👉 Follows the Law of Demeter.

---

### ✔ No Factory Pattern

Factory Pattern was intentionally not used.

### Reason

- No complex creation logic exists
- No varying creation workflows
- Requirements do not justify an additional abstraction layer

👉 Following KISS is preferable to introducing unnecessary factories.

---

## 🚀 Summary

This project demonstrates a strong understanding of:

- Object-Oriented Design
- System Design
- SOLID Principles
- Design Patterns
- UML Modeling
- Architectural Decision Making
- Clean Code Practices

The primary focus of this project was not simply building a working elevator simulation, but designing a system that is maintainable, extensible, and architecturally sound while remaining aligned with the given requirements.
