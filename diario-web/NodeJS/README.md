# # web-app | Tasks (NodeJS)

A modern, minimalist web application for writing and organizing your daily reflections, designed with simplicity and user experience in mind.

## ✨ Features

- **Clean Interface**: Minimalist design inspired by magazines and modern text editors
- **Dark/Light Theme**: Easy theme switching for better visual comfort
- **Auto Save**: Entries are saved automatically to a local file
- **Smart Search**: Look up entries by keyword across your entire journal
- **Local Backup**: Built-in backup system for your data
- **Responsive**: Works perfectly on desktop and mobile
- **Elegant Typography**: Uses Courier New for an authentic writing experience

## 🚀 Quick Start

### Prerequisites

- Node.js (v14 or newer)
- npm or yarn

### Installation

1. **Clone or download the project**
   ```bash
   git clone <repository-url>
   cd diario
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Run the project**

   **Option 1: npm**
   ```bash
   npm start
   ```

   **Option 2: Windows batch script**
   ```bash
   start-diario.bat
   ```

4. **Open the application**
   Visit `http://localhost:3001` in your browser

## 📱 How to Use

### Writing a New Entry

1. Click the **"+ New Entry"** button
2. Add your title and content
3. The entry is saved automatically
4. Use **Ctrl+S** at any time to save manually

### Navigation

- **Search**: Use the search bar to find specific entries
- **Theme**: Click the theme icon to toggle light/dark modes
- **Edit**: Click any entry to edit it
- **Backup**: Use the backup button to download your entries

### Keyboard Shortcuts

- `Ctrl + S` – Save the current entry
- `Ctrl + N` – Create a new entry
- `Esc` – Exit edit mode

## 🛠️ Project Structure

```
diario/
├── index.html              # Main UI for the app
├── styles.css              # Styling for the application
├── script.js               # Frontend JavaScript logic
├── server.js               # Express server
├── server-integration.js   # Backend/frontend integration helpers
├── diary-data.json         # Data file (created automatically)
├── package.json            # Dependencies and npm scripts
├── package-lock.json       # npm dependency lock file
├── start-diario.bat        # Startup script for Windows
├── /node_modules           # Node dependencies (auto-generated)
└── README.md               # Project documentation
```

## 🔧 Technologies

### Frontend
- **HTML5** – Semantic layout
- **CSS3** – Modern styling with Grid and Flexbox
- **JavaScript (ES6+)** – Application logic and interactivity

### Backend
- **Node.js** – JavaScript runtime
- **Express.js** – Web server framework
- **CORS** – Middleware for cross-origin requests

### Dependencies

```json
{
  "express": "^4.21.2",
  "cors": "^2.8.5"
}
```

## 📦 Available Scripts

- `npm start` – Starts the server in production mode
- `npm run dev` – Starts the server in development mode (with nodemon)

## 💾 Data Storage

- **Local File**: `diary-data.json` keeps all entries on disk
- **Automatic Backup**: Integrated backup system
- **JSON Format**: Structured data ready for migration

### Data Structure

```json
[
  {
    "id": "unique-id",
    "title": "Entry Title",
    "content": "Entry content...",
    "date": "2025-07-08",
    "timestamp": 1720425600000
  }
]
```

## 🎨 Customization

### Themes
The application supports light and dark themes. Adjust colors by editing the CSS variables in `index.html`:

```css
:root {
  --bg-primary: #ffffff;
  --text-primary: #000000;
  --accent-color: #000000;
  /* ... other variables */
}
```

### Fonts
The default font is `Courier New` for an authentic writing feel, but you can change it in the CSS.

## 🔒 Privacy and Security

- **Local Data**: Entries stay on your computer
- **No External Connections**: Nothing is sent to third-party servers
- **Local Backup**: You control your own backups

## 🐛 Troubleshooting

### Common Issues

1. **Port Already in Use (EADDRINUSE)**
   ```bash
   # 1. Check which process is using the port
   netstat -ano | findstr :3001

   # 2. Stop the process (replace XXXX with the PID)
   taskkill /PID XXXX /F

   # 3. Restart the app
   npm start
   ```

   **Alternative: Use another port**
   ```javascript
   const PORT = process.env.PORT || 3002; // or another available port
   ```

2. **Clear npm/server cache**
   ```bash
   npm cache clean --force

   rmdir /s node_modules
   del package-lock.json
   npm install

   # Or run in one line
   npm cache clean --force && rmdir /s node_modules && del package-lock.json && npm install
   ```

3. **Dependency installation errors**
   ```bash
   # Method 1: Clean cache and reinstall
   npm cache clean --force
   npm install

   # Method 2: Fresh reinstall
   rmdir /s node_modules
   npm install

   # Method 3: Switch to yarn
   npm install -g yarn
   yarn install
   ```

4. **Data file not found**
   - The `diary-data.json` file is created on the first run
   - If it becomes corrupted, rename it and a new one will be created:
     ```bash
     ren diary-data.json diary-data.json.backup
     ```

5. **Server unresponsive or hanging**
   ```bash
   # Check running Node.js processes
   tasklist | findstr node

   # Terminate all Node.js processes if needed
   taskkill /IM node.exe /F
   ```

6. **Permission issues (Windows)**
   - Run the terminal as Administrator
   - Or move the project to a less restricted folder

### Diagnostic Commands

```bash
# Check Node.js version
node --version

# Check npm version
npm --version

# Inspect active ports
netstat -ano | findstr :300

# List Node.js processes
tasklist | findstr node

# Clean reinstall workflow
npm cache clean --force && rmdir /s node_modules && del package-lock.json && npm install
```

## 📈 Roadmap

- [ ] Category/tag system
- [ ] PDF/Word export
- [ ] Calendar view
- [ ] Advanced search filters
- [ ] Optional cloud sync
- [ ] Desktop app (Electron)

## 🤝 Contributing

Contributions are welcome! Feel free to:

1. Fork the project
2. Create a feature branch (`git checkout -b feature/new-feature`)
3. Commit your changes (`git commit -am 'Add new feature'`)
4. Push the branch (`git push origin feature/new-feature`)
5. Open a Pull Request

## 📄 License

This project is licensed under MIT. See the `LICENSE` file for details.

## 📞 Support

If you encounter problems or have suggestions:

1. Open an issue in the repository
2. Describe the problem in detail
3. Include environment details (OS, Node.js version, etc.)

---

*Keep your reflections organized and accessible with this simple, powerful tool.*
