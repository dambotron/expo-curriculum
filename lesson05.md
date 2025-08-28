# Lesson 5: State Management and User Input
**Duration:** 90 minutes (block schedule) or 2 x 45-minute periods
**Module:** React Native Fundamentals
**Prerequisites:** Lesson 4 (Components)

---

## Quick Reference Card

### useState Hook
```javascript
import React, { useState } from 'react';

// Basic state
const [value, setValue] = useState(initialValue);

// Examples
const [count, setCount] = useState(0);
const [name, setName] = useState('');
const [isVisible, setIsVisible] = useState(true);
const [items, setItems] = useState([]);
const [user, setUser] = useState({ name: '', age: 0 });

// Updating state
setValue(newValue);                    // Replace
setValue(prevValue => prevValue + 1);  // Based on previous
setItems([...items, newItem]);        // Add to array
setUser({ ...user, name: 'New' });    // Update object
```

### Input Components
```javascript
// TextInput
<TextInput
  value={text}
  onChangeText={setText}
  placeholder="Enter text"
  onSubmitEditing={handleSubmit}
  onFocus={() => console.log('Focused')}
  onBlur={() => console.log('Blurred')}
/>

// Button
<Button 
  title="Press Me"
  onPress={handlePress}
  disabled={isDisabled}
/>

// TouchableOpacity
<TouchableOpacity 
  onPress={handlePress}
  activeOpacity={0.7}
>
  <Text>Custom Button</Text>
</TouchableOpacity>

// Switch
<Switch
  value={isEnabled}
  onValueChange={setIsEnabled}
/>
```
### State Update Patterns
```javascript
// ❌ DON'T: Mutate state directly
state.count = 5;           // Wrong!
state.items.push(item);    // Wrong!

// ✅ DO: Create new state
setState(5);                        // Replace
setState(prev => prev + 1);        // Update based on previous
setItems([...items, item]);        // New array
setItems(items.filter(i => i.id !== id));  // Remove item
setUser({ ...user, name: 'New' }); // New object
```

---

## Learning Objectives
By the end of this lesson, students will be able to:
1. Understand and use the useState hook
2. Handle user input with TextInput and other input components  
3. Create interactive buttons with proper event handling
4. Update UI dynamically based on state changes
5. Implement form validation and error handling
6. Build a complete interactive application with state

---

## Materials Needed
- Computer with internet access
- Expo Snack account
- Previous lesson code for reference
- State diagram (provided)
- Engineering notebook

---

## Vocabulary
- **State**: Data that can change over time in your app
- **Hook**: Special React function that starts with "use"
- **useState**: Hook for adding state to components
- **Controlled Component**: Input controlled by React state
- **Event Handler**: Function that runs when user interacts
- **Re-render**: Component updates when state changes
- **Immutability**: Not changing existing data, creating new instead
- **Callback**: Function passed to handle events
- **Side Effect**: Operations outside of rendering
- **State Lifting**: Moving state to parent component
---

## Setup Instructions for This Lesson

### Creating Your Lesson 5 Project

1. **Open Expo Snack**
   - Go to https://snack.expo.dev/
   - Sign in to your account

2. **Create New Snack**
   - Click "New Snack" button
   - Name it: "Lesson5-State-UserInput"

3. **Initial Setup Test**
   ```javascript
   import React, { useState } from 'react';
   import { 
     View, 
     Text, 
     StyleSheet, 
     SafeAreaView,
     TouchableOpacity 
   } from 'react-native';

   export default function App() {
     // Your first state variable!
     const [count, setCount] = useState(0);
     
     return (
       <SafeAreaView style={styles.container}>
         <Text style={styles.title}>State Management</Text>
         <Text style={styles.count}>{count}</Text>
         <TouchableOpacity 
           style={styles.button}
           onPress={() => setCount(count + 1)}
         >
           <Text style={styles.buttonText}>Increase Count</Text>
         </TouchableOpacity>
       </SafeAreaView>
     );
   }
   
   const styles = StyleSheet.create({
     container: {
       flex: 1,
       backgroundColor: '#f0f3f7',
       alignItems: 'center',
       justifyContent: 'center',
     },
     title: {
       fontSize: 28,
       fontWeight: 'bold',
       marginBottom: 20,
     },     count: {
       fontSize: 48,
       fontWeight: 'bold',
       marginBottom: 20,
     },
     button: {
       backgroundColor: '#3498db',
       paddingHorizontal: 30,
       paddingVertical: 15,
       borderRadius: 8,
     },
     buttonText: {
       color: 'white',
       fontSize: 18,
       fontWeight: 'bold',
     },
   });
   ```

4. **Test Your Setup**
   - Save (Ctrl/Cmd + S)
   - Click the button
   - See count increase!

---

## Lesson Structure

### 1. Introduction and Hook (10 minutes)

#### Opening Activity
"Open any app on your phone. Click something. Notice how it changes? The heart fills when you like something. The checkbox checks. The form submits. How does the app remember what you've done?"

#### State vs Props Comparison
| Props | State |
|-------|-------|
| Passed from parent | Defined in component |
| Read-only | Can be changed |
| Like function parameters | Like function variables |
| External data | Internal data |
| Don't change over time | Changes trigger re-render |

#### Why State Matters
1. **Interactivity**: Apps respond to user actions
2. **Dynamic UI**: Show different content based on conditions
3. **Data Management**: Track user input and choices
4. **User Experience**: Remember user preferences
5. **Real-time Updates**: Show live changes
#### Real-World State Examples
- **Instagram**: Like count, follow status, comments
- **Amazon**: Shopping cart items, quantity, filters
- **Spotify**: Play/pause, current song, volume
- **Forms**: Input values, validation errors, submit status

---

### 2. Understanding useState Hook (15 minutes)

#### Your First State Variable

**Live Coding Demo - Type along:**

