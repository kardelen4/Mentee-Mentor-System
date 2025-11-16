# 🎓 Mentee Mentor Matching System  

A Java MVC-based system designed to match mentors and mentees within an academic setting.  
The application supports administrators, mentors, and mentees, and handles matching logic, availability checks, allocation management, and user workflows.  
This project demonstrates strong use of **MVC architecture**, **SOLID principles**, **design patterns**, and **test driven development**.

---

## 🚫 Note  
Due to university policy, I cannot share the full source code publicly as it is stored in a private university Git repository. However, I’ve included the documentation outlining the project architecture, features, testing strategy, and design patterns used. I'm happy to discuss implementation details further if needed.

---

## Overview  
The system allows administrators to manage mentoring allocations by viewing unmatched mentees, identifying suitable mentors, checking availability, and pairing students for a set duration.  
Mentors and mentees have separate permissions and access levels, ensuring the system follows a clean and logical user flow.

---

## Key Features  

### Login System  
- Secure login interface  
- Clear feedback for incorrect login attempts  

### Matching Logic  
- Automatically filters mentors based on availability and suitability  
- Matches mentees with mentors for up to six months  
- Updates both users’ matched status  
- Allows administrators to unmatch users when required  

### 🖥 MVC Architecture  
- Clear separation of concerns with Model, View (JavaFX), and Controller layers  
- Controllers act as intermediaries between the interface and business logic  

### Test Driven Development  
- Implemented using the red green refactor cycle  
- Unit tests validate core logic such as retrieving mentee lists  
- Stub methods used during early development stages  

### Design Patterns  
- **Repository Pattern** for managing data access  
- **Factory Pattern** for creating repositories and objects  
- **Observer Pattern** enabling views to update automatically  

### SOLID Principles  
- **Single Responsibility:** Each class has one clear purpose  
- **Open Closed:** New features can be added without modifying existing code  
- **Liskov Substitution:** User subclasses behave correctly in place of their base class  
- **Interface Segregation:** Dedicated interfaces for availability and CV behaviour  
- **Dependency Inversion:** Controllers depend on abstractions rather than concrete classes  

---

## Tools Used  
- Java  
- JavaFX  
- JUnit testing  
- Git with branching and tagging  
- University-managed private Git server  

---

## 📄 Documentation  
The full coursework documentation includes:  
- System architecture overview  
- Use case diagrams  
- Class and sequence diagrams  
- Explanation of TDD process  
- Design pattern justification  
- Refactoring and code quality improvements  
