# Lesson 4: Introduction to React Native Components
**Duration:** 90 minutes (block schedule) or 2 x 45-minute periods
**Module:** React Native Fundamentals
**Prerequisites:** Lessons 1-3 (JavaScript Foundations)

---

## Quick Reference Card

### Component Syntax
```javascript
// Functional Component
function MyComponent(props) {
  return (
    <View>
      <Text>{props.title}</Text>
    </View>
  );
}

// Arrow Function Component
const MyComponent = (props) => {
  return (
    <View>
      <Text>{props.title}</Text>
    </View>
  );
};

// Component with Destructured Props
const MyComponent = ({ title, subtitle }) => {
  return (
    <View>
      <Text>{title}</Text>
      <Text>{subtitle}</Text>
    </View>
  );
};

// Using the Component
<MyComponent title="Hello" subtitle="World" />
```

### Core Components
| Component | Purpose | Example |
|-----------|---------|---------|
| View | Container | `<View style={styles.container}>` |
| Text | Display text | `<Text>Hello</Text>` |
| Image | Show images | `<Image source={{uri: 'url'}} />` |
| ScrollView | Scrollable content | `<ScrollView>...</ScrollView>` |
| TouchableOpacity | Pressable element | `<TouchableOpacity onPress={handlePress}>` |
| TextInput | User input | `<TextInput value={text} onChangeText={setText} />` |
| SafeAreaView | Safe area container | `<SafeAreaView>...</SafeAreaView>` |

### Props Reference
```javascript
// Passing props
<Component 
  stringProp="text"
  numberProp={42}
  booleanProp={true}
  arrayProp={[1, 2, 3]}
  objectProp={{key: 'value'}}
  functionProp={() => console.log('clicked')}
/>
// Receiving props
function Component(props) {
  // Access: props.stringProp, props.numberProp, etc.
}

// With destructuring
function Component({ stringProp, numberProp }) {
  // Direct access: stringProp, numberProp
}

// Default props
const Component = ({ title = "Default Title", color = "blue" }) => {
  // Use defaults if props not provided
};
```

---

## Learning Objectives
By the end of this lesson, students will be able to:
1. Understand what components are and why they're important
2. Create custom functional components
3. Pass and receive props effectively
4. Build reusable UI components
5. Compose complex UIs from simple components
6. Apply component best practices

---

## Materials Needed
- Computer with internet access
- Expo Snack account
- Previous lesson code for reference
- Component hierarchy diagram (provided)
- Engineering notebook

---

## Vocabulary
- **Component**: Reusable piece of UI code
- **Props**: Properties passed to components (like function parameters)
- **Functional Component**: Component defined as a function
- **JSX**: JavaScript XML syntax for writing UI
- **Component Tree**: Hierarchy of nested components
- **Composition**: Building complex UI from simple components
- **Reusability**: Using the same component in multiple places
- **Children**: Components or content nested inside a component
- **Parent/Child**: Relationship between components
- **Prop Drilling**: Passing props through multiple levels
---

## Setup Instructions for This Lesson

### Creating Your Lesson 4 Project

1. **Open Expo Snack**
   - Go to https://snack.expo.dev/
   - Sign in to your account

2. **Create New Snack**
   - Click "New Snack" button
   - Name it: "Lesson4-Components"

3. **Initial Setup Test**
   ```javascript
   import React from 'react';
   import { View, Text, StyleSheet, SafeAreaView } from 'react-native';

   export default function App() {
     console.log("Lesson 4: React Native Components");
     
     return (
       <SafeAreaView style={styles.container}>
         <Text style={styles.title}>Component Workshop</Text>
         <Text style={styles.subtitle}>Building Reusable UI</Text>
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
       marginTop: 50,
       color: '#2c3e50',
     },
     subtitle: {
       fontSize: 16,
       textAlign: 'center',
       color: '#7f8c8d',
       marginTop: 10,
     },
   });
   ```

4. **Test Your Setup**
   - Save (Ctrl/Cmd + S)
   - Check preview updates
   - See "Component Workshop" title
---

## Lesson Structure

### 1. Introduction and Hook (10 minutes)

#### Opening Activity
"Open Instagram or Twitter on your phone. Notice how posts all look similar? Each has a profile picture, username, content, and buttons. How do you think they build thousands of these without copying code each time?"

#### What Are Components?
- **Building Blocks**: Like LEGO pieces for apps
- **Reusable**: Write once, use many times
- **Customizable**: Same structure, different content
- **Composable**: Combine simple components into complex UIs

#### Real-World Component Examples
- **Instagram Post**: Avatar + Username + Image + Like Button + Comments
- **YouTube Video Card**: Thumbnail + Title + Channel + Views + Duration
- **Amazon Product**: Image + Title + Price + Rating + Add to Cart
- **Twitter Tweet**: Avatar + Name + Handle + Text + Actions

