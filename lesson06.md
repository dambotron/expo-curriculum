# Lesson 6: Styling and Flexbox Layouts
**Duration:** 90 minutes (block schedule) or 2 x 45-minute periods
**Module:** React Native Fundamentals
**Prerequisites:** Lesson 5 (State Management)

---

## Quick Reference Card

### Flexbox Properties
```javascript
// Container Properties
flexDirection: 'row' | 'column' | 'row-reverse' | 'column-reverse'
justifyContent: 'flex-start' | 'flex-end' | 'center' | 'space-between' | 'space-around' | 'space-evenly'
alignItems: 'flex-start' | 'flex-end' | 'center' | 'stretch' | 'baseline'
flexWrap: 'wrap' | 'nowrap' | 'wrap-reverse'
alignContent: 'flex-start' | 'flex-end' | 'center' | 'stretch' | 'space-between' | 'space-around'

// Item Properties
flex: 1  // Take available space
alignSelf: 'auto' | 'flex-start' | 'flex-end' | 'center' | 'stretch' | 'baseline'
flexGrow: 0  // Growth factor
flexShrink: 1  // Shrink factor
flexBasis: 'auto' | number  // Initial main size
```

### Common Style Properties
```javascript
// Layout
width: 100 | '50%'
height: 100 | '50%'
margin: 10
marginTop, marginRight, marginBottom, marginLeft
padding: 10
paddingTop, paddingRight, paddingBottom, paddingLeft
position: 'absolute' | 'relative'
top, right, bottom, left
zIndex: 1

// Visual
backgroundColor: '#3498db' | 'rgba(52, 152, 219, 0.5)'
borderRadius: 10
borderWidth: 1
borderColor: '#ddd'
opacity: 0.5

// Shadows (iOS)
shadowColor: '#000'
shadowOffset: { width: 0, height: 2 }
shadowOpacity: 0.25
shadowRadius: 3.84

// Elevation (Android)
elevation: 5
```
### Text Styling
```javascript
fontSize: 16
fontWeight: 'normal' | 'bold' | '100' | '200' ... '900'
fontStyle: 'normal' | 'italic'
textAlign: 'auto' | 'left' | 'right' | 'center' | 'justify'
textDecorationLine: 'none' | 'underline' | 'line-through'
color: '#333' | 'rgb(51, 51, 51)'
lineHeight: 24
letterSpacing: 1
```

---

## Learning Objectives
By the end of this lesson, students will be able to:
1. Master Flexbox layout system in React Native
2. Create responsive and flexible layouts
3. Apply advanced styling techniques
4. Build complex UI layouts
5. Implement conditional and dynamic styling
6. Create professional-looking interfaces

---

## Materials Needed
- Computer with internet access
- Expo Snack account
- Previous lesson code for reference
- Flexbox visual guide (provided)
- Engineering notebook

---

## Vocabulary
- **Flexbox**: Flexible box layout model for arranging elements
- **Main Axis**: Primary axis defined by flexDirection
- **Cross Axis**: Perpendicular to main axis
- **Flex Container**: Parent element with display: flex
- **Flex Item**: Child elements of flex container
- **Justify Content**: Alignment along main axis
- **Align Items**: Alignment along cross axis
- **Responsive Design**: Adapts to different screen sizes
- **Elevation**: Android shadow property
- **Style Cascade**: How styles are combined and applied
---

## Setup Instructions for This Lesson

### Creating Your Lesson 6 Project

1. **Open Expo Snack**
   - Go to https://snack.expo.dev/
   - Sign in to your account

2. **Create New Snack**
   - Click "New Snack" button
   - Name it: "Lesson6-Styling-Flexbox"

3. **Initial Setup Test**
   ```javascript
   import React, { useState } from 'react';
   import { 
     View, 
     Text, 
     StyleSheet, 
     SafeAreaView,
     ScrollView 
   } from 'react-native';

   export default function App() {
     return (
       <SafeAreaView style={styles.container}>
         <ScrollView>
           <Text style={styles.title}>Flexbox & Styling Lab</Text>
           <View style={styles.flexDemo}>
             <View style={[styles.box, styles.box1]}>
               <Text style={styles.boxText}>1</Text>
             </View>
             <View style={[styles.box, styles.box2]}>
               <Text style={styles.boxText}>2</Text>
             </View>
             <View style={[styles.box, styles.box3]}>
               <Text style={styles.boxText}>3</Text>
             </View>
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
     title: {
       fontSize: 28,
       fontWeight: 'bold',
       textAlign: 'center',
       padding: 20,
     },     flexDemo: {
       flexDirection: 'row',
       justifyContent: 'space-around',
       padding: 20,
     },
     box: {
       width: 80,
       height: 80,
       justifyContent: 'center',
       alignItems: 'center',
       borderRadius: 10,
     },
     box1: {
       backgroundColor: '#e74c3c',
     },
     box2: {
       backgroundColor: '#3498db',
     },
     box3: {
       backgroundColor: '#2ecc71',
     },
     boxText: {
       color: 'white',
       fontSize: 24,
       fontWeight: 'bold',
     },
   });
   ```

4. **Test Your Setup**
   - Save (Ctrl/Cmd + S)
   - See three colored boxes in a row
   - Ready to learn Flexbox!

