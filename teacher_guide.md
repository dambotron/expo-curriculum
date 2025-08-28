# Teacher's Quick Reference Guide

## Course Overview
**Duration:** 12 weeks (24-36 class periods)
**Platform:** https://snack.expo.dev/
**Prerequisites:** Basic computer skills
**Target:** High school students (grades 9-12)

## Module Breakdown

### Module 1: JavaScript Foundations (Weeks 1-3)
**Goal:** Students understand JavaScript basics

| Lesson | Topic | Key Skills | Project |
|--------|-------|------------|---------|
| 1 | Intro to Expo | Setup, JSX basics | Personal Info Card |
| 2 | Variables & Functions | Data types, functions | Grade Calculator |
| 3 | Arrays & Control Flow | Loops, conditionals | Student Database |

**Assessment Ideas:**
- Exit tickets after each lesson
- Code-along participation
- Weekly coding challenges
- Peer code reviews

### Module 2: React Native Fundamentals (Weeks 4-6)
**Goal:** Students can build interactive UIs

| Lesson | Topic | Key Skills | Project |
|--------|-------|------------|---------|
| 4 | Components | Props, composition | Component Library |
| 5 | State Management | useState, events | Todo App |
| 6 | Styling & Layout | Flexbox, StyleSheet | Photo Feed UI |

**Common Issues:**
- State not updating → Check immutability
- Styles not applying → Verify syntax
- Components not rendering → Check imports

### Module 3: App Features (Weeks 7-9)
**Goal:** Students create multi-screen apps with data

| Lesson | Topic | Key Skills | Project |
|--------|-------|------------|---------|
| 7 | Navigation | Screen routing | Multi-screen Notes |
| 8 | AsyncStorage | Local data | Journal App |
| 9 | APIs | Fetch, JSON | Weather Dashboard |
**Technical Requirements:**
- Check school network allows snack.expo.dev
- Test API endpoints aren't blocked
- Have offline alternatives ready

### Module 4: Advanced & Final Project (Weeks 10-12)
**Goal:** Students build complete apps independently

| Lesson | Topic | Key Skills | Project |
|--------|-------|------------|---------|
| 10 | Lists & Performance | FlatList, optimization | Social Feed |
| 11 | Forms & Validation | Complex input | Registration Form |
| 12 | Final Project | All skills | Student Choice |

**Final Project Support:**
- Daily check-ins
- Code review sessions
- Peer programming time
- Office hours

## Essential Code Snippets for Teaching

### Basic App Structure
```javascript
import React, { useState } from 'react';
import { View, Text, StyleSheet } from 'react-native';

export default function App() {
  const [data, setData] = useState('');
  
  return (
    <View style={styles.container}>
      <Text>Hello World</Text>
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

### State Management Pattern
```javascript
const [count, setCount] = useState(0);

// Update state
setCount(count + 1);  // Simple update
setCount(prev => prev + 1);  // Using previous state
```
### AsyncStorage Pattern
```javascript
import AsyncStorage from '@react-native-async-storage/async-storage';

// Save data
const saveData = async (key, value) => {
  try {
    await AsyncStorage.setItem(key, JSON.stringify(value));
  } catch (error) {
    console.error('Save error:', error);
  }
};