#### Why Components Matter
1. **Don't Repeat Yourself (DRY)**: Write code once
2. **Consistency**: Same look across your app
3. **Maintenance**: Fix bugs in one place
4. **Team Work**: Different people can work on different components
5. **Testing**: Test components individually

---

### 2. Your First Custom Component (15 minutes)

#### Creating a Simple Component

**Live Coding Demo - Type along:**

```javascript
import React from 'react';
import { View, Text, StyleSheet, SafeAreaView } from 'react-native';

// STEP 1: Create a custom component
const Greeting = () => {
  return (
    <View style={styles.greetingContainer}>
      <Text style={styles.greetingText}>Hello, World!</Text>
    </View>
  );
};
// STEP 2: Use the component in your App
export default function App() {
  return (
    <SafeAreaView style={styles.container}>
      <Text style={styles.title}>Component Demo</Text>
      
      {/* Using our custom component */}
      <Greeting />
      <Greeting />
      <Greeting />
      {/* Notice we can use it multiple times! */}
    </SafeAreaView>
  );
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    backgroundColor: '#f0f3f7',
    padding: 20,
  },
  title: {
    fontSize: 24,
    fontWeight: 'bold',
    textAlign: 'center',
    marginBottom: 20,
  },
  greetingContainer: {
    backgroundColor: 'white',
    padding: 15,
    marginVertical: 5,
    borderRadius: 8,
    shadowColor: '#000',
    shadowOffset: { width: 0, height: 2 },
    shadowOpacity: 0.1,
    shadowRadius: 4,
    elevation: 3,
  },
  greetingText: {
    fontSize: 18,
    color: '#2c3e50',
  },
});
```

#### Key Concepts
1. **Component Name**: Always starts with capital letter
2. **Return JSX**: Component must return JSX
3. **Reusable**: Can use component multiple times
4. **Independent**: Each instance is separate
---

### 3. Props - Making Components Dynamic (20 minutes)

#### Understanding Props

```javascript
import React from 'react';
import { View, Text, StyleSheet, SafeAreaView, Image } from 'react-native';

// Component that accepts props
const UserCard = (props) => {
  return (
    <View style={styles.card}>
      <Text style={styles.userName}>{props.name}</Text>
      <Text style={styles.userRole}>{props.role}</Text>
      <Text style={styles.userEmail}>{props.email}</Text>
    </View>
  );
};

// Better way: Destructure props
const BetterUserCard = ({ name, role, email }) => {
  return (
    <View style={styles.card}>
      <Text style={styles.userName}>{name}</Text>
      <Text style={styles.userRole}>{role}</Text>
      <Text style={styles.userEmail}>{email}</Text>
    </View>
  );
};

// Component with default props
const ProfileCard = ({ 
  name = "Anonymous User", 
  role = "Member", 
  email = "no-email@example.com",
  avatar = "https://via.placeholder.com/100"
}) => {
  return (
    <View style={styles.profileCard}>
      <Image 
        source={{ uri: avatar }}
        style={styles.avatar}
      />
      <View style={styles.profileInfo}>
        <Text style={styles.profileName}>{name}</Text>
        <Text style={styles.profileRole}>{role}</Text>
        <Text style={styles.profileEmail}>{email}</Text>
      </View>
    </View>
  );
};
export default function App() {
  // Data to pass as props
  const users = [
    { id: 1, name: "Alice Johnson", role: "Designer", email: "alice@design.com" },
    { id: 2, name: "Bob Smith", role: "Developer", email: "bob@code.com" },
    { id: 3, name: "Charlie Davis", role: "Manager", email: "charlie@manage.com" }
  ];
  
  return (
    <SafeAreaView style={styles.container}>
      <Text style={styles.title}>Team Directory</Text>
      
      {/* Passing props to components */}
      {users.map(user => (
        <ProfileCard
          key={user.id}
          name={user.name}
          role={user.role}
          email={user.email}
        />
      ))}
      
      {/* Component with default props */}
      <ProfileCard /> 
    </SafeAreaView>
  );
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    backgroundColor: '#f0f3f7',
    padding: 20,
  },
  title: {
    fontSize: 28,
    fontWeight: 'bold',
    textAlign: 'center',
    marginBottom: 20,
    color: '#2c3e50',
  },
  card: {
    backgroundColor: 'white',
    padding: 15,
    marginVertical: 8,
    borderRadius: 10,
    shadowColor: '#000',
    shadowOffset: { width: 0, height: 2 },
    shadowOpacity: 0.1,
    shadowRadius: 4,
    elevation: 3,
  },  userName: {
    fontSize: 18,
    fontWeight: 'bold',
    color: '#2c3e50',
  },
  userRole: {
    fontSize: 14,
    color: '#3498db',
    marginTop: 4,
  },
  userEmail: {
    fontSize: 14,
    color: '#7f8c8d',
    marginTop: 4,
  },
  profileCard: {
    backgroundColor: 'white',
    padding: 15,
    marginVertical: 8,
    borderRadius: 10,
    flexDirection: 'row',
    alignItems: 'center',
    shadowColor: '#000',
    shadowOffset: { width: 0, height: 2 },
    shadowOpacity: 0.1,
    shadowRadius: 4,
    elevation: 3,
  },
  avatar: {
    width: 60,
    height: 60,
    borderRadius: 30,
    marginRight: 15,
  },
  profileInfo: {
    flex: 1,
  },
  profileName: {
    fontSize: 18,
    fontWeight: 'bold',
    color: '#2c3e50',
  },
  profileRole: {
    fontSize: 14,
    color: '#3498db',
    marginTop: 2,
  },
  profileEmail: {
    fontSize: 14,
    color: '#7f8c8d',
    marginTop: 2,
  },
});
```
#### Props Best Practices