---

## Lesson Structure

### 1. Introduction and Hook (10 minutes)

#### Opening Activity
"Open Instagram, Twitter, or TikTok. Notice how content is arranged? Posts stack vertically, stories scroll horizontally, grids show photos. How do developers create these perfect layouts on every screen size?"

#### Why Layout Matters
1. **User Experience**: Good layout = easy to use
2. **Visual Hierarchy**: Guide user's attention
3. **Responsive Design**: Works on all devices
4. **Professional Look**: First impressions matter
5. **Accessibility**: Clear layout helps everyone
#### Real-World Layout Examples
- **Instagram**: Grid layout for profile, vertical feed
- **Twitter**: Cards with consistent spacing
- **Spotify**: Horizontal scrolling playlists
- **YouTube**: Responsive grid that adapts to screen size
- **WhatsApp**: Chat bubbles aligned left/right

---

### 2. Understanding Flexbox (20 minutes)

#### Flexbox Fundamentals

**Live Coding Demo - Type along:**

```javascript
import React from 'react';
import { View, Text, StyleSheet, ScrollView } from 'react-native';

export default function App() {
  return (
    <ScrollView style={styles.container}>
      <Text style={styles.sectionTitle}>1. Flex Direction</Text>
      
      {/* Row Direction (default is column) */}
      <View style={styles.demoContainer}>
        <Text style={styles.label}>Row:</Text>
        <View style={[styles.flexContainer, { flexDirection: 'row' }]}>
          <View style={[styles.item, styles.item1]}><Text>1</Text></View>
          <View style={[styles.item, styles.item2]}><Text>2</Text></View>
          <View style={[styles.item, styles.item3]}><Text>3</Text></View>
        </View>
      </View>
      
      {/* Column Direction */}
      <View style={styles.demoContainer}>
        <Text style={styles.label}>Column:</Text>
        <View style={[styles.flexContainer, { flexDirection: 'column' }]}>
          <View style={[styles.item, styles.item1]}><Text>1</Text></View>
          <View style={[styles.item, styles.item2]}><Text>2</Text></View>
          <View style={[styles.item, styles.item3]}><Text>3</Text></View>
        </View>
      </View>      
      <Text style={styles.sectionTitle}>2. Justify Content (Main Axis)</Text>
      
      {/* Different justifyContent values */}
      {['flex-start', 'flex-end', 'center', 'space-between', 'space-around', 'space-evenly'].map(value => (
        <View key={value} style={styles.demoContainer}>
          <Text style={styles.label}>{value}:</Text>
          <View style={[styles.flexContainer, { 
            flexDirection: 'row',
            justifyContent: value 
          }]}>
            <View style={[styles.item, styles.item1]}><Text>1</Text></View>
            <View style={[styles.item, styles.item2]}><Text>2</Text></View>
            <View style={[styles.item, styles.item3]}><Text>3</Text></View>
          </View>
        </View>
      ))}
      
      <Text style={styles.sectionTitle}>3. Align Items (Cross Axis)</Text>
      
      {/* Different alignItems values */}
      {['flex-start', 'flex-end', 'center', 'stretch'].map(value => (
        <View key={value} style={styles.demoContainer}>
          <Text style={styles.label}>{value}:</Text>
          <View style={[styles.flexContainer, { 
            flexDirection: 'row',
            alignItems: value,
            height: 100
          }]}>
            <View style={[styles.item, styles.item1, 
              value === 'stretch' && { height: 'auto' }
            ]}><Text>1</Text></View>
            <View style={[styles.item, styles.item2,
              value === 'stretch' && { height: 'auto' }
            ]}><Text>2</Text></View>
            <View style={[styles.item, styles.item3,
              value === 'stretch' && { height: 'auto' }
            ]}><Text>3</Text></View>
          </View>
        </View>
      ))}
      
      <Text style={styles.sectionTitle}>4. Flex Property</Text>
      
      {/* Flex property demo */}
      <View style={styles.demoContainer}>
        <Text style={styles.label}>flex: 1, 2, 1</Text>
        <View style={[styles.flexContainer, { flexDirection: 'row' }]}>
          <View style={[styles.item, styles.item1, { flex: 1 }]}><Text>1</Text></View>
          <View style={[styles.item, styles.item2, { flex: 2 }]}><Text>2</Text></View>
          <View style={[styles.item, styles.item3, { flex: 1 }]}><Text>3</Text></View>
        </View>
      </View>      
      <Text style={styles.sectionTitle}>5. Flex Wrap</Text>
      
      {/* Flex wrap demo */}
      <View style={styles.demoContainer}>
        <Text style={styles.label}>flexWrap: 'wrap'</Text>
        <View style={[styles.flexContainer, { 
          flexDirection: 'row',
          flexWrap: 'wrap'
        }]}>
          {[1,2,3,4,5,6,7,8].map(num => (
            <View key={num} style={[styles.item, { 
              width: 70,
              backgroundColor: `hsl(${num * 45}, 70%, 60%)` 
            }]}>
              <Text>{num}</Text>
            </View>
          ))}
        </View>
      </View>
    </ScrollView>
  );
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    backgroundColor: '#f5f5f5',
  },
  sectionTitle: {
    fontSize: 20,
    fontWeight: 'bold',
    padding: 15,
    backgroundColor: '#34495e',
    color: 'white',
    marginTop: 10,
  },
  demoContainer: {
    padding: 10,
    backgroundColor: 'white',
    marginVertical: 5,
  },
  label: {
    fontSize: 14,
    color: '#7f8c8d',
    marginBottom: 5,
  },
  flexContainer: {
    backgroundColor: '#ecf0f1',
    padding: 5,
    borderRadius: 5,
  },
  item: {
    width: 50,
    height: 50,
    justifyContent: 'center',
    alignItems: 'center',
    margin: 5,
    borderRadius: 5,
  },  item1: {
    backgroundColor: '#e74c3c',
  },
  item2: {
    backgroundColor: '#3498db',
  },
  item3: {
    backgroundColor: '#2ecc71',
  },
});
```

