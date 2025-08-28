# Lesson 3: JavaScript Arrays, Objects, and Control Flow
**Duration:** 90 minutes (block schedule) or 2 x 45-minute periods
**Module:** JavaScript Foundations
**Prerequisites:** Lesson 2 (Variables and Functions)

---

## Quick Reference Card

### Array Methods
```javascript
const arr = [1, 2, 3, 4, 5];
arr.push(6);           // Add to end: [1,2,3,4,5,6]
arr.pop();             // Remove from end
arr.unshift(0);        // Add to beginning
arr.shift();           // Remove from beginning
arr.slice(1, 3);       // Get portion [2, 3]
arr.includes(3);       // Check if contains: true
arr.indexOf(3);        // Find index: 2
arr.join(', ');        // Join to string: "1, 2, 3, 4, 5"
arr.map(x => x * 2);   // Transform each element
arr.filter(x => x > 2); // Filter elements
arr.find(x => x > 3);   // Find first match
arr.reduce((sum, x) => sum + x, 0); // Reduce to single value
```

### Object Methods
```javascript
const obj = {name: "Alex", age: 16};
Object.keys(obj);      // Get keys: ["name", "age"]
Object.values(obj);    // Get values: ["Alex", 16]
Object.entries(obj);   // Get pairs: [["name", "Alex"], ["age", 16]]
obj.hasOwnProperty('name'); // Check property: true
delete obj.age;        // Remove property
Object.assign({}, obj); // Copy object
```

### Control Flow
```javascript
// If-Else
if (condition) {
  // code
} else if (otherCondition) {
  // code
} else {
  // code
}

// Switch Statement
switch(value) {
  case 'A':
    // code
    break;
  case 'B':
    // code
    break;
  default:
    // code
}
// Ternary Operator
const result = condition ? valueIfTrue : valueIfFalse;

// For Loop
for (let i = 0; i < array.length; i++) {
  // code
}

// For...of Loop (arrays)
for (const item of array) {
  // code
}

// For...in Loop (objects)
for (const key in object) {
  // code
}

// While Loop
while (condition) {
  // code
}

// Do...While Loop
do {
  // code
} while (condition);
```

---

## Learning Objectives
By the end of this lesson, students will be able to:
1. Create and manipulate arrays with various methods
2. Work with complex objects and nested data structures
3. Use if-else statements for decision making
4. Implement different types of loops effectively
5. Apply array methods like map, filter, and reduce
6. Combine arrays, objects, and control flow in real applications

---

## Materials Needed
- Computer with internet access
- Expo Snack account from previous lessons
- Engineering notebook
- Array/Object reference sheet (provided)
- Previous lesson code for reference
---

## Vocabulary
- **Array**: Ordered collection of values
- **Index**: Position in an array (starts at 0)
- **Object**: Collection of key-value pairs
- **Property**: Key-value pair in an object
- **Method**: Function that belongs to an object
- **Iteration**: Repeating a process for each item
- **Conditional**: Code that runs based on a condition
- **Loop**: Code that repeats until a condition is met
- **Callback Function**: Function passed to another function
- **Immutability**: Not changing original data
- **Spread Operator**: ... syntax for copying arrays/objects
- **Destructuring**: Extracting values from arrays/objects

---

## Setup Instructions for This Lesson

### Creating Your Lesson 3 Project

1. **Open Expo Snack**
   - Go to https://snack.expo.dev/
   - Sign in to your account

2. **Create New Snack**
   - Click "New Snack" button
   - Name it: "Lesson3-Arrays-Objects-ControlFlow"

3. **Initial Setup Test**
   ```javascript
   import React from 'react';
   import { Text, View, StyleSheet, ScrollView } from 'react-native';

   export default function App() {
     console.log("Lesson 3: Arrays, Objects, and Control Flow");
     
     return (
       <View style={styles.container}>
         <Text style={styles.title}>Data Structures Lab</Text>
       </View>
     );
   }   
   const styles = StyleSheet.create({
     container: {
       flex: 1,
       padding: 20,
       backgroundColor: '#f0f0f0',
     },
     title: {
       fontSize: 24,
       fontWeight: 'bold',
       textAlign: 'center',
       marginBottom: 20,
     },
   });
   ```

4. **Test Your Setup**
   - Save (Ctrl/Cmd + S)
   - Check preview updates
   - Verify console shows message

---

## Lesson Structure

### 1. Introduction and Review (10 minutes)

#### Opening Activity
"Think about Instagram. How do you think it stores all your photos? How does it know which ones to show in your feed? How does it decide what to show first?"

#### Quick Review from Lesson 2
- Variables store single values
- Functions perform actions
- We can pass data to functions
- Template literals format strings