```javascript
// ❌ DON'T: Modify props
const BadComponent = (props) => {
  props.name = "Changed Name"; // This will cause an error!
  return <Text>{props.name}</Text>;
};

// ✅ DO: Use props as read-only
const GoodComponent = (props) => {
  const displayName = props.name.toUpperCase();
  return <Text>{displayName}</Text>;
};

// ✅ DO: Validate prop types (conceptually)
const TypedComponent = ({ 
  name,      // expects string
  age,       // expects number
  isActive,  // expects boolean
  items,     // expects array
  onPress    // expects function
}) => {
  // Component implementation
};

// ✅ DO: Use meaningful prop names
<Button 
  title="Click Me"        // Clear what this is
  onPress={handleClick}   // Clear this is event handler
  disabled={false}        // Clear boolean
  style={buttonStyle}     // Clear this is styling
/>
```

---

### 4. Component Composition (20 minutes)

#### Building Complex UIs from Simple Components

```javascript
import React from 'react';
import { 
  View, 
  Text, 
  StyleSheet, 
  TouchableOpacity, 
  ScrollView,
  SafeAreaView 
} from 'react-native';

// Small, focused components
const Badge = ({ text, color = '#3498db' }) => (
  <View style={[styles.badge, { backgroundColor: color }]}>
    <Text style={styles.badgeText}>{text}</Text>
  </View>
);
const Button = ({ title, onPress, variant = 'primary' }) => {
  const buttonStyle = variant === 'primary' 
    ? styles.primaryButton 
    : styles.secondaryButton;
  const textStyle = variant === 'primary'
    ? styles.primaryButtonText
    : styles.secondaryButtonText;
    
  return (
    <TouchableOpacity style={buttonStyle} onPress={onPress}>
      <Text style={textStyle}>{title}</Text>
    </TouchableOpacity>
  );
};

const StatItem = ({ label, value }) => (
  <View style={styles.statItem}>
    <Text style={styles.statValue}>{value}</Text>
    <Text style={styles.statLabel}>{label}</Text>
  </View>
);

const Header = ({ title, subtitle }) => (
  <View style={styles.header}>
    <Text style={styles.headerTitle}>{title}</Text>
    {subtitle && <Text style={styles.headerSubtitle}>{subtitle}</Text>}
  </View>
);

// Compose components into larger component
const UserProfile = ({ user }) => {
  const handleFollow = () => {
    console.log(`Following ${user.name}`);
  };
  
  const handleMessage = () => {
    console.log(`Messaging ${user.name}`);
  };
  
  return (
    <View style={styles.profileContainer}>
      <Header 
        title={user.name}
        subtitle={`@${user.username}`}
      />
      
      <View style={styles.badgeContainer}>
        {user.badges.map((badge, index) => (
          <Badge 
            key={index}
            text={badge.text}
            color={badge.color}
          />
        ))}
      </View>      
      <Text style={styles.bio}>{user.bio}</Text>
      
      <View style={styles.statsContainer}>
        <StatItem label="Posts" value={user.posts} />
        <StatItem label="Followers" value={user.followers} />
        <StatItem label="Following" value={user.following} />
      </View>
      
      <View style={styles.buttonContainer}>
        <Button 
          title="Follow"
          onPress={handleFollow}
          variant="primary"
        />
        <Button 
          title="Message"
          onPress={handleMessage}
          variant="secondary"
        />
      </View>
    </View>
  );
};

// Main App using composed components
export default function App() {
  const userData = {
    name: "Sarah Chen",
    username: "sarahcodes",
    bio: "Full-stack developer | React Native enthusiast | Coffee lover ☕",
    badges: [
      { text: "Pro", color: "#9b59b6" },
      { text: "Verified", color: "#3498db" },
      { text: "Top Contributor", color: "#27ae60" }
    ],
    posts: "127",
    followers: "2.5K",
    following: "389"
  };
  
  return (
    <SafeAreaView style={styles.container}>
      <ScrollView showsVerticalScrollIndicator={false}>
        <UserProfile user={userData} />
      </ScrollView>
    </SafeAreaView>
  );
}
const styles = StyleSheet.create({
  container: {
    flex: 1,
    backgroundColor: '#f0f3f7',
  },
  profileContainer: {
    backgroundColor: 'white',
    margin: 20,
    borderRadius: 15,
    padding: 20,
    shadowColor: '#000',
    shadowOffset: { width: 0, height: 4 },
    shadowOpacity: 0.1,
    shadowRadius: 8,
    elevation: 5,
  },
  header: {
    alignItems: 'center',
    marginBottom: 15,
  },
  headerTitle: {
    fontSize: 24,
    fontWeight: 'bold',
    color: '#2c3e50',
  },
  headerSubtitle: {
    fontSize: 16,
    color: '#7f8c8d',
    marginTop: 4,
  },
  badgeContainer: {
    flexDirection: 'row',
    justifyContent: 'center',
    marginBottom: 15,
    flexWrap: 'wrap',
  },
  badge: {
    paddingHorizontal: 12,
    paddingVertical: 6,
    borderRadius: 15,
    margin: 4,
  },
  badgeText: {
    color: 'white',
    fontSize: 12,
    fontWeight: 'bold',
  },
  bio: {
    fontSize: 16,
    color: '#34495e',
    textAlign: 'center',
    marginBottom: 20,
    lineHeight: 24,
  },  statsContainer: {
    flexDirection: 'row',
    justifyContent: 'space-around',
    marginBottom: 20,
    paddingVertical: 15,
    borderTopWidth: 1,
    borderBottomWidth: 1,
    borderColor: '#ecf0f1',
  },
  statItem: {
    alignItems: 'center',
  },
  statValue: {
    fontSize: 20,
    fontWeight: 'bold',
    color: '#2c3e50',
  },
  statLabel: {
    fontSize: 14,
    color: '#7f8c8d',
    marginTop: 4,
  },
  buttonContainer: {
    flexDirection: 'row',
    justifyContent: 'space-between',
    gap: 10,
  },
  primaryButton: {
    flex: 1,
    backgroundColor: '#3498db',
    paddingVertical: 12,
    borderRadius: 8,
    alignItems: 'center',
  },
  secondaryButton: {
    flex: 1,
    backgroundColor: 'transparent',
    paddingVertical: 12,
    borderRadius: 8,
    alignItems: 'center',
    borderWidth: 2,
    borderColor: '#3498db',
  },
  primaryButtonText: {
    color: 'white',
    fontSize: 16,
    fontWeight: 'bold',
  },
  secondaryButtonText: {
    color: '#3498db',
    fontSize: 16,
    fontWeight: 'bold',
  },
});
```
---

