<template>
  <form @submit.prevent="onSubmit" class="film-form">
    <div class="form-grid">
      <input
        v-model="newFilm.name"
        placeholder="Название фильма"
        class="form-input"
        required
      />
      
      <input
        v-model="newFilm.raiting"
        type="number"
        placeholder="Рейтинг (1-10)"
        max="10"
        min="1"
        class="form-input"
        required
      />
      
      <input 
        v-model="newFilm.year"
        type="number"
        placeholder="Год выпуска"
        class="form-input"
        min="1900"
        max="2025"
        required
      />
      
      <textarea 
        v-model="newFilm.description"
        placeholder="Описание фильма..."
        class="form-textarea"
        rows="4"
        required
      ></textarea>
      
      <button type="submit" class="submit-btn">
        <span class="btn-text">🎬 Добавить фильм</span>
      </button>
    </div>
  </form>
</template>

<script setup>
  import { reactive } from 'vue';

  const emit = defineEmits(['submit']);

  const newFilm = reactive({
    name: '',
    raiting: '',
    year: '',
    description: ''
  });

  function onSubmit() {
    emit('submit', {
      name: newFilm.name,
      raiting: newFilm.raiting,
      year: newFilm.year,
      description: newFilm.description,
    });

    newFilm.name = '';
    newFilm.raiting = '';
    newFilm.year = '';
    newFilm.description = '';
  }
</script>

<style scoped>
.film-form {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  padding: 2rem;
  border-radius: 16px;
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.2);
  margin-bottom: 2rem;
}

.form-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 1.5rem;
}

.form-input {
  padding: 1rem 1.2rem;
  border: 2px solid rgba(255, 255, 255, 0.2);
  border-radius: 12px;
  background: rgba(255, 255, 255, 0.1);
  color: white;
  font-size: 1rem;
  backdrop-filter: blur(10px);
  transition: all 0.3s ease;
}

.form-input::placeholder {
  color: rgba(255, 255, 255, 0.7);
}

.form-input:focus {
  outline: none;
  border-color: rgba(255, 255, 255, 0.5);
  background: rgba(255, 255, 255, 0.15);
  box-shadow: 0 0 0 3px rgba(255, 255, 255, 0.1);
}

.form-input:hover {
  border-color: rgba(255, 255, 255, 0.4);
}

.form-textarea {
  grid-column: span 3;
  padding: 1.2rem;
  border: 2px solid rgba(255, 255, 255, 0.2);
  border-radius: 12px;
  background: rgba(255, 255, 255, 0.1);
  color: white;
  font-size: 1rem;
  resize: vertical;
  min-height: 120px;
  backdrop-filter: blur(10px);
  transition: all 0.3s ease;
}

.form-textarea::placeholder {
  color: rgba(255, 255, 255, 0.7);
}

.form-textarea:focus {
  outline: none;
  border-color: rgba(255, 255, 255, 0.5);
  background: rgba(255, 255, 255, 0.15);
  box-shadow: 0 0 0 3px rgba(255, 255, 255, 0.1);
}

.submit-btn {
  grid-column: span 3;
  padding: 1.2rem;
  background: linear-gradient(45deg, #ff6b6b, #ee5a24);
  border: none;
  border-radius: 12px;
  color: white;
  font-size: 1.1rem;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s ease;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 0.5rem;
  box-shadow: 0 4px 15px rgba(238, 90, 36, 0.3);
}

.submit-btn:hover {
  transform: translateY(-2px);
  box-shadow: 0 6px 20px rgba(238, 90, 36, 0.4);
}

.submit-btn:active {
  transform: translateY(0);
}

.btn-text {
  display: flex;
  align-items: center;
  gap: 0.5rem;
}

@media (max-width: 768px) {
  .form-grid {
    grid-template-columns: 1fr;
    gap: 1rem;
  }
  
  .form-input,
  .form-textarea,
  .submit-btn {
    grid-column: span 1;
  }
}
</style>