#### Today's Mission
Build a "Student Roster Manager" app that:
- Stores student information in arrays and objects
- Filters and sorts students
- Calculates class statistics
- Displays organized data with proper formatting
---

### 2. Arrays - Working with Lists (20 minutes)

#### Understanding Arrays

**Live Coding Demo - Type along:**

```javascript
export default function App() {
  // CREATING ARRAYS
  const fruits = ["apple", "banana", "orange", "grape"];
  const scores = [95, 87, 92, 78, 100, 88];
  const mixed = ["text", 42, true, null, {name: "Alex"}];
  const empty = [];
  
  // ACCESSING ARRAY ELEMENTS
  const firstFruit = fruits[0];      // "apple"
  const lastFruit = fruits[fruits.length - 1]; // "grape"
  const thirdScore = scores[2];      // 92
  
  // MODIFYING ARRAYS
  const colors = ["red", "blue"];
  colors.push("green");               // Add to end: ["red", "blue", "green"]
  colors.unshift("yellow");           // Add to start: ["yellow", "red", "blue", "green"]
  const removed = colors.pop();       // Remove from end, returns "green"
  const first = colors.shift();       // Remove from start, returns "yellow"
  
  // ARRAY METHODS THAT DON'T CHANGE ORIGINAL
  const numbers = [1, 2, 3, 4, 5];
  
  // slice - get portion
  const middle = numbers.slice(1, 4);     // [2, 3, 4]
  
  // includes - check if contains
  const hasThree = numbers.includes(3);    // true
  
  // indexOf - find position
  const position = numbers.indexOf(4);     // 3
  
  // join - convert to string
  const text = fruits.join(", ");         // "apple, banana, orange, grape"
  
  console.log("First fruit:", firstFruit);
  console.log("Scores:", scores);
  console.log("Colors after changes:", colors);
  console.log("Joined fruits:", text);  
  return (
    <ScrollView style={styles.container}>
      <Text style={styles.title}>Array Operations</Text>
      
      <View style={styles.section}>
        <Text style={styles.sectionTitle}>Fruits Array</Text>
        {fruits.map((fruit, index) => (
          <Text key={index} style={styles.item}>
            {index}: {fruit}
          </Text>
        ))}
      </View>
      
      <View style={styles.section}>
        <Text style={styles.sectionTitle}>Scores Array</Text>
        <Text>Count: {scores.length}</Text>
        <Text>First: {scores[0]}</Text>
        <Text>Last: {scores[scores.length - 1]}</Text>
        <Text>All scores: {scores.join(", ")}</Text>
      </View>
    </ScrollView>
  );
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    padding: 20,
    backgroundColor: '#f0f0f0',
  },
  title: {
    fontSize: 24,
    fontWeight: 'bold',
    textAlign: 'center',
    marginBottom: 20,
  },
  section: {
    backgroundColor: 'white',
    padding: 15,
    marginBottom: 10,
    borderRadius: 8,
  },
  sectionTitle: {
    fontSize: 18,
    fontWeight: 'bold',
    marginBottom: 10,
  },
  item: {
    fontSize: 16,
    marginVertical: 2,
  },
});
```
#### Advanced Array Methods

```javascript
// MAP - Transform each element
const numbers = [1, 2, 3, 4, 5];
const doubled = numbers.map(num => num * 2);
console.log(doubled); // [2, 4, 6, 8, 10]

// FILTER - Keep elements that pass a test
const ages = [12, 17, 22, 14, 18, 25];
const adults = ages.filter(age => age >= 18);
console.log(adults); // [22, 18, 25]

// FIND - Get first element that passes test
const users = [{name: "Alice", age: 17}, {name: "Bob", age: 18}];
const adult = users.find(user => user.age >= 18);
console.log(adult); // {name: "Bob", age: 18}

// REDUCE - Combine all elements into single value
const prices = [10, 20, 30, 40];
const total = prices.reduce((sum, price) => sum + price, 0);
console.log(total); // 100

// SORT - Order elements (modifies original!)
const names = ["Charlie", "Alice", "Bob"];
names.sort();
console.log(names); // ["Alice", "Bob", "Charlie"]

// For numbers, need compare function
const nums = [10, 5, 40, 25, 1];
nums.sort((a, b) => a - b);  // Ascending
console.log(nums); // [1, 5, 10, 25, 40]
```

---

### 3. Objects - Structured Data (20 minutes)

#### Creating and Using Objects

