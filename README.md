
# 📝 My Notes App

> A beautiful, modern note-taking web application with glass morphism design and full responsiveness.

![My Notes App](image.png)

## ✨ Features

- 🎨 **Modern Glass Morphism Design** - Beautiful translucent UI with backdrop blur effects
- 📱 **Fully Responsive** - Works seamlessly on desktop, tablet, and mobile devices
- 💾 **Local Storage** - Your notes are automatically saved and persist between sessions
- ⚡ **Real-time Updates** - Add, view, and delete notes instantly
- 🎯 **Clean Interface** - Intuitive and user-friendly design
- 🌈 **Gradient Background** - Eye-catching purple-blue gradient backdrop
- ✍️ **Custom Titles** - Add personalized titles to organize your notes
- 🗑️ **Easy Deletion** - Remove notes with a single click

## 🚀 Demo

The app features:
- **Add Notes**: Enter a title and content, then click "Add" to save your note
- **View Notes**: All notes are displayed in a responsive grid layout
- **Delete Notes**: Click the delete button on any note to remove it
- **Responsive Design**: Automatically adapts to any screen size

## 🛠️ Technologies Used

- **HTML** - Semantic markup structure
- **CSS** - Modern styling with:
  - CSS Grid for responsive layouts
  - Flexbox for component alignment
  - Custom animations and transitions
  - Glass morphism effects
  - Media queries for responsiveness
- **JavaScript** - Interactive functionality and local storage
- **Google Fonts** - Inter font family for clean typography

## 📁 Project Structure

```
my-notes-app/
├── index.html          # Main HTML file
├── style.css           # Comprehensive CSS styling
├── script.js           # JavaScript functionality
├── image.png           # App screenshot
└── README.md           # Project documentation
```

## 🎨 Design Features

### Glass Morphism UI
- Translucent elements with backdrop blur
- Subtle shadows and borders
- Modern, clean aesthetic

### Responsive Grid System
- **Desktop**: 4-5 notes per row
- **Laptop**: 3-4 notes per row
- **Tablet**: 2-3 notes per row
- **Mobile**: 1 note per row

### Interactive Elements
- Smooth hover animations
- Bouncing emoji in header
- Button press feedback
- Slide-up animations for new notes

## 📱 Responsive Breakpoints

| Screen Size | Layout |
|-------------|--------|
| ≥1200px | Large desktop - Maximum spacing and larger cards |
| ≥1024px | Desktop/Laptop - 3-4 notes per row |
| ≥768px | Tablet - 2-3 notes per row, adjusted spacing |
| ≥480px | Large mobile - Single column, stacked header |
| ≥360px | Small mobile - Compact design |

## 🚀 Getting Started

### Prerequisites
- A modern web browser (Chrome, Firefox, Safari, Edge)
- No additional dependencies required!

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/saloni-st/Notes-App.git
   ```

2. **Navigate to the project directory**
   ```bash
   cd my-notes-app
   ```

3. **Open in browser**
   ```bash
   # Simply open index.html in your preferred browser
   # Or use a local server:
   npx serve .
   # Or
   python -m http.server 8000
   ```

### Usage

1. **Create a Note**
   - Enter a title in the "Title" field (optional)
   - Add your note content in the text area
   - Click the "Add" button

2. **View Notes**
   - All notes appear in a responsive grid below the input area
   - Notes display with title and content
   - Automatic "Note" title if no title is provided

3. **Delete Notes**
   - Click the red "Delete" button on any note
   - Note is immediately removed from storage

## 💻 Browser Support

- ✅ Chrome 60+
- ✅ Firefox 55+
- ✅ Safari 12+
- ✅ Edge 79+

## 🔧 Customization

### Colors
Modify the gradient background in `style.css`:
```css
background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
```

### Fonts
Change the font family:
```css
font-family: 'Inter', sans-serif;
```

### Note Card Styling
Customize note appearance:
```css
.note {
    background: rgba(255, 255, 255, 0.95);
    backdrop-filter: blur(10px);
    border-radius: 12px;
    /* Add your custom styles */
}
```

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 👨‍💻 Author

**Saloni**
- GitHub: [@saloni-st](https://github.com/saloni-st)

## 🙏 Acknowledgments

- Design inspiration from modern note-taking applications
- Glass morphism design trends
- Inter font family by Google Fonts

## 📸 Screenshots

### Desktop View
![Desktop View](image.png)

### Mobile Responsive
The app automatically adapts to different screen sizes with optimized layouts for mobile devices.

---

<div align="center">
  <p>Made with ❤️ by Saloni</p>
</div>