---

### 3. Common Layout Patterns (20 minutes)

#### Building Real-World Layouts

```javascript
import React from 'react';
import {
  View,
  Text,
  StyleSheet,
  ScrollView,
  Image,
  TouchableOpacity,
  SafeAreaView
} from 'react-native';

export default function App() {
  return (
    <SafeAreaView style={styles.container}>
      <ScrollView>
        {/* Pattern 1: Header-Body-Footer */}
        <View style={styles.appLayout}>
          <View style={styles.header}>
            <Text style={styles.headerText}>Header</Text>
          </View>
          <View style={styles.body}>
            <Text style={styles.bodyText}>Body Content</Text>
          </View>
          <View style={styles.footer}>
            <Text style={styles.footerText}>Footer</Text>
          </View>
        </View>
        
        {/* Pattern 2: Card Layout */}
        <View style={styles.card}>
          <Image 
            source={{ uri: 'https://picsum.photos/300/200' }}
            style={styles.cardImage}
          />
          <View style={styles.cardContent}>
            <Text style={styles.cardTitle}>Card Title</Text>
            <Text style={styles.cardDescription}>
              This is a description of the card content.
            </Text>
            <TouchableOpacity style={styles.cardButton}>
              <Text style={styles.cardButtonText}>Action</Text>
            </TouchableOpacity>
          </View>
        </View>        
        {/* Pattern 3: Two Column Layout */}
        <View style={styles.twoColumn}>
          <View style={styles.leftColumn}>
            <Text style={styles.columnText}>Left Column</Text>
          </View>
          <View style={styles.rightColumn}>
            <Text style={styles.columnText}>Right Column</Text>
          </View>
        </View>
        
        {/* Pattern 4: Grid Layout */}
        <View style={styles.grid}>
          {[1,2,3,4,5,6].map(num => (
            <View key={num} style={styles.gridItem}>
              <Text style={styles.gridText}>{num}</Text>
            </View>
          ))}
        </View>
        
        {/* Pattern 5: Centered Content */}
        <View style={styles.centeredContainer}>
          <Text style={styles.centeredText}>Perfectly Centered</Text>
        </View>
        
        {/* Pattern 6: Overlapping Elements */}
        <View style={styles.overlayContainer}>
          <Image 
            source={{ uri: 'https://picsum.photos/350/200' }}
            style={styles.backgroundImage}
          />
          <View style={styles.overlay}>
            <Text style={styles.overlayText}>Overlay Text</Text>
          </View>
          <View style={styles.badge}>
            <Text style={styles.badgeText}>NEW</Text>
          </View>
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
  
  // Header-Body-Footer
  appLayout: {
    flex: 1,
    margin: 10,
    backgroundColor: 'white',
    borderRadius: 10,
    overflow: 'hidden',
  },  header: {
    height: 60,
    backgroundColor: '#3498db',
    justifyContent: 'center',
    alignItems: 'center',
  },
  headerText: {
    color: 'white',
    fontSize: 18,
    fontWeight: 'bold',
  },
  body: {
    flex: 1,
    padding: 20,
    minHeight: 150,
    justifyContent: 'center',
    alignItems: 'center',
  },
  bodyText: {
    fontSize: 16,
    color: '#333',
  },
  footer: {
    height: 50,
    backgroundColor: '#34495e',
    justifyContent: 'center',
    alignItems: 'center',
  },
  footerText: {
    color: 'white',
    fontSize: 14,
  },
  
  // Card Layout
  card: {
    backgroundColor: 'white',
    borderRadius: 10,
    margin: 10,
    shadowColor: '#000',
    shadowOffset: { width: 0, height: 2 },
    shadowOpacity: 0.1,
    shadowRadius: 4,
    elevation: 3,
  },
  cardImage: {
    width: '100%',
    height: 200,
    borderTopLeftRadius: 10,
    borderTopRightRadius: 10,
  },
  cardContent: {
    padding: 15,
  },
  cardTitle: {
    fontSize: 20,
    fontWeight: 'bold',
    marginBottom: 8,
  },  cardDescription: {
    fontSize: 14,
    color: '#666',
    marginBottom: 15,
  },
  cardButton: {
    backgroundColor: '#3498db',
    padding: 10,
    borderRadius: 5,
    alignItems: 'center',
  },
  cardButtonText: {
    color: 'white',
    fontWeight: 'bold',
  },
  
  // Two Column
  twoColumn: {
    flexDirection: 'row',
    margin: 10,
  },
  leftColumn: {
    flex: 1,
    backgroundColor: '#e74c3c',
    padding: 20,
    marginRight: 5,
    borderRadius: 10,
    minHeight: 100,
    justifyContent: 'center',
    alignItems: 'center',
  },
  rightColumn: {
    flex: 1,
    backgroundColor: '#2ecc71',
    padding: 20,
    marginLeft: 5,
    borderRadius: 10,
    minHeight: 100,
    justifyContent: 'center',
    alignItems: 'center',
  },
  columnText: {
    color: 'white',
    fontWeight: 'bold',
  },
  
  // Grid Layout
  grid: {
    flexDirection: 'row',
    flexWrap: 'wrap',
    justifyContent: 'space-between',
    padding: 10,
  },
  gridItem: {
    width: '31%',
    aspectRatio: 1,
    backgroundColor: '#9b59b6',
    margin: '1%',
    justifyContent: 'center',
    alignItems: 'center',
    borderRadius: 10,
  },  gridText: {
    color: 'white',
    fontSize: 24,
    fontWeight: 'bold',
  },
  
  // Centered Content
  centeredContainer: {
    height: 200,
    margin: 10,
    backgroundColor: '#f39c12',
    justifyContent: 'center',
    alignItems: 'center',
    borderRadius: 10,
  },
  centeredText: {
    color: 'white',
    fontSize: 20,
    fontWeight: 'bold',
  },
  
  // Overlapping Elements
  overlayContainer: {
    margin: 10,
    height: 200,
    borderRadius: 10,
    overflow: 'hidden',
    position: 'relative',
  },
  backgroundImage: {
    width: '100%',
    height: '100%',
  },
  overlay: {
    position: 'absolute',
    bottom: 0,
    left: 0,
    right: 0,
    backgroundColor: 'rgba(0,0,0,0.7)',
    padding: 15,
  },
  overlayText: {
    color: 'white',
    fontSize: 18,
    fontWeight: 'bold',
  },
  badge: {
    position: 'absolute',
    top: 10,
    right: 10,
    backgroundColor: '#e74c3c',
    paddingHorizontal: 10,
    paddingVertical: 5,
    borderRadius: 15,
  },
  badgeText: {
    color: 'white',
    fontSize: 12,
    fontWeight: 'bold',
  },
});
```
---