```javascript
export default function App() {
  // CREATING OBJECTS
  const student = {
    firstName: "Sarah",
    lastName: "Johnson",
    age: 16,
    grade: 11,
    gpa: 3.75,
    classes: ["Math", "Science", "English", "History"],
    contact: {
      email: "sarah@school.edu",
      phone: "555-0123"
    }
  };  
  // ACCESSING OBJECT PROPERTIES
  const name = student.firstName;           // Dot notation
  const grade = student["grade"];          // Bracket notation
  const email = student.contact.email;     // Nested access
  
  // MODIFYING OBJECTS
  student.age = 17;                        // Update property
  student.nickname = "SJ";                 // Add new property
  delete student.phone;                    // Remove property
  
  // OBJECT METHODS
  const keys = Object.keys(student);       // Get all keys
  const values = Object.values(student);   // Get all values
  const entries = Object.entries(student); // Get key-value pairs
  
  // ARRAY OF OBJECTS
  const roster = [
    { name: "Alice", grade: 95, status: "present" },
    { name: "Bob", grade: 87, status: "present" },
    { name: "Charlie", grade: 92, status: "absent" },
    { name: "Diana", grade: 88, status: "present" }
  ];
  
  // Working with array of objects
  const presentStudents = roster.filter(s => s.status === "present");
  const averageGrade = roster.reduce((sum, s) => sum + s.grade, 0) / roster.length;
  const highPerformers = roster.filter(s => s.grade >= 90);
  
  console.log("Student:", student);
  console.log("Present students:", presentStudents);
  console.log("Class average:", averageGrade);
  
  return (
    <ScrollView style={styles.container}>
      <Text style={styles.title}>Student Information System</Text>
      
      <View style={styles.card}>
        <Text style={styles.cardTitle}>Student Profile</Text>
        <Text>Name: {student.firstName} {student.lastName}</Text>
        <Text>Age: {student.age}</Text>
        <Text>Grade: {student.grade}</Text>
        <Text>GPA: {student.gpa}</Text>
        <Text>Email: {student.contact.email}</Text>
        <Text>Classes: {student.classes.join(", ")}</Text>
      </View>      
      <View style={styles.card}>
        <Text style={styles.cardTitle}>Class Roster</Text>
        {roster.map((student, index) => (
          <View key={index} style={styles.rosterItem}>
            <Text>{student.name}</Text>
            <Text>Grade: {student.grade}%</Text>
            <Text>Status: {student.status}</Text>
          </View>
        ))}
        <Text style={styles.stats}>
          Class Average: {averageGrade.toFixed(1)}%
        </Text>
        <Text style={styles.stats}>
          High Performers: {highPerformers.length}
        </Text>
      </View>
    </ScrollView>
  );
}
```

#### Object Destructuring

```javascript
// Instead of:
const firstName = student.firstName;
const lastName = student.lastName;
const age = student.age;

// Use destructuring:
const { firstName, lastName, age } = student;

// Works with arrays too:
const colors = ["red", "green", "blue"];
const [first, second] = colors;  // first = "red", second = "green"

// In function parameters:
const displayStudent = ({ name, grade }) => {
  return `${name}: ${grade}%`;
};
```

---

### 4. Control Flow - Making Decisions (25 minutes)

#### If-Else Statements

```javascript
export default function App() {
  const grade = 85;
  const attendance = 92;
  const assignments = 8;
  const totalAssignments = 10;  
  // SIMPLE IF-ELSE
  let gradeStatus;
  if (grade >= 90) {
    gradeStatus = "Excellent! 🌟";
  } else if (grade >= 80) {
    gradeStatus = "Good job! 👍";
  } else if (grade >= 70) {
    gradeStatus = "Satisfactory 📚";
  } else if (grade >= 60) {
    gradeStatus = "Needs improvement 💪";
  } else {
    gradeStatus = "See teacher 🆘";
  }
  
  // MULTIPLE CONDITIONS
  let eligibility;
  if (grade >= 70 && attendance >= 90) {
    eligibility = "Eligible for honors";
  } else if (grade >= 70 || attendance >= 95) {
    eligibility = "Partially eligible";
  } else {
    eligibility = "Not eligible";
  }
  
  // TERNARY OPERATOR (short if-else)
  const passed = grade >= 60 ? "Passed ✅" : "Failed ❌";
  const attendanceStatus = attendance >= 90 ? "Good" : "Poor";
  
  // SWITCH STATEMENT
  const letterGrade = grade >= 90 ? 'A' : 
                      grade >= 80 ? 'B' :
                      grade >= 70 ? 'C' :
                      grade >= 60 ? 'D' : 'F';
  
  let gradeDescription;
  switch(letterGrade) {
    case 'A':
      gradeDescription = "Outstanding Achievement";
      break;
    case 'B':
      gradeDescription = "Above Average";
      break;
    case 'C':
      gradeDescription = "Average Performance";
      break;
    case 'D':
      gradeDescription = "Below Average";
      break;
    default:
      gradeDescription = "Failing Grade";
  }  
  return (
    <View style={styles.container}>
      <Text style={styles.title}>Grade Analysis</Text>
      
      <View style={styles.card}>
        <Text style={styles.metric}>Score: {grade}%</Text>
        <Text style={styles.metric}>Letter Grade: {letterGrade}</Text>
        <Text style={styles.status}>{gradeStatus}</Text>
        <Text style={styles.description}>{gradeDescription}</Text>
        <Text style={styles.result}>{passed}</Text>
      </View>
      
      <View style={styles.card}>
        <Text style={styles.metric}>Attendance: {attendance}%</Text>
        <Text style={styles.status}>Status: {attendanceStatus}</Text>
        <Text style={styles.result}>{eligibility}</Text>
      </View>
    </View>
  );
}
```

