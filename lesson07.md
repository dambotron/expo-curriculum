# Lesson 7: Multi-Screen Navigation
**Duration:** 90 minutes (block schedule) or 2 x 45-minute periods
**Module:** App Navigation and Data
**Prerequisites:** Lessons 1-6

---

## Quick Reference Card

### Navigation Setup
```javascript
// Install in Snack dependencies:
@react-navigation/native
@react-navigation/stack
@react-navigation/bottom-tabs
react-native-screens
react-native-safe-area-context

// Basic Setup
import { NavigationContainer } from '@react-navigation/native';
import { createStackNavigator } from '@react-navigation/stack';

const Stack = createStackNavigator();

function App() {
  return (
    <NavigationContainer>
      <Stack.Navigator>
        <Stack.Screen name="Home" component={HomeScreen} />
        <Stack.Screen name="Details" component={DetailsScreen} />
      </Stack.Navigator>
    </NavigationContainer>
  );
}
```

### Navigation Methods
```javascript
// Navigate to screen
navigation.navigate('ScreenName');

// Navigate with params
navigation.navigate('ScreenName', { 
  param1: 'value',
  param2: 123 
});

// Go back
navigation.goBack();

// Push new screen
navigation.push('ScreenName');

// Pop to top
navigation.popToTop();

// Replace current screen
navigation.replace('ScreenName');

// Reset navigation state
navigation.reset({
  index: 0,
  routes: [{ name: 'Home' }],
});
```
---

## Setup Instructions for This Lesson

### Creating Your Lesson 7 Project

1. **Open Expo Snack**
   - Go to https://snack.expo.dev/
   - Sign in to your account

2. **Create New Snack**
   - Click "New Snack" button
   - Name it: "Lesson7-Navigation"

3. **Add Dependencies**
   - Click the three dots menu
   - Select "Add dependencies"
   - Add these packages:
     - `@react-navigation/native`
     - `@react-navigation/stack`
     - `@react-navigation/bottom-tabs`
     - `react-native-screens`
     - `react-native-safe-area-context`
     - `react-native-gesture-handler`

4. **Initial Setup Test**
   ```javascript
   import React from 'react';
   import { View, Text, Button, StyleSheet } from 'react-native';
   import { NavigationContainer } from '@react-navigation/native';
   import { createStackNavigator } from '@react-navigation/stack';

   function HomeScreen({ navigation }) {
     return (
       <View style={styles.container}>
         <Text style={styles.title}>Home Screen</Text>
         <Button
           title="Go to Details"
           onPress={() => navigation.navigate('Details')}
         />
       </View>
     );
   }

   function DetailsScreen() {
     return (
       <View style={styles.container}>
         <Text style={styles.title}>Details Screen</Text>
       </View>
     );
   }

   const Stack = createStackNavigator();

   export default function App() {
     return (
       <NavigationContainer>
         <Stack.Navigator initialRouteName="Home">
           <Stack.Screen name="Home" component={HomeScreen} />
           <Stack.Screen name="Details" component={DetailsScreen} />
         </Stack.Navigator>
       </NavigationContainer>
     );
   }   
   const styles = StyleSheet.create({
     container: {
       flex: 1,
       alignItems: 'center',
       justifyContent: 'center',
     },
     title: {
       fontSize: 24,
       fontWeight: 'bold',
       marginBottom: 20,
     },
   });
   ```

5. **Test Your Setup**
   - Save (Ctrl/Cmd + S)
   - Click "Go to Details" button
   - See navigation working!

---

## Lesson Structure

### 1. Introduction and Hook (10 minutes)

#### Opening Activity
"Think about your favorite apps. How do you move around? Instagram has tabs at the bottom. Settings apps have lists that open new screens. Maps apps have overlays. How do these navigation patterns help you use the app?"

#### Why Navigation Matters
1. **Organization**: Separate concerns into screens
2. **User Flow**: Guide users through tasks
3. **Scalability**: Add features without cluttering
4. **Familiarity**: Users know common patterns
5. **State Management**: Each screen manages its own state

#### Real-World Navigation Patterns
- **Stack**: Settings → Account → Privacy (iOS Settings)
- **Tabs**: Home, Search, Create, Reels, Profile (Instagram)
- **Drawer**: Slide-out menu (Gmail, Facebook)
- **Modal**: Pop-up screens (Create post, filters)
- **Nested**: Tabs with stacks inside (Twitter, YouTube)

---

### 2. Stack Navigation Fundamentals (20 minutes)

#### Understanding Stack Navigation

**Live Coding Demo - Type along:**

