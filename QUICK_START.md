# Quick Start Guide

## 🚀 Getting Started in 3 Steps

### Step 1: Install Dependencies
```bash
npm install
```

### Step 2: Start Development Server
```bash
npm run dev
```

### Step 3: Open Browser
Navigate to `http://localhost:3000`

## 📝 Quick Reference

### Available Algorithms

| Algorithm | Description | Use Case |
|----------|-------------|----------|
| **Combined** | Merges all algorithms | Best overall results |
| **BFS** | Friends of friends | Find 2nd-degree connections |
| **Mutual Friends** | Most shared connections | Social network strength |
| **Interest Similarity** | Common interests | Interest-based matching |

### Key Functions

```javascript
// Get BFS suggestions
bfsFriendSuggestions(userId, users, maxDepth)

// Get mutual friends suggestions
mutualFriendsSuggestions(userId, users)

// Get interest-based suggestions
interestBasedSuggestions(userId, users)

// Get combined suggestions
getCombinedSuggestions(userId, users)
```

### Component Props

**FriendSuggestions**
```javascript
<FriendSuggestions
  currentUserId={1}
  users={usersArray}
  onAddFriend={handleAddFriend}
/>
```

**UserCard**
```javascript
<UserCard
  user={userObject}
  mutualFriends={5}
  commonInterests={['coding', 'gaming']}
  onAddFriend={handleAddFriend}
  isFriend={false}
/>
```

## 🎯 Common Tasks

### Add a New User
Edit `src/data/sampleData.js`:
```javascript
{
  id: 16,
  name: "New User",
  email: "new@example.com",
  avatar: "https://api.dicebear.com/7.x/avataaars/svg?seed=New",
  bio: "User bio",
  interests: ["interest1", "interest2"],
  friends: [1, 2, 3]
}
```

### Change Current User
Edit `src/data/sampleData.js`:
```javascript
export const currentUserId = 1; // Change this number
```

### Modify Algorithm Weights
Edit `src/algorithms/friendSuggestions.js` in `getCombinedSuggestions()`:
```javascript
// Current weights
bfsScore * 0.4      // 40%
mutualScore * 0.4   // 40%
interestScore * 0.2  // 20%
```

## 🔍 Debugging Tips

1. **Check Browser Console**: Look for errors
2. **Verify Data**: Check `sampleData.js` has valid users
3. **Clear localStorage**: `localStorage.clear()` in console
4. **Check Network**: Avatar images load from external API

## 📚 File Locations

- **Algorithms**: `src/algorithms/friendSuggestions.js`
- **Components**: `src/components/`
- **Sample Data**: `src/data/sampleData.js`
- **Utilities**: `src/utils/userUtils.js`
- **Main App**: `src/App.jsx`

## 🎨 Styling

- **Global Styles**: `src/index.css`
- **Tailwind Config**: `tailwind.config.js`
- **Custom Classes**: `.card`, `.btn-primary`, `.btn-secondary`

## ⚡ Performance Tips

- Algorithm results are cached in component state
- Suggestions reload only when needed
- Use `useCallback` for expensive operations
- Limit result sets to top 10 suggestions

---

**For detailed documentation, see [README.md](./README.md) and [DOCUMENTATION.md](./DOCUMENTATION.md)**
