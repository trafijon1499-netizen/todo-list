<script setup>
import { ref } from 'vue'
import TodoForm from './components/TodoForm.vue'
import TodoItem from './components/TodoItem.vue'

const todos = ref([])
let nextId = 1

// Yangi ish ro'yxatning yuqorisiga qo'shiladi
function addTodo(text) {
  todos.value.unshift({ id: nextId++, text })
}

function removeTodo(id) {
  todos.value = todos.value.filter((todo) => todo.id !== id)
}
</script>

<template>
  <main class="card">
    <TodoForm @add="addTodo" />

    <ul class="list">
      <TodoItem
        v-for="todo in todos"
        :key="todo.id"
        :text="todo.text"
        @remove="removeTodo(todo.id)"
      />
    </ul>
  </main>
</template>

<style>
* {
  box-sizing: border-box;
}

body {
  margin: 0;
  min-height: 100vh;
  padding: 80px 16px;
  background: #3f63cc;
  font-family: Poppins, 'Segoe UI', Arial, sans-serif;
}

.card {
  max-width: 680px;
  margin: 0 auto;
  padding: 44px 30px;
  background: #fff;
  border-radius: 14px;
}

.list {
  margin: 0;
  padding: 0;
  list-style: none;
}
</style>