```javascript
import React, { useState } from 'react';
import { View, Text, TouchableOpacity, StyleSheet } from 'react-native';

export default function App() {
  // ANATOMY OF useState
  // const [stateName, setStateName] = useState(initialValue);
  //        ↑ current    ↑ updater              ↑ starting
  //          value       function                value
  
  // Different types of state
  const [count, setCount] = useState(0);           // Number
  const [message, setMessage] = useState('Hello'); // String
  const [isVisible, setIsVisible] = useState(true); // Boolean
  const [items, setItems] = useState([]);          // Array
  const [user, setUser] = useState({               // Object
    name: '',
    email: ''
  });
  
  // Using state in JSX
  return (
    <View style={styles.container}>
      <Text style={styles.title}>State Examples</Text>
      
      {/* Display state values */}
      <Text>Count: {count}</Text>
      <Text>Message: {message}</Text>
      <Text>Visible: {isVisible ? 'Yes' : 'No'}</Text>
      <Text>Items: {items.length}</Text>
      <Text>User: {user.name || 'No name'}</Text>
      
      {/* Update state with buttons */}
      <TouchableOpacity 
        style={styles.button}
        onPress={() => setCount(count + 1)}
      >
        <Text style={styles.buttonText}>Increase Count</Text>
      </TouchableOpacity>      
      <TouchableOpacity 
        style={styles.button}
        onPress={() => setMessage('Goodbye')}
      >
        <Text style={styles.buttonText}>Change Message</Text>
      </TouchableOpacity>
      
      <TouchableOpacity 
        style={styles.button}
        onPress={() => setIsVisible(!isVisible)}
      >
        <Text style={styles.buttonText}>Toggle Visibility</Text>
      </TouchableOpacity>
      
      <TouchableOpacity 
        style={styles.button}
        onPress={() => setItems([...items, 'New Item'])}
      >
        <Text style={styles.buttonText}>Add Item</Text>
      </TouchableOpacity>
    </View>
  );
}
```

#### State Update Rules

```javascript
// RULE 1: Never mutate state directly
// ❌ Wrong
count = count + 1;           // Don't do this!
items.push('new item');      // Don't do this!
user.name = 'New Name';      // Don't do this!

// ✅ Correct
setCount(count + 1);                    // Replace number
setItems([...items, 'new item']);       // New array
setUser({ ...user, name: 'New Name' }); // New object

// RULE 2: State updates are asynchronous
setCount(count + 1);
console.log(count); // Still shows old value!

// RULE 3: Use function form for updates based on previous state
// ❌ Risky (multiple rapid clicks might miss updates)
setCount(count + 1);

// ✅ Safe (always uses latest state)
setCount(prevCount => prevCount + 1);

// RULE 4: State updates trigger re-renders
// Every setState causes component to re-render with new values
```
---

### 3. User Input with TextInput (20 minutes)

#### Controlled TextInput Component