### 4. Advanced Styling Techniques (15 minutes)

#### Dynamic and Conditional Styling

```javascript
import React, { useState } from 'react';
import {
  View,
  Text,
  TouchableOpacity,
  StyleSheet,
  ScrollView,
  Platform,
  Dimensions
} from 'react-native';

const { width: screenWidth, height: screenHeight } = Dimensions.get('window');

export default function App() {
  const [isDarkMode, setIsDarkMode] = useState(false);
  const [selectedTab, setSelectedTab] = useState('home');
  
  // Dynamic theme
  const theme = isDarkMode ? darkTheme : lightTheme;
  
  return (
    <View style={[styles.container, { backgroundColor: theme.background }]}>
      <ScrollView>
        {/* Theme Toggle */}
        <TouchableOpacity 
          style={[styles.themeToggle, { backgroundColor: theme.primary }]}
          onPress={() => setIsDarkMode(!isDarkMode)}
        >
          <Text style={[styles.themeToggleText, { color: theme.text }]}>
            {isDarkMode ? '☀️ Light Mode' : '🌙 Dark Mode'}
          </Text>
        </TouchableOpacity>
        
        {/* Responsive Design */}
        <View style={styles.responsiveContainer}>
          <Text style={[styles.infoText, { color: theme.text }]}>
            Screen Width: {screenWidth}px
          </Text>
          <Text style={[styles.infoText, { color: theme.text }]}>
            Screen Height: {screenHeight}px
          </Text>
          <Text style={[styles.infoText, { color: theme.text }]}>
            Platform: {Platform.OS}
          </Text>
        </View>        
        {/* Conditional Styles */}
        <View style={styles.tabContainer}>
          {['home', 'profile', 'settings'].map(tab => (
            <TouchableOpacity
              key={tab}
              style={[
                styles.tab,
                { backgroundColor: theme.card },
                selectedTab === tab && styles.selectedTab,
                selectedTab === tab && { backgroundColor: theme.primary }
              ]}
              onPress={() => setSelectedTab(tab)}
            >
              <Text style={[
                styles.tabText,
                { color: theme.text },
                selectedTab === tab && styles.selectedTabText
              ]}>
                {tab.toUpperCase()}
              </Text>
            </TouchableOpacity>
          ))}
        </View>
        
        {/* Platform-Specific Styles */}
        <View style={[
          styles.platformBox,
          { backgroundColor: theme.card },
          Platform.select({
            ios: styles.iosShadow,
            android: styles.androidShadow,
          })
        ]}>
          <Text style={[styles.platformText, { color: theme.text }]}>
            This box has {Platform.OS === 'ios' ? 'iOS' : 'Android'} shadow
          </Text>
        </View>
        
        {/* Responsive Grid */}
        <View style={styles.responsiveGrid}>
          {[1,2,3,4,5,6,7,8,9].map(num => (
            <View 
              key={num}
              style={[
                styles.gridBox,
                { 
                  backgroundColor: theme.accent,
                  width: screenWidth < 400 ? '30%' : '22%'
                }
              ]}
            >
              <Text style={styles.gridNumber}>{num}</Text>
            </View>
          ))}
        </View>                styles.button,
                { backgroundColor: theme.primary },
                size === 'small' && styles.smallButton,
                size === 'medium' && styles.mediumButton,
                size === 'large' && styles.largeButton,
              ]}
            >
              <Text style={[styles.buttonText, { color: theme.buttonText }]}>
                {size.toUpperCase()}
              </Text>
            </TouchableOpacity>
          ))}
        </View>
      </ScrollView>
    </View>
  );
}

// Theme definitions
const lightTheme = {
  background: '#f0f3f7',
  text: '#2c3e50',
  primary: '#3498db',
  accent: '#e74c3c',
  card: '#ffffff',
  buttonText: '#ffffff',
};

const darkTheme = {
  background: '#1a1a1a',
  text: '#ffffff',
  primary: '#2980b9',
  accent: '#c0392b',
  card: '#2c2c2c',
  buttonText: '#ffffff',
};

const styles = StyleSheet.create({
  container: {
    flex: 1,
  },
  themeToggle: {
    margin: 20,
    padding: 15,
    borderRadius: 10,
    alignItems: 'center',
  },
  themeToggleText: {
    fontSize: 18,
    fontWeight: 'bold',
  },
  responsiveContainer: {
    padding: 20,
    alignItems: 'center',
  },
  infoText: {
    fontSize: 16,
    marginVertical: 2,
  },  tabContainer: {
    flexDirection: 'row',
    justifyContent: 'space-around',
    padding: 20,
  },
  tab: {
    padding: 10,
    borderRadius: 5,
    minWidth: 80,
    alignItems: 'center',
  },
  selectedTab: {
    transform: [{ scale: 1.1 }],
  },
  tabText: {
    fontSize: 14,
    fontWeight: '600',
  },
  selectedTabText: {
    color: 'white',
    fontWeight: 'bold',
  },
  platformBox: {
    margin: 20,
    padding: 20,
    borderRadius: 10,
    alignItems: 'center',
  },
  platformText: {
    fontSize: 16,
  },
  iosShadow: {
    shadowColor: '#000',
    shadowOffset: { width: 0, height: 4 },
    shadowOpacity: 0.3,
    shadowRadius: 5,
  },
  androidShadow: {
    elevation: 8,
  },
  responsiveGrid: {
    flexDirection: 'row',
    flexWrap: 'wrap',
    justifyContent: 'space-around',
    padding: 10,
  },
  gridBox: {
    aspectRatio: 1,
    margin: 5,
    justifyContent: 'center',
    alignItems: 'center',
    borderRadius: 10,
  },
  gridNumber: {
    color: 'white',
    fontSize: 20,
    fontWeight: 'bold',
  },  buttonContainer: {
    flexDirection: 'row',
    justifyContent: 'space-around',
    padding: 20,
  },
  button: {
    borderRadius: 5,
    justifyContent: 'center',
    alignItems: 'center',
  },
  smallButton: {
    paddingHorizontal: 15,
    paddingVertical: 8,
  },
  mediumButton: {
    paddingHorizontal: 25,
    paddingVertical: 12,
  },
  largeButton: {
    paddingHorizontal: 35,
    paddingVertical: 16,
  },
  buttonText: {
    fontWeight: 'bold',
  },
});
```