```javascript
import React, { useState } from 'react';
import {
  View,
  Text,
  Button,
  TextInput,
  TouchableOpacity,
  StyleSheet,
  Image
} from 'react-native';
import { NavigationContainer } from '@react-navigation/native';
import { createStackNavigator } from '@react-navigation/stack';
// Home Screen
function HomeScreen({ navigation }) {
  const [name, setName] = useState('');
  
  return (
    <View style={styles.container}>
      <Text style={styles.title}>Welcome!</Text>
      <Text style={styles.subtitle}>What's your name?</Text>
      
      <TextInput
        style={styles.input}
        value={name}
        onChangeText={setName}
        placeholder="Enter your name"
      />
      
      <TouchableOpacity
        style={styles.button}
        onPress={() => {
          if (name.trim()) {
            navigation.navigate('Profile', {
              userName: name,
              timestamp: new Date().toISOString()
            });
          }
        }}
      >
        <Text style={styles.buttonText}>Continue</Text>
      </TouchableOpacity>
      
      <TouchableOpacity
        style={[styles.button, styles.secondaryButton]}
        onPress={() => navigation.navigate('About')}
      >
        <Text style={styles.secondaryButtonText}>About This App</Text>
      </TouchableOpacity>
    </View>
  );
}

// Profile Screen
function ProfileScreen({ route, navigation }) {
  // Get params passed from previous screen
  const { userName, timestamp } = route.params || {};
  
  return (
    <View style={styles.container}>
      <Image
        source={{ uri: `https://ui-avatars.com/api/?name=${userName}&size=200` }}
        style={styles.avatar}
      />
      
      <Text style={styles.title}>Hello, {userName}!</Text>
      <Text style={styles.subtitle}>
        Joined: {new Date(timestamp).toLocaleDateString()}
      </Text>
      
      <View style={styles.buttonGroup}>
        <TouchableOpacity
          style={styles.button}
          onPress={() => navigation.navigate('Settings', { userName })}
        >
          <Text style={styles.buttonText}>Settings</Text>
        </TouchableOpacity>        
        <TouchableOpacity
          style={styles.button}
          onPress={() => navigation.push('Profile', {
            userName: userName + ' Jr.',
            timestamp: new Date().toISOString()
          })}
        >
          <Text style={styles.buttonText}>Push Another Profile</Text>
        </TouchableOpacity>
        
        <TouchableOpacity
          style={[styles.button, styles.dangerButton]}
          onPress={() => navigation.popToTop()}
        >
          <Text style={styles.buttonText}>Go to Start</Text>
        </TouchableOpacity>
      </View>
    </View>
  );
}

// Settings Screen
function SettingsScreen({ route, navigation }) {
  const { userName } = route.params || {};
  
  const settings = [
    { id: '1', title: 'Notifications', icon: '🔔' },
    { id: '2', title: 'Privacy', icon: '🔒' },
    { id: '3', title: 'Account', icon: '👤' },
    { id: '4', title: 'Help', icon: '❓' },
    { id: '5', title: 'About', icon: 'ℹ️' },
  ];
  
  return (
    <View style={styles.container}>
      <Text style={styles.title}>Settings</Text>
      <Text style={styles.subtitle}>for {userName}</Text>
      
      <View style={styles.settingsList}>
        {settings.map(setting => (
          <TouchableOpacity
            key={setting.id}
            style={styles.settingItem}
            onPress={() => navigation.navigate('SettingDetail', {
              setting: setting.title,
              userName
            })}
          >
            <Text style={styles.settingIcon}>{setting.icon}</Text>
            <Text style={styles.settingTitle}>{setting.title}</Text>
            <Text style={styles.arrow}>›</Text>
          </TouchableOpacity>
        ))}
      </View>
      
      <Button title="Go Back" onPress={() => navigation.goBack()} />
    </View>
  );
}
// Setting Detail Screen
function SettingDetailScreen({ route }) {
  const { setting, userName } = route.params || {};
  
  return (
    <View style={styles.container}>
      <Text style={styles.title}>{setting}</Text>
      <Text style={styles.subtitle}>Settings for {userName}</Text>
      <Text style={styles.description}>
        This is where {setting.toLowerCase()} settings would be configured.
      </Text>
    </View>
  );
}

// About Screen
function AboutScreen({ navigation }) {
  return (
    <View style={styles.container}>
      <Text style={styles.title}>About This App</Text>
      <Text style={styles.description}>
        This is a demo app showing navigation between screens.
      </Text>
      <Text style={styles.version}>Version 1.0.0</Text>
      
      <TouchableOpacity
        style={styles.button}
        onPress={() => navigation.navigate('Home')}
      >
        <Text style={styles.buttonText}>Back to Home</Text>
      </TouchableOpacity>
    </View>
  );
}

// Create Stack Navigator
const Stack = createStackNavigator();

