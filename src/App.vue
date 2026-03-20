<template>
  <div class="app">
    <h1>Мой список дел</h1>

    <!-- Поле для ввода новой задачи -->
    <div class="input-group">
      <input
          v-model="newTask"
          type="text"
          placeholder="Напиши задачу..."
          @keyup.enter="addTask"
      >
      <button @click="addTask">Добавить</button>
    </div>

    <!-- Список задач -->
    <div v-if="tasks.length > 0" class="tasks-list">
      <div v-for="task in tasks" :key="task.id" class="task-item">
        <input
            type="checkbox"
            v-model="task.completed"
        >
        <span :class="{ done: task.completed }">
          {{ task.text }}
        </span>
        <button @click="deleteTask(task.id)" class="delete-btn">❌</button>
      </div>
    </div>

    <!-- Если задач нет -->
    <p v-else class="empty-message">
      Пока нет задач. Добавь первую!
    </p>

    <!-- Счетчик задач -->
    <div class="stats" v-if="tasks.length > 0">
      <p>Всего задач: {{ tasks.length }}</p>
      <p>Выполнено: {{ completedTasks }}</p>
      <p>Осталось: {{ activeTasks }}</p>
    </div>
  </div>
</template>

<script>
export default {
  data() {
    return {
      newTask: '', // Новая задача
      tasks: []    // Массив всех задач
    }
  },
  computed: {
    // Считаем выполненные задачи
    completedTasks() {
      return this.tasks.filter(task => task.completed).length
    },
    // Считаем активные задачи
    activeTasks() {
      return this.tasks.filter(task => !task.completed).length
    }
  },
  methods: {
    addTask() {
      // Проверяем, что задача не пустая и не состоит из пробелов
      if (this.newTask && this.newTask.trim() !== '') {
        this.tasks.push({
          id: Date.now(), // уникальный id на основе времени
          text: this.newTask,
          completed: false
        })
        this.newTask = '' // очищаем поле ввода
      }
    },
    deleteTask(id) {
      // Оставляем только те задачи, у которых id не совпадает с удаляемой
      this.tasks = this.tasks.filter(task => task.id !== id)
    }
  }
}
</script>

<style>
<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  background: #f0f0f0;
  display: flex;
  justify-content: center;
  align-items: center;
  min-height: 100vh;
  font-family: Arial, sans-serif;
}

.app {
  width: 100%;
  max-width: 500px;
  margin: 20px;
  padding: 20px;
  background: white;
  border-radius: 10px;
  box-shadow: 0 2px 10px rgba(0,0,0,0.1);
}

h1 {
  text-align: center;
  color: #333;
  margin-bottom: 20px;
}

.input-group {
  display: flex;
  gap: 10px;
  margin-bottom: 20px;
}

input[type="text"] {
  flex: 1;
  padding: 10px;
  border: 1px solid #ddd;
  border-radius: 5px;
  font-size: 16px;
}

input[type="text"]:focus {
  outline: none;
  border-color: #4CAF50;
}

button {
  padding: 10px 20px;
  background: #4CAF50;
  color: white;
  border: none;
  border-radius: 5px;
  cursor: pointer;
  font-size: 16px;
}

button:hover {
  background: #45a049;
}

.tasks-list {
  margin: 20px 0;
}

.task-item {
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 10px;
  background: #f9f9f9;
  border-radius: 5px;
  margin-bottom: 5px;
  border: 1px solid #eee;
}

.task-item span {
  flex: 1;
  font-size: 16px;
}

.done {
  text-decoration: line-through;
  color: #888;
}

.delete-btn {
  padding: 5px 10px;
  background: white;
}

.delete-btn:hover {
  background: #cc0000;
}

.empty-message {
  text-align: center;
  color: #888;
  padding: 20px;
}

.stats {
  margin-top: 20px;
  padding: 10px;
  background: #f9f9f9;
  border-radius: 5px;
  border: 1px solid #eee;
}

.stats p {
  margin: 5px 0;
  color: #333;
}
</style>