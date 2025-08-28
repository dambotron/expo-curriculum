# Lesson 8: AsyncStorage - Local Data Persistence
**Duration:** 90 minutes (block schedule) or 2 x 45-minute periods
**Module:** App Navigation and Data
**Prerequisites:** Lesson 7 (Navigation)

---

## Quick Reference Card

### AsyncStorage Methods
```javascript
import AsyncStorage from '@react-native-async-storage/async-storage';

// Store data
await AsyncStorage.setItem('key', 'value');
await AsyncStorage.setItem('user', JSON.stringify(userData));

// Retrieve data
const value = await AsyncStorage.getItem('key');
const userData = JSON.parse(await AsyncStorage.getItem('user'));

// Remove data
await AsyncStorage.removeItem('key');

// Clear all data
await AsyncStorage.clear();

// Get all keys
const keys = await AsyncStorage.getAllKeys();

// Multiple operations
await AsyncStorage.multiSet([['key1', 'value1'], ['key2', 'value2']]);
const values = await AsyncStorage.multiGet(['key1', 'key2']);
await AsyncStorage.multiRemove(['key1', 'key2']);

// Merge (for objects)
await AsyncStorage.mergeItem('settings', JSON.stringify({ theme: 'dark' }));
```

### Data Storage Patterns
```javascript
// Saving complex data
const saveData = async (key, data) => {
  try {
    const jsonValue = JSON.stringify(data);
    await AsyncStorage.setItem(key, jsonValue);
    return true;
  } catch (error) {
    console.error('Error saving data:', error);
    return false;
  }
};

// Loading with default value
const loadData = async (key, defaultValue = null) => {
  try {
    const jsonValue = await AsyncStorage.getItem(key);
    return jsonValue != null ? JSON.parse(jsonValue) : defaultValue;
  } catch (error) {
    console.error('Error loading data:', error);
    return defaultValue;
  }
};
```
---

## Learning Objectives
By the end of this lesson, students will be able to:
1. Understand AsyncStorage API and its limitations
2. Save and retrieve different types of data locally
3. Handle data serialization with JSON
4. Implement error handling for storage operations
5. Build apps that persist data between sessions
6. Create data migration and backup strategies

---

## Materials Needed
- Computer with internet access
- Expo Snack account
- Previous lesson code for reference
- Data flow diagram (provided)
- Engineering notebook

---

## Vocabulary
- **AsyncStorage**: Key-value storage system for React Native
- **Persistence**: Data that remains after app closes
- **Serialization**: Converting objects to strings for storage
- **Deserialization**: Converting strings back to objects
- **Key-Value Pair**: Storage format with unique key and associated value
- **JSON**: JavaScript Object Notation for data exchange
- **Cache**: Temporary storage for frequently accessed data
- **Migration**: Moving data to new format or structure
- **Backup**: Copy of data for recovery
- **Local Storage**: Device storage vs cloud storage

---

## Setup Instructions for This Lesson

### Creating Your Lesson 8 Project

1. **Open Expo Snack**
   - Go to https://snack.expo.dev/
   - Sign in to your account

2. **Create New Snack**
   - Click "New Snack" button
   - Name it: "Lesson8-AsyncStorage"

3. **Add Dependencies**
   - Click the three dots menu
   - Select "Add dependencies"
   - Add: `@react-native-async-storage/async-storage`
4. **Initial Setup Test**
   ```javascript
   import React, { useState, useEffect } from 'react';
   import {
     View,
     Text,
     TextInput,
     TouchableOpacity,
     StyleSheet,
     Alert
   } from 'react-native';
   import AsyncStorage from '@react-native-async-storage/async-storage';

   export default function App() {
     const [inputText, setInputText] = useState('');
     const [savedText, setSavedText] = useState('');

     useEffect(() => {
       loadData();
     }, []);

     const loadData = async () => {
       try {
         const value = await AsyncStorage.getItem('myTestKey');
         if (value !== null) {
           setSavedText(value);
         }
       } catch (error) {
         console.error('Error loading data:', error);
       }
     };

     const saveData = async () => {
       try {
         await AsyncStorage.setItem('myTestKey', inputText);
         setSavedText(inputText);
         Alert.alert('Success', 'Data saved!');
       } catch (error) {
         Alert.alert('Error', 'Failed to save data');
       }
     };

     return (
       <View style={styles.container}>
         <Text style={styles.title}>AsyncStorage Test</Text>
         <Text style={styles.label}>Saved Data:</Text>
         <Text style={styles.savedText}>{savedText || 'No data saved yet'}</Text>
         
         <TextInput
           style={styles.input}
           value={inputText}
           onChangeText={setInputText}
           placeholder="Enter text to save"
         />
         
         <TouchableOpacity style={styles.button} onPress={saveData}>
           <Text style={styles.buttonText}>Save Data</Text>
         </TouchableOpacity>
       </View>
     );
   }   
   const styles = StyleSheet.create({
     container: {
       flex: 1,
       padding: 20,
       justifyContent: 'center',
     },
     title: {
       fontSize: 24,
       fontWeight: 'bold',
       marginBottom: 20,
       textAlign: 'center',
     },
     label: {
       fontSize: 16,
       marginBottom: 5,
     },
     savedText: {
       fontSize: 18,
       padding: 10,
       backgroundColor: '#f0f0f0',
       borderRadius: 5,
       marginBottom: 20,
     },
     input: {
       borderWidth: 1,
       borderColor: '#ddd',
       padding: 10,
       borderRadius: 5,
       marginBottom: 20,
     },
     button: {
       backgroundColor: '#3498db',
       padding: 15,
       borderRadius: 5,
       alignItems: 'center',
     },
     buttonText: {
       color: 'white',
       fontSize: 16,
       fontWeight: 'bold',
     },
   });
   ```

