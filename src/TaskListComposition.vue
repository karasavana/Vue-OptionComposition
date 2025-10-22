<template>
  <div class="task-list">
    <h2>✨ Composition API Task List</h2>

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

<script setup>
import { ref, computed } from 'vue';

let nextId = 101;


const tasks = ref([
    { id: nextId++, text: 'Composition API Task 1', completed: false },
    { id: nextId++, text: 'Composition API Task 2', completed: false },
    { id: nextId++, text: 'Composition API Task 3', completed: true },
]);
const newTaskText = ref('');
const currentFilter = ref('all');


const incompleteTasksCount = computed(() => {

    return tasks.value.filter(task => !task.completed).length;
});

const filteredTasks = computed(() => {
    switch (currentFilter.value) {
        case 'active':
            return tasks.value.filter(task => !task.completed);
        case 'completed':
            return tasks.value.filter(task => task.completed);
        case 'all':
        default:
            return tasks.value;
    }
});

// 3. FUNCTIONS: Actions
const addTask = () => {
    const text = newTaskText.value.trim();
    if (text) {
        tasks.value.push({
            id: nextId++,
            text: text,
            completed: false,
        });
        newTaskText.value = '';
    }
};

const removeTask = (id) => {
    tasks.value = tasks.value.filter(task => task.id !== id);
};
</script>

<style scoped>

.task-list {
  padding: 20px 30px;
}
h2 {
    color: #42b983;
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
    background-color: #42b983;
    color: white;
    border: none;
    border-radius: 5px;
    cursor: pointer;
    transition: background-color 0.3s;
}
button:hover:not(:disabled) {
    background-color: #368e65;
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
    background-color: #42b983;
}
</style>