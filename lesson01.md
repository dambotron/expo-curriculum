# Lesson 1: Introduction to Expo Snack and JavaScript Basics
**Duration:** 90 minutes (block schedule) or 2 x 45-minute periods
**Module:** JavaScript Foundations
**Prerequisites:** None

---

## Quick Reference Card

### Essential Expo Snack Interface
| Element | Purpose |
|---------|---------|
| Code Editor (Left) | Write your JavaScript/React code |
| Device Preview (Right) | See your app running |
| Console (Bottom) | Debug messages and errors |
| Files Panel | Manage project files |
| Dependencies | Add external packages |
| Device Selector | Switch between iOS/Android/Web |

### Keyboard Shortcuts in Snack
| Shortcut | Action |
|----------|--------|
| Ctrl/Cmd + S | Save and refresh preview |
| Ctrl/Cmd + / | Comment/uncomment code |
| Tab | Indent code |
| Shift + Tab | Unindent code |
| Ctrl/Cmd + D | Duplicate line |

### Basic Project Structure
```
📁 Your Snack Project
├── 📄 App.js           # Main app file (entry point)
├── 📄 package.json     # Project configuration
├── 📁 components/      # Reusable components
├── 📁 screens/         # Different app screens
└── 📁 assets/          # Images and resources
```

---

## Learning Objectives
By the end of this lesson, students will be able to:
1. Navigate the Expo Snack development environment
2. Understand what React Native is and how it creates mobile apps
3. Write and run their first JavaScript mobile app
4. Use console.log() for debugging
5. Create basic text displays and understand JSX syntax
6. Save and share their Snack projects
---

## Materials Needed
- Computer with internet access and modern browser (Chrome, Firefox, or Safari)
- Stable internet connection
- Student account for Expo Snack (free)
- Engineering notebook for planning
- Smartphone with Expo Go app (optional but recommended)

---

## Vocabulary
- **React Native**: Framework for building mobile apps using JavaScript
- **Expo**: Platform that makes React Native development easier
- **JSX**: JavaScript XML - syntax for writing UI components
- **Component**: Reusable piece of UI code
- **Props**: Properties passed to components
- **State**: Data that can change in your app
- **Console**: Tool for debugging and viewing messages
- **API**: Application Programming Interface - way to get external data
- **AsyncStorage**: Local storage on the device for saving data

---

## Lesson Structure

### 1. Introduction and Hook (10 minutes)

#### Opening Activity
"Look at your phone. Pick your favorite app. What makes it useful? What features would you add if you could rebuild it?"

#### Discussion Points
- Native apps vs Web apps
- Why mobile development matters:
  - 6.8 billion smartphone users worldwide
  - Average person spends 4+ hours on mobile daily
  - Mobile-first design is now standard
  - Career opportunities in app development

#### What is React Native?
- Created by Facebook (Meta)
- Write once, run on iOS and Android
- Used by major apps:
  - Instagram
  - Facebook
  - Discord
  - Uber Eats
  - Pinterest
  - Skype
#### Why Expo Snack?
- No installation required
- Instant preview on multiple devices
- Free forever
- Share projects with a link
- Test on real devices with Expo Go app
- Perfect for learning

---

### 2. Setting Up Expo Snack (15 minutes)

#### Step-by-Step Account Creation

1. **Navigate to Expo Snack**
   - Open browser to https://snack.expo.dev/
   - Click "Sign Up" in top right corner

2. **Create Your Account**
   - Use school email if available
   - Or create with Google/GitHub account
   - Choose username (will be in your project URLs)

3. **Explore the Interface**
   - **Left Panel**: Code editor
   - **Right Panel**: Device preview
   - **Bottom**: Console for debugging
   - **Top Bar**: Save, share, and device options

#### First Project Setup