5. **Test Your Setup**
   - Save (Ctrl/Cmd + S)
   - Enter some text
   - Click "Save Data"
   - Refresh the app - data persists!

---

## Lesson Structure

### 1. Introduction and Hook (10 minutes)

#### Opening Activity
"Close your favorite app right now. Open it again. Notice how it remembers you? Your login, preferences, recent activity? Where does all that information go when the app closes? How does it remember?"
#### Why Local Storage Matters
1. **User Experience**: Remember preferences and state
2. **Offline Capability**: Work without internet
3. **Performance**: Faster than network requests
4. **Privacy**: Keep sensitive data local
5. **Convenience**: No login required for basic features

#### Real-World Local Storage Examples
- **Spotify**: Downloaded songs for offline playback
- **Instagram**: Draft posts saved locally
- **Games**: Progress saved on device
- **Notes Apps**: All notes stored locally
- **Settings**: Theme, language, preferences

---

### 2. Understanding AsyncStorage (15 minutes)

#### AsyncStorage Fundamentals

**Live Coding Demo - Type along:**

```javascript
import React, { useState, useEffect } from 'react';
import {
  View,
  Text,
  TextInput,
  TouchableOpacity,
  ScrollView,
  StyleSheet,
  Alert
} from 'react-native';
import AsyncStorage from '@react-native-async-storage/async-storage';

export default function App() {
  // State for different data types
  const [username, setUsername] = useState('');
  const [userAge, setUserAge] = useState('');
  const [userPreferences, setUserPreferences] = useState({
    theme: 'light',
    notifications: true,
    language: 'en'
  });
  const [todoList, setTodoList] = useState([]);
  const [newTodo, setNewTodo] = useState('');
  
  // Load all data on app start
  useEffect(() => {
    loadAllData();
  }, []);
  
  const loadAllData = async () => {
    try {
      // Load simple string
      const savedUsername = await AsyncStorage.getItem('username');
      if (savedUsername !== null) {
        setUsername(savedUsername);
      }      
      // Load number (stored as string)
      const savedAge = await AsyncStorage.getItem('userAge');
      if (savedAge !== null) {
        setUserAge(savedAge);
      }
      
      // Load object (JSON)
      const savedPreferences = await AsyncStorage.getItem('preferences');
      if (savedPreferences !== null) {
        setUserPreferences(JSON.parse(savedPreferences));
      }
      
      // Load array (JSON)
      const savedTodos = await AsyncStorage.getItem('todos');
      if (savedTodos !== null) {
        setTodoList(JSON.parse(savedTodos));
      }
      
      console.log('All data loaded successfully');
    } catch (error) {
      console.error('Error loading data:', error);
      Alert.alert('Error', 'Failed to load saved data');
    }
  };
  
  // Save different data types
  const saveUsername = async () => {
    try {
      await AsyncStorage.setItem('username', username);
      Alert.alert('Success', 'Username saved!');
    } catch (error) {
      Alert.alert('Error', 'Failed to save username');
    }
  };
  
  const saveAge = async () => {
    try {
      await AsyncStorage.setItem('userAge', userAge);
      Alert.alert('Success', 'Age saved!');
    } catch (error) {
      Alert.alert('Error', 'Failed to save age');
    }
  };
  
  const savePreferences = async () => {
    try {
      const jsonValue = JSON.stringify(userPreferences);
      await AsyncStorage.setItem('preferences', jsonValue);
      Alert.alert('Success', 'Preferences saved!');
    } catch (error) {
      Alert.alert('Error', 'Failed to save preferences');
    }
  };
  
  const addTodo = async () => {
    if (newTodo.trim() === '') return;    
    const updatedTodos = [...todoList, {
      id: Date.now().toString(),
      text: newTodo,
      completed: false
    }];
    
    try {
      await AsyncStorage.setItem('todos', JSON.stringify(updatedTodos));
      setTodoList(updatedTodos);
      setNewTodo('');
      Alert.alert('Success', 'Todo added!');
    } catch (error) {
      Alert.alert('Error', 'Failed to save todo');
    }
  };
  
  const clearAllData = async () => {
    Alert.alert(
      'Clear All Data',
      'This will delete all saved data. Are you sure?',
      [
        { text: 'Cancel', style: 'cancel' },
        {
          text: 'Clear',
          style: 'destructive',
          onPress: async () => {
            try {
              await AsyncStorage.clear();
              setUsername('');
              setUserAge('');
              setUserPreferences({
                theme: 'light',
                notifications: true,
                language: 'en'
              });
              setTodoList([]);
              Alert.alert('Success', 'All data cleared');
            } catch (error) {
              Alert.alert('Error', 'Failed to clear data');
            }
          }
        }
      ]
    );
  };
  
  // Get storage info
  const getStorageInfo = async () => {
    try {
      const keys = await AsyncStorage.getAllKeys();
      Alert.alert('Storage Info', `Number of stored items: ${keys.length}\n\nKeys: ${keys.join(', ')}`);
    } catch (error) {
      Alert.alert('Error', 'Failed to get storage info');
    }
  };  
  return (
    <ScrollView style={styles.container}>
      <Text style={styles.title}>AsyncStorage Demo</Text>
      
      {/* String Storage */}
      <View style={styles.section}>
        <Text style={styles.sectionTitle}>String Storage</Text>
        <TextInput
          style={styles.input}
          value={username}
          onChangeText={setUsername}
          placeholder="Enter username"
        />
        <TouchableOpacity style={styles.button} onPress={saveUsername}>
          <Text style={styles.buttonText}>Save Username</Text>
        </TouchableOpacity>
      </View>
      
      {/* Number Storage */}
      <View style={styles.section}>
        <Text style={styles.sectionTitle}>Number Storage</Text>
        <TextInput
          style={styles.input}
          value={userAge}
          onChangeText={setUserAge}
          placeholder="Enter age"
          keyboardType="numeric"
        />
        <TouchableOpacity style={styles.button} onPress={saveAge}>
          <Text style={styles.buttonText}>Save Age</Text>
        </TouchableOpacity>
      </View>
      
      {/* Object Storage */}
      <View style={styles.section}>
        <Text style={styles.sectionTitle}>Object Storage (Preferences)</Text>
        <View style={styles.preferenceRow}>
          <Text>Theme: {userPreferences.theme}</Text>
          <TouchableOpacity
            style={styles.toggleButton}
            onPress={() => setUserPreferences({
              ...userPreferences,
              theme: userPreferences.theme === 'light' ? 'dark' : 'light'
            })}
          >
            <Text>Toggle</Text>
          </TouchableOpacity>
        </View>
        <View style={styles.preferenceRow}>
          <Text>Notifications: {userPreferences.notifications ? 'On' : 'Off'}</Text>
          <TouchableOpacity
            style={styles.toggleButton}
            onPress={() => setUserPreferences({
              ...userPreferences,
              notifications: !userPreferences.notifications
            })}
          >
            <Text>Toggle</Text>
          </TouchableOpacity>
        </View>
        <TouchableOpacity style={styles.button} onPress={savePreferences}>
          <Text style={styles.buttonText}>Save Preferences</Text>
        </TouchableOpacity>
      </View>      
      {/* Array Storage */}
      <View style={styles.section}>
        <Text style={styles.sectionTitle}>Array Storage (Todo List)</Text>
        <View style={styles.todoInput}>
          <TextInput
            style={[styles.input, { flex: 1 }]}
            value={newTodo}
            onChangeText={setNewTodo}
            placeholder="Add a todo"
          />
          <TouchableOpacity style={styles.addButton} onPress={addTodo}>
            <Text style={styles.buttonText}>Add</Text>
          </TouchableOpacity>
        </View>
        {todoList.map(todo => (
          <Text key={todo.id} style={styles.todoItem}>
            • {todo.text}
          </Text>
        ))}
      </View>
      
      {/* Storage Management */}
      <View style={styles.section}>
        <Text style={styles.sectionTitle}>Storage Management</Text>
        <TouchableOpacity style={styles.button} onPress={getStorageInfo}>
          <Text style={styles.buttonText}>Get Storage Info</Text>
        </TouchableOpacity>
        <TouchableOpacity style={[styles.button, styles.dangerButton]} onPress={clearAllData}>
          <Text style={styles.buttonText}>Clear All Data</Text>
        </TouchableOpacity>
      </View>
    </ScrollView>
  );
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    padding: 20,
  },
  title: {
    fontSize: 28,
    fontWeight: 'bold',
    textAlign: 'center',
    marginBottom: 20,
  },
  section: {
    backgroundColor: '#f8f8f8',
    padding: 15,
    borderRadius: 10,
    marginBottom: 20,
  },
  sectionTitle: {
    fontSize: 18,
    fontWeight: 'bold',
    marginBottom: 10,
  },
  input: {
    borderWidth: 1,
    borderColor: '#ddd',
    padding: 10,
    borderRadius: 5,
    marginBottom: 10,
  },  button: {
    backgroundColor: '#3498db',
    padding: 10,
    borderRadius: 5,
    alignItems: 'center',
  },
  buttonText: {
    color: 'white',
    fontWeight: 'bold',
  },
  preferenceRow: {
    flexDirection: 'row',
    justifyContent: 'space-between',
    alignItems: 'center',
    marginBottom: 10,
  },
  toggleButton: {
    backgroundColor: '#95a5a6',
    padding: 5,
    borderRadius: 5,
  },
  todoInput: {
    flexDirection: 'row',
    marginBottom: 10,
  },
  addButton: {
    backgroundColor: '#27ae60',
    padding: 10,
    borderRadius: 5,
    marginLeft: 10,
  },
  todoItem: {
    fontSize: 16,
    marginVertical: 5,
  },
  dangerButton: {
    backgroundColor: '#e74c3c',
    marginTop: 10,
  },
});
```