#### Loops - Repeating Actions

```javascript
export default function App() {
  const tasks = [
    { id: 1, text: "Complete homework", done: true },
    { id: 2, text: "Study for test", done: false },
    { id: 3, text: "Submit project", done: true },
    { id: 4, text: "Read chapter 5", done: false },
    { id: 5, text: "Practice coding", done: true }
  ];
  
  // FOR LOOP - Traditional
  const taskSummary = [];
  for (let i = 0; i < tasks.length; i++) {
    taskSummary.push(`Task ${i + 1}: ${tasks[i].text}`);
  }
  
  // FOR...OF LOOP - Iterate over array values
  let completedCount = 0;
  for (const task of tasks) {
    if (task.done) {
      completedCount++;
    }
  }  
  // WHILE LOOP - Continue while condition is true
  let counter = 0;
  let message = "";
  while (counter < 3) {
    message += "⭐";
    counter++;
  }
  
  // DO...WHILE LOOP - Runs at least once
  let attempts = 0;
  let randomNumber;
  do {
    randomNumber = Math.floor(Math.random() * 10);
    attempts++;
  } while (randomNumber !== 7 && attempts < 10);
  
  // FOR...IN LOOP - Iterate over object keys
  const studentScores = {
    Alice: 95,
    Bob: 87,
    Charlie: 92,
    Diana: 88
  };
  
  const scoreReport = [];
  for (const name in studentScores) {
    scoreReport.push(`${name}: ${studentScores[name]}%`);
  }
  
  // BREAK AND CONTINUE
  const numbers = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10];
  const firstEven = [];
  
  for (const num of numbers) {
    if (num % 2 !== 0) {
      continue;  // Skip odd numbers
    }
    firstEven.push(num);
    if (firstEven.length === 3) {
      break;  // Stop after finding 3 even numbers
    }
  }
  
  return (
    <ScrollView style={styles.container}>
      <Text style={styles.title}>Loop Examples</Text>
      
      <View style={styles.card}>
        <Text style={styles.cardTitle}>Task List</Text>
        {tasks.map((task) => (
          <Text key={task.id} style={task.done ? styles.done : styles.pending}>
            {task.done ? "✅" : "⭕"} {task.text}
          </Text>
        ))}
        <Text style={styles.summary}>
          Completed: {completedCount}/{tasks.length}
        </Text>
      </View>      
      <View style={styles.card}>
        <Text style={styles.cardTitle}>Score Report</Text>
        {scoreReport.map((score, index) => (
          <Text key={index}>{score}</Text>
        ))}
      </View>
      
      <View style={styles.card}>
        <Text style={styles.cardTitle}>Loop Results</Text>
        <Text>Stars (while loop): {message}</Text>
        <Text>Lucky 7 attempts: {attempts}</Text>
        <Text>First 3 even numbers: {firstEven.join(", ")}</Text>
      </View>
    </ScrollView>
  );
}
```

---

### 5. Hands-On Project: Student Management System (20 minutes)

#### Build This Complete App Together