1. **Click "Create New Snack"**
2. **Name Your Project**: "MyFirstApp"
3. **Observe the Default Code**
   ```javascript
   import React from 'react';
   import { Text, View, StyleSheet } from 'react-native';

   export default function App() {
     return (
       <View style={styles.container}>
         <Text style={styles.paragraph}>
           Change code in the editor and watch it change on your phone!
         </Text>
       </View>
     );
   }
   const styles = StyleSheet.create({
     container: {
       flex: 1,
       justifyContent: 'center',
       backgroundColor: '#ecf0f1',
       padding: 8,
     },
     paragraph: {
       margin: 24,
       fontSize: 18,
       fontWeight: 'bold',
       textAlign: 'center',
     },
   });
   ```

#### Understanding the Starter Code

1. **Imports**: Bringing in React Native components
2. **App Function**: Main component of your app
3. **Return Statement**: What gets displayed
4. **View**: Container component (like a div in HTML)
5. **Text**: Component for displaying text
6. **StyleSheet**: How we style components
7. **Export**: Makes App available to run

---

### 3. Creating Your First App (25 minutes)

#### IDE Workflow Instructions

⚠️ **IMPORTANT**: Follow these steps for every change:

1. **Write Code** in the left panel
2. **Press Ctrl/Cmd + S** to save
3. **Watch Preview Update** on the right
4. **Check Console** for errors (bottom panel)
5. **Fix Any Red Errors** before continuing
#### Step-by-Step: Build a Personal Info App

**Replace all the code in App.js with:**

```javascript
// Lesson 1: My First React Native App
// Your Name
// Date

import React from 'react';
import { Text, View, StyleSheet, Image } from 'react-native';

export default function App() {
  // Variables for personal information
  const myName = "Alex Smith";
  const mySchool = "Lincoln High School";
  const myGrade = "10th Grade";
  const favoriteApp = "Spotify";
  
  // Variable for current date
  const today = new Date().toLocaleDateString();
  
  // Console.log for debugging
  console.log("App is running!");
  console.log("Today is: " + today);
  
  return (
    <View style={styles.container}>
      <Text style={styles.title}>📱 My First App</Text>
      
      <View style={styles.card}>
        <Text style={styles.label}>Name:</Text>
        <Text style={styles.info}>{myName}</Text>
        
        <Text style={styles.label}>School:</Text>
        <Text style={styles.info}>{mySchool}</Text>
        
        <Text style={styles.label}>Grade:</Text>
        <Text style={styles.info}>{myGrade}</Text>        
        <Text style={styles.label}>Favorite App:</Text>
        <Text style={styles.info}>{favoriteApp}</Text>
        
        <Text style={styles.label}>Today's Date:</Text>
        <Text style={styles.info}>{today}</Text>
      </View>
      
      <Text style={styles.footer}>Built with React Native 🚀</Text>
    </View>
  );
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    backgroundColor: '#3498db',
    alignItems: 'center',
    justifyContent: 'center',
    padding: 20,
  },
  title: {
    fontSize: 32,
    fontWeight: 'bold',
    color: 'white',
    marginBottom: 20,
  },
  card: {
    backgroundColor: 'white',
    borderRadius: 10,
    padding: 20,
    width: '100%',
    maxWidth: 300,
    shadowColor: '#000',
    shadowOffset: { width: 0, height: 2 },
    shadowOpacity: 0.25,
    shadowRadius: 3.84,
    elevation: 5,
  },  label: {
    fontSize: 14,
    color: '#7f8c8d',
    marginTop: 10,
  },
  info: {
    fontSize: 18,
    fontWeight: 'bold',
    color: '#2c3e50',
    marginBottom: 5,
  },
  footer: {
    marginTop: 20,
    fontSize: 14,
    color: 'white',
  },
});
```

#### Code Breakdown

1. **Imports**: We added Image component for future use
2. **Variables**: Store personal information as constants
3. **Date Object**: JavaScript's built-in date handling
4. **Console.log**: Debug messages appear in console
5. **JSX Return**: Mix of JavaScript and HTML-like syntax
6. **{variableName}**: How to display JavaScript values in JSX
7. **Styles Object**: CSS-like styling with camelCase