---

### 5. Hands-On Project: Instagram-Style Photo Feed (25 minutes)

#### Build a Complete Photo Feed UI

```javascript
import React, { useState } from 'react';
import {
  View,
  Text,
  Image,
  ScrollView,
  TouchableOpacity,
  StyleSheet,
  SafeAreaView,
  FlatList,
  Dimensions
} from 'react-native';

const { width: screenWidth } = Dimensions.get('window');

export default function App() {
  const [viewMode, setViewMode] = useState('grid'); // grid or list
  const [isDarkMode, setIsDarkMode] = useState(false);
  
  // Sample photo data
  const photos = [
    { id: '1', url: 'https://picsum.photos/400/400?random=1', likes: 234, comments: 12 },
    { id: '2', url: 'https://picsum.photos/400/400?random=2', likes: 189, comments: 8 },
    { id: '3', url: 'https://picsum.photos/400/400?random=3', likes: 567, comments: 45 },
    { id: '4', url: 'https://picsum.photos/400/400?random=4', likes: 89, comments: 3 },
    { id: '5', url: 'https://picsum.photos/400/400?random=5', likes: 432, comments: 28 },
    { id: '6', url: 'https://picsum.photos/400/400?random=6', likes: 765, comments: 61 },
    { id: '7', url: 'https://picsum.photos/400/400?random=7', likes: 123, comments: 7 },
    { id: '8', url: 'https://picsum.photos/400/400?random=8', likes: 890, comments: 92 },
    { id: '9', url: 'https://picsum.photos/400/400?random=9', likes: 345, comments: 19 },
  ];  
  const profile = {
    username: 'photography_pro',
    name: 'Alex Johnson',
    bio: '📷 Capturing moments | 🌍 Travel enthusiast | 📍 NYC',
    avatar: 'https://i.pravatar.cc/150?img=32',
    posts: photos.length,
    followers: '12.5K',
    following: '892'
  };
  
  const theme = isDarkMode ? darkTheme : lightTheme;
  
  // Render grid item
  const renderGridItem = ({ item, index }) => (
    <TouchableOpacity 
      style={[
        styles.gridItem,
        (index + 1) % 3 === 0 ? { marginRight: 0 } : { marginRight: 2 }
      ]}
    >
      <Image source={{ uri: item.url }} style={styles.gridImage} />
      <View style={styles.gridOverlay}>
        <Text style={styles.gridStats}>❤️ {item.likes}</Text>
        <Text style={styles.gridStats}>💬 {item.comments}</Text>
      </View>
    </TouchableOpacity>
  );
  
  // Render list item
  const renderListItem = ({ item }) => (
    <View style={[styles.listItem, { backgroundColor: theme.card }]}>
      <View style={styles.postHeader}>
        <Image source={{ uri: profile.avatar }} style={styles.smallAvatar} />
        <Text style={[styles.username, { color: theme.text }]}>{profile.username}</Text>
        <TouchableOpacity style={styles.moreButton}>
          <Text style={{ color: theme.text }}>•••</Text>
        </TouchableOpacity>
      </View>
      
      <Image source={{ uri: item.url }} style={styles.listImage} />
      
      <View style={styles.postActions}>
        <View style={styles.leftActions}>
          <TouchableOpacity style={styles.actionButton}>
            <Text style={styles.actionIcon}>❤️</Text>
          </TouchableOpacity>
          <TouchableOpacity style={styles.actionButton}>
            <Text style={styles.actionIcon}>💬</Text>
          </TouchableOpacity>
          <TouchableOpacity style={styles.actionButton}>
            <Text style={styles.actionIcon}>📤</Text>
          </TouchableOpacity>
        </View>
        <TouchableOpacity style={styles.actionButton}>
          <Text style={styles.actionIcon}>🔖</Text>
        </TouchableOpacity>
      </View>      
      <View style={styles.postInfo}>
        <Text style={[styles.likes, { color: theme.text }]}>
          {item.likes} likes
        </Text>
        <Text style={[styles.caption, { color: theme.text }]}>
          <Text style={styles.captionUsername}>{profile.username} </Text>
          Beautiful capture! 📸
        </Text>
        <Text style={[styles.comments, { color: theme.textSecondary }]}>
          View all {item.comments} comments
        </Text>
      </View>
    </View>
  );
  
  return (
    <SafeAreaView style={[styles.container, { backgroundColor: theme.background }]}>
      {/* Profile Header */}
      <ScrollView stickyHeaderIndices={[1]}>
        <View style={[styles.profileHeader, { backgroundColor: theme.card }]}>
          <View style={styles.profileTop}>
            <Image source={{ uri: profile.avatar }} style={styles.avatar} />
            <View style={styles.statsContainer}>
              <View style={styles.stat}>
                <Text style={[styles.statNumber, { color: theme.text }]}>{profile.posts}</Text>
                <Text style={[styles.statLabel, { color: theme.textSecondary }]}>Posts</Text>
              </View>
              <View style={styles.stat}>
                <Text style={[styles.statNumber, { color: theme.text }]}>{profile.followers}</Text>
                <Text style={[styles.statLabel, { color: theme.textSecondary }]}>Followers</Text>
              </View>
              <View style={styles.stat}>
                <Text style={[styles.statNumber, { color: theme.text }]}>{profile.following}</Text>
                <Text style={[styles.statLabel, { color: theme.textSecondary }]}>Following</Text>
              </View>
            </View>
          </View>
          
          <View style={styles.profileInfo}>
            <Text style={[styles.profileName, { color: theme.text }]}>{profile.name}</Text>
            <Text style={[styles.profileBio, { color: theme.text }]}>{profile.bio}</Text>
          </View>
          
          <View style={styles.profileActions}>
            <TouchableOpacity style={[styles.followButton, { backgroundColor: theme.primary }]}>
              <Text style={styles.followButtonText}>Follow</Text>
            </TouchableOpacity>
            <TouchableOpacity style={[styles.messageButton, { borderColor: theme.primary }]}>
              <Text style={[styles.messageButtonText, { color: theme.primary }]}>Message</Text>
            </TouchableOpacity>
          </View>
        </View>        
        {/* View Mode Toggle */}
        <View style={[styles.viewToggle, { backgroundColor: theme.card }]}>
          <TouchableOpacity 
            style={[styles.toggleButton, viewMode === 'grid' && { backgroundColor: theme.primary }]}
            onPress={() => setViewMode('grid')}
          >
            <Text style={[
              styles.toggleText,
              viewMode === 'grid' && { color: 'white' }
            ]}>
              Grid
            </Text>
          </TouchableOpacity>
          <TouchableOpacity 
            style={[styles.toggleButton, viewMode === 'list' && { backgroundColor: theme.primary }]}
            onPress={() => setViewMode('list')}
          >
            <Text style={[
              styles.toggleText,
              viewMode === 'list' && { color: 'white' }
            ]}>
              List
            </Text>
          </TouchableOpacity>
          <TouchableOpacity 
            style={styles.themeButton}
            onPress={() => setIsDarkMode(!isDarkMode)}
          >
            <Text>{isDarkMode ? '☀️' : '🌙'}</Text>
          </TouchableOpacity>
        </View>
        
        {/* Photo Grid/List */}
        {viewMode === 'grid' ? (
          <FlatList
            data={photos}
            renderItem={renderGridItem}
            keyExtractor={item => item.id}
            numColumns={3}
            scrollEnabled={false}
            contentContainerStyle={styles.gridContainer}
          />
        ) : (
          <View>
            {photos.map(photo => (
              <View key={photo.id}>
                {renderListItem({ item: photo })}
              </View>
            ))}
          </View>
        )}
      </ScrollView>
    </SafeAreaView>
  );
}
// Theme definitions
const lightTheme = {
  background: '#ffffff',
  card: '#ffffff',
  text: '#000000',
  textSecondary: '#8e8e8e',
  primary: '#0095f6',
  border: '#dbdbdb',
};

const darkTheme = {
  background: '#000000',
  card: '#262626',
  text: '#ffffff',
  textSecondary: '#8e8e8e',
  primary: '#0095f6',
  border: '#262626',
};

const styles = StyleSheet.create({
  container: {
    flex: 1,
  },
  
  // Profile Header
  profileHeader: {
    padding: 15,
    borderBottomWidth: 1,
    borderBottomColor: '#dbdbdb',
  },
  profileTop: {
    flexDirection: 'row',
    alignItems: 'center',
  },
  avatar: {
    width: 80,
    height: 80,
    borderRadius: 40,
    marginRight: 20,
  },
  statsContainer: {
    flex: 1,
    flexDirection: 'row',
    justifyContent: 'space-around',
  },
  stat: {
    alignItems: 'center',
  },
  statNumber: {
    fontSize: 18,
    fontWeight: 'bold',
  },
  statLabel: {
    fontSize: 12,
    marginTop: 2,
  },  profileInfo: {
    marginTop: 15,
  },
  profileName: {
    fontSize: 14,
    fontWeight: 'bold',
  },
  profileBio: {
    fontSize: 14,
    marginTop: 4,
  },
  profileActions: {
    flexDirection: 'row',
    marginTop: 15,
    gap: 10,
  },
  followButton: {
    flex: 1,
    paddingVertical: 8,
    borderRadius: 5,
    alignItems: 'center',
  },
  followButtonText: {
    color: 'white',
    fontWeight: 'bold',
  },
  messageButton: {
    flex: 1,
    paddingVertical: 8,
    borderRadius: 5,
    borderWidth: 1,
    alignItems: 'center',
  },
  messageButtonText: {
    fontWeight: 'bold',
  },
  
  // View Toggle
  viewToggle: {
    flexDirection: 'row',
    padding: 10,
    borderBottomWidth: 1,
    borderBottomColor: '#dbdbdb',
  },
  toggleButton: {
    flex: 1,
    paddingVertical: 8,
    alignItems: 'center',
    borderRadius: 5,
    marginHorizontal: 5,
  },
  toggleText: {
    fontWeight: 'bold',
  },
  themeButton: {
    padding: 8,
    marginLeft: 10,
  },  
  // Grid View
  gridContainer: {
    paddingHorizontal: 1,
  },
  gridItem: {
    width: (screenWidth - 4) / 3,
    height: (screenWidth - 4) / 3,
    marginBottom: 2,
  },
  gridImage: {
    width: '100%',
    height: '100%',
  },
  gridOverlay: {
    position: 'absolute',
    bottom: 0,
    left: 0,
    right: 0,
    backgroundColor: 'rgba(0,0,0,0.6)',
    flexDirection: 'row',
    justifyContent: 'space-around',
    padding: 5,
    opacity: 0.9,
  },
  gridStats: {
    color: 'white',
    fontSize: 12,
  },
  
  // List View
  listItem: {
    marginBottom: 10,
  },
  postHeader: {
    flexDirection: 'row',
    alignItems: 'center',
    padding: 10,
  },
  smallAvatar: {
    width: 32,
    height: 32,
    borderRadius: 16,
    marginRight: 10,
  },
  username: {
    flex: 1,
    fontWeight: 'bold',
  },
  moreButton: {
    padding: 5,
  },
  listImage: {
    width: screenWidth,
    height: screenWidth,
  },
  postActions: {
    flexDirection: 'row',
    justifyContent: 'space-between',
    padding: 10,
  },  leftActions: {
    flexDirection: 'row',
  },
  actionButton: {
    padding: 5,
    marginRight: 10,
  },
  actionIcon: {
    fontSize: 24,
  },
  postInfo: {
    padding: 10,
    paddingTop: 0,
  },
  likes: {
    fontWeight: 'bold',
    marginBottom: 5,
  },
  caption: {
    marginBottom: 5,
  },
  captionUsername: {
    fontWeight: 'bold',
  },
  comments: {
    fontSize: 14,
  },
});
```