```javascript
import React, { useState } from 'react';
import {
  View,
  Text,
  TextInput,
  TouchableOpacity,
  ScrollView,
  StyleSheet,
  Alert
} from 'react-native';

export default function App() {
  // Sample student data
  const [students] = useState([
    { id: 1, name: "Alice Johnson", grade: 95, subject: "Math", status: "active" },
    { id: 2, name: "Bob Smith", grade: 78, subject: "Math", status: "active" },
    { id: 3, name: "Charlie Brown", grade: 92, subject: "Science", status: "active" },
    { id: 4, name: "Diana Prince", grade: 88, subject: "English", status: "inactive" },
    { id: 5, name: "Eve Wilson", grade: 73, subject: "Math", status: "active" },
    { id: 6, name: "Frank Miller", grade: 96, subject: "Science", status: "active" },
    { id: 7, name: "Grace Lee", grade: 84, subject: "English", status: "active" },
    { id: 8, name: "Henry Davis", grade: 91, subject: "Science", status: "inactive" }
  ]);  
  const [filterSubject, setFilterSubject] = useState("all");
  const [sortBy, setSortBy] = useState("name");
  const [searchTerm, setSearchTerm] = useState("");
  
  // FILTER STUDENTS
  const getFilteredStudents = () => {
    let filtered = students;
    
    // Filter by search term
    if (searchTerm) {
      filtered = filtered.filter(student => 
        student.name.toLowerCase().includes(searchTerm.toLowerCase())
      );
    }
    
    // Filter by subject
    if (filterSubject !== "all") {
      filtered = filtered.filter(student => 
        student.subject === filterSubject
      );
    }
    
    // Filter only active students
    filtered = filtered.filter(student => student.status === "active");
    
    // Sort students
    filtered.sort((a, b) => {
      if (sortBy === "name") {
        return a.name.localeCompare(b.name);
      } else if (sortBy === "grade") {
        return b.grade - a.grade;  // Descending
      }
      return 0;
    });
    
    return filtered;
  };
  
  // CALCULATE STATISTICS
  const calculateStats = () => {
    const activeStudents = students.filter(s => s.status === "active");
    
    if (activeStudents.length === 0) {
      return { average: 0, highest: 0, lowest: 0, passing: 0 };
    }
    
    const grades = activeStudents.map(s => s.grade);
    const sum = grades.reduce((total, grade) => total + grade, 0);
    const average = sum / grades.length;
    const highest = Math.max(...grades);
    const lowest = Math.min(...grades);
    const passing = grades.filter(g => g >= 70).length;              </Text>
            </TouchableOpacity>
          ))}
        </ScrollView>
      </View>
      
      {/* SORT OPTIONS */}
      <View style={styles.sortContainer}>
        <Text style={styles.filterLabel}>Sort by:</Text>
        <View style={styles.sortButtons}>
          <TouchableOpacity
            style={[styles.sortButton, sortBy === 'name' && styles.activeSort]}
            onPress={() => setSortBy('name')}
          >
            <Text style={sortBy === 'name' ? styles.activeSortText : styles.sortText}>
              Name A-Z
            </Text>
          </TouchableOpacity>
          <TouchableOpacity
            style={[styles.sortButton, sortBy === 'grade' && styles.activeSort]}
            onPress={() => setSortBy('grade')}
          >
            <Text style={sortBy === 'grade' ? styles.activeSortText : styles.sortText}>
              Grade ↓
            </Text>
          </TouchableOpacity>
        </View>
      </View>
      
      {/* STATISTICS */}
      <View style={styles.statsContainer}>
        <Text style={styles.statsTitle}>Class Statistics</Text>
        <View style={styles.statsGrid}>
          <View style={styles.statItem}>
            <Text style={styles.statValue}>{stats.average.toFixed(1)}%</Text>
            <Text style={styles.statLabel}>Average</Text>
          </View>
          <View style={styles.statItem}>
            <Text style={styles.statValue}>{stats.highest}%</Text>
            <Text style={styles.statLabel}>Highest</Text>
          </View>
          <View style={styles.statItem}>
            <Text style={styles.statValue}>{stats.lowest}%</Text>
            <Text style={styles.statLabel}>Lowest</Text>
          </View>
          <View style={styles.statItem}>
            <Text style={styles.statValue}>{stats.passing}/{students.filter(s => s.status === "active").length}</Text>
            <Text style={styles.statLabel}>Passing</Text>
          </View>
        </View>
      </View>      
      {/* STUDENT LIST */}
      <View style={styles.studentList}>
        <Text style={styles.listTitle}>
          Students ({filteredStudents.length})
        </Text>
        
        {filteredStudents.length === 0 ? (
          <Text style={styles.noResults}>No students found</Text>
        ) : (
          filteredStudents.map(student => {
            const gradeInfo = getGradeInfo(student.grade);
            return (
              <View key={student.id} style={styles.studentCard}>
                <View style={styles.studentInfo}>
                  <Text style={styles.studentName}>{student.name}</Text>
                  <Text style={styles.studentSubject}>{student.subject}</Text>
                </View>
                <View style={styles.gradeContainer}>
                  <Text style={[styles.grade, { color: gradeInfo.color }]}>
                    {student.grade}%
                  </Text>
                  <Text style={[styles.letterGrade, { backgroundColor: gradeInfo.color }]}>
                    {gradeInfo.letter}
                  </Text>
                </View>
              </View>
            );
          })
        )}
      </View>
    </ScrollView>
  );
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    backgroundColor: '#f5f5f5',
  },
  title: {
    fontSize: 28,
    fontWeight: 'bold',
    textAlign: 'center',
    marginVertical: 20,
    color: '#2c3e50',
  },
  searchContainer: {
    paddingHorizontal: 20,
    marginBottom: 15,
  },  searchInput: {
    backgroundColor: 'white',
    borderRadius: 10,
    padding: 12,
    fontSize: 16,
    borderWidth: 1,
    borderColor: '#ddd',
  },
  filterContainer: {
    paddingHorizontal: 20,
    marginBottom: 10,
  },
  filterLabel: {
    fontSize: 14,
    color: '#7f8c8d',
    marginBottom: 8,
    fontWeight: '600',
  },
  filterButton: {
    backgroundColor: 'white',
    paddingHorizontal: 15,
    paddingVertical: 8,
    borderRadius: 20,
    marginRight: 10,
    borderWidth: 1,
    borderColor: '#ddd',
  },
  activeFilter: {
    backgroundColor: '#3498db',
    borderColor: '#3498db',
  },
  filterText: {
    color: '#2c3e50',
    fontSize: 14,
  },
  activeFilterText: {
    color: 'white',
  },
  sortContainer: {
    paddingHorizontal: 20,
    marginBottom: 15,
  },
  sortButtons: {
    flexDirection: 'row',
    gap: 10,
  },
  sortButton: {
    backgroundColor: 'white',
    paddingHorizontal: 15,
    paddingVertical: 8,
    borderRadius: 8,
    borderWidth: 1,
    borderColor: '#ddd',
  },  activeSort: {
    backgroundColor: '#2ecc71',
    borderColor: '#2ecc71',
  },
  sortText: {
    color: '#2c3e50',
    fontSize: 14,
  },
  activeSortText: {
    color: 'white',
    fontSize: 14,
  },
  statsContainer: {
    backgroundColor: 'white',
    margin: 20,
    padding: 15,
    borderRadius: 10,
    shadowColor: '#000',
    shadowOffset: { width: 0, height: 2 },
    shadowOpacity: 0.1,
    shadowRadius: 4,
    elevation: 3,
  },
  statsTitle: {
    fontSize: 18,
    fontWeight: 'bold',
    marginBottom: 15,
    color: '#2c3e50',
  },
  statsGrid: {
    flexDirection: 'row',
    justifyContent: 'space-around',
  },
  statItem: {
    alignItems: 'center',
  },
  statValue: {
    fontSize: 24,
    fontWeight: 'bold',
    color: '#3498db',
  },
  statLabel: {
    fontSize: 12,
    color: '#7f8c8d',
    marginTop: 5,
  },
  studentList: {
    paddingHorizontal: 20,
    paddingBottom: 20,
  },
  listTitle: {
    fontSize: 18,
    fontWeight: 'bold',
    marginBottom: 15,
    color: '#2c3e50',
  },  studentCard: {
    backgroundColor: 'white',
    borderRadius: 10,
    padding: 15,
    marginBottom: 10,
    flexDirection: 'row',
    justifyContent: 'space-between',
    alignItems: 'center',
    shadowColor: '#000',
    shadowOffset: { width: 0, height: 1 },
    shadowOpacity: 0.05,
    shadowRadius: 2,
    elevation: 2,
  },
  studentInfo: {
    flex: 1,
  },
  studentName: {
    fontSize: 16,
    fontWeight: '600',
    color: '#2c3e50',
  },
  studentSubject: {
    fontSize: 14,
    color: '#7f8c8d',
    marginTop: 4,
  },
  gradeContainer: {
    alignItems: 'center',
  },
  grade: {
    fontSize: 20,
    fontWeight: 'bold',
  },
  letterGrade: {
    color: 'white',
    paddingHorizontal: 10,
    paddingVertical: 4,
    borderRadius: 12,
    marginTop: 5,
    fontSize: 14,
    fontWeight: 'bold',
  },
  noResults: {
    textAlign: 'center',
    color: '#7f8c8d',
    fontSize: 16,
    marginTop: 20,
  },
});
```
---

