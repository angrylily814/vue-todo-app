<template>
  <div class="app">
    <header class="header">
      <h1>Todo List</h1>
      <p>Vue 3 + Vite + LocalStorage</p>
    </header>

    <main class="main">
      <!-- 添加新待办事项 -->
      <div class="add-todo">
        <input
          v-model="newTodo"
          @keyup.enter="addTodo"
          placeholder="What needs to be done?"
          class="todo-input"
          type="text"
          autofocus
        />
        <button @click="addTodo" class="add-button">Add</button>
      </div>

      <!-- 待办事项列表 -->
      <div class="todo-list" v-if="filteredTodos.length > 0">
        <div
          v-for="todo in filteredTodos"
          :key="todo.id"
          class="todo-item"
          :class="{ completed: todo.completed }"
        >
          <input
            type="checkbox"
            v-model="todo.completed"
            @change="updateTodo(todo)"
            class="todo-checkbox"
          />
          <span class="todo-text">{{ todo.text }}</span>
          <button @click="deleteTodo(todo.id)" class="delete-button">×</button>
        </div>
      </div>
      <div v-else class="empty-message">
        <p>No todos found. Add a new todo above!</p>
      </div>

      <!-- 底部状态栏 -->
      <div class="footer">
        <div class="stats">
          {{ remainingCount }} {{ remainingCount === 1 ? 'item' : 'items' }} left
        </div>

        <!-- 筛选按钮 -->
        <div class="filters">
          <button
            v-for="filter in filters"
            :key="filter"
            @click="currentFilter = filter"
            :class="{ active: currentFilter === filter }"
            class="filter-button"
          >
            {{ filter }}
          </button>
        </div>

        <!-- 清除已完成 -->
        <button
          @click="clearCompleted"
          :disabled="completedCount === 0"
          class="clear-button"
        >
          Clear completed
        </button>
      </div>
    </main>

    <footer class="app-footer">
      <p>Double-click to edit a todo • Press Enter to save</p>
      <p>Data is saved automatically in your browser's localStorage</p>
    </footer>
  </div>
</template>

<script setup>
import { ref, computed, onMounted, watch } from 'vue'

// 待办事项类型
const todo = (text, id = Date.now()) => ({
  id,
  text,
  completed: false
})

// 响应式数据
const todos = ref([])
const newTodo = ref('')
const currentFilter = ref('All')
const filters = ['All', 'Active', 'Completed']

// 从localStorage加载数据
const loadTodos = () => {
  const saved = localStorage.getItem('vue-todos')
  if (saved) {
    todos.value = JSON.parse(saved)
  }
}

// 保存数据到localStorage
const saveTodos = () => {
  localStorage.setItem('vue-todos', JSON.stringify(todos.value))
}

// 添加新待办事项
const addTodo = () => {
  const text = newTodo.value.trim()
  if (text) {
    todos.value.push(todo(text))
    newTodo.value = ''
    saveTodos()
  }
}

// 删除待办事项
const deleteTodo = (id) => {
  todos.value = todos.value.filter(t => t.id !== id)
  saveTodos()
}

// 更新待办事项（保存到localStorage）
const updateTodo = () => {
  saveTodos()
}

// 清除所有已完成事项
const clearCompleted = () => {
  todos.value = todos.value.filter(t => !t.completed)
  saveTodos()
}

// 计算属性：未完成数量
const remainingCount = computed(() => {
  return todos.value.filter(t => !t.completed).length
})

// 计算属性：已完成数量
const completedCount = computed(() => {
  return todos.value.filter(t => t.completed).length
})

// 计算属性：根据筛选条件过滤待办事项
const filteredTodos = computed(() => {
  switch (currentFilter.value) {
    case 'Active':
      return todos.value.filter(t => !t.completed)
    case 'Completed':
      return todos.value.filter(t => t.completed)
    default:
      return todos.value
  }
})

// 监听todos变化，自动保存
watch(todos, () => {
  saveTodos()
}, { deep: true })

// 初始化：加载数据
onMounted(() => {
  loadTodos()
})
</script>

<style>
/* 全局样式 */
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  background: linear-gradient(135deg, #1a1a2e 0%, #16213e 100%);
  color: #f0f0f0;
  min-height: 100vh;
  display: flex;
  justify-content: center;
  align-items: center;
  padding: 20px;
}

.app {
  max-width: 600px;
  width: 100%;
  background: rgba(255, 255, 255, 0.05);
  backdrop-filter: blur(10px);
  border-radius: 20px;
  padding: 30px;
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.3);
  border: 1px solid rgba(255, 255, 255, 0.1);
}

