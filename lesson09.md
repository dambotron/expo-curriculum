# Lesson 9: Working with Free APIs
**Duration:** 90 minutes (block schedule) or 2 x 45-minute periods
**Module:** App Navigation and Data
**Prerequisites:** Lesson 8 (AsyncStorage)

---

## Quick Reference Card

### Fetch API Basics
```javascript
// GET request
const response = await fetch('https://api.example.com/data');
const data = await response.json();

// POST request
const response = await fetch('https://api.example.com/data', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json',
  },
  body: JSON.stringify({ key: 'value' })
});

// With error handling
try {
  const response = await fetch(url);
  if (!response.ok) {
    throw new Error(`HTTP error! status: ${response.status}`);
  }
  const data = await response.json();
} catch (error) {
  console.error('Fetch error:', error);
}

// With loading state
const [loading, setLoading] = useState(false);
const [data, setData] = useState(null);
const [error, setError] = useState(null);

const fetchData = async () => {
  setLoading(true);
  setError(null);
  try {
    const response = await fetch(url);
    const result = await response.json();
    setData(result);
  } catch (err) {
    setError(err.message);
  } finally {
    setLoading(false);
  }
};
```

### Popular Free APIs
```javascript
// Weather - OpenWeatherMap
`https://api.openweathermap.org/data/2.5/weather?q=${city}&appid=${API_KEY}`

// Random User
'https://randomuser.me/api/?results=10'

// Pokemon
'https://pokeapi.co/api/v2/pokemon/pikachu'

// Jokes
'https://official-joke-api.appspot.com/random_joke'

// Countries
'https://restcountries.com/v3.1/all'
```
---

## Learning Objectives
By the end of this lesson, students will be able to:
1. Understand how APIs work and what they provide
2. Make HTTP requests using the Fetch API
3. Handle API responses and errors properly
4. Parse and display JSON data in their apps
5. Implement loading states and error handling
6. Work with multiple free public APIs

---

## Materials Needed
- Computer with internet access
- Expo Snack account
- API documentation references
- Network debugging tools
- Engineering notebook

---

## Vocabulary
- **API**: Application Programming Interface
- **REST**: Representational State Transfer
- **Endpoint**: Specific URL for API resource
- **HTTP Methods**: GET, POST, PUT, DELETE
- **JSON**: JavaScript Object Notation
- **Response**: Data returned from API
- **Request**: Call made to API
- **Headers**: Metadata sent with request
- **Status Code**: HTTP response status (200, 404, 500, etc.)
- **Rate Limiting**: Restrictions on API usage