### 6. Practice Challenges (15 minutes)

#### Challenge 1: Shopping Cart
Create a shopping cart that calculates totals:
```javascript
const cart = [
  { item: "Laptop", price: 999, quantity: 1 },
  { item: "Mouse", price: 25, quantity: 2 },
  { item: "Keyboard", price: 75, quantity: 1 },
  { item: "Monitor", price: 350, quantity: 2 }
];

// Calculate subtotal
const subtotal = cart.reduce((total, item) => {
  return total + (item.price * item.quantity);
}, 0);

// Apply discount if over $1000
const discount = subtotal > 1000 ? subtotal * 0.1 : 0;

// Calculate tax (8%)
const tax = (subtotal - discount) * 0.08;

// Final total
const total = subtotal - discount + tax;

console.log(`Subtotal: $${subtotal.toFixed(2)}`);
console.log(`Discount: $${discount.toFixed(2)}`);
console.log(`Tax: $${tax.toFixed(2)}`);
console.log(`Total: $${total.toFixed(2)}`);
```

#### Challenge 2: Grade Distribution
Analyze grade distribution in a class:
```javascript
const grades = [92, 88, 76, 95, 83, 70, 91, 87, 84, 79, 96, 73, 89, 85, 90];

// Count grades by letter
const distribution = {
  A: grades.filter(g => g >= 90).length,
  B: grades.filter(g => g >= 80 && g < 90).length,
  C: grades.filter(g => g >= 70 && g < 80).length,
  D: grades.filter(g => g >= 60 && g < 70).length,
  F: grades.filter(g => g < 60).length
};

// Find highest and lowest
const highest = Math.max(...grades);
const lowest = Math.min(...grades);

// Calculate average
const average = grades.reduce((sum, g) => sum + g, 0) / grades.length;
// Display distribution
for (const [letter, count] of Object.entries(distribution)) {
  const bar = "📊".repeat(count);
  console.log(`${letter}: ${bar} (${count})`);
}
```

