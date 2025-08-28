# Student Resources & Quick Start Guide

## Welcome to Mobile App Development! 📱

### What You'll Learn
- Build real iOS and Android apps
- JavaScript programming
- React Native framework
- Work with data and APIs
- Create professional UIs
- Problem-solving skills

### Getting Started

#### 1. Create Your Account
1. Go to https://snack.expo.dev/
2. Click "Sign Up"
3. Use your school email
4. Choose a username (this will be in your project URLs)

#### 2. First Day Checklist
- [ ] Account created
- [ ] Can access Snack from school network
- [ ] Saved bookmark to Snack
- [ ] Joined class team (if applicable)
- [ ] Downloaded Expo Go app on phone (optional)

### Essential Keyboard Shortcuts

| Shortcut | What it does |
|----------|-------------|
| Ctrl/Cmd + S | Save your work |
| Ctrl/Cmd + / | Comment/uncomment code |
| Ctrl/Cmd + Z | Undo |
| Ctrl/Cmd + Shift + Z | Redo |
| Tab | Indent code |
| Shift + Tab | Unindent code |

### JavaScript Basics Cheat Sheet

#### Variables
```javascript
const name = "Alex";        // Can't change
let age = 16;              // Can change
let isStudent = true;      // Boolean
```

#### Arrays (Lists)
```javascript
const colors = ["red", "blue", "green"];
colors[0]      // "red" (arrays start at 0!)
colors.length  // 3
colors.push("yellow");  // Add to end
```
#### Objects
```javascript
const student = {
  name: "Alex",
  grade: 10,
  gpa: 3.5
};
student.name    // "Alex"
student.grade   // 10
```

#### Functions
```javascript
// Traditional function
function add(a, b) {
  return a + b;
}

// Arrow function
const multiply = (a, b) => a * b;

// Using functions
add(5, 3);        // 8
multiply(4, 2);   // 8
```

#### If Statements
```javascript
if (grade >= 90) {
  return "A";
} else if (grade >= 80) {
  return "B";
} else {
  return "C or below";
}
```

#### Loops
```javascript
// For loop
for (let i = 0; i < 5; i++) {
  console.log(i);  // 0, 1, 2, 3, 4
}

// For...of (arrays)
for (const color of colors) {
  console.log(color);
}
```

### React Native Component Basics

#### Basic App Structure
```javascript
import React from 'react';
import { View, Text, StyleSheet } from 'react-native';

export default function App() {
  return (
    <View style={styles.container}>
      <Text>Hello World!</Text>
    </View>
  );
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    justifyContent: 'center',
    alignItems: 'center',
  },
});
```
#### Common Components
```javascript
<View>        // Container (like a div)
<Text>        // Display text
<TextInput>   // User input field
<Button>      // Clickable button
<Image>       // Display images
<ScrollView>  // Scrollable container
<FlatList>    // Efficient lists
```

### Debugging Tips 🐛

#### 1. Check the Console
- Bottom panel in Snack
- Shows errors and console.log messages
- Red = Error, Yellow = Warning

#### 2. Common Errors and Fixes

| Error Message | What It Means | How to Fix |
|--------------|---------------|------------|
| "Unexpected token" | Syntax error | Check brackets, commas |
| "undefined is not an object" | Trying to use something that doesn't exist | Check variable names |
| "Text strings must be rendered..." | Text not in Text component | Wrap text in `<Text>` |
| "Cannot read property 'map' of undefined" | Array doesn't exist | Check if data is loaded |

#### 3. Debugging Strategy
1. **Save your file** (Ctrl/Cmd + S)
2. **Read the error message** carefully
3. **Check the line number** mentioned
4. **Console.log** your variables
5. **Comment out** new code to find the problem
6. **Ask for help** if stuck > 15 minutes

### Project Ideas 💡

#### Beginner Projects
- Personal profile card
- Simple calculator
- Todo list
- Quote display app
- Color picker

#### Intermediate Projects
- Weather app
- Flash cards
- Recipe book
- Expense tracker
- Habit tracker
#### Advanced Projects
- Social media feed
- Music playlist manager
- Study timer with stats
- Multi-user chat app
- Game (trivia, memory, etc.)

### Free APIs You Can Use