```javascript
import React, { useState } from 'react';
import { 
  View, 
  Text, 
  TextInput,
  TouchableOpacity,
  StyleSheet,
  SafeAreaView,
  KeyboardAvoidingView,
  Platform
} from 'react-native';

export default function App() {
  // State for different input types
  const [username, setUsername] = useState('');
  const [email, setEmail] = useState('');
  const [password, setPassword] = useState('');
  const [bio, setBio] = useState('');
  const [age, setAge] = useState('');
  
  // State for form status
  const [errors, setErrors] = useState({});
  const [submitted, setSubmitted] = useState(false);
  
  // Validation function
  const validateForm = () => {
    const newErrors = {};
    
    if (username.length < 3) {
      newErrors.username = 'Username must be at least 3 characters';
    }
    
    if (!email.includes('@')) {
      newErrors.email = 'Please enter a valid email';
    }
    
    if (password.length < 6) {
      newErrors.password = 'Password must be at least 6 characters';
    }
    
    if (age && (isNaN(age) || age < 13 || age > 120)) {
      newErrors.age = 'Please enter a valid age (13-120)';
    }
    
    setErrors(newErrors);
    return Object.keys(newErrors).length === 0;
  };  
  // Handle form submission
  const handleSubmit = () => {
    if (validateForm()) {
      setSubmitted(true);
      console.log('Form submitted:', { username, email, password, bio, age });
    }
  };
  
  // Reset form
  const handleReset = () => {
    setUsername('');
    setEmail('');
    setPassword('');
    setBio('');
    setAge('');
    setErrors({});
    setSubmitted(false);
  };
  
  return (
    <SafeAreaView style={styles.container}>
      <KeyboardAvoidingView 
        behavior={Platform.OS === 'ios' ? 'padding' : 'height'}
        style={styles.keyboardView}
      >
        <Text style={styles.title}>User Registration</Text>
        
        {/* Username Input */}
        <View style={styles.inputContainer}>
          <Text style={styles.label}>Username</Text>
          <TextInput
            style={[
              styles.input,
              errors.username && styles.inputError
            ]}
            value={username}
            onChangeText={setUsername}
            placeholder="Enter username"
            autoCapitalize="none"
            autoCorrect={false}
          />
          {errors.username && (
            <Text style={styles.errorText}>{errors.username}</Text>
          )}
        </View>
        
        {/* Email Input */}
        <View style={styles.inputContainer}>
          <Text style={styles.label}>Email</Text>
          <TextInput
            style={[
              styles.input,
              errors.email && styles.inputError
            ]}
            value={email}
            onChangeText={setEmail}
            placeholder="email@example.com"
            keyboardType="email-address"
            autoCapitalize="none"
            autoCorrect={false}
          />
          {errors.email && (
            <Text style={styles.errorText}>{errors.email}</Text>
          )}
        </View>        
        {/* Password Input */}
        <View style={styles.inputContainer}>
          <Text style={styles.label}>Password</Text>
          <TextInput
            style={[
              styles.input,
              errors.password && styles.inputError
            ]}
            value={password}
            onChangeText={setPassword}
            placeholder="Enter password"
            secureTextEntry={true}
            autoCapitalize="none"
          />
          {errors.password && (
            <Text style={styles.errorText}>{errors.password}</Text>
          )}
        </View>
        
        {/* Age Input */}
        <View style={styles.inputContainer}>
          <Text style={styles.label}>Age (optional)</Text>
          <TextInput
            style={[
              styles.input,
              errors.age && styles.inputError
            ]}
            value={age}
            onChangeText={setAge}
            placeholder="Enter your age"
            keyboardType="numeric"
            maxLength={3}
          />
          {errors.age && (
            <Text style={styles.errorText}>{errors.age}</Text>
          )}
        </View>
        
        {/* Bio Input */}
        <View style={styles.inputContainer}>
          <Text style={styles.label}>Bio</Text>
          <TextInput
            style={[
              styles.input,
              styles.textArea
            ]}
            value={bio}
            onChangeText={setBio}
            placeholder="Tell us about yourself..."
            multiline={true}
            numberOfLines={4}
            maxLength={200}
          />
          <Text style={styles.charCount}>{bio.length}/200</Text>
        </View>        
        {/* Buttons */}
        <View style={styles.buttonContainer}>
          <TouchableOpacity 
            style={styles.submitButton}
            onPress={handleSubmit}
          >
            <Text style={styles.submitButtonText}>Submit</Text>
          </TouchableOpacity>
          
          <TouchableOpacity 
            style={styles.resetButton}
            onPress={handleReset}
          >
            <Text style={styles.resetButtonText}>Reset</Text>
          </TouchableOpacity>
        </View>
        
        {/* Success Message */}
        {submitted && (
          <View style={styles.successContainer}>
            <Text style={styles.successText}>✅ Form submitted successfully!</Text>
          </View>
        )}
      </KeyboardAvoidingView>
    </SafeAreaView>
  );
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    backgroundColor: '#f0f3f7',
  },
  keyboardView: {
    flex: 1,
    padding: 20,
  },
  title: {
    fontSize: 28,
    fontWeight: 'bold',
    textAlign: 'center',
    marginBottom: 30,
    color: '#2c3e50',
  },
  inputContainer: {
    marginBottom: 20,
  },
  label: {
    fontSize: 16,
    fontWeight: '600',
    color: '#34495e',
    marginBottom: 8,
  },  input: {
    backgroundColor: 'white',
    borderWidth: 1,
    borderColor: '#ddd',
    borderRadius: 8,
    padding: 12,
    fontSize: 16,
  },
  inputError: {
    borderColor: '#e74c3c',
  },
  textArea: {
    height: 100,
    textAlignVertical: 'top',
  },
  errorText: {
    color: '#e74c3c',
    fontSize: 14,
    marginTop: 5,
  },
  charCount: {
    textAlign: 'right',
    color: '#7f8c8d',
    fontSize: 12,
    marginTop: 5,
  },
  buttonContainer: {
    flexDirection: 'row',
    justifyContent: 'space-between',
    marginTop: 20,
  },
  submitButton: {
    flex: 1,
    backgroundColor: '#27ae60',
    padding: 15,
    borderRadius: 8,
    marginRight: 10,
  },
  submitButtonText: {
    color: 'white',
    textAlign: 'center',
    fontSize: 18,
    fontWeight: 'bold',
  },
  resetButton: {
    flex: 1,
    backgroundColor: '#95a5a6',
    padding: 15,
    borderRadius: 8,
    marginLeft: 10,
  },
  resetButtonText: {
    color: 'white',
    textAlign: 'center',
    fontSize: 18,
    fontWeight: 'bold',
  },  successContainer: {
    backgroundColor: '#d4edda',
    padding: 15,
    borderRadius: 8,
    marginTop: 20,
  },
  successText: {
    color: '#155724',
    textAlign: 'center',
    fontSize: 16,
  },
});
```

#### TextInput Properties Reference

```javascript
<TextInput
  // Value and change handler
  value={text}
  onChangeText={setText}
  
  // Placeholder
  placeholder="Enter text here"
  placeholderTextColor="#999"
  
  // Keyboard types
  keyboardType="default"        // Normal keyboard
  keyboardType="numeric"        // Numbers only
  keyboardType="email-address"  // Email keyboard
  keyboardType="phone-pad"      // Phone number pad
  
  // Text input options
  autoCapitalize="none"         // none, sentences, words, characters
  autoCorrect={false}           // Auto-correction
  autoFocus={true}              // Focus on mount
  secureTextEntry={true}        // Password field
  
  // Multiline
  multiline={true}              // Allow multiple lines
  numberOfLines={4}             // Initial height
  
  // Limits
  maxLength={100}               // Maximum characters
  editable={true}               // Can be edited
  
  // Events
  onFocus={() => {}}            // When focused
  onBlur={() => {}}             // When unfocused
  onSubmitEditing={() => {}}    // When submit button pressed
/>
```
---

### 4. Interactive Components (15 minutes)

#### Building Interactive UI Elements

