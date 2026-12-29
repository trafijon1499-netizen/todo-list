<script setup>
import { ref } from 'vue'

const emit = defineEmits(['add'])
const text = ref('')

function submit() {
  const value = text.value.trim()

  // Input bo'sh bo'lsa, hech narsa qo'shilmaydi
  if (!value) return

  emit('add', value)
  text.value = ''
}
</script>

<template>
  <form class="form" @submit.prevent="submit">
    <input v-model="text" class="input" type="text" aria-label="Yangi ish" />
    <button class="add" type="submit">Add</button>
  </form>
</template>

<style scoped>
.form {
  display: flex;
  gap: 30px;
  margin-bottom: 60px;
}

.input {
  flex: 1;
  min-width: 0;
  padding: 18px 20px;
  border: 2px solid #4a7be0;
  border-radius: 8px;
  font: inherit;
  font-size: 18px;
}

.add {
  padding: 0 36px;
  border: 0;
  border-radius: 8px;
  background: #4a6fea;
  color: #fff;
  font: inherit;
  font-size: 18px;
  font-weight: 500;
  cursor: pointer;
}

.add:hover {
  background: #3859cc;
}
</style>