#### Challenge 3: Contact List Filter
Create a searchable contact list:
```javascript
const contacts = [
  { name: "Alice Anderson", phone: "555-0001", email: "alice@email.com", group: "friends" },
  { name: "Bob Brown", phone: "555-0002", email: "bob@email.com", group: "work" },
  { name: "Charlie Chen", phone: "555-0003", email: "charlie@email.com", group: "family" },
  { name: "Diana Davis", phone: "555-0004", email: "diana@email.com", group: "friends" },
  { name: "Eve Evans", phone: "555-0005", email: "eve@email.com", group: "work" }
];

// Search function
const searchContacts = (term) => {
  return contacts.filter(contact => 
    contact.name.toLowerCase().includes(term.toLowerCase()) ||
    contact.email.toLowerCase().includes(term.toLowerCase()) ||
    contact.phone.includes(term)
  );
};

// Group contacts
const groupContacts = () => {
  const grouped = {};
  for (const contact of contacts) {
    if (!grouped[contact.group]) {
      grouped[contact.group] = [];
    }
    grouped[contact.group].push(contact);
  }
  return grouped;
};

// Test the functions
console.log("Search 'ali':", searchContacts("ali"));
console.log("Grouped:", groupContacts());
```

---

### 7. Wrap-up and Assessment (5 minutes)

#### Exit Ticket Questions
1. What's the difference between `map()` and `filter()`?
2. How do you access a property in an object using a variable?
3. When would you use a `for...of` loop vs a `for...in` loop?
4. What does the `reduce()` method do?
5. How do you check if an array includes a specific value?
#### Homework Assignment
Create a "Movie Collection Manager" app that:
1. Stores movies as objects with properties:
   - title, year, genre, rating (1-5), watched (boolean)
2. Implements these features:
   - Filter by genre
   - Filter watched/unwatched
   - Sort by title, year, or rating
   - Calculate average rating
   - Count movies by genre
3. Uses array methods (map, filter, reduce)
4. Includes search functionality
5. Shows statistics (total movies, average rating, etc.)
6. Uses conditional rendering based on data

**Bonus Features:**
- Add new movies to the collection
- Mark movies as watched/unwatched
- Group movies by decade
- Find highest and lowest rated movies
- Create a "recommendation" based on highest rated unwatched movie

---

## Common Issues and Solutions

| Problem | Possible Cause | Solution |
|---------|---------------|----------|
| "Cannot read property 'map' of undefined" | Array doesn't exist | Check if array is defined before mapping |
| "Objects are not valid as React child" | Trying to display object directly | Display specific properties: `{obj.property}` |
| Filter returns empty array | Condition too strict | Check filter logic, console.log intermediate values |
| Sort not working | Modifying copy, not original | Remember sort modifies in place |
| Reduce returns NaN | Starting value not set | Provide initial value: `reduce(..., 0)` |
| Loop infinite | Condition never false | Check loop condition and increment |
| Object property undefined | Wrong property name | Check exact spelling and case |

---

## Extension Activities

### Advanced Array Methods
```javascript
// SOME - Check if any element passes test
const hasHighScore = scores.some(score => score > 95);

// EVERY - Check if all elements pass test
const allPassing = scores.every(score => score >= 60);

// FINDINDEX - Get index of first match
const firstAIndex = grades.findIndex(grade => grade >= 90);
// FLAT - Flatten nested arrays
const nested = [[1, 2], [3, 4], [5, 6]];
const flat = nested.flat(); // [1, 2, 3, 4, 5, 6]

// FLATMAP - Map then flatten
const sentences = ["Hello world", "How are you"];
const words = sentences.flatMap(s => s.split(" "));
// ["Hello", "world", "How", "are", "you"]
```

### Object Manipulation
```javascript
// Spread operator for copying
const original = { name: "Alice", age: 20 };
const copy = { ...original };
const modified = { ...original, age: 21 };

// Combining objects
const defaults = { color: "blue", size: "medium" };
const userPrefs = { color: "red" };
const final = { ...defaults, ...userPrefs }; // color: "red", size: "medium"

// Dynamic property names
const prop = "score";
const obj = {
  [prop]: 100,  // Creates { score: 100 }
  [`${prop}2`]: 200  // Creates { score2: 200 }
};
```