### 5. Hands-On Project: Social Media Post Component (25 minutes)

#### Build a Complete Instagram-Style Post

```javascript
import React from 'react';
import {
  View,
  Text,
  Image,
  TouchableOpacity,
  StyleSheet,
  ScrollView,
  SafeAreaView
} from 'react-native';

// Icon component (using emojis for simplicity)
const Icon = ({ name, size = 24, color = '#000' }) => {
  const icons = {
    heart: '❤️',
    heartOutline: '🤍',
    comment: '💬',
    share: '📤',
    bookmark: '🔖',
    bookmarkFilled: '📌',
    dots: '•••'
  };
  
  return (
    <Text style={{ fontSize: size }}>
      {icons[name] || '❓'}
    </Text>
  );
};

// Avatar component
const Avatar = ({ uri, size = 40 }) => (
  <Image 
    source={{ uri: uri || 'https://via.placeholder.com/40' }}
    style={{
      width: size,
      height: size,
      borderRadius: size / 2,
      borderWidth: 2,
      borderColor: '#e1306c',
    }}
  />
);

// Post header component
const PostHeader = ({ username, location, avatar, onMenuPress }) => (
  <View style={styles.postHeader}>
    <View style={styles.headerLeft}>
      <Avatar uri={avatar} />
      <View style={styles.headerText}>
        <Text style={styles.username}>{username}</Text>
        {location && <Text style={styles.location}>{location}</Text>}
      </View>
    </View>
    <TouchableOpacity onPress={onMenuPress}>
      <Icon name="dots" />
    </TouchableOpacity>
  </View>
);
// Post image component
const PostImage = ({ uri, onDoubleTap }) => (
  <TouchableOpacity activeOpacity={1} onPress={onDoubleTap}>
    <Image 
      source={{ uri }}
      style={styles.postImage}
      resizeMode="cover"
    />
  </TouchableOpacity>
);

// Post actions component
const PostActions = ({ 
  liked, 
  saved, 
  onLike, 
  onComment, 
  onShare, 
  onSave 
}) => (
  <View style={styles.postActions}>
    <View style={styles.leftActions}>
      <TouchableOpacity onPress={onLike} style={styles.actionButton}>
        <Icon name={liked ? 'heart' : 'heartOutline'} />
      </TouchableOpacity>
      <TouchableOpacity onPress={onComment} style={styles.actionButton}>
        <Icon name="comment" />
      </TouchableOpacity>
      <TouchableOpacity onPress={onShare} style={styles.actionButton}>
        <Icon name="share" />
      </TouchableOpacity>
    </View>
    <TouchableOpacity onPress={onSave}>
      <Icon name={saved ? 'bookmarkFilled' : 'bookmark'} />
    </TouchableOpacity>
  </View>
);

// Post footer component
const PostFooter = ({ likes, caption, username, comments, time }) => (
  <View style={styles.postFooter}>
    <Text style={styles.likes}>{likes.toLocaleString()} likes</Text>
    
    <View style={styles.caption}>
      <Text>
        <Text style={styles.username}>{username} </Text>
        <Text style={styles.captionText}>{caption}</Text>
      </Text>
    </View>
    
    {comments > 0 && (
      <TouchableOpacity>
        <Text style={styles.viewComments}>
          View all {comments} comments
        </Text>
      </TouchableOpacity>
    )}
    
    <Text style={styles.time}>{time}</Text>
  </View>
);
// App component with sample data
export default function App() {
  const posts = [
    {
      id: 1,
      username: 'travel_photographer',
      location: 'Santorini, Greece',
      avatar: 'https://i.pravatar.cc/150?img=32',
      image: 'https://picsum.photos/400/400?random=1',
      likes: 1234,
      caption: 'Beautiful sunset in Santorini! 🌅 The colors were absolutely incredible today.',
      comments: 28,
      time: '2 hours ago'
    },
    {
      id: 2,
      username: 'foodie_adventures',
      location: 'Tokyo, Japan',
      avatar: 'https://i.pravatar.cc/150?img=47',
      image: 'https://picsum.photos/400/400?random=2',
      likes: 892,
      caption: 'Best ramen I\'ve ever had! 🍜 This little shop in Shibuya is a hidden gem.',
      comments: 15,
      time: '5 hours ago'
    },
    {
      id: 3,
      username: 'fitness_journey',
      avatar: 'https://i.pravatar.cc/150?img=13',
      image: 'https://picsum.photos/400/400?random=3',
      likes: 567,
      caption: 'Morning workout complete! 💪 Remember, consistency is key to reaching your goals.',
      comments: 42,
      time: '8 hours ago'
    }
  ];
  
  return (
    <SafeAreaView style={styles.container}>
      <ScrollView showsVerticalScrollIndicator={false}>
        <Text style={styles.appTitle}>📷 InstaClone</Text>
        {posts.map(post => (
          <Post key={post.id} postData={post} />
        ))}
      </ScrollView>
    </SafeAreaView>
  );
}
const styles = StyleSheet.create({
  container: {
    flex: 1,
    backgroundColor: '#f0f0f0',
  },
  appTitle: {
    fontSize: 28,
    fontWeight: 'bold',
    textAlign: 'center',
    paddingVertical: 15,
    backgroundColor: 'white',
    marginBottom: 2,
  },
  post: {
    backgroundColor: 'white',
    marginBottom: 2,
  },
  postHeader: {
    flexDirection: 'row',
    justifyContent: 'space-between',
    alignItems: 'center',
    padding: 12,
  },
  headerLeft: {
    flexDirection: 'row',
    alignItems: 'center',
  },
  headerText: {
    marginLeft: 10,
  },
  username: {
    fontWeight: 'bold',
    fontSize: 14,
    color: '#262626',
  },
  location: {
    fontSize: 12,
    color: '#666',
    marginTop: 2,
  },
  postImage: {
    width: '100%',
    height: 400,
  },
  postActions: {
    flexDirection: 'row',
    justifyContent: 'space-between',
    padding: 12,
  },
  leftActions: {
    flexDirection: 'row',
  },
  actionButton: {
    marginRight: 15,
  },  postFooter: {
    paddingHorizontal: 12,
    paddingBottom: 12,
  },
  likes: {
    fontWeight: 'bold',
    fontSize: 14,
    color: '#262626',
    marginBottom: 4,
  },
  caption: {
    marginBottom: 4,
  },
  captionText: {
    fontSize: 14,
    color: '#262626',
  },
  viewComments: {
    fontSize: 14,
    color: '#999',
    marginVertical: 4,
  },
  time: {
    fontSize: 12,
    color: '#999',
    marginTop: 4,
  },
});
```

