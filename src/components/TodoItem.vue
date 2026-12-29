<script setup>
defineProps({
  text: { type: String, required: true },
})
defineEmits(['remove'])
</script>

<template>
  <li class="item">
    <span class="text">{{ text }}</span>
    <button class="remove" type="button" aria-label="O'chirish" @click="$emit('remove')">
      <svg viewBox="0 0 24 24" width="22" height="22" fill="none" stroke="currentColor" stroke-width="2">
        <path d="M4 7h16M9 7V4h6v3M6 7l1 13h10l1-13M10 11v5M14 11v5" />
      </svg>
    </button>
  </li>
</template>

<style scoped>
.item {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 16px;
  margin-bottom: 12px;
  padding: 8px 16px;
  border: 2px solid #b4c5c9;
  border-radius: 8px;
  background: #cddfe5;
  font-size: 18px;
}

.text {
  overflow-wrap: anywhere;
}

.remove {
  display: grid;
  flex-shrink: 0;
  place-items: center;
  width: 58px;
  height: 56px;
  border: 0;
  border-radius: 8px;
  background: #1c1fa0;
  color: #fff;
  cursor: pointer;
}

.remove:hover {
  background: #12147a;
}
</style>