---

### 3. Advanced Storage Patterns (20 minutes)

#### Building a Data Manager

```javascript
import AsyncStorage from '@react-native-async-storage/async-storage';

// Create a reusable storage manager
class StorageManager {
  // Generic save method
  static async save(key, value) {
    try {
      const jsonValue = typeof value === 'string' 
        ? value 
        : JSON.stringify(value);
      await AsyncStorage.setItem(key, jsonValue);
      return { success: true };
    } catch (error) {
      console.error(`Error saving ${key}:`, error);
      return { success: false, error };
    }
  }  
  // Generic load method
  static async load(key, defaultValue = null) {
    try {
      const value = await AsyncStorage.getItem(key);
      if (value === null) return defaultValue;
      
      // Try to parse as JSON, fallback to string
      try {
        return JSON.parse(value);
      } catch {
        return value;
      }
    } catch (error) {
      console.error(`Error loading ${key}:`, error);
      return defaultValue;
    }
  }
  
  // Remove item
  static async remove(key) {
    try {
      await AsyncStorage.removeItem(key);
      return { success: true };
    } catch (error) {
      console.error(`Error removing ${key}:`, error);
      return { success: false, error };
    }
  }
  
  // Check if key exists
  static async exists(key) {
    try {
      const value = await AsyncStorage.getItem(key);
      return value !== null;
    } catch (error) {
      return false;
    }
  }
  
  // Get storage size (approximate)
  static async getSize() {
    try {
      const keys = await AsyncStorage.getAllKeys();
      let totalSize = 0;
      
      for (const key of keys) {
        const value = await AsyncStorage.getItem(key);
        if (value) {
          totalSize += key.length + value.length;
        }
      }
      
      return {
        keys: keys.length,
        approximateSize: `${(totalSize / 1024).toFixed(2)} KB`
      };
    } catch (error) {
      console.error('Error calculating storage size:', error);
      return { keys: 0, approximateSize: '0 KB' };
    }
  }  
  // Batch operations
  static async saveBatch(items) {
    try {
      const pairs = items.map(item => [
        item.key,
        typeof item.value === 'string' 
          ? item.value 
          : JSON.stringify(item.value)
      ]);
      await AsyncStorage.multiSet(pairs);
      return { success: true };
    } catch (error) {
      console.error('Error in batch save:', error);
      return { success: false, error };
    }
  }
  
  // Data migration
  static async migrate(oldKey, newKey, transform = null) {
    try {
      const oldData = await this.load(oldKey);
      if (oldData === null) return { success: false, error: 'No data to migrate' };
      
      const newData = transform ? transform(oldData) : oldData;
      await this.save(newKey, newData);
      await this.remove(oldKey);
      
      return { success: true, data: newData };
    } catch (error) {
      console.error('Error in migration:', error);
      return { success: false, error };
    }
  }
  
  // Backup and restore
  static async backup() {
    try {
      const keys = await AsyncStorage.getAllKeys();
      const result = await AsyncStorage.multiGet(keys);
      
      const backup = {};
      result.forEach(([key, value]) => {
        try {
          backup[key] = JSON.parse(value);
        } catch {
          backup[key] = value;
        }
      });
      
      return { success: true, data: backup, timestamp: new Date().toISOString() };
    } catch (error) {
      console.error('Error creating backup:', error);
      return { success: false, error };
    }
  }
  
  static async restore(backup) {
    try {
      await AsyncStorage.clear();
      const pairs = Object.entries(backup).map(([key, value]) => [
        key,
        typeof value === 'string' ? value : JSON.stringify(value)
      ]);
      await AsyncStorage.multiSet(pairs);
      return { success: true };
    } catch (error) {
      console.error('Error restoring backup:', error);
      return { success: false, error };
    }
  }
}
// Usage Example Component
function AdvancedStorageExample() {
  const [userData, setUserData] = useState(null);
  const [storageInfo, setStorageInfo] = useState(null);
  
  useEffect(() => {
    initializeApp();
  }, []);
  
  const initializeApp = async () => {
    // Load user data with default
    const user = await StorageManager.load('userData', {
      name: 'Guest',
      isFirstTime: true,
      preferences: {}
    });
    setUserData(user);
    
    // Get storage info
    const info = await StorageManager.getSize();
    setStorageInfo(info);
  };
  
  const saveUserData = async () => {
    const result = await StorageManager.save('userData', userData);
    if (result.success) {
      Alert.alert('Success', 'User data saved!');
    }
  };
  
  const performBackup = async () => {
    const backup = await StorageManager.backup();
    if (backup.success) {
      // In real app, you might upload this to cloud
      await StorageManager.save('backup_' + Date.now(), backup);
      Alert.alert('Success', `Backup created with ${Object.keys(backup.data).length} items`);
    }
  };
  
  const migrateData = async () => {
    // Example: Migrate old user format to new format
    const result = await StorageManager.migrate(
      'oldUserData',
      'userData',
      (oldData) => ({
        ...oldData,
        version: 2,
        updatedAt: new Date().toISOString()
      })
    );
    
    if (result.success) {
      Alert.alert('Success', 'Data migrated successfully');
    }
  };
  
  return (
    <View style={styles.container}>
      <Text style={styles.title}>Advanced Storage</Text>
      {storageInfo && (
        <Text>Storage: {storageInfo.keys} keys, ~{storageInfo.approximateSize}</Text>
      )}
      {/* UI components */}
    </View>
  );
}
```    calculateStats();
  }, [entries]);
  
  const loadEntries = async () => {
    try {
      const savedEntries = await AsyncStorage.getItem('journalEntries');
      if (savedEntries !== null) {
        const parsed = JSON.parse(savedEntries);
        setEntries(parsed.sort((a, b) => new Date(b.date) - new Date(a.date)));
      }
    } catch (error) {
      console.error('Error loading entries:', error);
    }
  };
  
  const saveEntries = async (updatedEntries) => {
    try {
      await AsyncStorage.setItem('journalEntries', JSON.stringify(updatedEntries));
      setEntries(updatedEntries.sort((a, b) => new Date(b.date) - new Date(a.date)));
    } catch (error) {
      Alert.alert('Error', 'Failed to save entry');
    }
  };
  
  const calculateStats = () => {
    const totalWords = entries.reduce((sum, entry) => 
      sum + entry.content.split(' ').length, 0
    );
    
    const moodCounts = entries.reduce((counts, entry) => {
      counts[entry.mood] = (counts[entry.mood] || 0) + 1;
      return counts;
    }, {});
    
    const allTags = entries.flatMap(entry => entry.tags);
    const tagCounts = allTags.reduce((counts, tag) => {
      counts[tag] = (counts[tag] || 0) + 1;
      return counts;
    }, {});
    
    const commonTags = Object.entries(tagCounts)
      .sort((a, b) => b[1] - a[1])
      .slice(0, 5)
      .map(([tag]) => tag);
    
    setStats({
      totalEntries: entries.length,
      totalWords,
      moodCounts,
      commonTags
    });
  };
  
  const saveEntry = () => {
    if (!title.trim() || !content.trim()) {
      Alert.alert('Error', 'Please fill in title and content');
      return;
    }
    
    const entry = {
      id: editingEntry ? editingEntry.id : Date.now().toString(),
      title: title.trim(),
      content: content.trim(),
      mood,
      tags: tags.split(',').map(t => t.trim()).filter(t => t),
      date: editingEntry ? editingEntry.date : new Date().toISOString(),
      updatedAt: new Date().toISOString()
    };
    
    let updatedEntries;
    if (editingEntry) {
      updatedEntries = entries.map(e => e.id === entry.id ? entry : e);
    } else {
      updatedEntries = [entry, ...entries];
    }
    
    saveEntries(updatedEntries);
    resetForm();
  };  
  const deleteEntry = (id) => {
    Alert.alert(
      'Delete Entry',
      'Are you sure you want to delete this journal entry?',
      [
        { text: 'Cancel', style: 'cancel' },
        {
          text: 'Delete',
          style: 'destructive',
          onPress: () => {
            const updatedEntries = entries.filter(e => e.id !== id);
            saveEntries(updatedEntries);
          }
        }
      ]
    );
  };
  
  const editEntry = (entry) => {
    setEditingEntry(entry);
    setTitle(entry.title);
    setContent(entry.content);
    setMood(entry.mood);
    setTags(entry.tags.join(', '));
    setModalVisible(true);
  };
  
  const resetForm = () => {
    setModalVisible(false);
    setEditingEntry(null);
    setTitle('');
    setContent('');
    setMood('neutral');
    setTags('');
  };
  
  const exportData = async () => {
    try {
      const backup = {
        version: 1,
        exportDate: new Date().toISOString(),
        entries,
        stats
      };
      
      // In a real app, you might share this via email or save to cloud
      await AsyncStorage.setItem('journalBackup', JSON.stringify(backup));
      Alert.alert('Success', `Exported ${entries.length} entries`);
    } catch (error) {
      Alert.alert('Error', 'Failed to export data');
    }
  };
  
  const filteredEntries = entries.filter(entry =>
    entry.title.toLowerCase().includes(searchQuery.toLowerCase()) ||
    entry.content.toLowerCase().includes(searchQuery.toLowerCase()) ||
    entry.tags.some(tag => tag.toLowerCase().includes(searchQuery.toLowerCase()))
  );
  
  const renderEntry = ({ item }) => {
    const moodData = moods.find(m => m.name === item.mood) || moods[4];
    
    return (
      <TouchableOpacity
        style={styles.entryCard}
        onPress={() => editEntry(item)}
        onLongPress={() => deleteEntry(item.id)}
      >        <View style={styles.entryHeader}>
          <View style={styles.entryTitleRow}>
            <Text style={styles.entryMood}>{moodData.emoji}</Text>
            <Text style={styles.entryTitle}>{item.title}</Text>
          </View>
          <Text style={styles.entryDate}>
            {new Date(item.date).toLocaleDateString()}
          </Text>
        </View>
        
        <Text style={styles.entryContent} numberOfLines={3}>
          {item.content}
        </Text>
        
        {item.tags.length > 0 && (
          <View style={styles.tagContainer}>
            {item.tags.map((tag, index) => (
              <View key={index} style={styles.tag}>
                <Text style={styles.tagText}>#{tag}</Text>
              </View>
            ))}
          </View>
        )}
      </TouchableOpacity>
    );
  };
  
  return (
    <SafeAreaView style={styles.container}>
      {/* Header */}
      <View style={styles.header}>
        <Text style={styles.title}>My Journal</Text>
        <View style={styles.statsRow}>
          <Text style={styles.statText}>{stats.totalEntries} entries</Text>
          <Text style={styles.statText}>{stats.totalWords} words</Text>
        </View>
      </View>
      
      {/* Search Bar */}
      <View style={styles.searchContainer}>
        <TextInput
          style={styles.searchInput}
          placeholder="Search entries..."
          value={searchQuery}
          onChangeText={setSearchQuery}
        />
      </View>
      
      {/* Mood Stats */}
      <ScrollView horizontal showsHorizontalScrollIndicator={false} style={styles.moodStats}>
        {moods.map(mood => {
          const count = stats.moodCounts[mood.name] || 0;
          if (count === 0) return null;
          return (
            <View key={mood.name} style={styles.moodStat}>
              <Text style={styles.moodStatEmoji}>{mood.emoji}</Text>
              <Text style={styles.moodStatCount}>{count}</Text>
            </View>
          );
        })}
      </ScrollView>      
      {/* Entries List */}
      <FlatList
        data={filteredEntries}
        renderItem={renderEntry}
        keyExtractor={item => item.id}
        contentContainerStyle={styles.entriesList}
        ListEmptyComponent={
          <View style={styles.emptyState}>
            <Text style={styles.emptyText}>No journal entries yet</Text>
            <Text style={styles.emptySubtext}>Tap + to write your first entry</Text>
          </View>
        }
      />
      
      {/* Action Buttons */}
      <View style={styles.actionButtons}>
        <TouchableOpacity style={styles.exportButton} onPress={exportData}>
          <Text style={styles.exportButtonText}>📤 Export</Text>
        </TouchableOpacity>
        <TouchableOpacity 
          style={styles.fab}
          onPress={() => setModalVisible(true)}
        >
          <Text style={styles.fabText}>+</Text>
        </TouchableOpacity>
      </View>
      
      {/* Add/Edit Modal */}
      <Modal
        animationType="slide"
        transparent={false}
        visible={modalVisible}
        onRequestClose={resetForm}
      >
        <SafeAreaView style={styles.modalContainer}>
          <View style={styles.modalHeader}>
            <TouchableOpacity onPress={resetForm}>
              <Text style={styles.cancelButton}>Cancel</Text>
            </TouchableOpacity>
            <Text style={styles.modalTitle}>
              {editingEntry ? 'Edit Entry' : 'New Entry'}
            </Text>
            <TouchableOpacity onPress={saveEntry}>
              <Text style={styles.saveButton}>Save</Text>
            </TouchableOpacity>
          </View>
          
          <ScrollView style={styles.modalContent}>
            <TextInput
              style={styles.titleInput}
              placeholder="Entry Title"
              value={title}
              onChangeText={setTitle}
            />
            
            <Text style={styles.label}>How are you feeling?</Text>
            <View style={styles.moodSelector}>
              {moods.map(m => (
                <TouchableOpacity
                  key={m.name}
                  style={[
                    styles.moodButton,
                    mood === m.name && { backgroundColor: m.color }
                  ]}
                  onPress={() => setMood(m.name)}
                >
                  <Text style={styles.moodEmoji}>{m.emoji}</Text>
                </TouchableOpacity>
              ))}
            </View>            
            <TextInput
              style={styles.contentInput}
              placeholder="Write your thoughts..."
              value={content}
              onChangeText={setContent}
              multiline
              textAlignVertical="top"
            />
            
            <TextInput
              style={styles.tagsInput}
              placeholder="Tags (comma-separated)"
              value={tags}
              onChangeText={setTags}
            />
          </ScrollView>
        </SafeAreaView>
      </Modal>
    </SafeAreaView>
  );
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    backgroundColor: '#f5f5f5',
  },
  header: {
    backgroundColor: '#6B46C1',
    padding: 20,
    paddingTop: 10,
  },
  title: {
    fontSize: 28,
    fontWeight: 'bold',
    color: 'white',
  },
  statsRow: {
    flexDirection: 'row',
    marginTop: 5,
  },
  statText: {
    color: 'rgba(255,255,255,0.8)',
    marginRight: 20,
  },
  searchContainer: {
    backgroundColor: 'white',
    padding: 10,
    borderBottomWidth: 1,
    borderBottomColor: '#e0e0e0',
  },
  searchInput: {
    backgroundColor: '#f0f0f0',
    padding: 10,
    borderRadius: 8,
    fontSize: 16,
  },
  moodStats: {
    backgroundColor: 'white',
    paddingVertical: 10,
    paddingHorizontal: 15,
    maxHeight: 60,
  },  moodStat: {
    alignItems: 'center',
    marginRight: 20,
  },
  moodStatEmoji: {
    fontSize: 24,
  },
  moodStatCount: {
    fontSize: 12,
    color: '#666',
  },
  entriesList: {
    padding: 15,
  },
  entryCard: {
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
  entryHeader: {
    flexDirection: 'row',
    justifyContent: 'space-between',
    marginBottom: 8,
  },
  entryTitleRow: {
    flexDirection: 'row',
    alignItems: 'center',
    flex: 1,
  },
  entryMood: {
    fontSize: 20,
    marginRight: 8,
  },
  entryTitle: {
    fontSize: 18,
    fontWeight: 'bold',
    flex: 1,
  },
  entryDate: {
    fontSize: 12,
    color: '#999',
  },
  entryContent: {
    fontSize: 14,
    color: '#666',
    lineHeight: 20,
  },
  tagContainer: {
    flexDirection: 'row',
    flexWrap: 'wrap',
    marginTop: 8,
  },
  tag: {
    backgroundColor: '#E8E4F3',
    paddingHorizontal: 8,
    paddingVertical: 4,
    borderRadius: 12,
    marginRight: 5,
    marginBottom: 5,
  },  tagText: {
    fontSize: 12,
    color: '#6B46C1',
  },
  emptyState: {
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
  },
  actionButtons: {
    position: 'absolute',
    bottom: 20,
    right: 20,
    flexDirection: 'row',
    alignItems: 'flex-end',
  },
  exportButton: {
    backgroundColor: '#9CA3AF',
    paddingHorizontal: 15,
    paddingVertical: 10,
    borderRadius: 20,
    marginRight: 10,
  },
  exportButtonText: {
    color: 'white',
    fontWeight: 'bold',
  },
  fab: {
    width: 60,
    height: 60,
    borderRadius: 30,
    backgroundColor: '#6B46C1',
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
  modalContainer: {
    flex: 1,
    backgroundColor: 'white',
  },
  modalHeader: {
    flexDirection: 'row',
    justifyContent: 'space-between',
    alignItems: 'center',
    padding: 15,
    borderBottomWidth: 1,
    borderBottomColor: '#e0e0e0',
  },  modalTitle: {
    fontSize: 18,
    fontWeight: 'bold',
  },
  cancelButton: {
    color: '#999',
    fontSize: 16,
  },
  saveButton: {
    color: '#6B46C1',
    fontSize: 16,
    fontWeight: 'bold',
  },
  modalContent: {
    padding: 20,
  },
  titleInput: {
    fontSize: 24,
    fontWeight: 'bold',
    marginBottom: 20,
    borderBottomWidth: 1,
    borderBottomColor: '#e0e0e0',
    paddingVertical: 10,
  },
  label: {
    fontSize: 16,
    fontWeight: 'bold',
    marginBottom: 10,
    color: '#333',
  },
  moodSelector: {
    flexDirection: 'row',
    flexWrap: 'wrap',
    marginBottom: 20,
  },
  moodButton: {
    width: 50,
    height: 50,
    borderRadius: 25,
    justifyContent: 'center',
    alignItems: 'center',
    margin: 5,
    backgroundColor: '#f0f0f0',
  },
  moodEmoji: {
    fontSize: 28,
  },
  contentInput: {
    fontSize: 16,
    minHeight: 200,
    marginBottom: 20,
    padding: 10,
    backgroundColor: '#f8f8f8',
    borderRadius: 8,
  },
  tagsInput: {
    fontSize: 16,
    padding: 10,
    backgroundColor: '#f8f8f8',
    borderRadius: 8,
    marginBottom: 20,
  },
});
```
---

### 5. Best Practices and Common Pitfalls (10 minutes)

#### AsyncStorage Best Practices

```javascript
// 1. Always use try-catch
const safeStorage = {
  async save(key, value) {
    try {
      await AsyncStorage.setItem(key, JSON.stringify(value));
      return true;
    } catch (error) {
      console.error('Storage Error:', error);
      return false;
    }
  },
  
  async load(key, defaultValue) {
    try {
      const value = await AsyncStorage.getItem(key);
      return value ? JSON.parse(value) : defaultValue;
    } catch (error) {
      console.error('Load Error:', error);
      return defaultValue;
    }
  }
};