// Main App
export default function App() {
  return (
    <NavigationContainer>
      <Stack.Navigator
        initialRouteName="Home"
        screenOptions={{
          headerStyle: {
            backgroundColor: '#3498db',
          },
          headerTintColor: '#fff',
          headerTitleStyle: {
            fontWeight: 'bold',
          },
        }}
      >
        <Stack.Screen 
          name="Home" 
          component={HomeScreen}
          options={{ title: 'Welcome' }}
        />
        <Stack.Screen 
          name="Profile" 
          component={ProfileScreen}
          options={({ route }) => ({ 
            title: route.params?.userName || 'Profile' 
          })}
        />        <Stack.Screen 
          name="Settings" 
          component={SettingsScreen}
        />
        <Stack.Screen 
          name="SettingDetail" 
          component={SettingDetailScreen}
          options={({ route }) => ({ 
            title: route.params?.setting || 'Setting' 
          })}
        />
        <Stack.Screen 
          name="About" 
          component={AboutScreen}
          options={{ 
            title: 'About',
            headerLeft: null  // Remove back button
          }}
        />
      </Stack.Navigator>
    </NavigationContainer>
  );
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    padding: 20,
    alignItems: 'center',
    justifyContent: 'center',
  },
  title: {
    fontSize: 28,
    fontWeight: 'bold',
    marginBottom: 10,
  },
  subtitle: {
    fontSize: 18,
    color: '#666',
    marginBottom: 20,
  },
  input: {
    width: '100%',
    height: 50,
    borderWidth: 1,
    borderColor: '#ddd',
    borderRadius: 8,
    paddingHorizontal: 15,
    fontSize: 16,
    marginBottom: 20,
  },
  button: {
    backgroundColor: '#3498db',
    paddingHorizontal: 30,
    paddingVertical: 15,
    borderRadius: 8,
    marginVertical: 5,
    minWidth: 200,
    alignItems: 'center',
  },
  buttonText: {
    color: 'white',
    fontSize: 16,
    fontWeight: 'bold',
  },  secondaryButton: {
    backgroundColor: 'transparent',
    borderWidth: 2,
    borderColor: '#3498db',
  },
  secondaryButtonText: {
    color: '#3498db',
    fontSize: 16,
    fontWeight: 'bold',
  },
  dangerButton: {
    backgroundColor: '#e74c3c',
  },
  buttonGroup: {
    marginTop: 20,
  },
  avatar: {
    width: 150,
    height: 150,
    borderRadius: 75,
    marginBottom: 20,
  },
  settingsList: {
    width: '100%',
    marginVertical: 20,
  },
  settingItem: {
    flexDirection: 'row',
    alignItems: 'center',
    padding: 15,
    backgroundColor: '#f8f8f8',
    borderRadius: 8,
    marginVertical: 5,
  },
  settingIcon: {
    fontSize: 24,
    marginRight: 15,
  },
  settingTitle: {
    flex: 1,
    fontSize: 16,
  },
  arrow: {
    fontSize: 24,
    color: '#999',
  },
  description: {
    fontSize: 16,
    textAlign: 'center',
    marginVertical: 20,
    paddingHorizontal: 20,
  },
  version: {
    fontSize: 14,
    color: '#999',
    marginTop: 10,
  },
});
```

---

### 3. Tab Navigation (20 minutes)

#### Adding Bottom Tabs

```javascript
import React from 'react';
import { View, Text, StyleSheet, ScrollView } from 'react-native';
import { NavigationContainer } from '@react-navigation/native';
import { createBottomTabNavigator } from '@react-navigation/bottom-tabs';
import { createStackNavigator } from '@react-navigation/stack';
// Home Tab Screen
function HomeTab() {
  return (
    <ScrollView style={styles.container}>
      <Text style={styles.title}>Home Feed</Text>
      {[1, 2, 3, 4, 5].map(item => (
        <View key={item} style={styles.feedItem}>
          <Text style={styles.feedTitle}>Post #{item}</Text>
          <Text style={styles.feedContent}>
            This is sample content for post {item}. 
            In a real app, this would be dynamic content.
          </Text>
        </View>
      ))}
    </ScrollView>
  );
}

// Search Tab Screen
function SearchTab() {
  return (
    <View style={styles.centerContainer}>
      <Text style={styles.title}>🔍 Search</Text>
      <Text style={styles.subtitle}>Search functionality here</Text>
    </View>
  );
}

// Create Tab Screen
function CreateTab() {
  return (
    <View style={styles.centerContainer}>
      <Text style={styles.title}>➕ Create Post</Text>
      <Text style={styles.subtitle}>Create new content here</Text>
    </View>
  );
}

// Notifications Tab Screen
function NotificationsTab() {
  const notifications = [
    { id: '1', type: 'like', message: 'John liked your post' },
    { id: '2', type: 'comment', message: 'Sarah commented on your photo' },
    { id: '3', type: 'follow', message: 'Mike started following you' },
  ];
  
  return (
    <ScrollView style={styles.container}>
      <Text style={styles.title}>Notifications</Text>
      {notifications.map(notif => (
        <View key={notif.id} style={styles.notificationItem}>
          <Text style={styles.notifIcon}>
            {notif.type === 'like' ? '❤️' : 
             notif.type === 'comment' ? '💬' : '👤'}
          </Text>
          <Text style={styles.notifMessage}>{notif.message}</Text>
        </View>
      ))}
    </ScrollView>
  );
}
// Profile Tab with Stack
function ProfileScreen({ navigation }) {
  return (
    <View style={styles.centerContainer}>
      <Text style={styles.title}>Profile</Text>
      <TouchableOpacity 
        style={styles.button}
        onPress={() => navigation.navigate('EditProfile')}
      >
        <Text style={styles.buttonText}>Edit Profile</Text>
      </TouchableOpacity>
    </View>
  );
}

function EditProfileScreen() {
  return (
    <View style={styles.centerContainer}>
      <Text style={styles.title}>Edit Profile</Text>
      <Text style={styles.subtitle}>Edit your profile here</Text>
    </View>
  );
}