---

### 6. Component Patterns and Best Practices (10 minutes)

#### Children Props Pattern

```javascript
// Container component that accepts children
const Card = ({ children, style }) => (
  <View style={[styles.card, style]}>
    {children}
  </View>
);

// Usage with children
<Card>
  <Text>This is inside the card</Text>
  <Button title="Click me" />
  <Image source={{uri: 'image.jpg'}} />
</Card>

// Layout component with children
const Layout = ({ children, header, footer }) => (
  <View style={styles.layout}>
    {header && <View style={styles.header}>{header}</View>}
    <View style={styles.content}>{children}</View>
    {footer && <View style={styles.footer}>{footer}</View>}
  </View>
);
// Using layout component
<Layout
  header={<Text>Header Content</Text>}
  footer={<Text>Footer Content</Text>}
>
  <Text>Main Content Goes Here</Text>
</Layout>
```

#### Conditional Rendering Pattern

```javascript
// Show/hide components based on conditions
const Notification = ({ message, type }) => {
  if (!message) return null;  // Don't render if no message
  
  const backgroundColor = type === 'error' ? '#e74c3c' : 
                          type === 'success' ? '#27ae60' : 
                          '#3498db';
  
  return (
    <View style={[styles.notification, { backgroundColor }]}>
      <Text style={styles.notificationText}>{message}</Text>
    </View>
  );
};

// Conditional content within component
const UserStatus = ({ isLoggedIn, username }) => (
  <View>
    {isLoggedIn ? (
      <Text>Welcome back, {username}!</Text>
    ) : (
      <Text>Please log in to continue</Text>
    )}
  </View>
);

// Loading state pattern
const DataDisplay = ({ isLoading, data, error }) => {
  if (isLoading) {
    return <Text>Loading...</Text>;
  }
  
  if (error) {
    return <Text>Error: {error}</Text>;
  }
  
  if (!data || data.length === 0) {
    return <Text>No data available</Text>;
  }
  
  return (
    <View>
      {data.map(item => (
        <Text key={item.id}>{item.name}</Text>
      ))}
    </View>
  );
};
```
#### Component Organization Tips

