# web-app | Tasks (NodeJS)

A modern, efficient web application for managing your daily tasks, built with productivity and ease of use in mind.

## ✨ Features

- **Intuitive Interface**: Clean, modern layout that keeps you focused
- **Dark/Light Theme**: Switch between themes to match your working style
- **Categorization**: Organize tasks by category (Work, Personal, Study, etc.)
- **Priority Levels**: Assign High, Medium, or Low priority to each task
- **Due Dates**: Track deadlines with visual alerts
- **Smart Search**: Find tasks by title, description, or category
- **Quick Add**: Submit new tasks directly from the home screen
- **Advanced Filters**: Filter tasks by priority and category
- **Local Backup**: Built-in backup system for your data
- **Responsive Design**: Works well on both desktop and mobile
- **Auto Save**: Tasks persist automatically as you work

## 🚀 Quick Start

### Prerequisites

- Node.js (v14 or newer)
- npm or yarn

### Installation

1. **Clone or download the project**
   ```bash
   git clone <repository-url>
   cd lista-tarefas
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
   Visit `http://localhost:3002` in your browser

## 📱 How to Use

### Adding a New Task

1. **Quick Add**: Type into the “Add task quickly...” field on the home screen
2. **Full Form**:
   - Click **“New Task”**
   - Provide the title, optional description, priority, category, and due date
   - Click **“Save”**

### Managing Tasks

- **Mark as Completed**: Click the checkbox next to the task
- **Edit**: Click the pencil icon or the task itself
- **Delete**: Click the trash icon
- **Filter**: Use the priority and category filters
- **Search**: Use the search bar to locate specific tasks

### Navigation

- **Home**: Overview with quick add and stats
- **Tasks**: Pending tasks with filters
- **Completed**: History of finished tasks
- **Search**: Advanced search across all tasks
- **Theme**: Toggle between light and dark modes

### Available Categories

- 🏢 **Work**: Professional tasks
- 👤 **Personal**: Private or household tasks
- 📚 **Study**: Academic or learning-related tasks
- 🏥 **Health**: Medical appointments and self-care
- 🛒 **Shopping**: Shopping lists
- 📋 **Others**: Miscellaneous tasks

## 🛠️ Project Structure

```
lista-tarefas/
├── index.html              # Main UI for the app
├── styles.css              # Application styling
├── script.js               # Frontend JavaScript logic
├── server.js               # Express server
├── server-integration.js   # Backend/frontend integration helpers
├── tasks-data.json         # Task storage file (auto-generated)
├── package.json            # Dependencies and npm scripts
├── package-lock.json       # npm dependency lock file
├── start-diario.bat        # Startup script for Windows
├── /node_modules           # Node dependencies (auto-generated)
└── README.md               # Project documentation
```

## 🔧 Technologies

### Frontend
- **HTML5** – Semantic structure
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

- `npm start` – Launches the server in production mode
- `npm run dev` – Starts the server in development mode (with nodemon)

## 💾 Data Storage

- **Local File**: `tasks-data.json` stores all tasks locally
- **Automatic Backup**: Built-in backup utility
- **JSON Format**: Structured data for easy migration

### Data Structure

```json
[
  {
    "id": "unique-id",
    "title": "Task title",
    "description": "Optional task description",
    "priority": "high|medium|low",
    "category": "work|personal|study|health|shopping|other",
    "dueDate": "2025-07-10",
    "completed": false,
    "createdAt": "2025-07-09T10:00:00.000Z",
    "updatedAt": "2025-07-09T10:00:00.000Z",
    "completedAt": null
  }
]
```

## 🎨 Customization

### Themes
Switch between light and dark mode. Customize colors by editing the CSS variables in `styles.css`:

```css
:root {
  --bg-primary: #ffffff;
  --text-primary: #000000;
  --accent-color: #000000;
  /* ... other variables */
}
```

### Categories
Add new categories by updating the options in `index.html` and their styles in `styles.css`.

### Fonts
The default font is `Courier New` for an authentic writing experience; feel free to change it in the CSS.

## 🔒 Privacy and Security

- **Local Data**: Everything stays on your computer
- **No External Connections**: Nothing is sent to third-party servers
- **Local Backup**: Full control over backups

## 🐛 Troubleshooting

### Common Issues

1. **Port Already in Use (EADDRINUSE)**
   ```bash
   # 1. Check which process uses the port
   netstat -ano | findstr :3001

   # 2. Stop the process (replace XXXX with the PID)
   taskkill /PID XXXX /F

   # 3. Restart the app
   npm start
   ```

   **Alternative: Use a different port**
   - Update `server.js`:
     ```javascript
     const PORT = process.env.PORT || 3002; // or another available port
     ```

2. **Clear npm/server cache**
   ```bash
   npm cache clean --force

   rmdir /s node_modules
   del package-lock.json
   npm install

   # Or run in one command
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

   # Method 3: Use yarn instead
   npm install -g yarn
   yarn install
   ```

4. **Data file not found**
   - The `tasks-data.json` file is created during the first run
   - If it becomes corrupted, rename it so a fresh copy can be generated:
     ```bash
     ren tasks-data.json tasks-data.json.backup
     ```

5. **Server unresponsive or hanging**
   ```bash
   tasklist | findstr node

   taskkill /IM node.exe /F
   ```

6. **Permission issues (Windows)**
   - Run the terminal as Administrator
   - Or move the project to a folder with fewer restrictions

### Diagnostic Commands

```bash
# Check Node.js version
node --version

# Check npm version
npm --version

# Check open ports
netstat -ano | findstr :300

# List Node processes
tasklist | findstr node

# Clean reinstall workflow
npm cache clean --force && rmdir /s node_modules && del package-lock.json && npm install
```

## 📈 Roadmap

- [ ] Category/tag system
- [ ] Export to PDF/Word
- [ ] Calendar view
- [ ] Advanced search filters
- [ ] Optional cloud sync
- [ ] Desktop app (Electron)

## 🤝 Contributing

Contributions welcome:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/new-feature`)
3. Commit your changes (`git commit -am 'Add new feature'`)
4. Push the branch (`git push origin feature/new-feature`)
5. Open a Pull Request

## 📄 License

This project is licensed under MIT. See the `LICENSE` file for details.

## 📞 Support

If you run into issues or have suggestions:

1. Open an issue in the repository
2. Describe the problem in detail
3. Include environment information (OS, Node.js version, etc.)

---

*Keep your tasks organized and accessible with this simple, powerful tool.*