// Create Stack Navigator for Profile Tab
const ProfileStack = createStackNavigator();

function ProfileStackScreen() {
  return (
    <ProfileStack.Navigator>
      <ProfileStack.Screen name="Profile" component={ProfileScreen} />
      <ProfileStack.Screen name="EditProfile" component={EditProfileScreen} />
    </ProfileStack.Navigator>
  );
}

// Create Tab Navigator
const Tab = createBottomTabNavigator();

export default function App() {
  return (
    <NavigationContainer>
      <Tab.Navigator
        screenOptions={({ route }) => ({
          tabBarIcon: ({ focused, color, size }) => {
            let icon;
            
            if (route.name === 'Home') {
              icon = focused ? '🏠' : '🏡';
            } else if (route.name === 'Search') {
              icon = '🔍';
            } else if (route.name === 'Create') {
              icon = '➕';
            } else if (route.name === 'Notifications') {
              icon = focused ? '🔔' : '🔕';
            } else if (route.name === 'Profile') {
              icon = '👤';
            }
            
            return <Text style={{ fontSize: size }}>{icon}</Text>;
          },
          tabBarActiveTintColor: '#3498db',
          tabBarInactiveTintColor: 'gray',
        })}
      >        <Tab.Screen name="Home" component={HomeTab} />
        <Tab.Screen name="Search" component={SearchTab} />
        <Tab.Screen name="Create" component={CreateTab} />
        <Tab.Screen name="Notifications" component={NotificationsTab} />
        <Tab.Screen 
          name="Profile" 
          component={ProfileStackScreen}
          options={{ headerShown: false }}
        />
      </Tab.Navigator>
    </NavigationContainer>
  );
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    padding: 20,
  },
  centerContainer: {
    flex: 1,
    justifyContent: 'center',
    alignItems: 'center',
    padding: 20,
  },
  title: {
    fontSize: 28,
    fontWeight: 'bold',
    marginBottom: 20,
  },
  subtitle: {
    fontSize: 18,
    color: '#666',
  },
  feedItem: {
    backgroundColor: '#f8f8f8',
    padding: 15,
    borderRadius: 8,
    marginBottom: 10,
  },
  feedTitle: {
    fontSize: 18,
    fontWeight: 'bold',
    marginBottom: 5,
  },
  feedContent: {
    fontSize: 14,
    color: '#666',
  },
  notificationItem: {
    flexDirection: 'row',
    alignItems: 'center',
    padding: 15,
    backgroundColor: '#f8f8f8',
    borderRadius: 8,
    marginBottom: 10,
  },
  notifIcon: {
    fontSize: 24,
    marginRight: 15,
  },
  notifMessage: {
    flex: 1,
    fontSize: 16,
  },
  button: {
    backgroundColor: '#3498db',
    paddingHorizontal: 30,
    paddingVertical: 15,
    borderRadius: 8,
  },
  buttonText: {
    color: 'white',
    fontSize: 16,
    fontWeight: 'bold',
  },
});
```
---

### 4. Hands-On Project: Complete Notes App (25 minutes)

#### Build a Multi-Screen Notes Application

```javascript
import React, { useState, useEffect } from 'react';
import {
  View,
  Text,
  TextInput,
  TouchableOpacity,
  FlatList,
  StyleSheet,
  Alert,
  SafeAreaView
} from 'react-native';
import { NavigationContainer } from '@react-navigation/native';
import { createStackNavigator } from '@react-navigation/stack';
import { createBottomTabNavigator } from '@react-navigation/bottom-tabs';
import AsyncStorage from '@react-native-async-storage/async-storage';

// Notes List Screen
function NotesListScreen({ navigation, route }) {
  const [notes, setNotes] = useState([]);
  const [searchQuery, setSearchQuery] = useState('');
  
  useEffect(() => {
    loadNotes();
  }, []);
  
  useEffect(() => {
    if (route.params?.updatedNote) {
      loadNotes();
    }
  }, [route.params?.updatedNote]);
  
  const loadNotes = async () => {
    try {
      const savedNotes = await AsyncStorage.getItem('notes');
      if (savedNotes) {
        setNotes(JSON.parse(savedNotes));
      }
    } catch (error) {
      console.error('Error loading notes:', error);
    }
  };
  
  const filteredNotes = notes.filter(note =>
    note.title.toLowerCase().includes(searchQuery.toLowerCase()) ||
    note.content.toLowerCase().includes(searchQuery.toLowerCase())
  );
  
  const deleteNote = (id) => {
    Alert.alert(
      'Delete Note',
      'Are you sure you want to delete this note?',
      [
        { text: 'Cancel', style: 'cancel' },
        {
          text: 'Delete',
          style: 'destructive',
          onPress: async () => {
            const updatedNotes = notes.filter(note => note.id !== id);
            setNotes(updatedNotes);
            await AsyncStorage.setItem('notes', JSON.stringify(updatedNotes));
          }
        }
      ]
    );
  };  
  const renderNote = ({ item }) => (
    <TouchableOpacity
      style={styles.noteCard}
      onPress={() => navigation.navigate('NoteDetail', { note: item })}
      onLongPress={() => deleteNote(item.id)}
    >
      <View style={styles.noteHeader}>
        <Text style={styles.noteTitle}>{item.title}</Text>
        <Text style={styles.noteCategory}>{item.category}</Text>
      </View>
      <Text style={styles.notePreview} numberOfLines={2}>
        {item.content}
      </Text>
      <Text style={styles.noteDate}>
        {new Date(item.createdAt).toLocaleDateString()}
      </Text>
    </TouchableOpacity>
  );
  
  return (
    <SafeAreaView style={styles.container}>
      <View style={styles.searchContainer}>
        <TextInput
          style={styles.searchInput}
          placeholder="Search notes..."
          value={searchQuery}
          onChangeText={setSearchQuery}
        />
      </View>
      
      <FlatList
        data={filteredNotes}
        renderItem={renderNote}
        keyExtractor={item => item.id}
        contentContainerStyle={styles.notesList}
        ListEmptyComponent={
          <View style={styles.emptyContainer}>
            <Text style={styles.emptyText}>No notes yet</Text>
            <Text style={styles.emptySubtext}>Tap + to create your first note</Text>
          </View>
        }
      />
      
      <TouchableOpacity
        style={styles.fab}
        onPress={() => navigation.navigate('CreateNote')}
      >
        <Text style={styles.fabText}>+</Text>
      </TouchableOpacity>
    </SafeAreaView>
  );
}