---

### 6. Practice Challenges (10 minutes)

#### Challenge 1: Create a Spotify-Style Player Card
```javascript
const MusicPlayer = () => (
  <View style={styles.playerCard}>
    <Image source={{ uri: 'album.jpg' }} style={styles.albumArt} />
    <View style={styles.playerInfo}>
      <Text style={styles.songTitle}>Song Title</Text>
      <Text style={styles.artist}>Artist Name</Text>
    </View>
    <View style={styles.controls}>
      <TouchableOpacity><Text>⏮</Text></TouchableOpacity>
      <TouchableOpacity><Text>▶️</Text></TouchableOpacity>
      <TouchableOpacity><Text>⏭</Text></TouchableOpacity>
    </View>
  </View>
);
```

#### Challenge 2: Create a WhatsApp-Style Chat Bubble
```javascript
const ChatBubble = ({ message, isSent }) => (
  <View style={[
    styles.bubble,
    isSent ? styles.sentBubble : styles.receivedBubble
  ]}>
    <Text style={isSent ? styles.sentText : styles.receivedText}>
      {message}
    </Text>
    <Text style={styles.time}>10:30 AM</Text>
  </View>
);
```
#### Challenge 3: Create a Netflix-Style Category Row
```javascript
const CategoryRow = ({ title, movies }) => (
  <View style={styles.category}>
    <Text style={styles.categoryTitle}>{title}</Text>
    <ScrollView horizontal showsHorizontalScrollIndicator={false}>
      {movies.map(movie => (
        <Image 
          key={movie.id}
          source={{ uri: movie.poster }}
          style={styles.moviePoster}
        />
      ))}
    </ScrollView>
  </View>
);
```

