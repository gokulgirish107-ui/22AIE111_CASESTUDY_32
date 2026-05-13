# 📚 CaseStudy_32_ResourceManagement

> **Smart Campus Resource Management System**
> A Java-based OOP application to digitize campus resource management — eliminating conflicts, misuse, and inefficiency caused by manual allocation.

---

## 👥 Team Members

| Roll No | Name |
|---------|------|
| AM.SC.U4AIE25149 | K.S.V. Vishal |
| AM.SC.U4AIE25114 | S. Kishore Raju |
| AM.SC.U4AIE25113 | Gokul Giresh |

**Group No:** 32
**Course:** 22AIE111 Object Oriented Programming in Java
**Department:** Computer Science and Engineering (CSE-AI)
**Institution:** Amrita School of Computing, Amritapuri Campus

---

## 📋 Problem Description

In a traditional campus setup, resources like classrooms, labs, projectors, and equipment are allocated **manually**. This leads to:

- ❌ Double bookings and scheduling conflicts
- ❌ Misuse and unauthorized use of facilities
- ❌ No transparency in resource allocation
- ❌ Wasted resources due to poor tracking

**Our system solves this** by digitizing resource management using Java OOP concepts — allowing users to request, allocate, and track resources efficiently with full transparency.

---

## 👤 Actors and Their Roles

| Actor | Role |
|-------|------|
| 🧑‍🏫 **Faculty** | Requests campus resources, views request status |
| 🧑‍🎓 **Student** | Uses allocated facilities, views resource availability |
| 🛠️ **Admin** | Allocates resources, rejects requests, manages system |
| 🖥️ **System** | Tracks usage, generates reports, manages workflow |

---

## 🏗️ OOP Class Design (Phase 1)

### Identified Classes and Attributes

| Class | Attributes | Methods |
|-------|-----------|---------|
| `Faculty` | facultyId, name, department | requestResource(), viewStatus() |
| `Student` | studentId, name, course | useResource(), viewAvailability() |
| `Admin` | adminId, name | allocateResource(), rejectRequest(), manageResources() |
| `Resource` | resourceId, type, availability | checkAvailability(), updateStatus() |
| `Request` | requestId, requester, resource, status | createRequest(), approveRequest(), rejectRequest() |
| `SystemManager` | systemId, records | trackUsage(), generateReport() |

---

## 🏛️ Architecture (Phase 2 — Design)

### Class Relationships (UML)

```
         Student
        (studentId, name)
        viewResources()
              |
            uses
              ↓
Faculty ──requests──▶ Resource ◀──allocates── Admin
(facultyId, name)    (resourceId, type,       (adminId)
requestResource()     availabilityStatus)      allocateResource()
                                               trackUsage()
```

### Use Case Diagram Summary

| Actor | Use Case |
|-------|----------|
| Faculty | Request Resource |
| Student | View Resources |
| Admin | Allocate Resource |
| Admin | Track Usage |

### Sequence Flow

**Scenario A — Faculty requests a resource:**
```
Faculty → System: requestResource(id)
System  → Request: createRequest(name, resource)
System  → SystemManager: addRequest(req)
SystemManager → Admin: processRequest(req, true)
Admin   → Resource: approveRequest()
Resource → Resource: checkAvailability() → return true
Resource → Resource: updateStatus()
Admin   → Faculty: confirm(allocated)
```

**Scenario B — Admin allocates and system tracks:**
```
Admin   → Resource: checkAvailability()
Resource → Admin: return false (if conflict)
Admin   → Student: print(name + " is using " + resource.type)
SystemManager → SystemManager: trackUsage()
SystemManager → Request: displayRequest()
```

---

## 🛠️ Tools and Technologies

| Category | Technology |
|----------|-----------|
| **Language** | Java (JDK 17+) |
| **Paradigm** | Object Oriented Programming (OOP) |
| **IDE** | IntelliJ IDEA / Eclipse / VS Code |
| **Build Tool** | javac (manual) or Maven |
| **Version Control** | Git & GitHub |
| **Diagrams** | draw.io (UML Class, Use Case, Sequence) |
| **Documentation** | Markdown |

---

## 🚀 How to Run the Code

### Prerequisites
- Java JDK 17 or above installed
- Any Java IDE or terminal

### Check Java version
```bash
java --version
```

