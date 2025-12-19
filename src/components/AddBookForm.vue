<template>
  <form class="add-form" @submit.prevent="onSubmit">
    <input v-model="title" placeholder="书名" />
    <input v-model="author" placeholder="作者" />
    <button :disabled="!canAdd">添加</button>
  </form>
</template>

<script>
export default {
  name: 'AddBookForm',
  data() {
    return { title: '', author: '' }
  },
  computed: {
    canAdd() { return this.title.trim() !== '' && this.author.trim() !== '' }
  },
  methods: {
    onSubmit() {
      if (!this.canAdd) return
      this.$emit('add-book', { title: this.title.trim(), author: this.author.trim() })
      this.title = ''
      this.author = ''
    }
  }
}
</script>

<style scoped>
.add-form { display:flex; gap:8px; margin-bottom:12px }
.add-form input { flex:1; padding:6px }
.add-form button { padding:6px 12px }
</style>
