<template>
  <div id="app-container">
    <h1>📝 Vue Task List Comparison</h1>

    <div class="component-wrapper options-bg">
      <TaskListOptions />
    </div>

    <div class="component-wrapper composition-bg">
      <TaskListComposition />
    </div>

  </div>
</template>

<script>
// Import both components from the same directory level (relative path is './')
import TaskListOptions from './TaskListOptions.vue';
import TaskListComposition from './TaskListComposition.vue';

export default {
  name: 'App',
  // Register both components
  components: {
    TaskListOptions,
    TaskListComposition,
  },
};
</script>

<style>
/* Global styles */
body {
  background-color: #f4f4f9;
  margin: 0;
  padding: 50px 20px;
  min-height: 100vh;
}

h1 {
    text-align: center;
    color: #35495e;
    width: 100%;
    margin-bottom: 40px;
}

#app-container {
  font-family: Avenir, Helvetica, Arial, sans-serif;
  color: #2c3e50;
  display: flex;
  gap: 40px;
  justify-content: center;
  flex-wrap: wrap;
  max-width: 1200px;
  margin: 0 auto;
}

.component-wrapper {
  flex: 1 1 45%;
  min-width: 380px;
  border-radius: 15px;
  box-shadow: 0 8px 16px rgba(0, 0, 0, 0.1);
  padding: 10px 0;
}

/* Styling to differentiate the two boxes */
.options-bg {
    background-color: #fff8f8;
    border: 1px solid #e76f51;
}

.composition-bg {
    background-color: #f8fffb;
    border: 1px solid #42b983;
}
</style>