```javascript
import React, { useState } from 'react';
import {
  View,
  Text,
  Switch,
  StyleSheet,
  ScrollView,
  TouchableOpacity,
  SafeAreaView
} from 'react-native';

export default function App() {
  // Toggle states
  const [isDarkMode, setIsDarkMode] = useState(false);
  const [notifications, setNotifications] = useState(true);
  const [autoSave, setAutoSave] = useState(false);
  
  // Selection states
  const [selectedColor, setSelectedColor] = useState('blue');
  const [selectedSize, setSelectedSize] = useState('medium');
  const [selectedTags, setSelectedTags] = useState([]);
  
  // Counter state
  const [quantity, setQuantity] = useState(1);
  
  // Handle tag selection
  const toggleTag = (tag) => {
    if (selectedTags.includes(tag)) {
      setSelectedTags(selectedTags.filter(t => t !== tag));
    } else {
      setSelectedTags([...selectedTags, tag]);
    }
  };
  
  const colors = ['red', 'blue', 'green', 'purple', 'orange'];
  const sizes = ['small', 'medium', 'large', 'x-large'];
  const tags = ['React', 'JavaScript', 'Mobile', 'Design', 'Backend'];
  
  return (
    <SafeAreaView style={[
      styles.container,
      isDarkMode && styles.darkContainer
    ]}>
      <ScrollView contentContainerStyle={styles.content}>
        <Text style={[
          styles.title,
          isDarkMode && styles.darkText
        ]}>
          Interactive Settings
        </Text>        
        {/* Switch Components */}
        <View style={styles.section}>
          <Text style={[styles.sectionTitle, isDarkMode && styles.darkText]}>
            Preferences
          </Text>
          
          <View style={styles.switchRow}>
            <Text style={[styles.switchLabel, isDarkMode && styles.darkText]}>
              Dark Mode
            </Text>
            <Switch
              value={isDarkMode}
              onValueChange={setIsDarkMode}
              trackColor={{ false: '#767577', true: '#81b0ff' }}
              thumbColor={isDarkMode ? '#f5dd4b' : '#f4f3f4'}
            />
          </View>
          
          <View style={styles.switchRow}>
            <Text style={[styles.switchLabel, isDarkMode && styles.darkText]}>
              Notifications
            </Text>
            <Switch
              value={notifications}
              onValueChange={setNotifications}
              trackColor={{ false: '#767577', true: '#81b0ff' }}
            />
          </View>
          
          <View style={styles.switchRow}>
            <Text style={[styles.switchLabel, isDarkMode && styles.darkText]}>
              Auto-save
            </Text>
            <Switch
              value={autoSave}
              onValueChange={setAutoSave}
              trackColor={{ false: '#767577', true: '#81b0ff' }}
            />
          </View>
        </View>
        
        {/* Color Selection */}
        <View style={styles.section}>
          <Text style={[styles.sectionTitle, isDarkMode && styles.darkText]}>
            Select Color
          </Text>
          <View style={styles.colorContainer}>
            {colors.map(color => (
              <TouchableOpacity
                key={color}
                style={[
                  styles.colorButton,
                  { backgroundColor: color },
                  selectedColor === color && styles.selectedColor
                ]}
                onPress={() => setSelectedColor(color)}
              />
            ))}
          </View>
          <Text style={[styles.selectedText, isDarkMode && styles.darkText]}>
            Selected: {selectedColor}
          </Text>
        </View>        
        {/* Size Selection */}
        <View style={styles.section}>
          <Text style={[styles.sectionTitle, isDarkMode && styles.darkText]}>
            Select Size
          </Text>
          <View style={styles.sizeContainer}>
            {sizes.map(size => (
              <TouchableOpacity
                key={size}
                style={[
                  styles.sizeButton,
                  selectedSize === size && styles.selectedSize
                ]}
                onPress={() => setSelectedSize(size)}
              >
                <Text style={[
                  styles.sizeText,
                  selectedSize === size && styles.selectedSizeText
                ]}>
                  {size.toUpperCase()}
                </Text>
              </TouchableOpacity>
            ))}
          </View>
        </View>
        
        {/* Tag Selection (Multiple) */}
        <View style={styles.section}>
          <Text style={[styles.sectionTitle, isDarkMode && styles.darkText]}>
            Select Tags
          </Text>
          <View style={styles.tagContainer}>
            {tags.map(tag => (
              <TouchableOpacity
                key={tag}
                style={[
                  styles.tagButton,
                  selectedTags.includes(tag) && styles.selectedTag
                ]}
                onPress={() => toggleTag(tag)}
              >
                <Text style={[
                  styles.tagText,
                  selectedTags.includes(tag) && styles.selectedTagText
                ]}>
                  {tag}
                </Text>
              </TouchableOpacity>
            ))}
          </View>
          <Text style={[styles.selectedText, isDarkMode && styles.darkText]}>
            Selected: {selectedTags.join(', ') || 'None'}
          </Text>
        </View>        
        {/* Summary */}
        <View style={[styles.summaryContainer, isDarkMode && styles.darkSummary]}>
          <Text style={[styles.summaryTitle, isDarkMode && styles.darkText]}>
            Current Settings
          </Text>
          <Text style={[styles.summaryText, isDarkMode && styles.darkText]}>
            Theme: {isDarkMode ? 'Dark' : 'Light'}
          </Text>
          <Text style={[styles.summaryText, isDarkMode && styles.darkText]}>
            Notifications: {notifications ? 'On' : 'Off'}
          </Text>
          <Text style={[styles.summaryText, isDarkMode && styles.darkText]}>
            Auto-save: {autoSave ? 'On' : 'Off'}
          </Text>
          <Text style={[styles.summaryText, isDarkMode && styles.darkText]}>
            Color: {selectedColor}
          </Text>
          <Text style={[styles.summaryText, isDarkMode && styles.darkText]}>
            Size: {selectedSize}
          </Text>
          <Text style={[styles.summaryText, isDarkMode && styles.darkText]}>
            Quantity: {quantity}
          </Text>
          <Text style={[styles.summaryText, isDarkMode && styles.darkText]}>
            Tags: {selectedTags.length} selected
          </Text>
        </View>
      </ScrollView>
    </SafeAreaView>
  );
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    backgroundColor: '#f0f3f7',
  },
  darkContainer: {
    backgroundColor: '#1a1a1a',
  },
  content: {
    padding: 20,
  },
  title: {
    fontSize: 28,
    fontWeight: 'bold',
    textAlign: 'center',
    marginBottom: 30,
    color: '#2c3e50',
  },
  darkText: {
    color: '#ffffff',
  },  section: {
    marginBottom: 30,
  },
  sectionTitle: {
    fontSize: 20,
    fontWeight: 'bold',
    marginBottom: 15,
    color: '#34495e',
  },
  switchRow: {
    flexDirection: 'row',
    justifyContent: 'space-between',
    alignItems: 'center',
    paddingVertical: 10,
    borderBottomWidth: 1,
    borderBottomColor: '#ecf0f1',
  },
  switchLabel: {
    fontSize: 16,
    color: '#2c3e50',
  },
  colorContainer: {
    flexDirection: 'row',
    justifyContent: 'space-around',
  },
  colorButton: {
    width: 50,
    height: 50,
    borderRadius: 25,
    margin: 5,
  },
  selectedColor: {
    borderWidth: 3,
    borderColor: '#2c3e50',
  },
  sizeContainer: {
    flexDirection: 'row',
    flexWrap: 'wrap',
  },
  sizeButton: {
    paddingHorizontal: 20,
    paddingVertical: 10,
    borderWidth: 2,
    borderColor: '#bdc3c7',
    borderRadius: 8,
    margin: 5,
  },
  selectedSize: {
    backgroundColor: '#3498db',
    borderColor: '#3498db',
  },
  sizeText: {
    fontSize: 14,
    color: '#2c3e50',
  },
  selectedSizeText: {
    color: 'white',
  },  tagContainer: {
    flexDirection: 'row',
    flexWrap: 'wrap',
  },
  tagButton: {
    paddingHorizontal: 15,
    paddingVertical: 8,
    backgroundColor: '#ecf0f1',
    borderRadius: 20,
    margin: 5,
  },
  selectedTag: {
    backgroundColor: '#27ae60',
  },
  tagText: {
    fontSize: 14,
    color: '#2c3e50',
  },
  selectedTagText: {
    color: 'white',
  },
  selectedText: {
    marginTop: 10,
    fontSize: 14,
    color: '#7f8c8d',
  },
  counterContainer: {
    flexDirection: 'row',
    alignItems: 'center',
    justifyContent: 'center',
  },
  counterButton: {
    width: 50,
    height: 50,
    backgroundColor: '#3498db',
    borderRadius: 25,
    justifyContent: 'center',
    alignItems: 'center',
  },
  counterButtonText: {
    fontSize: 24,
    color: 'white',
    fontWeight: 'bold',
  },
  counterValue: {
    fontSize: 32,
    fontWeight: 'bold',
    marginHorizontal: 30,
    color: '#2c3e50',
  },
  summaryContainer: {
    backgroundColor: 'white',
    padding: 20,
    borderRadius: 10,
    marginTop: 20,
  },
  darkSummary: {
    backgroundColor: '#2c2c2c',
  },  summaryTitle: {
    fontSize: 18,
    fontWeight: 'bold',
    marginBottom: 10,
    color: '#2c3e50',
  },
  summaryText: {
    fontSize: 14,
    color: '#34495e',
    marginVertical: 2,
  },
});
```