// Create/Edit Note Screen
function CreateNoteScreen({ navigation, route }) {
  const existingNote = route.params?.note;
  const [title, setTitle] = useState(existingNote?.title || '');
  const [content, setContent] = useState(existingNote?.content || '');
  const [category, setCategory] = useState(existingNote?.category || 'General');
  
  const categories = ['General', 'Work', 'Personal', 'Ideas', 'Important'];  
  const saveNote = async () => {
    if (!title.trim() || !content.trim()) {
      Alert.alert('Error', 'Please fill in both title and content');
      return;
    }
    
    try {
      const savedNotes = await AsyncStorage.getItem('notes');
      let notes = savedNotes ? JSON.parse(savedNotes) : [];
      
      if (existingNote) {
        // Update existing note
        notes = notes.map(note =>
          note.id === existingNote.id
            ? { ...note, title, content, category, updatedAt: new Date().toISOString() }
            : note
        );
      } else {
        // Create new note
        const newNote = {
          id: Date.now().toString(),
          title,
          content,
          category,
          createdAt: new Date().toISOString(),
          updatedAt: new Date().toISOString()
        };
        notes.unshift(newNote);
      }
      
      await AsyncStorage.setItem('notes', JSON.stringify(notes));
      navigation.navigate('NotesList', { updatedNote: true });
    } catch (error) {
      Alert.alert('Error', 'Failed to save note');
    }
  };
  
  return (
    <SafeAreaView style={styles.container}>
      <View style={styles.formContainer}>
        <TextInput
          style={styles.titleInput}
          placeholder="Note Title"
          value={title}
          onChangeText={setTitle}
        />
        
        <View style={styles.categoryContainer}>
          <Text style={styles.label}>Category:</Text>
          <ScrollView horizontal showsHorizontalScrollIndicator={false}>
            {categories.map(cat => (
              <TouchableOpacity
                key={cat}
                style={[
                  styles.categoryButton,
                  category === cat && styles.selectedCategory
                ]}
                onPress={() => setCategory(cat)}
              >
                <Text style={[
                  styles.categoryText,
                  category === cat && styles.selectedCategoryText
                ]}>
                  {cat}
                </Text>
              </TouchableOpacity>
            ))}
          </ScrollView>
        </View>    </SafeAreaView>
  );
}

// Note Detail Screen
function NoteDetailScreen({ route, navigation }) {
  const { note } = route.params;
  
  React.useLayoutEffect(() => {
    navigation.setOptions({
      headerRight: () => (
        <TouchableOpacity
          onPress={() => navigation.navigate('CreateNote', { note })}
          style={{ marginRight: 15 }}
        >
          <Text style={{ color: '#3498db', fontSize: 16 }}>Edit</Text>
        </TouchableOpacity>
      ),
    });
  }, [navigation, note]);
  
  return (
    <SafeAreaView style={styles.container}>
      <ScrollView style={styles.noteDetailContainer}>
        <View style={styles.noteDetailHeader}>
          <Text style={styles.noteDetailTitle}>{note.title}</Text>
          <View style={styles.categoryBadge}>
            <Text style={styles.categoryBadgeText}>{note.category}</Text>
          </View>
        </View>
        
        <Text style={styles.noteDetailContent}>{note.content}</Text>
        
        <View style={styles.noteMetadata}>
          <Text style={styles.metadataText}>
            Created: {new Date(note.createdAt).toLocaleString()}
          </Text>
          {note.updatedAt && note.updatedAt !== note.createdAt && (
            <Text style={styles.metadataText}>
              Updated: {new Date(note.updatedAt).toLocaleString()}
            </Text>
          )}
        </View>
      </ScrollView>
    </SafeAreaView>
  );
}