---

### 7. Wrap-up and Assessment (5 minutes)

#### Exit Ticket Questions
1. What's the difference between justifyContent and alignItems?
2. How do you make elements take up equal space?
3. What property controls shadow on Android vs iOS?
4. How do you create a responsive grid layout?
5. When would you use position: 'absolute'?

#### Homework Assignment
Create a "Social Media Dashboard" app with:
1. **Profile Section**: Avatar, stats, bio
2. **Story Row**: Horizontal scrolling circles
3. **Feed**: Mix of different post types
4. **Tab Bar**: Bottom navigation
5. **Dark/Light Theme**: Toggle between themes

**Requirements:**
- Use Flexbox for all layouts
- Implement at least 3 different layout patterns
- Create responsive design (works on different screen sizes)
- Apply proper shadows and styling
- Use conditional styles for theme

**Bonus Features:**
- Animated theme transition
- Gradient backgrounds
- Custom fonts
- Blur effects
- Pull-to-refresh layout

---

## Common Issues and Solutions

| Problem | Possible Cause | Solution |
|---------|---------------|----------|
| Elements not centering | Wrong flex properties | Use justifyContent and alignItems: 'center' |
| Items overflowing | No flex or flexWrap | Add flex: 1 or flexWrap: 'wrap' |
| Shadow not showing (Android) | Using iOS shadow | Use elevation property |
| Grid not even | Wrong width calculation | Use (screenWidth - margins) / columns |
| Absolute positioning wrong | Parent not relative | Add position: 'relative' to parent |
| Styles not applying | Typo or wrong syntax | Check StyleSheet syntax |
---