```javascript
// 1. Keep components small and focused
// ❌ Bad: One giant component
const BadApp = () => {
  // 500 lines of code...
};

// ✅ Good: Multiple small components
const GoodApp = () => (
  <View>
    <Header />
    <Content />
    <Footer />
  </View>
);

// 2. Group related components
// Create a components folder structure:
/*
components/
  ├── common/
  │   ├── Button.js
  │   ├── Card.js
  │   └── Input.js
  ├── profile/
  │   ├── Avatar.js
  │   ├── Bio.js
  │   └── Stats.js
  └── posts/
      ├── Post.js
      ├── PostHeader.js
      └── PostActions.js
*/

// 3. Name components clearly
// ❌ Bad names:
Component1, Thing, Stuff, MyComponent

// ✅ Good names:
UserProfile, NavigationBar, ProductCard, SubmitButton

// 4. Keep consistent prop naming
// ❌ Inconsistent:
<Button click={handleClick} />
<Card onTap={handleTap} />

// ✅ Consistent:
<Button onPress={handlePress} />
<Card onPress={handlePress} />
```

---

### 7. Practice Challenges (15 minutes)

#### Challenge 1: Create a Product Card Component
Build a reusable product card for an e-commerce app:

```javascript
const ProductCard = ({ 
  image, 
  title, 
  price, 
  rating, 
  reviews,
  onAddToCart 
}) => {
  // Create a card that displays:
  // - Product image
  // - Title
  // - Price with currency
  // - Star rating (use ⭐ emoji)
  // - Number of reviews
  // - Add to Cart button
};
// Solution
const ProductCard = ({ 
  image, 
  title, 
  price, 
  rating, 
  reviews,
  onAddToCart 
}) => (
  <View style={styles.productCard}>
    <Image source={{ uri: image }} style={styles.productImage} />
    <View style={styles.productInfo}>
      <Text style={styles.productTitle} numberOfLines={2}>
        {title}
      </Text>
      <Text style={styles.productPrice}>${price.toFixed(2)}</Text>
      <View style={styles.ratingContainer}>
        <Text>{'⭐'.repeat(Math.round(rating))}</Text>
        <Text style={styles.reviewCount}>({reviews})</Text>
      </View>
      <TouchableOpacity 
        style={styles.addToCartButton}
        onPress={onAddToCart}
      >
        <Text style={styles.buttonText}>Add to Cart</Text>
      </TouchableOpacity>
    </View>
  </View>
);
```

#### Challenge 2: Create a Message Component
Build a chat message component with different styles for sent/received:

```javascript
const Message = ({ 
  text, 
  time, 
  isSent,
  isRead 
}) => {
  // Create a message bubble that:
  // - Aligns right if sent, left if received
  // - Shows different colors for sent/received
  // - Displays time stamp
  // - Shows read indicator if sent and read
};

// Solution
const Message = ({ text, time, isSent, isRead }) => (
  <View style={[
    styles.messageContainer,
    isSent ? styles.sentContainer : styles.receivedContainer
  ]}>
    <View style={[
      styles.messageBubble,
      isSent ? styles.sentBubble : styles.receivedBubble
    ]}>
      <Text style={[
        styles.messageText,
        isSent && styles.sentText
      ]}>
        {text}
      </Text>
      <Text style={styles.messageTime}>{time}</Text>
    </View>
    {isSent && isRead && <Text style={styles.readIndicator}>✓✓</Text>}
  </View>
);
```
#### Challenge 3: Create a Settings Item Component
Build a reusable settings item for a settings screen:

