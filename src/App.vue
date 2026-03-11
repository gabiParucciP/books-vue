<script setup>
import { ref, reactive } from "vue";
import Progress from "./components/Progress.vue";
import Books from "./components/Books.vue";
import BookProgress from "./components/BookProgress.vue";
import AddBook from "./components/AddBook.vue";

let count = ref(0);
let newBook = reactive({
  title: "",
  done: false,
});

let showAddBookForm = ref(false);

function toggleIsRead(bookId) {
  console.log(bookId);
  const book = books.find((b) => b.id === bookId);
  if (book) {
    book.isRead = !book.isRead;
  }
}

let books = reactive([
  {
    id: 1,
    title: "History of Europe",
    cover:
      "https://printpress.cmsmasters.net/default/wp-content/uploads/sites/11/2019/05/printpress-product-6-540x861.jpg",
    isRead: true,
    isbn: "0-395-07157-8",
    author: "Daniel Trejo",
  },
  {
    id: 2,
    title: "Penguin Classics",
    cover:
      "https://printpress.cmsmasters.net/default/wp-content/uploads/sites/11/2019/05/printpress-product-2-540x861.jpg",
    isRead: false,
    isbn: "0-395-07157-8",
    author: "Daniel Trejo, Jon Snow",
  },
  {
    id: 3,
    title: "Becoming",
    cover:
      "https://printpress.cmsmasters.net/default/wp-content/uploads/sites/11/2019/05/printpress-product-7-540x861.jpg",
    isRead: false,
    isbn: "0-395-07157-8",
    author: "Daniel Trejo",
  },
  {
    id: 4,
    title: "Sonnets",
    cover:
      "https://printpress.cmsmasters.net/default/wp-content/uploads/sites/11/2019/05/printpress-product-5-540x861.jpg",
    isRead: false,
    isbn: "0-395-07157-8",
    author: "Daniel Trejo",
  },
]);

function addBook(book) {
  console.log(book);
  const newBook = {
    id: Math.max(...books.map((b) => b.id)) + 1,
    title: book.title,
    cover: book.cover,
    isRead: book.isRead,
    isbn: book.isbn,
    author: book.author,
  };
  books.push(newBook);
  showAddBookForm.value = false;
}
// function increment() {
//   count.value++;
// }

// function addBook() {
//   if (newBook.title.trim() !== "") {
//     books.push({ title: newBook.title });
//     newBook = { title: "", done: false };
//   }
// }
</script>

<template>
  <!-- <div>
    <button @click="count--">-</button>
    <span>{{ count }}</span>
    <button @click="increment">+</button>
    <ul>
      <li v-for="book in books" :key="book.title">{{ book.title }}</li>
    </ul>
  </div>
  <input v-model="newBook.title" placeholder="Add a new book" />
  <button @click="addBook">Add Book</button>
  <Progress :books="books" /> -->

  <div class="container" v-if="!showAddBookForm">
    <h1>📖 Meus Livros</h1>
    <div class="header-btns">
      <button class="btn" @click="showAddBookForm = !showAddBookForm">
        {{ showAddBookForm ? "Fechar" : "Adicionar Livro +" }}
      </button>
    </div>

    <div class="books-container">
      <Books :books="books" @toggleIsRead="toggleIsRead" />
    </div>
    <BookProgress :books="books" />
  </div>
  <div class="container" v-else>
    <AddBook @close="showAddBookForm = !showAddBookForm" @addBook="addBook" />
  </div>
</template>

<style scoped></style>
