<template>
  <div class="container">
    <h1>阅读清单管理器</h1>
    <add-book-form @add-book="addBook" />

    <div class="controls">
      <label>筛选: 
        <select v-model="filter">
          <option value="all">全部</option>
          <option value="unread">未读</option>
          <option value="read">已读</option>
        </select>
      </label>
    </div>

    <book-list
      :books="filteredBooks"
      @toggle-read="toggleRead"
      @delete-book="deleteBook"
      @top-book="topBook"
    />
  </div>
</template>

<script>
import AddBookForm from './components/AddBookForm.vue'
import BookList from './components/BookList.vue'

export default {
  name: 'App',
  components: { AddBookForm, BookList },
  data() {
    return {
      books: [],
      filter: 'all'
    }
  },
  computed: {
    filteredBooks() {
      if (this.filter === 'all') return this.books
      if (this.filter === 'read') return this.books.filter(b => b.read)
      return this.books.filter(b => !b.read)
    }
  },
  created() {
    const saved = localStorage.getItem('books')
    if (saved) {
      try { this.books = JSON.parse(saved) } catch (e) { this.books = [] }
    }
  },
  watch: {
    books: {
      handler() { localStorage.setItem('books', JSON.stringify(this.books)) },
      deep: true
    }
  },
  methods: {
    addBook(book) {
      const newBook = { id: Date.now(), title: book.title, author: book.author, read: false }
      this.books.push(newBook)
    },
    toggleRead(id) {
      const b = this.books.find(x => x.id === id)
      if (b) b.read = !b.read
    },
    deleteBook(id) {
      this.books = this.books.filter(b => b.id !== id)
    },
    topBook(id) {
      const idx = this.books.findIndex(b => b.id === id)
      if (idx > -1) {
        const [item] = this.books.splice(idx, 1)
        this.books.unshift(item)
      }
    }
  }
}
</script>

<style>
.container { max-width: 700px; margin: 40px auto; font-family: Arial, Helvetica, sans-serif }
h1 { text-align: center }
.controls { margin: 10px 0 }
</style>