```javascript
const SettingsItem = ({ 
  icon, 
  title, 
  subtitle,
  value,
  showArrow,
  onPress 
}) => {
  // Create a settings row that:
  // - Shows an icon on the left
  // - Displays title and optional subtitle
  // - Shows a value or arrow on the right
  // - Is touchable if onPress provided
};

// Solution
const SettingsItem = ({ 
  icon, 
  title, 
  subtitle,
  value,
  showArrow = true,
  onPress 
}) => {
  const Container = onPress ? TouchableOpacity : View;
  
  return (
    <Container style={styles.settingsItem} onPress={onPress}>
      <View style={styles.settingsLeft}>
        <Text style={styles.settingsIcon}>{icon}</Text>
        <View style={styles.settingsText}>
          <Text style={styles.settingsTitle}>{title}</Text>
          {subtitle && (
            <Text style={styles.settingsSubtitle}>{subtitle}</Text>
          )}
        </View>
      </View>
      <View style={styles.settingsRight}>
        {value && <Text style={styles.settingsValue}>{value}</Text>}
        {showArrow && <Text>›</Text>}
      </View>
    </Container>
  );
};
```

---

### 8. Wrap-up and Assessment (5 minutes)

#### Exit Ticket Questions
1. What's the difference between props and children?
2. Why do component names need to start with a capital letter?
3. How do you pass a function as a prop?
4. What does "composition" mean in React Native?
5. When would you create a custom component vs using inline JSX?
#### Homework Assignment
Create a "Recipe Card Collection" app with:

1. **RecipeCard Component** that displays:
   - Recipe image
   - Title
   - Cooking time
   - Difficulty level (Easy/Medium/Hard)
   - Rating (stars)
   - Number of ingredients

2. **IngredientItem Component** for listing ingredients:
   - Checkbox indicator
   - Amount
   - Ingredient name

3. **CategoryBadge Component** for recipe categories:
   - Category name
   - Color coding
   - Icon

4. **ChefProfile Component** showing:
   - Avatar
   - Chef name
   - Number of recipes
   - Follow button

5. **App Requirements:**
   - Display at least 3 recipe cards
   - Each recipe should use all components
   - Props should be passed correctly
   - Components should be reusable
   - Include proper styling

**Bonus Features:**
- Add a search bar component
- Create a nutrition info component
- Add a preparation steps component
- Implement a favorites toggle
- Create different card layouts (list vs grid view)

---

## Common Issues and Solutions

| Problem | Possible Cause | Solution |
|---------|---------------|----------|
| Component not rendering | Wrong import or export | Check export default and import statement |
| Props undefined | Typo in prop name | Check exact spelling in parent and child |
| Style not applying | Wrong style prop | Use style={} not styles={} |
| "Not a valid React component" | Missing return statement | Ensure component returns JSX |
| Children not showing | Not using {children} | Add {children} in component JSX |
| Function prop not working | Not passing correctly | Use arrow function: onPress={() => func()} |
| Component name error | Lowercase first letter | Component names must start with capital |
---

## Extension Activities

### Advanced Component Patterns

```javascript
// Higher-Order Component (HOC) concept
const withLoading = (Component) => {
  return ({ isLoading, ...props }) => {
    if (isLoading) {
      return <Text>Loading...</Text>;
    }
    return <Component {...props} />;
  };
};

// Compound Components
const Card = ({ children }) => (
  <View style={styles.card}>{children}</View>
);

Card.Header = ({ children }) => (
  <View style={styles.cardHeader}>{children}</View>
);

Card.Body = ({ children }) => (
  <View style={styles.cardBody}>{children}</View>
);

Card.Footer = ({ children }) => (
  <View style={styles.cardFooter}>{children}</View>
);

// Usage
<Card>
  <Card.Header>
    <Text>Title</Text>
  </Card.Header>
  <Card.Body>
    <Text>Content</Text>
  </Card.Body>
  <Card.Footer>
    <Button title="Action" />
  </Card.Footer>
</Card>

// Render Props Pattern
const MouseTracker = ({ render }) => {
  const [position, setPosition] = useState({ x: 0, y: 0 });
  
  return (
    <View 
      onTouchMove={(e) => {
        setPosition({
          x: e.nativeEvent.pageX,
          y: e.nativeEvent.pageY
        });
      }}
    >
      {render(position)}
    </View>
  );
};

// Usage
<MouseTracker 
  render={({ x, y }) => (
    <Text>Position: {x}, {y}</Text>
  )}
/>
```
### Creating a Component Library