#### 🎮 Testing Your App

1. **Save Your Code**: Ctrl/Cmd + S
2. **Check the Preview**: Should update automatically
3. **Open Console**: Look for your debug messages
4. **Try Different Devices**: Use device selector at top
5. **Test on Phone** (Optional):
   - Download "Expo Go" from App Store/Play Store
   - Scan QR code from Snack
   - See your app on real device!
---

### 4. JavaScript Fundamentals (20 minutes)

#### Variables and Data Types

```javascript
// Add this inside your App function, before the return:

// String (text) variables
const firstName = "Jane";
const lastName = "Doe";
const fullName = firstName + " " + lastName;

// Number variables
const age = 16;
const nextYear = age + 1;
const birthYear = 2024 - age;

// Boolean variables
const isStudent = true;
const hasDriversLicense = false;

// Array (list) variable
const favoriteColors = ["blue", "green", "purple"];
const firstColor = favoriteColors[0]; // Arrays start at 0!

// Object variable
const student = {
  name: "Jane Doe",
  grade: 10,
  gpa: 3.8,
  activities: ["band", "chess", "robotics"]
};

// Log everything to console
console.log("Full Name:", fullName);
console.log("Next Year Age:", nextYear);
console.log("Birth Year:", birthYear);
console.log("Is Student?", isStudent);
console.log("First Favorite Color:", firstColor);
console.log("Student Object:", student);
```
#### Functions in JavaScript

```javascript
// Add these functions before your return statement:

// Simple function
function greetUser(name) {
  return "Hello, " + name + "!";
}

// Arrow function (modern syntax)
const calculateAge = (birthYear) => {
  const currentYear = new Date().getFullYear();
  return currentYear - birthYear;
};

// Function that modifies text
const makeExciting = (text) => {
  return text.toUpperCase() + "!!!";
};

// Using the functions
const greeting = greetUser(myName);
const myAge = calculateAge(2008);
const excitingSchool = makeExciting(mySchool);

console.log(greeting);
console.log("Age:", myAge);
console.log("Exciting:", excitingSchool);

// Display in your app by adding to the card:
<Text style={styles.info}>{greeting}</Text>
```

---

### 5. Experimentation and Modifications (20 minutes)

#### Challenge 1: Customize Your Information
Modify the app to display:
- Your actual name and information
- Add your favorite subject
- Include your hobbies
- Display your birthday
#### Challenge 2: Style Modifications
Try these style changes:
```javascript
// Different background colors
backgroundColor: '#e74c3c',  // Red
backgroundColor: '#2ecc71',  // Green
backgroundColor: '#9b59b6',  // Purple

// Different text sizes
fontSize: 24,
fontSize: 36,
fontSize: 12,

// Different border radius for card
borderRadius: 20,
borderRadius: 0,    // Square corners
borderRadius: 50,   // Very rounded
```

#### Challenge 3: Add Emojis and Symbols
```javascript
// Add emojis to make it fun!
const myHobbies = "🎮 Gaming, 🎵 Music, 📚 Reading";
const myMood = "😊 Happy";
const myGoal = "🎯 Learn to code apps!";

// Weather emojis based on conditions
const weather = "☀️ Sunny";
// or "🌧️ Rainy", "❄️ Snowy", "☁️ Cloudy"
```