// Settings Screen
function SettingsScreen() {
  const [settings, setSettings] = useState({
    darkMode: false,
    fontSize: 'medium',
    autoSave: true
  });
  
  return (
    <SafeAreaView style={styles.container}>
      <Text style={styles.title}>Settings</Text>
      
      <View style={styles.settingItem}>
        <Text style={styles.settingLabel}>Dark Mode</Text>
        <Switch
          value={settings.darkMode}
          onValueChange={(value) => 
            setSettings({...settings, darkMode: value})
          }
        />
      </View>
      
      <View style={styles.settingItem}>
        <Text style={styles.settingLabel}>Auto-save</Text>
        <Switch
          value={settings.autoSave}
          onValueChange={(value) => 
            setSettings({...settings, autoSave: value})
          }
        />
      </View>
      
      <TouchableOpacity 
        style={styles.dangerButton}
        onPress={() => {
          Alert.alert(
            'Clear All Notes',
            'This will delete all your notes. Are you sure?',
            [
              { text: 'Cancel', style: 'cancel' },
              {
                text: 'Clear All',
                style: 'destructive',
                onPress: async () => {
                  await AsyncStorage.removeItem('notes');
                  Alert.alert('Success', 'All notes cleared');
                }
              }
            ]
          );
        }}
      >
        <Text style={styles.dangerButtonText}>Clear All Notes</Text>
      </TouchableOpacity>
    </SafeAreaView>
  );
}
// Create navigators
const Stack = createStackNavigator();
const Tab = createBottomTabNavigator();

// Notes Stack Navigator
function NotesStack() {
  return (
    <Stack.Navigator
      screenOptions={{
        headerStyle: { backgroundColor: '#3498db' },
        headerTintColor: '#fff',
        headerTitleStyle: { fontWeight: 'bold' },
      }}
    >
      <Stack.Screen 
        name="NotesList" 
        component={NotesListScreen}
        options={{ title: 'My Notes' }}
      />
      <Stack.Screen 
        name="CreateNote" 
        component={CreateNoteScreen}
        options={({ route }) => ({
          title: route.params?.note ? 'Edit Note' : 'New Note'
        })}
      />
      <Stack.Screen 
        name="NoteDetail" 
        component={NoteDetailScreen}
        options={{ title: 'Note' }}
      />
    </Stack.Navigator>
  );
}

