<template>
  <div class="book-item">
    <div class="info">
      <strong>{{ book.title }}</strong>
      <span class="author">{{ book.author }}</span>
      <span class="status">[{{ book.read ? '已读' : '未读' }}]</span>
    </div>
    <div class="actions">
      <button @click="$emit('toggle-read', book.id)">{{ book.read ? '标记为未读' : '标记为已读' }}</button>
      <button @click="$emit('top-book', book.id)">置顶</button>
      <button @click="$emit('delete-book', book.id)">删除</button>
    </div>
  </div>
</template>

<script>
export default {
  name: 'BookItem',
  props: { book: { type: Object, required: true } }
}
</script>

<style scoped>
.book-item { display:flex; justify-content:space-between; align-items:center; padding:8px; border:1px solid #ddd; border-radius:4px }
.info { display:flex; gap:10px; align-items:center }
.author { color:#666 }
.actions button { margin-left:6px }
</style>