#### No Registration Required
- **Jokes**: https://official-joke-api.appspot.com/random_joke
- **Quotes**: https://api.quotable.io/random
- **Random Users**: https://randomuser.me/api/
- **Countries**: https://restcountries.com/v3.1/all
- **Pokemon**: https://pokeapi.co/api/v2/pokemon

#### Free with Sign-up
- **Weather**: OpenWeatherMap.org
- **News**: NewsAPI.org
- **Movies**: OMDB API
- **NASA**: NASA Open APIs
- **Recipes**: Spoonacular

### Styling Tips 🎨

#### Flexbox Layout
```javascript
// Center everything
container: {
  flex: 1,
  justifyContent: 'center',
  alignItems: 'center',
}

// Row layout
row: {
  flexDirection: 'row',
  justifyContent: 'space-between',
}

// Take up remaining space
flexible: {
  flex: 1,
}
```

#### Common Styles
```javascript
// Rounded corners
borderRadius: 10,

// Shadow (iOS)
shadowColor: '#000',
shadowOffset: { width: 0, height: 2 },
shadowOpacity: 0.25,
shadowRadius: 3.84,

// Shadow (Android)
elevation: 5,

// Padding and Margin
padding: 20,
margin: 10,
```
### Color Palette Ideas
```javascript
// Professional
colors: {
  primary: '#3498db',    // Blue
  secondary: '#2ecc71',  // Green
  danger: '#e74c3c',     // Red
  warning: '#f39c12',    // Orange
  dark: '#2c3e50',       // Dark blue
  light: '#ecf0f1',      // Light gray
}

// Pastel
colors: {
  pink: '#FFB6C1',
  blue: '#87CEEB',
  green: '#98FB98',
  yellow: '#FFFFE0',
  purple: '#DDA0DD',
}

// Dark Mode
colors: {
  background: '#1a1a1a',
  card: '#2d2d2d',
  text: '#ffffff',
  accent: '#4a9eff',
}
```

### Study Tips for Success 📚

1. **Practice Daily**
   - Even 15 minutes helps
   - Try modifying examples
   - Build small features

2. **Learn from Errors**
   - Errors are normal!
   - Each error teaches something
   - Keep a list of solutions

3. **Use Resources**
   - Google is your friend
   - Stack Overflow has answers
   - MDN for JavaScript docs
   - Ask classmates for help

4. **Plan Before Coding**
   - Sketch your UI first
   - List features needed
   - Break big problems into small steps

5. **Save Your Work**
   - Name projects clearly
   - Save different versions
   - Comment your code

### Getting Help

#### When to Ask for Help
- Stuck for more than 15 minutes
- Error message doesn't make sense
- Code should work but doesn't
- Need design feedback
#### How to Ask for Help
1. **Describe what you're trying to do**
2. **Show your code** (share Snack link)
3. **Explain what you've tried**
4. **Share the error message**
5. **Be specific** about the problem

#### Example Good Question
"I'm trying to make a button change the text color, but getting 'undefined is not an object' error on line 23. I've checked that my state variable exists. Here's my Snack: [link]"

### Career Connections 💼

#### Jobs That Use These Skills
- Mobile App Developer
- Web Developer
- Software Engineer
- UI/UX Designer
- Product Manager
- Tech Entrepreneur

#### Companies Using React Native
- Facebook/Meta
- Instagram
- Discord
- Uber Eats
- Pinterest
- Tesla
- Walmart
- Bloomberg

#### Keep Learning
- Build a portfolio of apps
- Contribute to open source
- Join coding communities
- Participate in hackathons
- Create apps that solve real problems

### Final Tips for Success 🎯

1. **Be Patient** - Learning takes time
2. **Be Persistent** - Don't give up when it's hard
3. **Be Creative** - Make apps YOU want to use
4. **Be Collaborative** - Help classmates, learn together
5. **Be Proud** - You're building real apps!

### Remember:
> "Every expert was once a beginner. Every pro was once an amateur. Every icon was once an iconoclast. And every legend was once an unheard of artist who refused to give up." 

**You've got this! 🚀**

---

## Quick Links
- [Expo Snack](https://snack.expo.dev/)
- [React Native Docs](https://reactnative.dev/)
- [JavaScript MDN](https://developer.mozilla.org/)
- [Stack Overflow](https://stackoverflow.com/)
- [Color Hunt](https://colorhunt.co/)
- [Free APIs](https://github.com/public-apis/public-apis)