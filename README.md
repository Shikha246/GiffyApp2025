# 🎬 Giffy Pal

A fun and interactive GIF discovery application built with React.

Giffy Pal allows users to search, explore, and share trending GIFs in real time using a clean and responsive user interface. Whether you're looking for reactions, memes, or trending animations, Giffy Pal helps you discover the perfect GIF instantly.

---

## 🔗 Live Demo

[View Live Demo](http://shikha246.github.io/GiffyApp2025/)

---

## 📂 GitHub Repository

[View Source Code](https://github.com/Shikha246/GiffyApp2025)

---

## ⚡ Quick Start

Clone the repository and run the project locally.

```bash
git clone https://github.com/Shikha246/GiffyApp2025.git

cd GiffyApp2025

npm install

npm start
```

---

## 🛠️ Tech Stack

### Frontend

- React.js
- JavaScript (ES6+)
- HTML5
- CSS3

### APIs

- Giphy API

### Development Tools

- Git & GitHub
- VS Code

### Additional Libraries Used

| Library | Purpose |
|----------|----------|
| React | Building reusable UI components |
| Axios / Fetch API | Fetching GIF data from API |
| React Hooks | State and lifecycle management |
| CSS3 | Responsive styling and layout |

---

## ✨ Features

### 🔍 GIF Search

- Search GIFs by keywords
- Instant search results
- Explore trending GIFs

### 🎭 Category Discovery

- Browse GIFs across different categories
- Discover popular animations
- Explore viral content

### ⚡ Real-Time Data

- Fetches GIFs directly from API
- Displays updated results instantly
- Dynamic content loading

### 📱 Responsive Design

- Mobile-friendly interface
- Tablet responsive layout
- Desktop optimized experience

### 🎨 User Experience

- Clean and intuitive UI
- Fast navigation
- Smooth browsing experience

---
## 🔐 Environment Variables

Create a `.env` file in the root directory:

```env
REACT_APP_GIPHY_API_KEY=your_giphy_api_key
```

Replace `your_giphy_api_key` with your API key from Giphy Developers.

---


## 📡 API Reference

### Search GIFs

#### Request

`GET /v1/gifs/search`

#### Example Query

```bash
https://api.giphy.com/v1/gifs/search?q=funny&api_key=YOUR_API_KEY
```

#### Response

```json
{
  "data": [
    {
      "id": "abc123",
      "title": "Funny GIF",
      "url": "https://giphy.com/gifs/example"
    }
  ]
}
```

---

### Trending GIFs

#### Request

`GET /v1/gifs/trending`

#### Example Query

```bash
https://api.giphy.com/v1/gifs/trending?api_key=YOUR_API_KEY
```

#### Response

```json
{
  "data": [
    {
      "id": "xyz456",
      "title": "Trending GIF",
      "url": "https://giphy.com/gifs/example"
    }
  ]
}
```

---



## 🚀 Future Enhancements

- Favorite GIFs
- Download GIFs
- Share GIFs on social media
- Infinite scrolling
- Dark Mode
- User Authentication
- GIF Collections
- Recently Viewed GIFs

---

## 🎯 Learning Outcomes

Through this project I gained experience with:

- React Components
- React Hooks
- API Integration
- State Management
- Responsive UI Design
- Asynchronous JavaScript
- REST API Consumption

---

## 📬 Contact

For bugs, issues, or feature requests, feel free to reach out:

📧 **ramrakhyani.shikha@gmail.com**

---

## 👩‍💻 Author

Built with ❤️ by **Shikha Ramrakhyani**

GitHub:
https://github.com/Shikha246

---

## ⭐ Support

If you found this project useful, consider giving it a star on GitHub.