---

### 5. Hands-On Project: Complete Todo App (25 minutes)

#### Build a Fully Functional Todo List

```javascript
import React, { useState } from 'react';
import {
  View,
  Text,
  TextInput,
  TouchableOpacity,
  FlatList,
  StyleSheet,
  SafeAreaView,
  KeyboardAvoidingView,
  Platform,
  Alert
} from 'react-native';

export default function App() {
  // State for todos
  const [todos, setTodos] = useState([
    { id: '1', text: 'Learn React Native', completed: false },
    { id: '2', text: 'Build a Todo App', completed: false },
    { id: '3', text: 'Practice State Management', completed: true }
  ]);
  
  // State for input
  const [inputText, setInputText] = useState('');
  const [editingId, setEditingId] = useState(null);
  
  // State for filter
  const [filter, setFilter] = useState('all'); // all, active, completed
  
  // Add or update todo
  const handleSubmit = () => {
    if (inputText.trim() === '') {
      Alert.alert('Error', 'Please enter a todo item');
      return;
    }    
    if (editingId) {
      // Update existing todo
      setTodos(todos.map(todo => 
        todo.id === editingId 
          ? { ...todo, text: inputText }
          : todo
      ));
      setEditingId(null);
    } else {
      // Add new todo
      const newTodo = {
        id: Date.now().toString(),
        text: inputText,
        completed: false
      };
      setTodos([newTodo, ...todos]);
    }
    
    setInputText('');
  };
  
  // Toggle todo completion
  const toggleTodo = (id) => {
    setTodos(todos.map(todo =>
      todo.id === id
        ? { ...todo, completed: !todo.completed }
        : todo
    ));
  };
  
  // Delete todo
  const deleteTodo = (id) => {
    Alert.alert(
      'Delete Todo',
      'Are you sure you want to delete this item?',
      [
        { text: 'Cancel', style: 'cancel' },
        { 
          text: 'Delete', 
          style: 'destructive',
          onPress: () => setTodos(todos.filter(todo => todo.id !== id))
        }
      ]
    );
  };
  
  // Edit todo
  const editTodo = (todo) => {
    setInputText(todo.text);
    setEditingId(todo.id);
  };
  
  // Clear completed todos
  const clearCompleted = () => {
    setTodos(todos.filter(todo => !todo.completed));
  };  
  // Get filtered todos
  const getFilteredTodos = () => {
    switch (filter) {
      case 'active':
        return todos.filter(todo => !todo.completed);
      case 'completed':
        return todos.filter(todo => todo.completed);
      default:
        return todos;
    }
  };
  
  // Get statistics
  const stats = {
    total: todos.length,
    active: todos.filter(todo => !todo.completed).length,
    completed: todos.filter(todo => todo.completed).length
  };
  
  // Render todo item
  const renderTodo = ({ item }) => (
    <View style={styles.todoItem}>
      <TouchableOpacity 
        style={styles.todoLeft}
        onPress={() => toggleTodo(item.id)}
      >
        <View style={[
          styles.checkbox,
          item.completed && styles.checkboxCompleted
        ]}>
          {item.completed && <Text style={styles.checkmark}>✓</Text>}
        </View>
        <Text style={[
          styles.todoText,
          item.completed && styles.todoTextCompleted
        ]}>
          {item.text}
        </Text>
      </TouchableOpacity>
      
      <View style={styles.todoActions}>
        <TouchableOpacity 
          onPress={() => editTodo(item)}
          style={styles.actionButton}
        >
          <Text style={styles.editButton}>✏️</Text>
        </TouchableOpacity>
        
        <TouchableOpacity 
          onPress={() => deleteTodo(item.id)}
          style={styles.actionButton}
        >
          <Text style={styles.deleteButton}>🗑️</Text>
        </TouchableOpacity>
      </View>
    </View>
  );  
  return (
    <SafeAreaView style={styles.container}>
      <KeyboardAvoidingView 
        behavior={Platform.OS === 'ios' ? 'padding' : 'height'}
        style={styles.keyboardView}
      >
        {/* Header */}
        <View style={styles.header}>
          <Text style={styles.title}>✅ Todo List</Text>
          <View style={styles.stats}>
            <Text style={styles.statText}>Total: {stats.total}</Text>
            <Text style={styles.statText}>Active: {stats.active}</Text>
            <Text style={styles.statText}>Done: {stats.completed}</Text>
          </View>
        </View>
        
        {/* Input Section */}
        <View style={styles.inputSection}>
          <TextInput
            style={styles.input}
            value={inputText}
            onChangeText={setInputText}
            placeholder={editingId ? "Edit todo..." : "Add a new todo..."}
            onSubmitEditing={handleSubmit}
            returnKeyType="done"
          />
          <TouchableOpacity 
            style={styles.addButton}
            onPress={handleSubmit}
          >
            <Text style={styles.addButtonText}>
              {editingId ? '✏️' : '+'}
            </Text>
          </TouchableOpacity>
        </View>
        
        {/* Filter Buttons */}
        <View style={styles.filterContainer}>
          {['all', 'active', 'completed'].map(filterType => (
            <TouchableOpacity
              key={filterType}
              style={[
                styles.filterButton,
                filter === filterType && styles.filterButtonActive
              ]}
              onPress={() => setFilter(filterType)}
            >
              <Text style={[
                styles.filterText,
                filter === filterType && styles.filterTextActive
              ]}>
                {filterType.charAt(0).toUpperCase() + filterType.slice(1)}
              </Text>
            </TouchableOpacity>
          ))}
        </View>        
        {/* Todo List */}
        <FlatList
          data={getFilteredTodos()}
          renderItem={renderTodo}
          keyExtractor={item => item.id}
          contentContainerStyle={styles.listContainer}
          ListEmptyComponent={
            <View style={styles.emptyContainer}>
              <Text style={styles.emptyText}>
                {filter === 'completed' 
                  ? 'No completed todos yet!'
                  : filter === 'active'
                  ? 'No active todos. Great job!'
                  : 'No todos yet. Add one above!'}
              </Text>
            </View>
          }
        />
        
        {/* Clear Completed Button */}
        {stats.completed > 0 && (
          <TouchableOpacity 
            style={styles.clearButton}
            onPress={clearCompleted}
          >
            <Text style={styles.clearButtonText}>
              Clear Completed ({stats.completed})
            </Text>
          </TouchableOpacity>
        )}
      </KeyboardAvoidingView>
    </SafeAreaView>
  );
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    backgroundColor: '#f0f3f7',
  },
  keyboardView: {
    flex: 1,
  },
  header: {
    backgroundColor: '#3498db',
    padding: 20,
    paddingTop: 40,
  },
  title: {
    fontSize: 32,
    fontWeight: 'bold',
    color: 'white',
    textAlign: 'center',
  },
  stats: {
    flexDirection: 'row',
    justifyContent: 'space-around',
    marginTop: 10,
  },  statText: {
    color: 'white',
    fontSize: 14,
  },
  inputSection: {
    flexDirection: 'row',
    padding: 15,
    backgroundColor: 'white',
    borderBottomWidth: 1,
    borderBottomColor: '#ecf0f1',
  },
  input: {
    flex: 1,
    fontSize: 16,
    padding: 10,
    backgroundColor: '#f8f9fa',
    borderRadius: 8,
    marginRight: 10,
  },
  addButton: {
    width: 50,
    height: 50,
    backgroundColor: '#27ae60',
    borderRadius: 25,
    justifyContent: 'center',
    alignItems: 'center',
  },
  addButtonText: {
    fontSize: 24,
    color: 'white',
    fontWeight: 'bold',
  },
  filterContainer: {
    flexDirection: 'row',
    padding: 10,
    backgroundColor: 'white',
    justifyContent: 'space-around',
  },
  filterButton: {
    paddingHorizontal: 20,
    paddingVertical: 8,
    borderRadius: 20,
    backgroundColor: '#ecf0f1',
  },
  filterButtonActive: {
    backgroundColor: '#3498db',
  },
  filterText: {
    fontSize: 14,
    color: '#2c3e50',
  },
  filterTextActive: {
    color: 'white',
    fontWeight: 'bold',
  },
  listContainer: {
    padding: 15,
  },  todoItem: {
    backgroundColor: 'white',
    padding: 15,
    borderRadius: 8,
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
  todoLeft: {
    flexDirection: 'row',
    alignItems: 'center',
    flex: 1,
  },
  checkbox: {
    width: 24,
    height: 24,
    borderWidth: 2,
    borderColor: '#bdc3c7',
    borderRadius: 4,
    marginRight: 12,
    justifyContent: 'center',
    alignItems: 'center',
  },
  checkboxCompleted: {
    backgroundColor: '#27ae60',
    borderColor: '#27ae60',
  },
  checkmark: {
    color: 'white',
    fontWeight: 'bold',
  },
  todoText: {
    fontSize: 16,
    color: '#2c3e50',
    flex: 1,
  },
  todoTextCompleted: {
    textDecorationLine: 'line-through',
    color: '#95a5a6',
  },
  todoActions: {
    flexDirection: 'row',
  },
  actionButton: {
    padding: 5,
    marginLeft: 10,
  },
  editButton: {
    fontSize: 20,
  },
  deleteButton: {
    fontSize: 20,
  },  emptyContainer: {
    padding: 50,
    alignItems: 'center',
  },
  emptyText: {
    fontSize: 16,
    color: '#7f8c8d',
    textAlign: 'center',
  },
  clearButton: {
    backgroundColor: '#e74c3c',
    padding: 15,
    margin: 15,
    borderRadius: 8,
    alignItems: 'center',
  },
  clearButtonText: {
    color: 'white',
    fontSize: 16,
    fontWeight: 'bold',
  },
});
```

