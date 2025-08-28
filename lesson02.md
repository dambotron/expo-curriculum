# Lesson 2: JavaScript Variables, Functions, and Data Types
**Duration:** 90 minutes (block schedule) or 2 x 45-minute periods
**Module:** JavaScript Foundations
**Prerequisites:** Lesson 1 (Introduction to Expo Snack)

---

## Quick Reference Card

### JavaScript Variable Declaration
```javascript
const myConstant = "Can't change";     // Constant - use most often
let myVariable = "Can change";         // Variable - can be reassigned
var oldStyle = "Avoid using var";      // Old way - don't use
```

### Data Types
| Type | Example | Description |
|------|---------|-------------|
| String | `"Hello"` or `'Hello'` | Text data |
| Number | `42` or `3.14` | Numeric values |
| Boolean | `true` or `false` | Yes/no values |
| Array | `[1, 2, 3]` | Ordered lists |
| Object | `{name: "Alex"}` | Key-value pairs |
| Null | `null` | Intentionally empty |
| Undefined | `undefined` | Not yet defined |

### Function Syntax
```javascript
// Traditional function
function addNumbers(a, b) {
  return a + b;
}

// Arrow function (modern)
const addNumbers = (a, b) => {
  return a + b;
};

// Short arrow function
const addNumbers = (a, b) => a + b;
```

---

## Learning Objectives
By the end of this lesson, students will be able to:
1. Declare and use variables with const and let
2. Work with all JavaScript data types
3. Create and call functions with parameters
4. Use template literals for string formatting
5. Manipulate arrays and objects
6. Apply functions to create dynamic app content
---

## Materials Needed
- Computer with internet access
- Expo Snack account from Lesson 1
- Engineering notebook
- JavaScript reference sheet (provided)
- Previous lesson's code

---

## Vocabulary
- **Variable**: Container for storing data values
- **Constant**: Variable that cannot be reassigned
- **Data Type**: Classification of data (string, number, etc.)
- **Function**: Reusable block of code
- **Parameter**: Input value for a function
- **Return Value**: Output from a function
- **Array**: Ordered collection of values
- **Object**: Collection of key-value pairs
- **Method**: Function that belongs to an object
- **Template Literal**: String with embedded expressions

---

## Setup Instructions for This Lesson

### Creating Your Lesson 2 Project

1. **Open Expo Snack**
   - Go to https://snack.expo.dev/
   - Sign in to your account

2. **Create New Snack**
   - Click "New Snack" button
   - Name it: "Lesson2-Variables-Functions"