#### Sample Solution - Enhanced Personal Card:
```javascript
import React from 'react';
import { Text, View, StyleSheet, ScrollView } from 'react-native';

export default function App() {
  // Personal information
  const profile = {
    name: "Alex Johnson",
    school: "Tech High",
    grade: "11th",
    age: 16,
    hobbies: ["🎮 Gaming", "🎸 Guitar", "💻 Coding"],
    favoriteSubject: "Computer Science",
    dream: "🚀 Build the next big app!"
  };  
  // Functions
  const getTimeOfDay = () => {
    const hour = new Date().getHours();
    if (hour < 12) return "🌅 Good Morning";
    if (hour < 17) return "☀️ Good Afternoon";
    return "🌙 Good Evening";
  };
  
  return (
    <ScrollView contentContainerStyle={styles.container}>
      <Text style={styles.greeting}>{getTimeOfDay()}</Text>
      <Text style={styles.title}>About Me</Text>
      
      <View style={styles.card}>
        <Text style={styles.cardTitle}>👤 {profile.name}</Text>
        
        <View style={styles.infoRow}>
          <Text style={styles.label}>🏫 School:</Text>
          <Text style={styles.value}>{profile.school}</Text>
        </View>
        
        <View style={styles.infoRow}>
          <Text style={styles.label}>📚 Grade:</Text>
          <Text style={styles.value}>{profile.grade}</Text>
        </View>
        
        <View style={styles.infoRow}>
          <Text style={styles.label}>🎂 Age:</Text>
          <Text style={styles.value}>{profile.age}</Text>
        </View>
        
        <Text style={styles.sectionTitle}>Hobbies:</Text>
        {profile.hobbies.map((hobby, index) => (
          <Text key={index} style={styles.hobby}>{hobby}</Text>
        ))}
        
        <Text style={styles.dream}>{profile.dream}</Text>
      </View>
    </ScrollView>
  );
}
const styles = StyleSheet.create({
  container: {
    flexGrow: 1,
    backgroundColor: 'linear-gradient(135deg, #667eea 0%, #764ba2 100%)',
    alignItems: 'center',
    paddingVertical: 50,
  },
  greeting: {
    fontSize: 20,
    color: 'white',
    marginBottom: 10,
  },
  title: {
    fontSize: 36,
    fontWeight: 'bold',
    color: 'white',
    marginBottom: 20,
  },
  card: {
    backgroundColor: 'white',
    borderRadius: 15,
    padding: 25,
    width: '90%',
    maxWidth: 350,
    shadowColor: '#000',
    shadowOffset: { width: 0, height: 4 },
    shadowOpacity: 0.3,
    shadowRadius: 5,
    elevation: 8,
  },
  cardTitle: {
    fontSize: 24,
    fontWeight: 'bold',
    color: '#2c3e50',
    marginBottom: 15,
    textAlign: 'center',
  },
  infoRow: {
    flexDirection: 'row',
    marginVertical: 8,
  },  label: {
    fontSize: 16,
    color: '#7f8c8d',
    width: 100,
  },
  value: {
    fontSize: 16,
    fontWeight: '600',
    color: '#2c3e50',
    flex: 1,
  },
  sectionTitle: {
    fontSize: 18,
    fontWeight: 'bold',
    color: '#34495e',
    marginTop: 15,
    marginBottom: 10,
  },
  hobby: {
    fontSize: 16,
    color: '#27ae60',
    marginLeft: 20,
    marginVertical: 3,
  },
  dream: {
    fontSize: 18,
    fontWeight: 'bold',
    color: '#e74c3c',
    textAlign: 'center',
    marginTop: 20,
    padding: 10,
    backgroundColor: '#fff3e0',
    borderRadius: 8,
  },
});
```

---

### 6. Understanding React Native Components (10 minutes)

#### Core Components Reference
```javascript
// Text - Displays text
<Text>Hello World</Text>
// View - Container for other components
<View>
  <Text>Inside a View</Text>
</View>

// ScrollView - Scrollable container
<ScrollView>
  <Text>Lots of content here...</Text>
</ScrollView>

// Image - Display images
<Image 
  source={{ uri: 'https://via.placeholder.com/150' }}
  style={{ width: 150, height: 150 }}
/>

// Button - Clickable button (we'll use in next lesson)
<Button title="Click Me" onPress={() => alert('Clicked!')} />
```

#### Component Hierarchy
```
App (root component)
├── View (container)
│   ├── Text (title)
│   ├── View (card)
│   │   ├── Text (label)
│   │   ├── Text (value)
│   │   └── Text (more content)
│   └── Text (footer)
```