---

### 6. State Management Best Practices (10 minutes)

#### Common Patterns and Anti-Patterns

```javascript
// ✅ GOOD: Functional state updates
setCount(prevCount => prevCount + 1);
setItems(prevItems => [...prevItems, newItem]);

// ❌ BAD: Direct mutations
count++;  // Never modify state directly
items.push(newItem);  // This won't trigger re-render

// ✅ GOOD: Separate state variables for unrelated data
const [username, setUsername] = useState('');
const [email, setEmail] = useState('');
const [age, setAge] = useState('');

// ❌ BAD: One huge state object (unless related)
const [formData, setFormData] = useState({
  username: '',
  email: '',
  age: '',
  // ... 20 more fields
});

// ✅ GOOD: Derived state (calculate from existing state)
const todoCount = todos.length;
const completedCount = todos.filter(t => t.completed).length;
const percentage = (completedCount / todoCount) * 100;
// ❌ BAD: Redundant state
const [todos, setTodos] = useState([]);
const [todoCount, setTodoCount] = useState(0);  // Redundant!

// ✅ GOOD: Conditional rendering based on state
{isLoading ? <LoadingSpinner /> : <Content />}
{error && <ErrorMessage message={error} />}
{items.length === 0 && <EmptyState />}

// ✅ GOOD: Form state management
const [form, setForm] = useState({
  name: '',
  email: '',
  message: ''
});

const updateField = (field, value) => {
  setForm(prev => ({
    ...prev,
    [field]: value
  }));
};

// Usage
<TextInput
  value={form.name}
  onChangeText={(text) => updateField('name', text)}
/>
```