### Complex Data Structures
```javascript
// Nested data structure
const school = {
  name: "Lincoln High",
  classes: [
    {
      subject: "Math",
      teacher: "Ms. Smith",
      students: [
        { name: "Alice", grades: [90, 85, 92] },
        { name: "Bob", grades: [78, 82, 85] }
      ]
    },
    {
      subject: "Science",
      teacher: "Mr. Jones",
      students: [
        { name: "Charlie", grades: [95, 91, 88] },
        { name: "Diana", grades: [86, 89, 90] }
      ]
    }
  ]
};
// Calculate overall class average
const calculateClassAverage = (className) => {
  const classData = school.classes.find(c => c.subject === className);
  if (!classData) return 0;
  
  const allGrades = classData.students.flatMap(s => s.grades);
  return allGrades.reduce((sum, g) => sum + g, 0) / allGrades.length;
};
```

---

## Assessment Rubric

| Criteria | Excellent (4) | Good (3) | Satisfactory (2) | Needs Improvement (1) |
|----------|--------------|-----------|------------------|---------------------|
| Array Methods | Uses map, filter, reduce effectively | Uses most array methods | Basic array operations | Struggles with arrays |
| Object Manipulation | Complex nested objects | Good object usage | Basic object properties | Difficulty with objects |
| Control Flow | Complex conditions and loops | Good use of if/else and loops | Basic conditionals | Simple if statements only |
| Problem Solving | Elegant solutions | Working solutions | Partial solutions | Needs significant help |
| Code Quality | Clean, efficient code | Readable code | Some organization | Disorganized code |

---

## Differentiation

### For Advanced Students
- Implement sorting algorithms from scratch
- Create recursive functions
- Work with multidimensional arrays
- Build a mini database with CRUD operations
- Use advanced array methods (flatMap, reduceRight)
- Create custom array methods

### For Struggling Students
- Provide code templates with comments
- Break down complex problems into steps
- Use visual representations of arrays/objects
- Practice with simpler data sets first
- Pair programming with stronger students
- Extra practice with basic loops before array methods
---

## Teacher Notes

### Preparation Checklist
- [ ] Test all code examples in Snack
- [ ] Prepare visual aids for array/object concepts
- [ ] Create simplified datasets for struggling students
- [ ] Have debugging strategies ready
- [ ] Prepare real-world examples (Instagram, Amazon cart)

### Pacing Guide
- **First 45 minutes**: Arrays and objects
- **Second 45 minutes**: Control flow and project

### Key Teaching Points
1. **Arrays start at 0**: Use real-world analogies (building floors)
2. **Objects vs Arrays**: When to use each
3. **Immutability**: Why not to modify original data
4. **Method chaining**: How to combine array methods
5. **Debugging loops**: Using console.log inside loops

### Common Misconceptions
1. **Arrays are objects**: Yes, but special kind
2. **map vs forEach**: map returns new array
3. **filter removes items**: No, creates new array
4. **break vs continue**: break exits, continue skips
5. **for...in with arrays**: Use for...of instead

### Real-World Connections
- Shopping carts (arrays of objects)
- Social media feeds (filtering, sorting)
- Grade books (calculations, statistics)
- Contact lists (searching, grouping)
- Playlists (reordering, filtering)

### Assessment Strategies
- Live coding observation
- Debugging challenges
- Explain the output exercises
- Peer code reviews
- Mini-projects

### Next Lesson Preview
Next class: React Native Components - Building reusable UI elements and understanding component composition!

---

## Additional Resources

### Quick Reference
```javascript
// Array essentials
arr.length              // Size
arr[0]                  // First
arr[arr.length-1]       // Last
arr.push(item)          // Add end
arr.pop()               // Remove end
arr.unshift(item)       // Add start
arr.shift()             // Remove start

// Object essentials  
obj.prop                // Dot notation
obj['prop']             // Bracket notation
delete obj.prop         // Remove
Object.keys(obj)        // Get keys
Object.values(obj)      // Get values
'prop' in obj           // Check exists

// Loop essentials
for (let i=0; i<n; i++) // Traditional
for (const x of array)  // Array values
for (const k in obj)    // Object keys
while (condition)       // While true
array.forEach(fn)       // Functional
```

### Debugging Tips
1. Console.log at each step
2. Check data types with typeof
3. Verify array length before accessing
4. Use Array.isArray() to check if array
5. JSON.stringify() to see full object
6. Break complex chains into steps
7. Test with simple data first

**Remember:** Arrays and objects are the foundation of data manipulation in JavaScript. Master these, and you can build anything! 🚀