### Step 1 — Clone the repository
```bash
git clone https://github.com/your-team/casestudy32-resourcemanagement.git
cd casestudy32-resourcemanagement
```

### Step 2 — Compile the code
```bash
javac -d out src/*.java
```

### Step 3 — Run the application
```bash
java -cp out Main
```

### Using an IDE (IntelliJ / Eclipse)
1. Open the project folder
2. Set `Main.java` as the entry point
3. Click **Run** ▶

---

## 💻 Sample Java Code Structure

```java
// Resource.java
public class Resource {
    int resourceId;
    String type;
    boolean availabilityStatus;

    public boolean checkAvailability() {
        return availabilityStatus;
    }

    public void updateStatus(boolean status) {
        this.availabilityStatus = status;
    }
}

// Faculty.java
public class Faculty {
    int facultyId;
    String name;

    public void requestResource(int id) {
        System.out.println(name + " requested resource ID: " + id);
    }
}

// Admin.java
public class Admin {
    int adminId;

    public void allocateResource(Resource r, String requesterName) {
        if (r.checkAvailability()) {
            r.updateStatus(false);
            System.out.println("Resource allocated to " + requesterName);
        } else {
            System.out.println("Resource not available.");
        }
    }

    public void trackUsage(String name, String type) {
        System.out.println(name + " is using " + type);
    }
}
```

---

## 💡 Sample Input and Output

### Sample Input (Main.java)

```java
public class Main {
    public static void main(String[] args) {
        Resource lab = new Resource(1, "Computer Lab");
        Faculty faculty = new Faculty(101, "Dr. Rao");
        Student student = new Student(201, "Vishal");
        Admin admin = new Admin(301, "Admin");

        admin.allocateResource(lab, faculty.name);
        student.useResource(lab);
        Request req = new Request(1, faculty.name, lab.type);
        req.approveRequest();
        System.out.println(req);
    }
}
```

### Sample Output (Actual — verified ✅)

```
Vishal is using Computer Lab
Request ID: 1, Requester: Dr. Rao, Resource: Computer Lab, Status: Approved
```

> Output matches the program run shown below:

![Sample Output Screenshot](docs/sample_output.png)

### What each line means

| Output Line | What happened |
|-------------|--------------|
| `Vishal is using Computer Lab` | `student.useResource(lab)` was called — Admin successfully allocated the lab and Vishal (Student) is now using it |
| `Request ID: 1, Requester: Dr. Rao, Resource: Computer Lab, Status: Approved` | The `Request` object's `toString()` printed all fields — Faculty Dr. Rao's request was approved by Admin |

---

## 📁 Project Structure

```
casestudy32-resourcemanagement/
│
├── src/
│   ├── Main.java              ← Entry point
│   ├── Faculty.java           ← Faculty class
│   ├── Student.java           ← Student class
│   ├── Admin.java             ← Admin class
│   ├── Resource.java          ← Resource class
│   ├── Request.java           ← Request class
│   └── SystemManager.java     ← System tracking class
│
├── diagrams/
│   ├── class_diagram.png      ← UML Class Diagram
│   ├── usecase_diagram.png    ← Use Case Diagram
│   └── sequence_diagram.png   ← Sequence Diagram
│
├── docs/
│   ├── Phase1_Analysis.pdf    ← Problem & Class Mapping
│   └── Phase2_Design.pdf      ← Architectural Modelling
│
└── README.md                  ← This file
```

---

## ✅ Features

- [x] Faculty can request resources
- [x] Student can view resource availability
- [x] Admin can allocate and reject requests
- [x] System tracks usage automatically
- [x] Conflict detection (availability check)
- [x] Usage report generation
- [x] Full OOP implementation (Encapsulation, Abstraction)

---

## 📐 OOP Concepts Used

| Concept | Where Used |
|---------|-----------|
| **Encapsulation** | Private attributes in all classes with getters/setters |
| **Abstraction** | Method signatures hide internal logic |
| **Inheritance** | Faculty, Student, Admin can extend a base User class |
| **Polymorphism** | rejectRequest() exists in both Admin and Request class |

---

## 📌 References

- Phase 1 — Problem Identification & Class Mapping (CO1)
- Phase 2 — Architectural Modelling / Design (CO2)
- Course: 22AIE111 Object Oriented Programming in Java

---

*Made with ❤️ by Vishal, Kishore & Gokul — Group 32, Amrita School of Computing*