/* 头部 */
.header {
  text-align: center;
  margin-bottom: 30px;
}

.header h1 {
  font-size: 2.5rem;
  background: linear-gradient(90deg, #6a11cb 0%, #2575fc 100%);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
  margin-bottom: 10px;
}

.header p {
  color: #aaa;
  font-size: 0.9rem;
}

/* 添加待办事项 */
.add-todo {
  display: flex;
  gap: 10px;
  margin-bottom: 30px;
}

.todo-input {
  flex: 1;
  padding: 15px 20px;
  border: none;
  border-radius: 10px;
  background: rgba(255, 255, 255, 0.1);
  color: #fff;
  font-size: 1rem;
  outline: none;
  transition: all 0.3s;
}

.todo-input:focus {
  background: rgba(255, 255, 255, 0.15);
  box-shadow: 0 0 0 2px #6a11cb;
}

.add-button {
  padding: 15px 25px;
  background: linear-gradient(90deg, #6a11cb 0%, #2575fc 100%);
  border: none;
  border-radius: 10px;
  color: white;
  font-weight: bold;
  cursor: pointer;
  transition: transform 0.2s, opacity 0.2s;
}

.add-button:hover {
  transform: translateY(-2px);
  opacity: 0.9;
}

/* 待办事项列表 */
.todo-list {
  display: flex;
  flex-direction: column;
  gap: 10px;
  margin-bottom: 30px;
}

.todo-item {
  display: flex;
  align-items: center;
  padding: 15px 20px;
  background: rgba(255, 255, 255, 0.07);
  border-radius: 10px;
  transition: all 0.3s;
}

.todo-item:hover {
  background: rgba(255, 255, 255, 0.1);
  transform: translateX(5px);
}

.todo-checkbox {
  width: 20px;
  height: 20px;
  margin-right: 15px;
  cursor: pointer;
  accent-color: #6a11cb;
}

.todo-text {
  flex: 1;
  font-size: 1.1rem;
  transition: all 0.3s;
}

.todo-item.completed .todo-text {
  text-decoration: line-through;
  color: #777;
  opacity: 0.7;
}

.delete-button {
  background: rgba(255, 0, 0, 0.2);
  border: none;
  color: #ff6b6b;
  width: 30px;
  height: 30px;
  border-radius: 50%;
  font-size: 1.5rem;
  display: flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
  transition: all 0.3s;
  opacity: 0;
}

.todo-item:hover .delete-button {
  opacity: 1;
}

.delete-button:hover {
  background: rgba(255, 0, 0, 0.3);
  transform: scale(1.1);
}

.empty-message {
  text-align: center;
  padding: 40px;
  color: #777;
  font-style: italic;
}

/* 底部状态栏 */
.footer {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding-top: 20px;
  border-top: 1px solid rgba(255, 255, 255, 0.1);
  flex-wrap: wrap;
  gap: 15px;
}

.stats {
  color: #aaa;
  font-size: 0.9rem;
}

.filters {
  display: flex;
  gap: 10px;
}

.filter-button {
  padding: 8px 16px;
  background: transparent;
  border: 1px solid rgba(255, 255, 255, 0.2);
  color: #aaa;
  border-radius: 5px;
  cursor: pointer;
  transition: all 0.3s;
}

.filter-button:hover {
  border-color: #6a11cb;
  color: #fff;
}

.filter-button.active {
  background: #6a11cb;
  border-color: #6a11cb;
  color: white;
}

.clear-button {
  padding: 8px 16px;
  background: rgba(255, 0, 0, 0.2);
  border: 1px solid rgba(255, 0, 0, 0.3);
  color: #ff6b6b;
  border-radius: 5px;
  cursor: pointer;
  transition: all 0.3s;
}

.clear-button:not(:disabled):hover {
  background: rgba(255, 0, 0, 0.3);
  border-color: #ff6b6b;
  color: #fff;
}

.clear-button:disabled {
  opacity: 0.3;
  cursor: not-allowed;
}

/* 页脚 */
.app-footer {
  margin-top: 30px;
  text-align: center;
  color: #666;
  font-size: 0.8rem;
  line-height: 1.5;
}

/* 响应式设计 */
@media (max-width: 640px) {
  .app {
    padding: 20px;
  }

  .header h1 {
    font-size: 2rem;
  }

  .footer {
    flex-direction: column;
    align-items: stretch;
  }

  .filters {
    justify-content: center;
  }

  .clear-button {
    width: 100%;
  }
}
</style>