3. **Initial Setup Test**
   ```javascript
   import React from 'react';
   import { Text, View, StyleSheet, ScrollView } from 'react-native';

   export default function App() {
     console.log("Lesson 2: Variables and Functions");
     
     return (
       <View style={styles.container}>
         <Text style={styles.title}>Variables & Functions Lab</Text>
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
"Think of your favorite game. What information does it need to remember? Player score? Lives? Level? How do you think apps remember things?"

#### Quick Review from Lesson 1
- React Native creates mobile apps
- JSX combines JavaScript and UI
- Components are building blocks
- Console.log helps debug

#### Today's Mission
Build a "Student Grade Calculator" app that:
- Stores student information
- Calculates averages
- Determines letter grades
- Displays formatted results
---

### 2. Variables and Constants (20 minutes)

#### Understanding const vs let

**Live Coding Demo - Type along:**

```javascript
export default function App() {
  // CONSTANTS - Values that won't change
  const schoolName = "Lincoln High School";
  const maxGrade = 100;
  const passingGrade = 60;
  
  // VARIABLES - Values that might change
  let currentGrade = 85;
  let studentName = "Alex";
  let isPassingClass = true;
  
  // This would cause an ERROR:
  // schoolName = "Different School";  // Can't reassign const!
  
  // This is OK:
  currentGrade = 90;  // Can reassign let
  
  console.log("School:", schoolName);
  console.log("Current Grade:", currentGrade);
  
  return (
    <View style={styles.container}>
      <Text style={styles.title}>{schoolName}</Text>
      <Text>Student: {studentName}</Text>
      <Text>Grade: {currentGrade}/{maxGrade}</Text>
      <Text>Passing: {isPassingClass ? "Yes ✅" : "No ❌"}</Text>
    </View>
  );
}
```

#### When to Use const vs let
- **Use const**: When value won't change (90% of the time)
- **Use let**: When value needs to update (counters, user input)
- **Never use var**: Outdated and can cause bugs
---

### 3. JavaScript Data Types (20 minutes)

#### Complete Data Types Example

```javascript
export default function App() {
  // 1. STRINGS (Text)
  const firstName = "Sarah";
  const lastName = 'Johnson';  // Single or double quotes
  const fullName = firstName + " " + lastName;  // Concatenation
  const greeting = `Hello, ${firstName}!`;  // Template literal
  
  // 2. NUMBERS
  const age = 16;
  const gpa = 3.85;
  const temperature = -5;
  const calculatedYear = 2024 - age;
  
  // 3. BOOLEANS
  const isStudent = true;
  const hasLicense = false;
  const isAdult = age >= 18;  // false
  
  // 4. ARRAYS (Lists)
  const classes = ["Math", "Science", "English", "History"];
  const grades = [92, 88, 95, 87, 91];
  const mixedArray = ["Test", 100, true, null];
  
  // Accessing array elements (0-indexed!)
  const firstClass = classes[0];  // "Math"
  const secondGrade = grades[1];  // 88
  const arrayLength = classes.length;  // 4
  
  // 5. OBJECTS (Key-Value Pairs)
  const student = {
    name: "Sarah Johnson",
    age: 16,
    grade: 11,
    gpa: 3.85,
    classes: ["Math", "Science", "English"],
    contact: {
      email: "sarah@school.edu",
      phone: "555-0123"
    }
  };  
  // Accessing object properties
  const studentName = student.name;  // Dot notation
  const studentAge = student["age"];  // Bracket notation
  const studentEmail = student.contact.email;  // Nested
  
  // 6. NULL and UNDEFINED
  let notYetDefined;  // undefined
  const intentionallyEmpty = null;
  
  // Log everything to understand
  console.log("String example:", greeting);
  console.log("Number example:", gpa);
  console.log("Boolean example:", isAdult);
  console.log("Array example:", classes);
  console.log("Object example:", student);
  console.log("Undefined:", notYetDefined);
  console.log("Null:", intentionallyEmpty);
  
  return (
    <ScrollView style={styles.container}>
      <Text style={styles.title}>Data Types Demo</Text>
      
      <View style={styles.section}>
        <Text style={styles.sectionTitle}>📝 Strings</Text>
        <Text>{greeting}</Text>
        <Text>Full Name: {fullName}</Text>
      </View>
      
      <View style={styles.section}>
        <Text style={styles.sectionTitle}>🔢 Numbers</Text>
        <Text>Age: {age}</Text>
        <Text>GPA: {gpa.toFixed(2)}</Text>
      </View>
      
      <View style={styles.section}>
        <Text style={styles.sectionTitle}>✓ Booleans</Text>
        <Text>Is Adult: {isAdult.toString()}</Text>
      </View>
      
      <View style={styles.section}>
        <Text style={styles.sectionTitle}>📚 Arrays</Text>
        <Text>Classes: {classes.join(", ")}</Text>
        <Text>Number of classes: {arrayLength}</Text>
      </View>      
      <View style={styles.section}>
        <Text style={styles.sectionTitle}>📦 Objects</Text>
        <Text>Student: {student.name}</Text>
        <Text>Contact: {student.contact.email}</Text>
      </View>
    </ScrollView>
  );
}
```

#### Type Checking and Conversion

```javascript
// Check data types
console.log(typeof "Hello");        // "string"
console.log(typeof 42);             // "number"
console.log(typeof true);           // "boolean"
console.log(typeof [1, 2, 3]);      // "object" (arrays are objects!)
console.log(typeof {name: "Alex"}); // "object"
console.log(typeof undefined);      // "undefined"