// 2. Size limitations (6MB on Android, 10MB on iOS)
const checkStorageSize = async () => {
  const keys = await AsyncStorage.getAllKeys();
  if (keys.length > 1000) {
    console.warn('Consider cleaning up old data');
  }
};

// 3. Don't store sensitive data unencrypted
// BAD: Storing passwords directly
await AsyncStorage.setItem('password', userPassword);

// BETTER: Use secure storage libraries or encrypt
// Consider: expo-secure-store for sensitive data

// 4. Use versioning for data structures
const saveWithVersion = async (key, data) => {
  const versionedData = {
    version: 1,
    data,
    savedAt: new Date().toISOString()
  };
  await AsyncStorage.setItem(key, JSON.stringify(versionedData));
};

// 5. Clean up old data
const cleanOldData = async (daysToKeep = 30) => {
  const keys = await AsyncStorage.getAllKeys();
  const cutoffDate = new Date();
  cutoffDate.setDate(cutoffDate.getDate() - daysToKeep);
  
  for (const key of keys) {
    if (key.startsWith('temp_')) {
      const data = await AsyncStorage.getItem(key);
      const parsed = JSON.parse(data);
      if (new Date(parsed.date) < cutoffDate) {
        await AsyncStorage.removeItem(key);
      }
    }
  }
};
```
---

### 6. Practice Challenges (10 minutes)

#### Challenge 1: Settings Manager
Create a settings component that saves user preferences:
```javascript
const SettingsManager = () => {
  const [settings, setSettings] = useState({
    darkMode: false,
    notifications: true,
    language: 'en',
    fontSize: 'medium'
  });
  
  // Auto-save when settings change
  useEffect(() => {
    AsyncStorage.setItem('userSettings', JSON.stringify(settings));
  }, [settings]);
  
  // Load on mount
  useEffect(() => {
    AsyncStorage.getItem('userSettings').then(saved => {
      if (saved) setSettings(JSON.parse(saved));
    });
  }, []);
};
```

#### Challenge 2: Favorites System
Implement a favorites feature for any list:
```javascript
const useFavorites = (storageKey) => {
  const [favorites, setFavorites] = useState([]);
  
  const toggleFavorite = async (itemId) => {
    const updated = favorites.includes(itemId)
      ? favorites.filter(id => id !== itemId)
      : [...favorites, itemId];
    
    setFavorites(updated);
    await AsyncStorage.setItem(storageKey, JSON.stringify(updated));
  };
  
  return { favorites, toggleFavorite };
};
```

#### Challenge 3: Data Cache
Create a cache system with expiration:
```javascript
const cache = {
  async set(key, data, expiresInMinutes = 60) {
    const cacheData = {
      data,
      expires: Date.now() + (expiresInMinutes * 60 * 1000)
    };
    await AsyncStorage.setItem(`cache_${key}`, JSON.stringify(cacheData));
  },
  
  async get(key) {
    const cached = await AsyncStorage.getItem(`cache_${key}`);
    if (!cached) return null;
    
    const { data, expires } = JSON.parse(cached);
    if (Date.now() > expires) {
      await AsyncStorage.removeItem(`cache_${key}`);
      return null;
    }
    return data;
  }
};
```
---

### 7. Wrap-up and Assessment (5 minutes)

#### Exit Ticket Questions
1. What's the difference between AsyncStorage and regular variables?
2. Why do we need to stringify objects before saving?
3. What are the size limitations of AsyncStorage?
4. How do you handle errors in storage operations?
5. When should you NOT use AsyncStorage?

#### Homework Assignment
Create a "Habit Tracker" app with:
1. **Add Habits**: Create new habits to track
2. **Daily Check-ins**: Mark habits as complete
3. **Streak Tracking**: Count consecutive days
4. **Statistics**: Show completion rates
5. **History**: View past performance
6. **Export Data**: Backup all data

**Requirements:**
- Use AsyncStorage for all persistence
- Handle all errors gracefully
- Implement data versioning
- Clean up old data (>30 days)
- Create backup/restore functionality

**Bonus Features:**
- Data encryption for sensitive habits
- Cloud backup integration
- Data visualization charts
- Reminder notifications
- Import from CSV

---

## Common Issues and Solutions

| Problem | Possible Cause | Solution |
|---------|---------------|----------|
| Data not persisting | Not awaiting async calls | Always use await with AsyncStorage |
| JSON parse errors | Invalid JSON string | Use try-catch when parsing |
| Storage full | Too much data | Implement data cleanup |
| Slow performance | Reading too frequently | Cache in state, batch operations |
| Data corruption | Partial writes | Use transactions for multiple operations |
| Lost data | No error handling | Always include fallback values |

---

## Assessment Rubric

| Criteria | Excellent (4) | Good (3) | Satisfactory (2) | Needs Improvement (1) |
|----------|--------------|-----------|------------------|---------------------|
| Storage Implementation | Complex data structures | Good storage usage | Basic storage works | Storage issues |
| Error Handling | Comprehensive error handling | Good error handling | Some error handling | No error handling |
| Data Management | Migration, backup, cleanup | Good data practices | Basic data storage | Poor data management |
| Performance | Optimized storage operations | Good performance | Acceptable performance | Slow operations |
| Code Quality | Clean, reusable storage layer | Good organization | Working code | Messy implementation |
---

## Teacher Notes

### Key Teaching Points
1. **AsyncStorage is asynchronous**: Always use async/await
2. **Everything is strings**: Must serialize/deserialize
3. **Limited storage**: ~6-10MB depending on platform
4. **Not secure**: Don't store passwords or sensitive data
5. **Persistence**: Data survives app restarts

### Common Misconceptions
1. **Storage is unlimited**: No, has size limits
2. **Data is secure**: No, it's plain text
3. **Can store any type**: No, only strings
4. **Instant operations**: No, they're asynchronous
5. **Automatic cleanup**: No, must manage manually

### Next Lesson Preview
Next class: Working with APIs - Connecting to the internet!

**Remember:** Local storage is what makes your app feel smart and personal! 💾📱