```javascript
// Button variations
const Button = ({ 
  title, 
  onPress, 
  variant = 'primary',
  size = 'medium',
  disabled = false,
  icon,
  fullWidth = false
}) => {
  const buttonStyles = [
    styles.button,
    styles[`${variant}Button`],
    styles[`${size}Button`],
    disabled && styles.disabledButton,
    fullWidth && styles.fullWidthButton
  ];
  
  return (
    <TouchableOpacity 
      style={buttonStyles}
      onPress={onPress}
      disabled={disabled}
    >
      {icon && <Text style={styles.buttonIcon}>{icon}</Text>}
      <Text style={styles.buttonText}>{title}</Text>
    </TouchableOpacity>
  );
};

// Usage examples
<Button title="Primary" variant="primary" />
<Button title="Secondary" variant="secondary" />
<Button title="Large" size="large" />
<Button title="With Icon" icon="🚀" />
<Button title="Full Width" fullWidth />
<Button title="Disabled" disabled />
```

---

## Assessment Rubric

| Criteria | Excellent (4) | Good (3) | Satisfactory (2) | Needs Improvement (1) |
|----------|--------------|-----------|------------------|---------------------|
| Component Creation | Creates complex, reusable components | Creates functional components | Basic components work | Struggles with component syntax |
| Props Usage | Expertly passes and receives props | Good prop management | Basic prop passing | Difficulty with props |
| Composition | Builds complex UIs from simple parts | Some composition | Basic nesting | Single-level components only |
| Code Organization | Very clean, well-organized | Good organization | Some organization | Disorganized code |
| Styling | Professional, consistent styling | Good styling | Basic styling | Minimal or no styling |
---

## Differentiation

### For Advanced Students
- Implement TypeScript prop types
- Create animated components
- Build a theme system with context
- Implement accessibility features
- Create compound components
- Build a form component system

### For Struggling Students
- Start with simpler components (just Text)
- Provide component templates
- Use visual diagrams of component trees
- Practice with props one at a time
- Pair programming with stronger students
- Break complex components into steps

---

## Teacher Notes

### Preparation Checklist
- [ ] Test all component examples
- [ ] Prepare component hierarchy diagrams
- [ ] Create prop flow visualizations
- [ ] Set up starter templates
- [ ] Review previous lesson concepts

### Pacing Guide
- **First 45 minutes**: Component basics and props
- **Second 45 minutes**: Composition and project

### Key Teaching Points
1. **Components are like functions**: They take input (props) and return output (JSX)
2. **Props are read-only**: Never modify props directly
3. **Composition over inheritance**: Build complex UIs from simple components
4. **DRY principle**: Don't repeat yourself - make reusable components
5. **Single responsibility**: Each component should do one thing well

### Common Misconceptions
1. **Props can be modified**: No, they're immutable
2. **All data goes in props**: No, some data is state (next lesson)
3. **Components must be complex**: No, simple is often better
4. **One component per file**: Not required, but often good practice
5. **Children is automatic**: No, must explicitly use {children}

### Real-World Connections
- Instagram posts are components
- YouTube video cards are components
- Amazon product listings are components
- Every UI element in apps is a component
- Component libraries used by companies

### Assessment Strategies
- Component creation exercises
- Props passing challenges
- Debug broken components
- Peer component reviews
- Build matching UI from image

### Next Lesson Preview
Next class: State Management - Making components interactive with useState!

---

## Additional Resources

### Component Best Practices
```javascript
// 1. Single Responsibility
// Each component does ONE thing

// 2. Props Validation (conceptual)
// Document expected prop types

// 3. Default Props
// Provide sensible defaults

// 4. Descriptive Names
// UserProfile not UP or Component1

// 5. Consistent Structure
// Same order: imports, component, styles

// 6. Extract Complex Logic
// Move complex calculations outside JSX

// 7. Avoid Inline Styles
// Use StyleSheet for performance

// 8. Key Props in Lists
// Always provide unique keys
```

### Quick Component Templates

```javascript
// Basic Component
const ComponentName = (props) => {
  return (
    <View>
      <Text>{props.text}</Text>
    </View>
  );
};

// Component with Destructuring
const ComponentName = ({ prop1, prop2 }) => (
  <View>
    <Text>{prop1}</Text>
    <Text>{prop2}</Text>
  </View>
);

// Component with Children
const Container = ({ children, style }) => (
  <View style={[styles.container, style]}>
    {children}
  </View>
);

// Component with Event Handler
const InteractiveComponent = ({ onPress, title }) => (
  <TouchableOpacity onPress={onPress}>
    <Text>{title}</Text>
  </TouchableOpacity>
);
```

**Remember:** Components are the building blocks of every React Native app. Master components, and you can build anything! 🎨🚀