// Convert between types
const stringNumber = "42";
const actualNumber = Number(stringNumber);  // 42
const backToString = String(actualNumber);  // "42"
const booleanValue = Boolean(1);            // true
```

---

### 4. Functions - The Power Tools (25 minutes)

#### Function Basics

```javascript
export default function App() {
  // TRADITIONAL FUNCTION
  function calculateAverage(numbers) {
    let sum = 0;
    for (let num of numbers) {
      sum += num;
    }
    return sum / numbers.length;
  }
  
  // ARROW FUNCTION
  const calculateLetterGrade = (percentage) => {
    if (percentage >= 90) return "A";
    if (percentage >= 80) return "B";
    if (percentage >= 70) return "C";
    if (percentage >= 60) return "D";
    return "F";
  };  
  // FUNCTION WITH MULTIPLE PARAMETERS
  const formatGrade = (score, total, letterGrade) => {
    const percentage = (score / total * 100).toFixed(1);
    return `${score}/${total} (${percentage}% - ${letterGrade})`;
  };
  
  // FUNCTION THAT RETURNS AN OBJECT
  const createStudent = (name, grade, classes) => {
    return {
      name: name,
      grade: grade,
      classes: classes,
      id: Math.random().toString(36).substr(2, 9),
      createdAt: new Date().toLocaleDateString()
    };
  };
  
  // Using our functions
  const testScores = [88, 92, 79, 95, 87];
  const average = calculateAverage(testScores);
  const letterGrade = calculateLetterGrade(average);
  const formattedGrade = formatGrade(average, 100, letterGrade);
  
  const newStudent = createStudent(
    "Jamie Smith",
    10,
    ["Algebra", "Biology", "English", "History"]
  );
  
  console.log("Average:", average);
  console.log("Letter Grade:", letterGrade);
  console.log("Formatted:", formattedGrade);
  console.log("New Student:", newStudent);
  
  return (
    <View style={styles.container}>
      <Text style={styles.title}>Grade Calculator</Text>
      
      <View style={styles.card}>
        <Text style={styles.cardTitle}>Test Scores</Text>
        <Text>Scores: {testScores.join(", ")}</Text>
        <Text>Average: {average.toFixed(1)}%</Text>
        <Text>Grade: {letterGrade}</Text>
        <Text>Summary: {formattedGrade}</Text>
      </View>      
      <View style={styles.card}>
        <Text style={styles.cardTitle}>New Student</Text>
        <Text>Name: {newStudent.name}</Text>
        <Text>Grade: {newStudent.grade}</Text>
        <Text>ID: {newStudent.id}</Text>
        <Text>Classes: {newStudent.classes.length}</Text>
        <Text>Created: {newStudent.createdAt}</Text>
      </View>
    </View>
  );
}
```

#### Advanced Function Concepts

```javascript
// DEFAULT PARAMETERS
const greetStudent = (name = "Student", time = "day") => {
  return `Good ${time}, ${name}!`;
};

console.log(greetStudent());  // "Good day, Student!"
console.log(greetStudent("Alex"));  // "Good day, Alex!"
console.log(greetStudent("Sam", "morning"));  // "Good morning, Sam!"

// REST PARAMETERS (... operator)
const sumAllNumbers = (...numbers) => {
  return numbers.reduce((sum, num) => sum + num, 0);
};

console.log(sumAllNumbers(1, 2, 3));  // 6
console.log(sumAllNumbers(10, 20, 30, 40));  // 100

// FUNCTIONS AS VARIABLES
const operations = {
  add: (a, b) => a + b,
  subtract: (a, b) => a - b,
  multiply: (a, b) => a * b,
  divide: (a, b) => a / b
};

console.log(operations.add(5, 3));  // 8
console.log(operations.multiply(4, 7));  // 28
```
---

### 5. Template Literals - Modern String Formatting (10 minutes)

#### Before Template Literals (Old Way)
```javascript
const name = "Alex";
const age = 16;
const grade = 10;

// Old concatenation (messy)
const oldWay = "Hello, my name is " + name + ". I am " + age + " years old and in grade " + grade + ".";
```

#### With Template Literals (Modern Way)
```javascript
// Clean template literal with backticks ``
const modernWay = `Hello, my name is ${name}. I am ${age} years old and in grade ${grade}.`;

