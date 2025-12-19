<template>
  <div class="book-list">
    <book-item
      v-for="book in books"
      :key="book.id"
      :book="book"
      @toggle-read="$emit('toggle-read', $event)"
      @delete-book="$emit('delete-book', $event)"
      @top-book="$emit('top-book', $event)"
    />
    <p v-if="books.length===0">当前没有书籍，请添加。</p>
  </div>
</template>

<script>
import BookItem from './BookItem.vue'
export default {
  name: 'BookList',
  props: { books: { type: Array, required: true } },
  components: { BookItem }
}
</script>

<style scoped>
.book-list { display:flex; flex-direction:column; gap:8px }
</style>
