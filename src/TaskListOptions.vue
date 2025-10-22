<template>
  <div class="task-list">
    <h2>🎯 Options API Task List</h2>

    <div class="task-input-group">
        <input
          type="text"
          v-model="newTaskText"
          @keyup.enter="addTask"
          placeholder="Add a new task..."
        />
        <button @click="addTask" :disabled="!newTaskText.trim()">Add</button>
    </div>

    <hr>

    <h3>Tasks ({{ incompleteTasksCount }} remaining)</h3>
    <ul class="task-items">
      <li v-for="task in filteredTasks" :key="task.id" :class="{ 'completed': task.completed }">
        <input type="checkbox" v-model="task.completed">
        <span>{{ task.text }}</span>
        <button @click="removeTask(task.id)" class="remove-btn">❌</button>
      </li>
    </ul>

    <div class="filters">
        <button @click="currentFilter = 'all'" :class="{ 'active': currentFilter === 'all' }">All</button>
        <button @click="currentFilter = 'active'" :class="{ 'active': currentFilter === 'active' }">Active ({{ incompleteTasksCount }})</button>
        <button @click="currentFilter = 'completed'" :class="{ 'active': currentFilter === 'completed' }">Completed</button>
    </div>
  </div>
</template>

<script>
let nextId = 1;

export default {
  name: 'TaskListOptions',

  // 1. DATA: Reactive state
  data() {
    return {
      tasks: [
        { id: nextId++, text: 'Options API Task 1', completed: true },
        { id: nextId++, text: 'Options API Task 2', completed: false },
        { id: nextId++, text: 'Options API Task 3', completed: false },
      ],
      newTaskText: '',
      currentFilter: 'all',
    };
  },

  // 2. METHODS: Actions
  methods: {
    addTask() {
      const text = this.newTaskText.trim();
      if (text) {
        this.tasks.push({
          id: nextId++,
          text: text,
          completed: false,
        });
        this.newTaskText = '';
      }
    },
    removeTask(id) {
      this.tasks = this.tasks.filter(task => task.id !== id);
    },
  },

  // 3. COMPUTED: Derived state
  computed: {
    incompleteTasksCount() {
      return this.tasks.filter(task => !task.completed).length;
    },
    filteredTasks() {
      switch (this.currentFilter) {
        case 'active':
          return this.tasks.filter(task => !task.completed);
        case 'completed':
          return this.tasks.filter(task => task.completed);
        case 'all':
        default:
          return this.tasks;
      }
    },
  },
};
</script>

<style scoped>
/* Scoped styles ensure they only apply to this component */
.task-list {
  padding: 20px 30px;
}
h2 {
    color: #e76f51; /* Options API color */
}
.task-input-group {
    display: flex;
    gap: 10px;
}
input[type="text"] {
    flex-grow: 1;
    padding: 10px;
    border: 1px solid #ccc;
    border-radius: 5px;
}
button {
    padding: 10px 15px;
    background-color: #e76f51; /* Options API color */
    color: white;
    border: none;
    border-radius: 5px;
    cursor: pointer;
    transition: background-color 0.3s;
}
button:hover:not(:disabled) {
    background-color: #d15c3d;
}
button:disabled {
    background-color: #a0a0a0;
    cursor: not-allowed;
}
.task-items {
  list-style-type: none;
  padding: 0;
}
.task-items li {
  display: flex;
  align-items: center;
  padding: 12px 0;
  border-bottom: 1px solid #f0f0f0;
}
.task-items li:last-child {
    border-bottom: none;
}
.task-items input[type="checkbox"] {
    margin-right: 15px;
    transform: scale(1.3);
}
.task-items span {
    flex-grow: 1;
    font-size: 1.1em;
}
.completed span {
  text-decoration: line-through;
  color: #a0a0a0;
}
.remove-btn {
    background: none;
    color: #cc3333;
    padding: 5px 10px;
}
.filters {
    margin-top: 20px;
    text-align: center;
}
.filters button {
    background-color: #e0e0e0;
    color: #2c3e50;
    margin: 0 5px;
}
.filters .active {
    background-color: #e76f51; /* Options API active color */
    color: white;
}
</style>