#### State Lifting Pattern

```javascript
// When multiple components need same state, lift it to parent

// Parent Component
const Parent = () => {
  const [sharedData, setSharedData] = useState('');
  
  return (
    <>
      <ChildA data={sharedData} />
      <ChildB onUpdate={setSharedData} />
    </>
  );
};

// Child A (reads state)
const ChildA = ({ data }) => (
  <Text>{data}</Text>
);

// Child B (updates state)
const ChildB = ({ onUpdate }) => (
  <TextInput onChangeText={onUpdate} />
);
```
---

### 7. Practice Challenges (15 minutes)

#### Challenge 1: Password Strength Indicator
Create a password input with real-time strength indicator:

```javascript
const PasswordInput = () => {
  const [password, setPassword] = useState('');
  
  const getStrength = (pass) => {
    if (pass.length < 6) return { level: 'Weak', color: '#e74c3c' };
    if (pass.length < 10) return { level: 'Medium', color: '#f39c12' };
    if (pass.length >= 10 && /[A-Z]/.test(pass) && /[0-9]/.test(pass)) {
      return { level: 'Strong', color: '#27ae60' };
    }
    return { level: 'Good', color: '#3498db' };
  };
  
  const strength = getStrength(password);
  
  return (
    <View>
      <TextInput
        value={password}
        onChangeText={setPassword}
        secureTextEntry
        placeholder="Enter password"
      />
      <View style={{ backgroundColor: strength.color, padding: 10 }}>
        <Text style={{ color: 'white' }}>{strength.level}</Text>
      </View>
    </View>
  );
};
```

#### Challenge 2: Counter with History
Create a counter that tracks all previous values:

```javascript
const CounterWithHistory = () => {
  const [count, setCount] = useState(0);
  const [history, setHistory] = useState([0]);
  
  const updateCount = (newCount) => {
    setCount(newCount);
    setHistory([...history, newCount]);
  };
  
  return (
    <View>
      <Text>Current: {count}</Text>
      <Button title="+" onPress={() => updateCount(count + 1)} />
      <Button title="-" onPress={() => updateCount(count - 1)} />
      <Text>History: {history.join(' → ')}</Text>
    </View>
  );
};
```
#### Challenge 3: Search Filter
Create a searchable list of items:

```javascript
const SearchableList = () => {
  const [items] = useState([
    'Apple', 'Banana', 'Orange', 'Grape', 'Strawberry',
    'Mango', 'Pineapple', 'Watermelon', 'Kiwi', 'Peach'
  ]);
  const [search, setSearch] = useState('');
  
  const filteredItems = items.filter(item =>
    item.toLowerCase().includes(search.toLowerCase())
  );
  
  return (
    <View>
      <TextInput
        value={search}
        onChangeText={setSearch}
        placeholder="Search fruits..."
      />
      <FlatList
        data={filteredItems}
        keyExtractor={(item) => item}
        renderItem={({ item }) => (
          <Text style={{ padding: 10 }}>{item}</Text>
        )}
        ListEmptyComponent={
          <Text>No fruits found matching "{search}"</Text>
        }
      />
    </View>
  );
};
```

---

### 8. Wrap-up and Assessment (5 minutes)

#### Exit Ticket Questions
1. What's the difference between state and props?
2. How do you update state based on the previous value?
3. Why can't you modify state directly?
4. What happens when state changes?
5. When would you lift state up to a parent component?

#### Homework Assignment
Create a "Quiz App" with:

1. **Question Display**: Show one question at a time
2. **Answer Selection**: Multiple choice options
3. **Score Tracking**: Keep track of correct answers
4. **Progress Indicator**: Show question number
5. **Timer**: Optional countdown timer
6. **Results Screen**: Show final score and percentage
**Requirements:**
- Use useState for all state management
- Handle user input with TouchableOpacity
- Show different UI based on state (questions vs results)
- Validate answers and provide feedback
- Allow user to restart quiz

**Bonus Features:**
- Add difficulty levels
- Randomize question order
- Show correct answers after selection
- Add categories
- Implement a high score system

---

## Common Issues and Solutions

| Problem | Possible Cause | Solution |
|---------|---------------|----------|
| State not updating | Direct mutation | Use setState function, create new objects/arrays |
| TextInput not working | Missing value prop | Add value={state} and onChangeText={setState} |
| Infinite re-renders | setState in render | Move setState to event handlers |
| Old state in handler | Closure issue | Use functional updates: setState(prev => ...) |
| Input loses focus | Component recreated | Check key props and component structure |
| Keyboard covers input | No KeyboardAvoidingView | Wrap in KeyboardAvoidingView |
| State reset unexpectedly | Component unmounting | Check navigation or conditional rendering |