// Main App with Tab Navigation
export default function App() {
  return (
    <NavigationContainer>
      <Tab.Navigator
        screenOptions={({ route }) => ({
          tabBarIcon: ({ focused, color, size }) => {
            let icon;
            if (route.name === 'Notes') {
              icon = focused ? '📝' : '📄';
            } else if (route.name === 'Settings') {
              icon = '⚙️';
            }
            return <Text style={{ fontSize: size }}>{icon}</Text>;
          },
          tabBarActiveTintColor: '#3498db',
          tabBarInactiveTintColor: 'gray',
        })}
      >
        <Tab.Screen 
          name="Notes" 
          component={NotesStack}
          options={{ headerShown: false }}
        />
        <Tab.Screen 
          name="Settings" 
          component={SettingsScreen}
        />
      </Tab.Navigator>
    </NavigationContainer>
  );
}
const styles = StyleSheet.create({
  container: {
    flex: 1,
    backgroundColor: '#f0f3f7',
  },
  searchContainer: {
    padding: 15,
    backgroundColor: 'white',
    borderBottomWidth: 1,
    borderBottomColor: '#e0e0e0',
  },
  searchInput: {
    backgroundColor: '#f5f5f5',
    padding: 10,
    borderRadius: 8,
    fontSize: 16,
  },
  notesList: {
    padding: 15,
  },
  noteCard: {
    backgroundColor: 'white',
    padding: 15,
    borderRadius: 10,
    marginBottom: 10,
    shadowColor: '#000',
    shadowOffset: { width: 0, height: 2 },
    shadowOpacity: 0.1,
    shadowRadius: 4,
    elevation: 3,
  },
  noteHeader: {
    flexDirection: 'row',
    justifyContent: 'space-between',
    marginBottom: 8,
  },
  noteTitle: {
    fontSize: 18,
    fontWeight: 'bold',
    flex: 1,
  },
  noteCategory: {
    fontSize: 12,
    color: '#3498db',
    backgroundColor: '#e3f2fd',
    paddingHorizontal: 8,
    paddingVertical: 4,
    borderRadius: 12,
  },
  notePreview: {
    fontSize: 14,
    color: '#666',
    marginBottom: 8,
  },
  noteDate: {
    fontSize: 12,
    color: '#999',
  },
  emptyContainer: {
    alignItems: 'center',
    marginTop: 100,
  },
  emptyText: {
    fontSize: 20,
    color: '#999',
    marginBottom: 10,
  },
  emptySubtext: {
    fontSize: 16,
    color: '#bbb',
  },  fab: {
    position: 'absolute',
    bottom: 20,
    right: 20,
    width: 60,
    height: 60,
    borderRadius: 30,
    backgroundColor: '#3498db',
    justifyContent: 'center',
    alignItems: 'center',
    shadowColor: '#000',
    shadowOffset: { width: 0, height: 4 },
    shadowOpacity: 0.3,
    shadowRadius: 6,
    elevation: 8,
  },
  fabText: {
    fontSize: 32,
    color: 'white',
  },
  formContainer: {
    padding: 20,
  },
  titleInput: {
    fontSize: 24,
    fontWeight: 'bold',
    borderBottomWidth: 1,
    borderBottomColor: '#e0e0e0',
    paddingVertical: 10,
    marginBottom: 20,
  },
  label: {
    fontSize: 16,
    fontWeight: 'bold',
    marginBottom: 10,
  },
  categoryContainer: {
    marginBottom: 20,
  },
  categoryButton: {
    paddingHorizontal: 15,
    paddingVertical: 8,
    backgroundColor: '#f0f0f0',
    borderRadius: 20,
    marginRight: 10,
  },
  selectedCategory: {
    backgroundColor: '#3498db',
  },
  categoryText: {
    fontSize: 14,
    color: '#666',
  },
  selectedCategoryText: {
    color: 'white',
  },
  contentInput: {
    fontSize: 16,
    minHeight: 200,
    padding: 15,
    backgroundColor: '#f8f8f8',
    borderRadius: 8,
    marginBottom: 20,
  },  saveButton: {
    backgroundColor: '#27ae60',
    padding: 15,
    borderRadius: 8,
    alignItems: 'center',
  },
  saveButtonText: {
    color: 'white',
    fontSize: 18,
    fontWeight: 'bold',
  },
  noteDetailContainer: {
    padding: 20,
  },
  noteDetailHeader: {
    flexDirection: 'row',
    alignItems: 'center',
    marginBottom: 20,
  },
  noteDetailTitle: {
    fontSize: 28,
    fontWeight: 'bold',
    flex: 1,
  },
  categoryBadge: {
    backgroundColor: '#e3f2fd',
    paddingHorizontal: 12,
    paddingVertical: 6,
    borderRadius: 15,
  },
  categoryBadgeText: {
    color: '#3498db',
    fontSize: 14,
    fontWeight: 'bold',
  },
  noteDetailContent: {
    fontSize: 18,
    lineHeight: 28,
    color: '#333',
    marginBottom: 30,
  },
  noteMetadata: {
    paddingTop: 20,
    borderTopWidth: 1,
    borderTopColor: '#e0e0e0',
  },
  metadataText: {
    fontSize: 12,
    color: '#999',
    marginVertical: 2,
  },
  title: {
    fontSize: 28,
    fontWeight: 'bold',
    marginBottom: 30,
    textAlign: 'center',
  },
  settingItem: {
    flexDirection: 'row',
    justifyContent: 'space-between',
    alignItems: 'center',
    paddingHorizontal: 20,
    paddingVertical: 15,
    backgroundColor: 'white',
    marginBottom: 1,
  },  settingLabel: {
    fontSize: 16,
  },
  dangerButton: {
    backgroundColor: '#e74c3c',
    margin: 20,
    padding: 15,
    borderRadius: 8,
    alignItems: 'center',
  },
  dangerButtonText: {
    color: 'white',
    fontSize: 16,
    fontWeight: 'bold',
  },
});
```

---

### 5. Navigation Best Practices (10 minutes)

#### Navigation Patterns and Tips

```javascript
// 1. Navigation Options
<Stack.Screen 
  name="Screen"
  component={ScreenComponent}
  options={{
    title: 'Custom Title',
    headerStyle: { backgroundColor: '#f4511e' },
    headerTintColor: '#fff',
    headerTitleStyle: { fontWeight: 'bold' },
    headerLeft: () => (
      <Button title="Back" onPress={() => navigation.goBack()} />
    ),
    headerRight: () => (
      <Button title="Info" onPress={() => alert('Info')} />
    ),
  }}
/>

// 2. Dynamic Options
<Stack.Screen 
  name="Profile"
  component={ProfileScreen}
  options={({ route }) => ({
    title: route.params?.name || 'Profile',
    headerStyle: {
      backgroundColor: route.params?.color || '#3498db'
    }
  })}
/>

// 3. Navigation Events
function MyScreen({ navigation }) {
  React.useEffect(() => {
    const unsubscribe = navigation.addListener('focus', () => {
      // Screen focused, refresh data
      console.log('Screen focused');
    });
    
    return unsubscribe;
  }, [navigation]);
}

// 4. Navigation State
const state = navigation.getState();
console.log('Current route:', state.routes[state.index].name);

// 5. Deep Linking
const linking = {
  prefixes: ['myapp://'],
  config: {
    screens: {
      Home: 'home',
      Profile: 'profile/:id',
      Settings: 'settings',
    },
  },
};

<NavigationContainer linking={linking}>
  {/* ... */}