// Load data
const loadData = async (key) => {
  try {
    const value = await AsyncStorage.getItem(key);
    return value ? JSON.parse(value) : null;
  } catch (error) {
    console.error('Load error:', error);
    return null;
  }
};
```

### API Fetch Pattern
```javascript
const fetchData = async () => {
  try {
    const response = await fetch('https://api.example.com/data');
    const json = await response.json();
    setData(json);
  } catch (error) {
    console.error('Fetch error:', error);
  }
};
```

## Differentiation Strategies

### For Struggling Students
- Provide starter templates
- Pair programming
- Break down complex tasks
- Extra practice problems
- Visual aids and diagrams
- One-on-one support

### For Advanced Students
- Extra challenges in each lesson
- Open-ended projects
- Peer mentoring opportunities
- Research assignments
- Advanced API usage
- Animation and performance optimization
## Free APIs for Student Projects

### No API Key Required
- **JSONPlaceholder**: https://jsonplaceholder.typicode.com/
  - Fake posts, users, todos
  - Perfect for testing

- **PokeAPI**: https://pokeapi.co/
  - Pokemon data
  - Great for games/collections

- **REST Countries**: https://restcountries.com/
  - Country information
  - Good for geography apps

- **Random User**: https://randomuser.me/
  - Fake user profiles
  - User testing data

- **Quotable**: https://api.quotable.io/
  - Inspirational quotes
  - Motivation apps

### Free with Registration
- **OpenWeatherMap**: https://openweathermap.org/api
  - Weather data
  - 1000 calls/day free

- **NewsAPI**: https://newsapi.org/
  - News articles
  - Developer plan free

## Grading Rubric Template

### Daily Participation (20%)
- [ ] Present and engaged
- [ ] Attempts all exercises
- [ ] Asks questions
- [ ] Helps peers

### Weekly Projects (40%)
- [ ] Meets requirements
- [ ] Code runs without errors
- [ ] Proper commenting
- [ ] Creative additions

### Assessments (20%)
- [ ] Exit tickets
- [ ] Code challenges
- [ ] Concept quizzes
- [ ] Debugging exercises

### Final Project (20%)
- [ ] Planning documents
- [ ] Implementation
- [ ] Presentation
- [ ] Peer review
## Troubleshooting Guide

### Common Student Issues

| Problem | Quick Solution |
|---------|---------------|
| "Unexpected token" | Check brackets, commas, quotes |
| "Cannot read property of undefined" | Object/array doesn't exist, check spelling |
| "Text strings must be rendered..." | Text not inside `<Text>` component |
| White screen | Check console for errors |
| Changes not showing | Save file (Ctrl/Cmd+S) |
| Import errors | Verify package name and installation |
| Network request failed | Check API URL and school firewall |

### Debugging Strategies to Teach
1. **Console.log everything**
   ```javascript
   console.log("Data:", data);
   console.log("Type:", typeof data);
   ```

2. **Comment out code**
   - Start with working code
   - Add features one at a time
   - Test after each addition

3. **Read error messages**
   - Line numbers are clues
   - Google specific errors
   - Check Stack Overflow

## Class Management Tips

### Project Work Time
- **First 5 minutes**: Review/mini-lesson
- **Middle time**: Individual/pair work
- **Last 5 minutes**: Share progress

### Keeping Students Engaged
- Daily warm-up challenges
- Show real-world apps using React Native
- Student app of the week
- Peer code reviews
- Mini competitions

### Assessment Strategies
- Live coding (students follow along)
- Pair programming assessments
- Code explanation (students explain their code)
- Debugging challenges
- Take-home projects
## Resources and References

### Official Documentation
- [React Native Docs](https://reactnative.dev/docs/getting-started)
- [Expo Documentation](https://docs.expo.dev/)
- [JavaScript MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript)

### Video Tutorials
- [React Native Course - FreeCodeCamp](https://www.youtube.com/watch?v=obH0Po_RdWk)
- [Expo Crash Course](https://www.youtube.com/watch?v=WnS7dcY5Hys)

### Additional Tools
- [Expo Snack Examples](https://snack.expo.dev/examples)
- [React Native Elements](https://reactnativeelements.com/)
- [Color Hunt](https://colorhunt.co/) - Color palettes

### Student Resources
- [W3Schools JavaScript](https://www.w3schools.com/js/)
- [Codecademy JavaScript](https://www.codecademy.com/learn/introduction-to-javascript)
- [React Native Express](http://www.reactnativeexpress.com/)

## Sample Course Schedule

### Traditional Schedule (45-minute periods)
- **Monday/Wednesday/Friday**: New content
- **Tuesday/Thursday**: Practice and projects

### Block Schedule (90-minute periods)
- **First 30 min**: Review and new concept
- **Middle 50 min**: Hands-on coding
- **Last 10 min**: Share and wrap-up

### Homework Suggestions
- Complete unfinished classwork
- Watch tutorial videos
- Research app ideas
- Peer code reviews online
- Optional challenges

## Professional Development

### Stay Current
- Join React Native community
- Follow Expo blog
- Attend virtual conferences
- Try new APIs and features

### Connect with Others
- CS teacher forums
- Local tech meetups
- Twitter #CSEducation
- GitHub education community

## Success Metrics

### Student Achievement Indicators
- Can build multi-screen apps
- Understands state management
- Successfully uses APIs
- Debugs independently
- Creates original projects

### Course Evaluation
- Student feedback surveys
- Final project quality
- Retention in advanced courses
- Student engagement levels
- Real-world application

---

**Remember:** The goal is to make app development accessible and fun while building real skills students can use beyond the classroom!