---

### 7. Saving and Sharing Your Work (10 minutes)

#### How to Save Your Snack

1. **Name Your Project**
   - Click on project name at top
   - Give it a descriptive name
   - Example: "Lesson1-PersonalCard"

2. **Save Your Work**
   - Press Ctrl/Cmd + S
   - Or click Save button
   - Creates a unique URL
3. **Share Your Project**
   - Click Share button
   - Copy the link
   - Anyone can view and remix
   - Example: snack.expo.dev/@yourname/project-name

4. **Export Options**
   - Download as ZIP
   - Open in Expo Go
   - Embed in website

#### Project Organization Tips
- Use clear, descriptive names
- Save different versions (v1, v2, etc.)
- Add comments to explain code
- Keep projects organized in your profile

---

### 8. Wrap-up and Assessment (5 minutes)

#### Exit Ticket Questions
1. What is React Native and why is it useful?
2. Name three basic React Native components
3. How do you display a JavaScript variable in JSX?
4. What's the difference between const and let?
5. Where do you see console.log messages?

#### Homework Assignment
Create a "Digital Business Card" app that includes:
1. Your name and a professional title (e.g., "Student Developer")
2. Contact information (school email)
3. Three skills you have or want to learn
4. A professional color scheme
5. At least one function that formats or calculates something
6. Console.log statements for debugging
7. Comments explaining your code

**Bonus Challenges:**
- Add the current time that updates
- Include a calculated value (like days until summer)
- Use an array to list skills and loop through them
- Add a gradient background effect
---

## Common Issues and Solutions

| Problem | Possible Cause | Solution |
|---------|---------------|----------|
| "Unexpected token" error | Missing comma or bracket | Check for missing punctuation |
| Preview not updating | Didn't save | Press Ctrl/Cmd + S |
| White screen | Error in code | Check console for red errors |
| Text not showing | Wrong style or missing return | Verify styles and JSX structure |
| "Cannot read property" error | Trying to use undefined variable | Check variable names and spelling |
| Styles not applying | Typo in style name | Match style names exactly |
| App crashes | Infinite loop or bad import | Check imports and logic |
| Console not showing | Hidden panel | Click Console tab at bottom |

---

## Extension Activities

### Mini-Project: Daily Schedule Display
```javascript
export default function App() {
  const schedule = [
    { period: 1, class: "Math", time: "8:00 AM" },
    { period: 2, class: "English", time: "9:00 AM" },
    { period: 3, class: "Science", time: "10:00 AM" },
    { period: 4, class: "Lunch", time: "11:00 AM" },
    { period: 5, class: "History", time: "12:00 PM" },
    { period: 6, class: "Coding", time: "1:00 PM" },
  ];
  
  const currentPeriod = () => {
    const hour = new Date().getHours();
    if (hour < 9) return 1;
    if (hour < 10) return 2;
    if (hour < 11) return 3;
    if (hour < 12) return 4;
    if (hour < 13) return 5;
    return 6;
  }; app:
<View style={styles.quoteCard}>
  <Text style={styles.quoteText}>"{randomQuote.text}"</Text>
  <Text style={styles.quoteAuthor}>- {randomQuote.author}</Text>
</View>
```

### Research Project
Research and present on one popular app built with React Native:
- App features and functionality
- Why they chose React Native
- User base and success metrics
- What makes it successful

---

## Assessment Rubric

| Criteria | Excellent (4) | Good (3) | Satisfactory (2) | Needs Improvement (1) |
|----------|--------------|-----------|------------------|---------------------|
| Environment Setup | Snack account created and working perfectly | Account works with minor issues | Some setup problems | Unable to use Snack |
| Code Functionality | App runs perfectly with creative additions | App runs without errors | App runs with minor fixes | App has major errors |
| Understanding | Can explain all concepts clearly | Can explain most concepts | Can explain basic concepts | Struggles with concepts |
| Experimentation | Multiple creative modifications | Some modifications | Basic modifications | No modifications |
| Code Organization | Well-commented, clean structure | Some comments, good structure | Minimal comments | No organization |