## Extension Activities

### Advanced Layout Techniques
```javascript
// Aspect Ratio
<View style={{ aspectRatio: 16/9, backgroundColor: 'blue' }} />

// Percentage-based layouts
<View style={{ width: '50%', height: '100%' }} />

// Transform properties
<View style={{
  transform: [
    { rotate: '45deg' },
    { scale: 1.5 },
    { translateX: 10 },
  ]
}} />

// Linear Gradient (with expo-linear-gradient)
import { LinearGradient } from 'expo-linear-gradient';

<LinearGradient
  colors={['#4c669f', '#3b5998', '#192f6a']}
  style={styles.gradient}
>
  <Text>Gradient Background</Text>
</LinearGradient>
```

---

## Assessment Rubric

| Criteria | Excellent (4) | Good (3) | Satisfactory (2) | Needs Improvement (1) |
|----------|--------------|-----------|------------------|---------------------|
| Flexbox Usage | Masters all flex properties | Uses most flex properties | Basic flexbox usage | Struggles with flexbox |
| Layout Creation | Complex responsive layouts | Good layouts | Simple layouts work | Layout issues |
| Styling | Professional, polished styles | Good styling | Basic styling | Minimal styling |
| Responsiveness | Fully responsive design | Mostly responsive | Some responsive elements | Not responsive |
| Code Organization | Very clean StyleSheet usage | Good style organization | Some organization | Disorganized styles |

---

## Teacher Notes

### Key Teaching Points
1. **Flexbox is everything**: Almost all layouts use flexbox
2. **Main vs Cross axis**: Changes with flexDirection
3. **Platform differences**: iOS shadows vs Android elevation
4. **Responsive design**: Use Dimensions API
5. **Style composition**: Arrays and conditional styles

### Next Lesson Preview
Next class: Multi-Screen Navigation - Building apps with multiple screens!

**Remember:** Great design makes the difference between an app people tolerate and one they love! 🎨📱