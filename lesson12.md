# Lesson 12: Final Project - Complete App
**Duration:** 2-3 weeks (multiple class periods)
**Module:** Advanced Features
**Prerequisites:** All previous lessons

---

## Project Requirements

### Core Features (Required)
1. **Minimum 3 Screens** with navigation
2. **User Input** with at least 3 different input types
3. **Data Persistence** using AsyncStorage
4. **External Data** from at least 1 free API
5. **List Display** using FlatList or SectionList
6. **Professional UI** with consistent styling

### Technical Requirements
- Clean, commented code
- Error handling for all operations
- Loading states for async operations
- Empty states where applicable
- Responsive design for different screen sizes
- No external downloads required

---

## Project Ideas

### 1. Habit Tracker
- Daily habit checklist
- Progress visualization
- Streak counting
- Motivational quotes API
- Achievement badges

### 2. Study Buddy
- Flash cards with spaced repetition
- Study timer/Pomodoro
- Subject categories
- Progress tracking
- Dictionary API integration

### 3. Recipe Collection
- Recipe search and save
- Ingredient lists
- Cooking instructions
- Favorites system
- Recipe API or nutrition API

### 4. Personal Finance Tracker
- Expense categories
- Budget management
- Transaction history
- Currency conversion API
- Monthly summaries### 8. Movie/Book Tracker
- Search movies/books via API
- Personal ratings
- Watch/read lists
- Reviews and notes
- Recommendations

---

## Assessment Rubric

### Functionality (40%)
- All required features work correctly
- Proper error handling
- Data persists correctly
- API integration functions
- Navigation flows properly

### Code Quality (25%)
- Clean, organized code
- Proper commenting
- Consistent naming conventions
- Efficient algorithms
- No unnecessary repetition

### User Interface (20%)
- Professional appearance
- Consistent styling
- Responsive layout
- Intuitive navigation
- Appropriate feedback

### Innovation (15%)
- Creative features beyond requirements
- Unique problem solving
- Additional APIs or features
- Enhanced user experience
- Original design elements

---

## Project Timeline

### Week 1: Planning & Setup
**Day 1-2: Project Planning**
- Choose project idea
- Create wireframes/mockups
- Plan data structure
- List required features
- Research APIs

**Day 3-4: Basic Structure**
- Set up navigation
- Create screen components
- Basic styling setup
- Placeholder data
### Week 2: Core Development
**Day 5-6: Data Management**
- Implement AsyncStorage
- Set up state management
- Create data models
- Build CRUD operations

**Day 7-8: API Integration**
- Connect to chosen APIs
- Handle API responses
- Implement error handling
- Add loading states

### Week 3: Polish & Present
**Day 9-10: UI Enhancement**
- Refine styling
- Add animations
- Improve user feedback
- Test all features

**Day 11-12: Final Testing**
- Bug fixes
- Performance optimization
- Code cleanup
- Prepare presentation

**Day 13-14: Presentations**
- Present to class
- Peer reviews
- Submit final code

---

## Presentation Requirements

### 5-Minute Demo Including:
1. **App Overview** - Problem it solves
2. **Live Demo** - Show all features
3. **Technical Highlights** - Interesting code/solutions
4. **Challenges** - What was difficult and how you solved it
5. **Future Features** - What you'd add with more time

### Submission Checklist
- [ ] Snack link shared
- [ ] Code is commented
- [ ] README with instructions
- [ ] Test data included
- [ ] Presentation slides (optional)
- [ ] Peer review completed
---

## Code Examples and Templates

### Basic App Structure Template
```javascript
import React, { useState, useEffect } from 'react';
import { 
  View, 
  Text, 
  StyleSheet, 
  SafeAreaView,
  ActivityIndicator 
} from 'react-native';
import AsyncStorage from '@react-native-async-storage/async-storage';

export default function App() {
  const [data, setData] = useState([]);
  const [loading, setLoading] = useState(true);
  
  // Load saved data on app start
  useEffect(() => {
    loadData();
  }, []);
  
  const loadData = async () => {
    try {
      const savedData = await AsyncStorage.getItem('myAppData');
      if (savedData) {
        setData(JSON.parse(savedData));
      }
    } catch (error) {
      console.error('Error loading data:', error);
    } finally {
      setLoading(false);
    }
  };
  
  const saveData = async (newData) => {
    try {
      await AsyncStorage.setItem('myAppData', JSON.stringify(newData));
      setData(newData);
    } catch (error) {
      console.error('Error saving data:', error);
    }
  };
  
  if (loading) {
    return (
      <View style={styles.centered}>
        <ActivityIndicator size="large" />
      </View>
    );
  }  
  return (
    <SafeAreaView style={styles.container}>
      <Text style={styles.title}>My App</Text>
      {/* Your app content here */}
    </SafeAreaView>
  );
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    backgroundColor: '#f5f5f5',
  },
  centered: {
    flex: 1,
    justifyContent: 'center',
    alignItems: 'center',
  },
  title: {
    fontSize: 24,
    fontWeight: 'bold',
    textAlign: 'center',
    marginVertical: 20,
  },
});
```

### API Fetch Template
```javascript
const fetchData = async () => {
  setLoading(true);
  try {
    const response = await fetch('https://api.example.com/data');
    if (!response.ok) {
      throw new Error('Network response was not ok');
    }
    const json = await response.json();
    setData(json);
    
    // Cache the data
    await AsyncStorage.setItem('cachedData', JSON.stringify(json));
  } catch (error) {
    console.error('Fetch error:', error);
    // Try to load cached data
    const cached = await AsyncStorage.getItem('cachedData');
    if (cached) {
      setData(JSON.parse(cached));
    }
  } finally {
    setLoading(false);
  }
};```

---

## Teacher Resources

### Project Monitoring
- Daily check-ins with each student
- Code review sessions
- Peer programming opportunities
- Troubleshooting support
- Progress tracking sheet

### Common Issues
1. **AsyncStorage not working**: Check imports and async/await
2. **API errors**: CORS issues in web, check API limits
3. **Navigation problems**: Ensure proper screen registration
4. **State not updating**: Check state immutability
5. **Styling issues**: Review flexbox properties

### Grading Timeline
- Week 1: Planning documents (10%)
- Week 2: Progress check (20%)
- Week 3: Final submission (50%)
- Presentation: (20%)

### Support Resources
- Office hours schedule
- Peer tutoring sign-up
- Stack Overflow guidelines
- Discord/Slack channel
- Code review checklist

---

## Student Tips for Success

### Planning Phase
✅ Start with wireframes/sketches
✅ List all features before coding
✅ Research APIs early
✅ Plan your data structure
✅ Create a development timeline

### Development Phase
✅ Test frequently in preview
✅ Commit to version control often
✅ Comment as you code
✅ Handle errors gracefully
✅ Ask for help when stuck > 30 min

### Presentation Phase
✅ Practice your demo
✅ Prepare for questions
✅ Have backup plan if demo fails
✅ Highlight unique features
✅ Be proud of your work!