---

## Differentiation

### For Advanced Students
- Implement a dark mode toggle
- Add animation to text or components
- Create multiple screens (preview of navigation)
- Fetch and display data from a free API
- Add touch interactions and gestures
- Create reusable component functions

### For Struggling Students
- Provide starter code templates
- Pair with supportive peer
- Focus on modifying values rather than writing from scratch
- Use visual diagrams to explain component hierarchy
- Offer additional one-on-one support
- Provide step-by-step checklist with screenshots
---

## Resources

### Official Documentation
- [Expo Documentation](https://docs.expo.dev/)
- [React Native Documentation](https://reactnative.dev/docs/getting-started)
- [JavaScript MDN Reference](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
- [Expo Snack Examples](https://snack.expo.dev/examples)

### Learning Resources
- [React Native Express](http://www.reactnativeexpress.com/)
- [Codecademy JavaScript Course](https://www.codecademy.com/learn/introduction-to-javascript)
- [FreeCodeCamp React Native](https://www.freecodecamp.org/news/react-native-guide/)

### Free APIs for Future Projects
- [OpenWeatherMap](https://openweathermap.org/api) - Weather data
- [JSONPlaceholder](https://jsonplaceholder.typicode.com/) - Fake data for testing
- [PokeAPI](https://pokeapi.co/) - Pokemon data
- [REST Countries](https://restcountries.com/) - Country information
- [The Cat API](https://thecatapi.com/) - Cat images and facts

---

## Teacher Notes

### Preparation Checklist
- [ ] Test Snack.expo.dev on school network
- [ ] Create teacher account with example projects
- [ ] Prepare backup offline activities if internet fails
- [ ] Test on different browsers
- [ ] Have example code snippets ready to share
- [ ] Create a class Snack team (optional)
- [ ] Prepare device with Expo Go for demonstration

### Timing Adjustments
- If running short: Skip Challenge 3, focus on basic setup
- If extra time: Add more styling experiments
- For 45-minute periods: Split after "Creating Your First App"

### Common First-Day Issues
1. **School Network Blocks**: May need IT to whitelist expo.dev
2. **Slow Internet**: Have students work locally, share at end
3. **Browser Issues**: Chrome/Firefox work best, avoid Safari
4. **Account Creation**: Consider using school Google accounts
5. **Code Syntax Errors**: Emphasize checking brackets and commas
### Safety and Digital Citizenship
- Remind students not to share personal information in public apps
- Use school emails for accounts
- Discuss appropriate content for apps
- Review commenting etiquette for shared code
- Emphasize respecting others' work when remixing

### Assessment Notes
- Monitor console usage during class
- Check for understanding via exit tickets
- Note students who complete challenges quickly for peer mentoring
- Identify students needing extra support early
- Keep record of creative solutions for sharing

### Accommodation Suggestions
- Provide printed code examples for reference
- Allow extended time for challenges
- Offer pre-written code snippets for modification
- Use screen sharing for students who need visual guidance
- Create visual diagrams of component structure
- Pair students strategically for peer support

### Next Lesson Preview
Next class we'll dive deeper into JavaScript fundamentals and learn how to work with variables, functions, and data types to make our apps more dynamic and interactive!

---

## Additional Notes

### Why React Native Matters
- Industry standard for cross-platform development
- Single codebase for iOS and Android
- Hot reload for instant feedback
- Large community and job market
- Transferable skills to React web development

### Building Student Confidence
- Start with working code they can modify
- Celebrate small wins
- Show that errors are normal and fixable
- Encourage experimentation
- Share student creations with class

### Real-World Connections
- Discuss apps students use daily
- Show job postings for React Native developers
- Invite guest speakers from industry
- Create apps that solve real problems
- Connect to computer science careers