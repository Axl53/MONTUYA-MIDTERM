<template>
  <div>
    <h2>Search for Books</h2>
    <form @submit.prevent="handleSubmit">
      <div class="mb-3">
        <label for="search" class="form-label">Book Title</label>
        <input
          v-model="query"
          type="text"
          id="search"
          class="form-control"
          required
        />
      </div>
      <button type="submit" class="btn btn-primary" :disabled="loading">
        {{ loading ? "Searching..." : "Search" }}
      </button>
    </form>

    <div v-if="books.length" class="row mt-4">
      <div v-for="book in books" :key="book.id" class="col-md-4">
        <div class="card mb-3">
          <img
            :src="
              book.volumeInfo.imageLinks?.thumbnail ||
              'https://via.placeholder.com/150'
            "
            class="card-img-top"
            alt="Book cover"
          />
          <div class="card-body">
            <h5 class="card-title">{{ book.volumeInfo.title }}</h5>
            <p class="card-text">
              {{ book.volumeInfo.authors?.join(", ") || "Unknown author" }}
            </p>
          </div>
        </div>
      </div>
    </div>

    <div v-if="message" class="alert alert-info mt-3">{{ message }}</div>
  </div>
</template>

<script setup>
import { ref } from "vue";

const query = ref("");
const books = ref([]);
const loading = ref(false);
const message = ref("");

const handleSubmit = async () => {
  if (!query.value.trim()) return;

  loading.value = true;
  books.value = [];
  message.value = "";

  try {
    const res = await fetch(`https://www.googleapis.com/books/v1/volumes?q=${encodeURIComponent(query.value
      )}`
    );
    const data = await res.json();
    books.value = data.items || [];
    if (!books.value.length) {
      message.value = "No results found.";
    }
  } catch (err) {
    message.value = "Error fetching data.";
  } finally {
    loading.value = false;
  }
};
</script>