</NavigationContainer>
```
---

### 6. Practice Challenges (10 minutes)

#### Challenge 1: Add a Search Screen
Add a search screen to the notes app that filters notes in real-time.

#### Challenge 2: Implement Favorites
Add ability to mark notes as favorites and show them in a separate tab.

#### Challenge 3: Add Categories Filter
Create a screen that shows notes grouped by category.

---

### 7. Wrap-up and Assessment (5 minutes)

#### Exit Ticket Questions
1. What's the difference between navigate() and push()?
2. How do you pass data between screens?
3. What's the purpose of navigation.goBack()?
4. How do you combine stack and tab navigation?
5. When would you use navigation.replace()?

#### Homework Assignment
Create a "Recipe Book" app with:
1. **Home Screen**: List of recipe categories
2. **Category Screen**: Recipes in that category
3. **Recipe Detail**: Full recipe with ingredients
4. **Add Recipe**: Form to add new recipes
5. **Favorites Tab**: Saved recipes
6. **Search Tab**: Search recipes by name or ingredient

**Requirements:**
- Use both Stack and Tab navigation
- Pass data between screens
- Implement at least one modal screen
- Use AsyncStorage for persistence
- Include proper navigation headers

**Bonus Features:**
- Custom header animations
- Swipe gestures between screens
- Deep linking support
- Custom tab bar
- Drawer navigation

---

## Common Issues and Solutions

| Problem | Possible Cause | Solution |
|---------|---------------|----------|
| Navigation not working | Missing NavigationContainer | Wrap app in NavigationContainer |
| Can't access navigation prop | Component not in navigator | Use useNavigation hook |
| Params undefined | Not passing params | Check navigation.navigate call |
| Screen not updating | Stale params | Use route.params in useEffect |
| Back button missing | First screen in stack | Check navigation structure |
| Tab icons not showing | Wrong property name | Use tabBarIcon in screenOptions |
---

## Extension Activities

### Advanced Navigation Features

```javascript
// Modal Presentation
<Stack.Navigator mode="modal">
  <Stack.Screen name="Home" component={Home} />
  <Stack.Screen 
    name="Modal"
    component={ModalScreen}
    options={{ 
      presentation: 'modal',
      headerShown: false 
    }}
  />
</Stack.Navigator>

// Custom Transitions
<Stack.Screen
  name="Screen"
  component={Screen}
  options={{
    cardStyleInterpolator: ({ current, layouts }) => {
      return {
        cardStyle: {
          transform: [
            {
              translateX: current.progress.interpolate({
                inputRange: [0, 1],
                outputRange: [layouts.screen.width, 0],
              }),
            },
          ],
        },
      };
    },
  }}
/>

// Authentication Flow
function App() {
  const [isSignedIn, setIsSignedIn] = useState(false);
  
  return (
    <NavigationContainer>
      {isSignedIn ? (
        <AppStack />
      ) : (
        <AuthStack />
      )}
    </NavigationContainer>
  );
}
```

---

## Assessment Rubric

| Criteria | Excellent (4) | Good (3) | Satisfactory (2) | Needs Improvement (1) |
|----------|--------------|-----------|------------------|---------------------|
| Navigation Setup | Complex multi-navigator app | Good navigation structure | Basic navigation works | Navigation issues |
| Data Passing | Expert param handling | Good data flow | Basic params work | Data passing problems |
| Screen Organization | Well-organized screens | Good structure | Basic organization | Poor organization |
| User Experience | Smooth, intuitive flow | Good UX | Functional UX | Confusing navigation |
| Code Quality | Clean, reusable code | Good code | Working code | Messy code |
---

## Teacher Notes

### Preparation Checklist
- [ ] Test navigation setup in Snack
- [ ] Create navigation flow diagrams
- [ ] Prepare troubleshooting guide
- [ ] Set up example projects
- [ ] Review common navigation patterns

### Key Teaching Points
1. **NavigationContainer**: Must wrap entire app
2. **Navigation prop**: Available in screen components
3. **Route prop**: Contains params and route info
4. **Stack behavior**: Screens pile on top
5. **Tab behavior**: Screens switch but persist

### Common Misconceptions
1. **All components get navigation**: No, only screens
2. **Params persist forever**: No, only for that screen instance
3. **Can navigate anywhere**: No, only to registered screens
4. **Back always works**: No, not on first screen
5. **Tabs reload on switch**: No, they maintain state

### Pacing Guide
- **First 45 minutes**: Stack navigation
- **Second 45 minutes**: Tabs and project

### Next Lesson Preview
Next class: AsyncStorage - Saving data locally on the device!

---

## Additional Resources

### Navigation Quick Reference

```javascript
// Essential imports
import { NavigationContainer } from '@react-navigation/native';
import { createStackNavigator } from '@react-navigation/stack';
import { createBottomTabNavigator } from '@react-navigation/bottom-tabs';
import { useNavigation, useRoute } from '@react-navigation/native';

// In functional component (not screen)
const navigation = useNavigation();
const route = useRoute();

// Common navigation methods
navigation.navigate('Screen', { data });
navigation.goBack();
navigation.push('Screen');
navigation.pop();
navigation.popToTop();
navigation.replace('Screen');
navigation.reset({ index: 0, routes: [{ name: 'Home' }] });

// Get current screen
const currentScreen = navigation.getCurrentRoute().name;

// Check if can go back
const canGoBack = navigation.canGoBack();
```

**Remember:** Navigation is what makes your app feel like a real app, not just a single page! 🗺️📱