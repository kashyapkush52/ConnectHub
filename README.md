# Social Media Friend Suggestion System

A modern React.js application that implements various Data Structures and Algorithms (DSA) to provide intelligent friend suggestions in a social media context. This project demonstrates real-world application of graph algorithms, set theory, and recommendation systems.

## 📋 Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Technologies Used](#technologies-used)
- [Installation](#installation)
- [Usage](#usage)
- [Project Structure](#project-structure)
- [DSA Algorithms Implemented](#dsa-algorithms-implemented)
- [Component Documentation](#component-documentation)
- [API Reference](#api-reference)
- [Algorithm Details](#algorithm-details)
- [Contributing](#contributing)

## 🎯 Overview

This project is a social media friend suggestion system that uses multiple DSA algorithms to recommend potential friends to users. It implements:

- **BFS (Breadth-First Search)** for finding friends of friends
- **Mutual Friends Algorithm** for connection-based recommendations
- **Jaccard Similarity** for interest-based matching
- **Combined Algorithm** that merges all approaches with weighted scores

The application provides an interactive UI where users can:
- View friend suggestions based on different algorithms
- Compare algorithm performance
- Add/remove friends
- See mutual connections and common interests

## ✨ Features

### Core Features
- 🔍 **Multiple Algorithm Selection**: Choose between BFS, Mutual Friends, Interest-based, or Combined algorithms
- 👥 **Friend Management**: Add and remove friends with real-time updates
- 📊 **Mutual Friends Display**: See how many mutual friends you share with suggestions
- ❤️ **Interest Matching**: View common interests with suggested users
- 💾 **Local Storage**: Friends list persists across browser sessions
- 📱 **Responsive Design**: Works on desktop, tablet, and mobile devices

### Algorithm Features
- **BFS Algorithm**: Explores social network graph to find 2nd-degree connections
- **Mutual Friends**: Ranks suggestions by number of mutual connections
- **Jaccard Similarity**: Calculates similarity based on common interests
- **Combined Scoring**: Weighted combination of all algorithms for optimal results

## 🛠 Technologies Used

- **React.js 18.2.0** - Frontend framework
- **JavaScript (ES6+)** - Programming language
- **Vite 5.0** - Build tool and dev server
- **Tailwind CSS 3.3.5** - Utility-first CSS framework
- **Lucide React** - Icon library
- **PostCSS & Autoprefixer** - CSS processing

## 📦 Installation

### Prerequisites
- Node.js (v16 or higher)
- npm or yarn package manager

### Setup Steps

1. **Clone or navigate to the project directory**
   ```bash
   cd social
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Start the development server**
   ```bash
   npm run dev
   ```

4. **Open in browser**
   - The app will automatically open at `http://localhost:3000`
   - Or manually navigate to the URL shown in the terminal

### Build for Production

```bash
npm run build
```

The production build will be in the `dist/` directory.

## 🚀 Usage

### Getting Started

1. **Launch the application** using `npm run dev`
2. **View Friend Suggestions**: The app opens on the "Suggestions" tab by default
3. **Select an Algorithm**: Choose from:
   - **Combined Algorithm** (default): Best overall suggestions
   - **BFS Algorithm**: Friends of friends
   - **Mutual Friends**: Most mutual connections
   - **Interest Similarity**: Common interests
4. **Add Friends**: Click "Add Friend" on any suggestion card
5. **View Your Friends**: Switch to "My Friends" tab to see your network

### Understanding Suggestions

Each suggestion card displays:
- **User Avatar**: Profile picture
- **Name & Bio**: User information
- **Mutual Friends Count**: Number of shared connections
- **Common Interests**: Shared interests with the user
- **Interest Tags**: User's interests
- **Action Button**: Add or Remove friend

## 📁 Project Structure

```
social/
├── public/                          # Static assets
├── src/
│   ├── algorithms/                  # DSA Algorithms Implementation
│   │   └── friendSuggestions.js    # BFS, Mutual Friends, Jaccard Similarity
│   ├── components/                  # React Components
│   │   ├── FriendSuggestions.jsx   # Main suggestions component
│   │   ├── Header.jsx               # Navigation header
│   │   ├── MyFriends.jsx           # Friends list component
│   │   └── UserCard.jsx            # Reusable user card component
│   ├── data/                        # Sample Data
│   │   └── sampleData.js           # User data with friends and interests
│   ├── utils/                       # Utility Functions
│   │   └── userUtils.js             # User operations (add/remove friends)
│   ├── App.jsx                      # Main App Component
│   ├── main.jsx                     # React Entry Point
│   └── index.css                    # Global Styles with Tailwind
├── index.html                       # HTML Entry Point
├── package.json                     # Dependencies and Scripts
├── vite.config.js                   # Vite Configuration
├── tailwind.config.js               # Tailwind CSS Configuration
├── postcss.config.js                # PostCSS Configuration
└── README.md                        # This file
```

## 🧮 DSA Algorithms Implemented

### 1. BFS (Breadth-First Search) Algorithm

**Purpose**: Find friends of friends (2nd-degree connections)

**How it works**:
- Uses queue-based traversal of the social network graph
- Explores connections level by level (breadth-first)
- Stops at depth 2 (friends of friends)
- Counts mutual friends for each suggestion
- Scores based on mutual friends and depth

**Time Complexity**: O(V + E) where V = vertices (users), E = edges (friendships)
**Space Complexity**: O(V) for visited set and queue

**Code Location**: `src/algorithms/friendSuggestions.js` - `bfsFriendSuggestions()`

### 2. Mutual Friends Algorithm

**Purpose**: Suggest users with the most mutual connections

**How it works**:
- Iterates through all friends of the current user
- For each friend, checks their friends
- Counts how many times each user appears (mutual friend count)
- Ranks suggestions by mutual friend count
- Returns top 10 suggestions

**Time Complexity**: O(n × m) where n = number of friends, m = average friends per friend
**Space Complexity**: O(n) for storing suggestion counts

**Code Location**: `src/algorithms/friendSuggestions.js` - `mutualFriendsSuggestions()`

### 3. Jaccard Similarity Algorithm

**Purpose**: Calculate similarity based on common interests

**How it works**:
- Uses Jaccard Similarity formula: |A ∩ B| / |A ∪ B|
- Compares user's interests with all other users
- Calculates similarity score (0 to 1)
- Filters out users with 0 similarity
- Ranks by similarity score

**Time Complexity**: O(n × m) where n = users, m = interests per user
**Space Complexity**: O(m) for sets

**Code Location**: `src/algorithms/friendSuggestions.js` - `interestBasedSuggestions()`

### 4. Combined Algorithm

**Purpose**: Merge all algorithms with weighted scores for best results

**How it works**:
- Runs all three algorithms
- Combines results with weighted scores:
  - BFS: 40% weight
  - Mutual Friends: 40% weight
  - Interest Similarity: 20% weight
- Calculates final score for each suggestion
- Returns top 10 ranked suggestions

**Time Complexity**: O(V + E + n×m) - combination of all algorithms
**Space Complexity**: O(V) for storing combined results

**Code Location**: `src/algorithms/friendSuggestions.js` - `getCombinedSuggestions()`

## 📚 Component Documentation

### App.jsx
**Main application component**

**Props**: None

**State**:
- `allUsers`: Array of all users in the system
- `activeTab`: Current tab ('suggestions' or 'friends')

**Features**:
- Manages user data state
- Handles localStorage persistence
- Routes between Suggestions and My Friends views
- Provides friend add/remove handlers

### Header.jsx
**Navigation header component**

**Props**:
- `currentUser`: Current logged-in user object
- `activeTab`: Current active tab
- `setActiveTab`: Function to change active tab

**Features**:
- Displays app logo and title
- Navigation buttons for tabs
- User profile display
- Sticky header (stays at top when scrolling)

### FriendSuggestions.jsx
**Friend suggestions display component**

**Props**:
- `currentUserId`: ID of current user
- `users`: Array of all users
- `onAddFriend`: Callback function when friend is added

**State**:
- `suggestions`: Array of friend suggestions
- `algorithm`: Selected algorithm type
- `loading`: Loading state

**Features**:
- Algorithm selector (4 options)
- Dynamic suggestion loading
- Real-time updates when friends are added
- Loading states and empty states

### MyFriends.jsx
**Friends list component**

**Props**:
- `currentUserId`: ID of current user
- `users`: Array of all users
- `onRemoveFriend`: Callback function when friend is removed

**Features**:
- Displays all current friends
- Empty state when no friends
- Remove friend functionality

### UserCard.jsx
**Reusable user card component**

**Props**:
- `user`: User object to display
- `mutualFriends`: Number of mutual friends (optional)
- `commonInterests`: Array of common interests (optional)
- `onAddFriend`: Add friend callback (optional)
- `onRemoveFriend`: Remove friend callback (optional)
- `isFriend`: Boolean indicating if user is already a friend
- `showMutual`: Boolean to show/hide mutual friends info

**Features**:
- Displays user avatar, name, and bio
- Shows mutual friends count
- Displays common interests
- Interest tags
- Add/Remove friend button

## 🔌 API Reference

### Algorithm Functions

#### `bfsFriendSuggestions(userId, users, maxDepth = 2)`
Returns friend suggestions using BFS algorithm.

**Parameters**:
- `userId` (number): ID of the current user
- `users` (array): Array of all user objects
- `maxDepth` (number, optional): Maximum depth to explore (default: 2)

**Returns**: Array of suggestion objects with `userId`, `mutualFriends`, `depth`, and `score`

#### `mutualFriendsSuggestions(userId, users)`
Returns friend suggestions based on mutual friends.

**Parameters**:
- `userId` (number): ID of the current user
- `users` (array): Array of all user objects

**Returns**: Array of suggestion objects with `userId`, `mutualFriends` array, and `count`

#### `interestBasedSuggestions(userId, users)`
Returns friend suggestions based on interest similarity.

**Parameters**:
- `userId` (number): ID of the current user
- `users` (array): Array of all user objects

**Returns**: Array of suggestion objects with `userId`, `similarity`, `commonInterests`, and `score`

#### `getCombinedSuggestions(userId, users)`
Returns friend suggestions using combined algorithm.

**Parameters**:
- `userId` (number): ID of the current user
- `users` (array): Array of all user objects

**Returns**: Array of suggestion objects with combined scores from all algorithms

### Utility Functions

#### `getUserById(userId, users)`
Finds a user by ID.

**Parameters**:
- `userId` (number): User ID to find
- `users` (array): Array of all users

**Returns**: User object or undefined

#### `getMutualFriends(userId1, userId2, users)`
Gets mutual friends between two users.

**Parameters**:
- `userId1` (number): First user ID
- `userId2` (number): Second user ID
- `users` (array): Array of all users

**Returns**: Array of mutual friend IDs

#### `addFriend(userId1, userId2, users)`
Adds a friendship between two users.

**Parameters**:
- `userId1` (number): First user ID
- `userId2` (number): Second user ID
- `users` (array): Array of all users

**Returns**: Updated users array

#### `removeFriend(userId1, userId2, users)`
Removes a friendship between two users.

**Parameters**:
- `userId1` (number): First user ID
- `userId2` (number): Second user ID
- `users` (array): Array of all users

**Returns**: Updated users array

## 📊 Algorithm Details

### BFS Algorithm Flow

```
1. Initialize queue with current user (depth 0)
2. Mark current user as visited
3. While queue is not empty:
   a. Dequeue a user
   b. If depth >= maxDepth, skip
   c. For each friend of dequeued user:
      - If not visited and not already a friend:
        * Mark as visited
        * Count mutual friends
        * Add to suggestions if mutual friends > 0 or depth = 1
        * If depth < maxDepth - 1, enqueue for further exploration
4. Sort suggestions by score (mutual friends × 10 + depth bonus)
5. Return top 10
```

### Mutual Friends Algorithm Flow

```
1. Get current user's friends list
2. For each friend:
   a. Get friend's friends list
   b. For each friend-of-friend:
      - If not already a friend and not self:
        * Add to suggestion count
        * Track which mutual friend introduced them
3. Sort by mutual friend count
4. Return top 10
```

### Jaccard Similarity Formula

```
J(A, B) = |A ∩ B| / |A ∪ B|

Where:
- A = Set of current user's interests
- B = Set of other user's interests
- |A ∩ B| = Number of common interests
- |A ∪ B| = Total unique interests between both users

Result: Value between 0 (no similarity) and 1 (identical interests)
```

### Combined Algorithm Scoring

```
Final Score = (BFS Score × 0.4) + (Mutual Score × 0.4) + (Interest Score × 0.2)

Where:
- BFS Score = mutualFriends × 10 + (maxDepth - depth) × 5
- Mutual Score = mutualFriendCount × 10
- Interest Score = jaccardSimilarity × 100
```

## 🎨 Data Structure

### User Object Structure

```javascript
{
  id: number,                    // Unique user ID
  name: string,                   // User's full name
  email: string,                  // User's email
  avatar: string,                 // Avatar image URL
  bio: string,                    // User's bio/description
  interests: string[],            // Array of interest tags
  friends: number[]               // Array of friend user IDs
}
```

### Suggestion Object Structure

```javascript
{
  userId: number,                 // Suggested user's ID
  mutualFriends: number,          // Count of mutual friends
  mutualFriendsList: number[],    // Array of mutual friend IDs
  commonInterests: string[],      // Array of shared interests
  score: number,                  // Algorithm-specific score
  finalScore: number,             // Combined algorithm final score
  algorithm: string,              // Algorithm used ('BFS', 'Mutual Friends', etc.)
  user: User                      // Full user object
}
```

## 🔧 Configuration

### Tailwind CSS Custom Colors

The project uses a custom primary color palette defined in `tailwind.config.js`:

```javascript
primary: {
  50: '#f0f9ff',   // Lightest
  100: '#e0f2fe',
  ...
  600: '#0284c7',   // Main color
  ...
  900: '#0c4a6e'    // Darkest
}
```

### Vite Configuration

Development server runs on port 3000 with auto-open browser enabled.

## 🐛 Troubleshooting

### CSS Not Loading
- Clear browser cache (Cmd+Shift+R / Ctrl+Shift+R)
- Restart dev server
- Check that `index.css` is imported in `main.jsx`

### No Suggestions Appearing
- Check browser console for errors
- Verify sample data is loaded correctly
- Try different algorithms
- Check that users have friends in the data

### Images Not Loading
- Check internet connection (avatars are from external API)
- Verify avatar URLs in sample data
- Check browser console for CORS errors

## 📝 Code Examples

### Using BFS Algorithm

```javascript
import { bfsFriendSuggestions } from './algorithms/friendSuggestions';

const suggestions = bfsFriendSuggestions(1, users, 2);
// Returns array of friend suggestions
```

### Adding a Friend

```javascript
import { addFriend } from './utils/userUtils';

const updatedUsers = addFriend(userId1, userId2, users);
// Returns new array with friendship added
```

### Calculating Jaccard Similarity

```javascript
import { jaccardSimilarity } from './algorithms/friendSuggestions';

const set1 = new Set(['coding', 'gaming', 'music']);
const set2 = new Set(['coding', 'music', 'travel']);
const similarity = jaccardSimilarity(set1, set2);
// Returns 0.5 (2 common / 4 total unique)
```

## 🚀 Future Enhancements

Potential improvements for the project:

- [ ] Backend API integration
- [ ] User authentication
- [ ] Real-time updates
- [ ] Graph visualization
- [ ] Algorithm performance metrics
- [ ] More sophisticated scoring algorithms
- [ ] Machine learning integration
- [ ] Social network analysis features

## 📄 License

This project is open source and available for educational purposes.

## 👥 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## 📧 Contact

For questions or suggestions, please open an issue in the repository.

---

**Built with ❤️ using React.js and DSA Algorithms**