---

## Extension Activities

### Advanced State Patterns

```javascript
// useReducer preview (complex state logic)
const initialState = { count: 0, history: [] };

function reducer(state, action) {
  switch (action.type) {
    case 'increment':
      return {
        count: state.count + 1,
        history: [...state.history, state.count + 1]
      };
    case 'decrement':
      return {
        count: state.count - 1,
        history: [...state.history, state.count - 1]
      };
    case 'reset':
      return initialState;
    default:
      return state;
  }
}      <TextInput {...emailBind} placeholder="Email" />
      <Button title="Reset" onPress={() => { resetName(); resetEmail(); }} />
    </>
  );
};
```

### Local Storage with AsyncStorage (Preview)

```javascript
import AsyncStorage from '@react-native-async-storage/async-storage';

// Save state to device
const saveData = async (key, value) => {
  try {
    await AsyncStorage.setItem(key, JSON.stringify(value));
  } catch (error) {
    console.error('Error saving data:', error);
  }
};

// Load state from device
const loadData = async (key) => {
  try {
    const value = await AsyncStorage.getItem(key);
    return value ? JSON.parse(value) : null;
  } catch (error) {
    console.error('Error loading data:', error);
    return null;
  }
};

// Use with state
const [todos, setTodos] = useState([]);

// Save when todos change
useEffect(() => {
  saveData('todos', todos);
}, [todos]);

// Load on app start
useEffect(() => {
  loadData('todos').then(data => {
    if (data) setTodos(data);
  });
}, []);
```

---

## Assessment Rubric

| Criteria | Excellent (4) | Good (3) | Satisfactory (2) | Needs Improvement (1) |
|----------|--------------|-----------|------------------|---------------------|
| State Management | Expert use of useState | Good state handling | Basic state usage | Struggles with state |
| User Input | Complex forms with validation | Good input handling | Basic input works | Input issues |
| Event Handling | All events handled properly | Most events work | Basic events work | Event problems |
| UI Updates | Dynamic UI based on state | Good UI updates | Some UI updates | Static UI |
| Code Quality | Clean, organized code | Good organization | Some organization | Messy code |
---

## Differentiation

### For Advanced Students
- Implement complex form validation
- Create multi-step forms with progress
- Build a state management system
- Add animations to state changes
- Implement undo/redo functionality
- Create custom hooks

### For Struggling Students
- Start with single state variables
- Provide working examples to modify
- Use visual state diagrams
- Practice with simple counters first
- Pair programming with peers
- Break complex states into simple ones

---

## Teacher Notes

### Preparation Checklist
- [ ] Test all interactive examples
- [ ] Prepare state flow diagrams
- [ ] Create debugging exercises
- [ ] Set up starter templates
- [ ] Review form validation patterns

### Pacing Guide
- **First 45 minutes**: useState basics and input
- **Second 45 minutes**: Interactive components and Todo app

### Key Teaching Points
1. **State triggers re-renders**: Every setState causes update
2. **State is async**: Updates don't happen immediately
3. **Immutability matters**: Always create new objects/arrays
4. **Controlled components**: Input value tied to state
5. **Event handlers**: Where state updates happen

### Common Misconceptions
1. **State updates are instant**: No, they're batched
2. **Can modify state directly**: No, must use setState
3. **Need one big state object**: No, multiple states often better
4. **Props can be modified**: No, only state can change
5. **setState merges objects**: No, it replaces (unlike class components)

### Real-World Connections
- Form submissions on websites
- Shopping cart management
- Social media likes/comments
- Game scores and progress
- App settings and preferences
### Assessment Strategies
- Live coding exercises
- Debug broken state code
- State flow diagrams
- Peer code reviews
- Interactive component challenges

### Next Lesson Preview
Next class: Styling and Flexbox Layouts - Making your apps beautiful!

---

## Additional Resources

### State Management Best Practices

```javascript
// 1. Name state clearly
const [isLoading, setIsLoading] = useState(false);  // Not "loading"
const [hasError, setHasError] = useState(false);    // Not "error"

// 2. Group related state
const [user, setUser] = useState({
  name: '',
  email: '',
  avatar: ''
});

// 3. Avoid redundant state
// Bad: storing derived values
const [items, setItems] = useState([]);
const [itemCount, setItemCount] = useState(0);  // Redundant!

// Good: calculate when needed
const [items, setItems] = useState([]);
const itemCount = items.length;  // Calculated

// 4. Use meaningful update functions
const addItem = (item) => setItems([...items, item]);
const removeItem = (id) => setItems(items.filter(i => i.id !== id));
const updateItem = (id, updates) => setItems(
  items.map(i => i.id === id ? {...i, ...updates} : i)
);

// 5. Handle async operations
const [loading, setLoading] = useState(false);
const [data, setData] = useState(null);
const [error, setError] = useState(null);

const fetchData = async () => {
  setLoading(true);
  setError(null);
  try {
    const result = await api.getData();
    setData(result);
  } catch (err) {
    setError(err.message);
  } finally {
    setLoading(false);
  }
};
```

### Quick Reference State Patterns

```javascript
// Toggle boolean
const toggle = () => setState(!state);
const toggle = () => setState(prev => !prev);

// Increment counter
const increment = () => setCount(count + 1);
const increment = () => setCount(prev => prev + 1);

// Add to array
const add = (item) => setItems([...items, item]);
const add = (item) => setItems(prev => [...prev, item]);

// Remove from array
const remove = (id) => setItems(items.filter(i => i.id !== id));

// Update in array
const update = (id, data) => setItems(
  items.map(i => i.id === id ? {...i, ...data} : i)
);

// Update object
const update = (key, value) => setState({...state, [key]: value});
const update = (updates) => setState({...state, ...updates});
```

**Remember:** State is what makes your app come alive! Master state, and you can build any interactive experience! 🎯🚀