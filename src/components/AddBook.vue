<script setup>
import { reactive } from "vue";
const props = defineProps(["addBook", "close"]);

function addBook() {}

const book = reactive({
  title: "",
  cover: "",
  author: "",
  isbn: "",
  isRead: false,
});
</script>
<template>
  <h1>📖 Adicionar Livro</h1>

  <div class="header-btns">
    <button @click="$emit('close')" class="btn">Fechar x</button>
  </div>

  <form class="add-form">
    <div class="form-control">
      <label>Título</label>
      <input
        type="text"
        name="text"
        v-model="book.title"
        placeholder="Adicione o título"
      />
    </div>
    <div class="form-control">
      <label>Capa</label>
      <input
        type="text"
        name="cover"
        v-model="book.cover"
        placeholder="Adicione o link da imagem de capa"
      />
    </div>
    <div class="form-control">
      <label>Autor</label>
      <input
        type="text"
        name="author"
        v-model="book.author"
        placeholder="Adicione o autor"
      />
    </div>
    <div class="form-control">
      <label>ISBN#</label>
      <input
        type="text"
        name="isbn"
        v-model="book.isbn"
        placeholder="Adicione o ISBN"
      />
    </div>
    <div class="form-control form-control-check">
      <input type="checkbox" name="readIt" id="readIt" v-model="book.isRead" />
      <label for="readIt">Já li o livro</label>
    </div>

    <button
      type="submit"
      @click.prevent="$emit('addBook', book)"
      class="btn btn-block"
    >
      Salvar livro
    </button>
  </form>
</template>
