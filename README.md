# FAQ Accordion React App

A modern, interactive FAQ (Frequently Asked Questions) accordion component built with React. This application features a clean, responsive design with dark/light mode toggle functionality and smooth animations.

## 🚀 Features

- **Interactive Accordion**: Expandable/collapsible FAQ sections
- **Dark/Light Mode Toggle**: Switch between dark and light themes
- **Responsive Design**: Works seamlessly on desktop and mobile devices
- **Smooth Animations**: CSS transitions for enhanced user experience
- **Multiple FAQ Items**: Support for multiple questions and detailed answers
- **Modern UI**: Clean, professional design with hover effects

## 🛠️ Technologies Used

- **React 19.1.1** - Frontend framework
- **CSS3** - Styling and animations
- **JavaScript ES6+** - Modern JavaScript features
- **Create React App** - Development environment

## 📦 Installation

1. **Clone the repository** (if applicable):
   ```bash
   git clone <repository-url>
   cd ui
   ```

2. **Install dependencies**:
   ```bash
   npm install
   ```

3. **Start the development server**:
   ```bash
   npm start
   ```

4. **Open your browser** and navigate to `http://localhost:3000`

## 🎯 Usage

### Running the Application

```bash
# Start development server
npm start

# Build for production
npm run build

# Run tests
npm test

# Eject from Create React App (not recommended)
npm run eject
```

### Project Structure

```
ui/
├── public/                 # Static files
│   ├── index.html         # Main HTML file
│   └── favicon.ico        # App icon
├── src/                   # Source code
│   ├── App.js            # Main FAQ Accordion component
│   ├── FAQAccordion.css  # Component styles
│   ├── App.css           # App-level styles
│   └── index.js          # App entry point
├── package.json          # Dependencies and scripts
└── README.md            # This file
```

## 🎨 Features in Detail

### FAQ Accordion Component

The main component (`App.js`) includes:

- **State Management**: Uses React hooks (`useState`, `useEffect`) for managing accordion state and dark mode
- **Dynamic Content**: FAQ items are stored in an array and rendered dynamically
- **Accessibility**: Proper button elements and ARIA attributes for screen readers
- **Responsive Design**: CSS Grid and Flexbox for responsive layouts

### Dark Mode Toggle

- **Theme Switching**: Toggle between light and dark themes
- **Persistent State**: Theme preference is maintained during the session
- **Visual Indicators**: Sun/moon icons to indicate current theme

### Styling

- **CSS Custom Properties**: Uses CSS variables for consistent theming
- **Smooth Transitions**: CSS transitions for accordion animations
- **Hover Effects**: Interactive elements with hover states
- **Typography**: Clean, readable font styling

## 🔧 Customization

### Adding New FAQ Items

To add new FAQ items, modify the `faqItems` array in `App.js`:

```javascript
const faqItems = [
  {
    question: "Your question here?",
    answer: [
      "First paragraph of your answer.",
      "Second paragraph of your answer.",
      "Additional paragraphs as needed."
    ],
  },
  // Add more items...
];
```

### Styling Customization

Modify `FAQAccordion.css` to customize:
- Colors and themes
- Typography
- Spacing and layout
- Animation timing
- Responsive breakpoints

## 🧪 Testing

The project includes testing setup with:
- **Jest** - Testing framework
- **React Testing Library** - Component testing utilities
- **User Event** - User interaction simulation

Run tests with:
```bash
npm test
```

## 📱 Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 🙏 Acknowledgments

- Built with [Create React App](https://create-react-app.dev/)
- Icons and styling inspiration from modern UI design principles
- Community feedback and contributions

## 📞 Support

If you have any questions or need help with this project, please:

1. Check the existing issues in the repository
2. Create a new issue with a detailed description
3. Contact the maintainers

---

**Happy coding! 🎉**