// Can include expressions
const nextYear = `Next year I'll be ${age + 1} and in grade ${grade + 1}.`;

// Multi-line strings
const paragraph = `
  Student Information:
  Name: ${name}
  Age: ${age}
  Grade: ${grade}
  Status: ${age >= 16 ? "Can drive" : "Cannot drive yet"}
`;

// Function calls inside templates
const formatStudent = (student) => {
  return `
    📚 ${student.name.toUpperCase()}
    📊 GPA: ${student.gpa.toFixed(2)}
    📧 Contact: ${student.email}
    🎂 Age: ${student.age} (Born ${2024 - student.age})
  `;
};
```
---

### 6. Hands-On Project: Student Report Card App (20 minutes)

#### Build This Complete App Together

```javascript
import React from 'react';
import { Text, View, StyleSheet, ScrollView } from 'react-native';

export default function App() {
  // STUDENT DATA
  const student = {
    firstName: "Jordan",
    lastName: "Taylor",
    grade: 11,
    id: "STU-2024-1847"
  };
  
  // COURSE GRADES
  const courses = [
    { name: "AP Calculus", grade: 92, credits: 4 },
    { name: "English Literature", grade: 88, credits: 3 },
    { name: "Chemistry", grade: 95, credits: 4 },
    { name: "US History", grade: 85, credits: 3 },
    { name: "Spanish III", grade: 90, credits: 3 },
    { name: "Computer Science", grade: 98, credits: 3 }
  ];
  
  // UTILITY FUNCTIONS
  const calculateGPA = (courses) => {
    let totalPoints = 0;
    let totalCredits = 0;
    
    courses.forEach(course => {
      let gradePoint = 0;
      if (course.grade >= 90) gradePoint = 4.0;
      else if (course.grade >= 80) gradePoint = 3.0;
      else if (course.grade >= 70) gradePoint = 2.0;
      else if (course.grade >= 60) gradePoint = 1.0;
      
      totalPoints += gradePoint * course.credits;
      totalCredits += course.credits;
    });
    
    return totalPoints / totalCredits;
  };  
  const getLetterGrade = (score) => {
    if (score >= 93) return "A";
    if (score >= 90) return "A-";
    if (score >= 87) return "B+";
    if (score >= 83) return "B";
    if (score >= 80) return "B-";
    if (score >= 77) return "C+";
    if (score >= 73) return "C";
    if (score >= 70) return "C-";
    if (score >= 67) return "D+";
    if (score >= 63) return "D";
    if (score >= 60) return "D-";
    return "F";
  };
  
  const getGradeColor = (score) => {
    if (score >= 90) return "#27ae60";  // Green
    if (score >= 80) return "#3498db";  // Blue
    if (score >= 70) return "#f39c12";  // Orange
    if (score >= 60) return "#e67e22";  // Dark Orange
    return "#e74c3c";  // Red
  };
  
  const calculateAverage = () => {
    const sum = courses.reduce((total, course) => total + course.grade, 0);
    return sum / courses.length;
  };
  
  const getHonorsStatus = (gpa) => {
    if (gpa >= 3.8) return "🏆 Summa Cum Laude";
    if (gpa >= 3.6) return "🥇 Magna Cum Laude";
    if (gpa >= 3.4) return "🥈 Cum Laude";
    if (gpa >= 3.0) return "📚 Honor Roll";
    return "";
  };
  
  // CALCULATIONS
  const gpa = calculateGPA(courses);
  const average = calculateAverage();
  const honorsStatus = getHonorsStatus(gpa);
  const reportDate = new Date().toLocaleDateString('en-US', {
    weekday: 'long',
    year: 'numeric',
    month: 'long',
    day: 'numeric'
  });  
  return (
    <ScrollView style={styles.container}>
      <View style={styles.header}>
        <Text style={styles.schoolName}>Lincoln High School</Text>
        <Text style={styles.reportTitle}>Student Report Card</Text>
        <Text style={styles.date}>{reportDate}</Text>
      </View>
      
      <View style={styles.studentInfo}>
        <Text style={styles.studentName}>
          {student.firstName} {student.lastName}
        </Text>
        <Text style={styles.studentDetails}>
          Grade {student.grade} | ID: {student.id}
        </Text>
      </View>
      
      <View style={styles.gradesSection}>
        <Text style={styles.sectionTitle}>Course Grades</Text>
        
        {courses.map((course, index) => (
          <View key={index} style={styles.courseRow}>
            <Text style={styles.courseName}>{course.name}</Text>
            <View style={styles.gradeInfo}>
              <Text style={[
                styles.gradeScore,
                { color: getGradeColor(course.grade) }
              ]}>
                {course.grade}%
              </Text>
              <Text style={styles.letterGrade}>
                {getLetterGrade(course.grade)}
              </Text>
              <Text style={styles.credits}>
                {course.credits} cr
              </Text>
            </View>
          </View>
        ))}
      </View>
      
      <View style={styles.summarySection}>
        <Text style={styles.sectionTitle}>Academic Summary</Text>
        <View style={styles.summaryRow}>
          <Text style={styles.summaryLabel}>Overall Average:</Text>
          <Text style={styles.summaryValue}>{average.toFixed(1)}%</Text>
        </View>        <View style={styles.summaryRow}>
          <Text style={styles.summaryLabel}>Total Credits:</Text>
          <Text style={styles.summaryValue}>
            {courses.reduce((sum, c) => sum + c.credits, 0)}
          </Text>
        </View>
        {honorsStatus && (
          <Text style={styles.honors}>{honorsStatus}</Text>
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
  header: {
    backgroundColor: '#2c3e50',
    padding: 20,
    alignItems: 'center',
  },
  schoolName: {
    fontSize: 20,
    color: 'white',
    fontWeight: 'bold',
  },
  reportTitle: {
    fontSize: 16,
    color: '#ecf0f1',
    marginTop: 5,
  },
  date: {
    fontSize: 12,
    color: '#bdc3c7',
    marginTop: 5,
  },  studentInfo: {
    backgroundColor: 'white',
    padding: 15,
    marginTop: 2,
    borderBottomWidth: 1,
    borderBottomColor: '#ecf0f1',
  },
  studentName: {
    fontSize: 22,
    fontWeight: 'bold',
    color: '#2c3e50',
  },
  studentDetails: {
    fontSize: 14,
    color: '#7f8c8d',
    marginTop: 5,
  },
  gradesSection: {
    backgroundColor: 'white',
    marginTop: 2,
    padding: 15,
  },
  sectionTitle: {
    fontSize: 18,
    fontWeight: 'bold',
    color: '#34495e',
    marginBottom: 15,
  },
  courseRow: {
    flexDirection: 'row',
    justifyContent: 'space-between',
    alignItems: 'center',
    paddingVertical: 10,
    borderBottomWidth: 1,
    borderBottomColor: '#f0f0f0',
  },  courseName: {
    fontSize: 16,
    color: '#2c3e50',
    flex: 1,
  },
  gradeInfo: {
    flexDirection: 'row',
    alignItems: 'center',
  },
  gradeScore: {
    fontSize: 16,
    fontWeight: 'bold',
    marginRight: 10,
  },
  letterGrade: {
    fontSize: 14,
    color: '#7f8c8d',
    marginRight: 10,
  },
  credits: {
    fontSize: 12,
    color: '#95a5a6',
  },
  summarySection: {
    backgroundColor: 'white',
    marginTop: 2,
    padding: 15,
  },
  summaryRow: {
    flexDirection: 'row',
    justifyContent: 'space-between',
    marginVertical: 5,
  },  summaryLabel: {
    fontSize: 16,
    color: '#7f8c8d',
  },
  summaryValue: {
    fontSize: 16,
    fontWeight: 'bold',
    color: '#2c3e50',
  },
  honors: {
    fontSize: 18,
    fontWeight: 'bold',
    color: '#f39c12',
    textAlign: 'center',
    marginTop: 15,
    padding: 10,
    backgroundColor: '#fff8e1',
    borderRadius: 5,
  },
});
```

---

### 7. Practice Challenges (15 minutes)

#### Challenge 1: Temperature Converter
Create functions to convert between Fahrenheit and Celsius:
```javascript
const fahrenheitToCelsius = (f) => {
  return (f - 32) * 5/9;
};

const celsiusToFahrenheit = (c) => {
  return (c * 9/5) + 32;
};

// Test it
const tempF = 72;
const tempC = fahrenheitToCelsius(tempF);
console.log(`${tempF}°F = ${tempC.toFixed(1)}°C`);
```
#### Challenge 2: Shopping Cart Calculator
Create an object and functions for a shopping cart:
```javascript
const shoppingCart = {
  items: [
    { name: "T-Shirt", price: 19.99, quantity: 2 },
    { name: "Jeans", price: 49.99, quantity: 1 },
    { name: "Sneakers", price: 79.99, quantity: 1 },
    { name: "Hat", price: 15.99, quantity: 3 }
  ],
  taxRate: 0.08,
  discountCode: "STUDENT10"  // 10% off
};

const calculateSubtotal = (cart) => {
  return cart.items.reduce((total, item) => {
    return total + (item.price * item.quantity);
  }, 0);
};

const applyDiscount = (subtotal, code) => {
  if (code === "STUDENT10") return subtotal * 0.9;
  if (code === "SAVE20") return subtotal * 0.8;
  return subtotal;
};

const calculateTotal = (cart) => {
  const subtotal = calculateSubtotal(cart);
  const discounted = applyDiscount(subtotal, cart.discountCode);
  const tax = discounted * cart.taxRate;
  return discounted + tax;
};

// Display results
const subtotal = calculateSubtotal(shoppingCart);
const total = calculateTotal(shoppingCart);
console.log(`Subtotal: $${subtotal.toFixed(2)}`);
console.log(`Total with tax and discount: $${total.toFixed(2)}`);
```
#### Challenge 3: Student Database
Create functions to manage student data:
```javascript
const students = [
  { id: 1, name: "Alice", grade: 11, gpa: 3.8 },
  { id: 2, name: "Bob", grade: 10, gpa: 3.2 },
  { id: 3, name: "Charlie", grade: 12, gpa: 3.9 },
  { id: 4, name: "Diana", grade: 11, gpa: 3.5 }
];

// Find student by ID
const findStudent = (id) => {
  return students.find(student => student.id === id);
};

// Get all students in a grade
const getStudentsByGrade = (grade) => {
  return students.filter(student => student.grade === grade);
};

// Calculate average GPA
const calculateAverageGPA = () => {
  const totalGPA = students.reduce((sum, student) => sum + student.gpa, 0);
  return totalGPA / students.length;
};

// Get honor roll students (GPA >= 3.5)
const getHonorRoll = () => {
  return students.filter(student => student.gpa >= 3.5);
};

// Test the functions
console.log("Student #3:", findStudent(3));
console.log("Grade 11 students:", getStudentsByGrade(11));
console.log("Average GPA:", calculateAverageGPA().toFixed(2));
console.log("Honor Roll:", getHonorRoll());
```

---

### 8. Wrap-up and Assessment (5 minutes)
#### Exit Ticket Questions
1. What's the difference between const and let?
2. Name five JavaScript data types
3. How do you access the third element in an array?
4. What symbol starts a template literal?
5. What does a function's return statement do?

#### Homework Assignment
Create a "Personal Finance Tracker" app that:
1. Uses an object to store user financial data
2. Has an array of transactions (income and expenses)
3. Includes functions to:
   - Add a transaction
   - Calculate total income
   - Calculate total expenses
   - Get current balance
   - Find biggest expense
4. Uses template literals to display formatted results
5. Shows different colors for positive/negative balance
6. Includes at least 5 sample transactions

**Bonus Features:**
- Group transactions by category
- Calculate average transaction amount
- Show spending by percentage
- Add date to each transaction

---

## Common Issues and Solutions

| Problem | Possible Cause | Solution |
|---------|---------------|----------|
| "undefined is not a function" | Typo in function name | Check spelling and case |
| "Cannot read property of undefined" | Accessing non-existent data | Check if object/array exists |
| Function returns undefined | Missing return statement | Add return keyword |
| Template literal shows ${variable} | Using quotes instead of backticks | Use `` not "" or '' |
| Array index returns undefined | Index out of bounds | Check array length |
| NaN (Not a Number) result | Math with non-numbers | Convert strings to numbers first |
| Object property undefined | Wrong property name | Check exact spelling/case |
---

## Extension Activities

### Advanced Project: Quiz App with Scoring
```javascript
const quiz = {
  title: "JavaScript Basics Quiz",
  questions: [
    {
      question: "What keyword creates a constant?",
      options: ["let", "var", "const", "static"],
      correct: 2
    },
    {
      question: "Arrays in JavaScript start at index:",
      options: ["0", "1", "-1", "null"],
      correct: 0
    }
  ],
  userAnswers: [],
  
  checkAnswer: function(questionIndex, answerIndex) {
    return this.questions[questionIndex].correct === answerIndex;
  },
  
  calculateScore: function() {
    let correct = 0;
    this.userAnswers.forEach((answer, index) => {
      if (this.checkAnswer(index, answer)) correct++;
    });
    return (correct / this.questions.length) * 100;
  }
};
```

### Math Helper Library
```javascript
const MathHelper = {
  // Calculate factorial
  factorial: (n) => {
    if (n <= 1) return 1;
    return n * MathHelper.factorial(n - 1);
  },
  
  // Check if prime
  isPrime: (n) => {
    if (n <= 1) return false;
    for (let i = 2; i <= Math.sqrt(n); i++) {
      if (n % i === 0) return false;
    }
    return true;
  },  
  // Greatest common divisor
  gcd: (a, b) => {
    if (b === 0) return a;
    return MathHelper.gcd(b, a % b);
  },
  
  // Random integer between min and max
  randomInt: (min, max) => {
    return Math.floor(Math.random() * (max - min + 1)) + min;
  }
};
```

---

## Assessment Rubric

| Criteria | Excellent (4) | Good (3) | Satisfactory (2) | Needs Improvement (1) |
|----------|--------------|-----------|------------------|---------------------|
| Variable Usage | Correctly uses const/let in all cases | Mostly correct usage | Some confusion between const/let | Frequent incorrect usage |
| Data Types | Masters all data types | Understands most types | Basic understanding | Struggles with types |
| Functions | Creates complex functions with parameters | Creates basic functions | Can modify functions | Cannot create functions |
| Problem Solving | Solves all challenges creatively | Solves most challenges | Solves basic challenges | Needs significant help |
| Code Quality | Clean, well-commented code | Mostly clean code | Some organization | Disorganized code |

---

## Teacher Notes

### Preparation Checklist
- [ ] Test all code examples in Snack
- [ ] Prepare additional practice problems
- [ ] Create reference sheet handout
- [ ] Set up example Snacks to share
- [ ] Review student submissions from Lesson 1
### Pacing Guide
- **First 45 minutes**: Variables, data types
- **Second 45 minutes**: Functions, project

### Common Misconceptions
1. **Arrays start at 1**: Emphasize 0-indexing
2. **const means constant value**: Explain object/array mutation
3. **Functions need parentheses**: Show when to use () and when not to
4. **Template literals with quotes**: Demonstrate backticks clearly

### Differentiation Strategies
- **Struggling**: Provide code templates, pair programming
- **Advanced**: Additional challenges, helper functions
- **Visual Learners**: Use diagrams for data structures
- **Kinesthetic**: Physical props for arrays/objects

### Next Lesson Preview
Next class: Arrays, Objects, and Control Flow - Making decisions in code with if/else, loops, and more complex data manipulation!

---

## Additional Resources

### Quick Reference Functions
```javascript
// String methods
text.toUpperCase()
text.toLowerCase()
text.length
text.includes("search")
text.split(",")

// Array methods
array.push(item)
array.pop()
array.length
array.join(", ")
array.indexOf(item)

// Math functions
Math.round(3.7)  // 4
Math.floor(3.7)  // 3
Math.ceil(3.2)   // 4
Math.random()    // 0-1
Math.max(1,2,3)  // 3
```