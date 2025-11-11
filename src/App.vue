<script setup lang="ts">
import AppHeader from './components/AppHeader.vue';
import Task from './components/Task.vue';

</script>

<!-- HTML -->
<template>
  <!-- <header> -->
    <!-- <h1>🐱‍🏍 Todo List</h1> -->
    <AppHeader />
    <Task :isChecked="true">True Task Membuat Komponen Task</Task>
    <Task :isChecked="false">False Task Membuat Komponen Task</Task>

  <!-- </header> -->
</template>

<!-- HTML
<template>
  <AppHeader />
</template> -->

<!--CSS-->
<style>
*{
  margin: 0;
  padding: 0;
  box-sizing: border-box;
  font-family: 'Courier New', Courier, monospace,
  system-ui, -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen, Ubuntu, Cantarell, 'Open Sans', 'Helvetica Neue', sans-serif;
}

body {
  background : #f3f4f6;
}
#app {
  min-height: 100vh;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  padding: 2rem;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  text-align: center;
  color: #2c3e50;
  font-size:1.2rem;
}

</style>

