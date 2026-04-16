# Vue 3 Todo App

A modern todo application built with Vue 3 (Composition API), Vite, and localStorage for data persistence.

## Features

- Add new todos with Enter key or Add button
- Mark todos as complete/incomplete with checkbox
- Delete individual todos
- Filter todos: All, Active, Completed
- View remaining item count
- Clear all completed todos with one click
- Automatic save to localStorage (data persists on page refresh)
- Responsive design for mobile and desktop
- Dark theme with gradient accents
- Smooth hover effects and transitions

## Project Structure

```
vue-todo-app/
├── index.html
├── package.json
├── vite.config.js
├── README.md
└── src/
    ├── main.js
    └── App.vue (all application logic and styles)
```

## Getting Started

### Prerequisites

- Node.js (version 18 or higher recommended)
- npm or yarn

### Installation

1. Navigate to the project directory:
   ```bash
   cd vue-todo-app
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

### Development

Start the development server:
```bash
npm run dev
```

Open your browser and visit `http://localhost:5173`

### Building for Production

Build the project:
```bash
npm run build
```

Preview the production build:
```bash
npm run preview
```

## Usage

1. **Adding a todo**: Type in the input field and press Enter or click the Add button.
2. **Completing a todo**: Click the checkbox next to any todo item.
3. **Deleting a todo**: Hover over a todo item and click the × button that appears.
4. **Filtering**: Use the filter buttons (All, Active, Completed) to view different subsets.
5. **Clearing completed**: Click "Clear completed" to remove all finished todos.

## Technical Details

- **Vue 3**: Uses Composition API with `<script setup>` syntax
- **Vite**: Fast build tool and development server
- **LocalStorage**: All data is saved automatically in the browser
- **Modern CSS**: Uses Flexbox, Grid, CSS variables, and responsive design
- **ES Modules**: Native JavaScript modules for modern browser support

## Code Highlights

- Reactive state management with `ref`, `computed`, and `watch`
- Automatic localStorage persistence with deep watching
- Computed properties for filtered lists and counts
- Responsive design with mobile-first approach
- Accessible form controls and keyboard navigation

## Browser Support

Works in all modern browsers that support ES modules and the following features:
- Vue 3
- localStorage
- Flexbox
- CSS Grid

## License

MIT

## Acknowledgments

- Built with [Vue.js](https://vuejs.org/)
- Developed using [Vite](https://vitejs.dev/)
- Inspired by classic todo applications