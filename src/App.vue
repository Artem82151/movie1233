<template>
  <div class="app-container">
    <header class="app-header">
      <h1 class="app-title">🎥 Кинотека</h1>
      <p class="app-subtitle">Управляйте своей коллекцией фильмов</p>
    </header>
    
    <main class="app-main">
      <div class="search-container">
        <input
          v-model="searchQuery"
          placeholder="🔍 Поиск по названию фильма..."
          class="search-input"
        >
      </div>
      
      <div class="content-grid">
        <div class="form-section">
          <FilmForm @submit="onForm" />
        </div>
        
        <div class="sort-section">
          <FilmSort v-model="sort" />
        </div>
        
        <div class="films-section">
          <div class="films-header">
            <h2 class="films-title">
              Коллекция фильмов 
              <span class="films-count">({{ filteredFilms.length }})</span>
            </h2>
            <div class="sort-indicator">
              <span v-if="sort !== 'none'" class="active-sort">
                Сортировка: {{ getSortLabel(sort) }}
              </span>
            </div>
          </div>
          
          <div v-if="sortedFilms.length === 0" class="empty-state">
            <div class="empty-icon">🎬</div>
            <h3>Фильмы не найдены</h3>
            <p>Попробуйте изменить поисковый запрос</p>
          </div>
          
          <div class="films-grid">
            <FilmCard
              v-for="(film, idx) in sortedFilms" 
              :key="film.name + idx"
              :film="film"
              @delete="onDelete(idx)"
            />
          </div>
        </div>
      </div>
    </main>
    
    <footer class="app-footer">
      <p>© 2024 Кинотека. Все фильмы добавлены пользователями.</p>
    </footer>
  </div>
</template>

<script setup>
import { ref, computed } from "vue"
import FilmForm from "./FilmForm.vue"
import FilmSort from "./FilmSort.vue"
import FilmCard from "./FilmCard.vue"

const films = ref([
  { name: 'Зеленая миля', raiting: 9, year: 1999, description: 'Экранизация романа Стивена Кинга о необычном заключенном' },
  { name: 'Побег из Шоушенка', raiting: 9, year: 1994, description: 'История о невиновном банкире и его пути к свободе' },
  { name: 'Форрест Гамп', raiting: 9, year: 1994, description: 'История жизни простого человека с добрым сердцем' },
  { name: 'Список Шиндлера', raiting: 9, year: 1993, description: 'История немецкого промышленника, спасавшего евреев' },
  { name: 'Криминальное чтиво', raiting: 8, year: 1994, description: 'Культовый фильм Тарантино о преступном мире' },
  { name: 'Начало', raiting: 8, year: 2010, description: 'Фантастический триллер о проникновении в сны' },
  { name: 'Интерстеллар', raiting: 8, year: 2014, description: 'Эпическое космическое путешествие ради спасения человечества' },
])

const sort = ref('none')
const searchQuery = ref('')

const filteredFilms = computed(() => {
  if (!searchQuery.value) {
    return films.value 
  }
  
  const query = searchQuery.value.toLowerCase()
  return films.value.filter(film => 
    film.name.toLowerCase().includes(query)
  )
})

const sortedFilms = computed(() => {
  const filmsCopy = [...filteredFilms.value]
  
  if (sort.value === 'none') return filmsCopy
  if (sort.value === 'raiting-ask') return filmsCopy.sort((a, b) => a.raiting - b.raiting)
  if (sort.value === 'raiting-desk') return filmsCopy.sort((a, b) => b.raiting - a.raiting)
  if (sort.value === 'year-desk') return filmsCopy.sort((a, b) => b.year - a.year)
  if (sort.value === 'year-ask') return filmsCopy.sort((a, b) => a.year - b.year)
  
  return filmsCopy
})

function getSortLabel(sortValue) {
  const labels = {
    'none': 'Без сортировки',
    'raiting-ask': 'По рейтингу (возрастание)',
    'raiting-desk': 'По рейтингу (убывание)',
    'year-desk': 'По году (сначала новые)',
    'year-ask': 'По году (сначала старые)'
  }
  return labels[sortValue] || 'Без сортировки'
}

function onDelete(idx) {
  if (confirm('Вы уверены, что хотите удалить этот фильм?')) {
    films.value = films.value.filter((v, i) => i !== idx)
  }
}

function onForm(data) {
  films.value.push({
    name: data.name,
    raiting: data.raiting,
    year: data.year,
    description: data.description
  })
}
</script>

<style scoped>
.app-container {
  min-height: 100vh;
  background: linear-gradient(135deg, #f5f7fa 0%, #c3cfe2 100%);
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
}

.app-header {
  text-align: center;
  padding: 3rem 2rem 2rem;
  background: white;
  margin-bottom: 2rem;
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.05);
}

.app-title {
  margin: 0;
  font-size: 2.5rem;
  color: #2c3e50;
  background: linear-gradient(45deg, #3498db, #8e44ad);
  -webkit-text-fill-color: transparent;
  margin-bottom: 0.5rem;
}

.app-subtitle {
  margin: 0;
  color: #7f8c8d;
  font-size: 1.1rem;
}

.app-main {
  max-width: 1400px;
  margin: 0 auto;
  padding: 0 2rem 3rem;
}

.search-container {
  margin-bottom: 2rem;
  text-align: center;
}

.search-input {
  width: 100%;
  max-width: 500px;
  padding: 1rem 1.5rem;
  border: 2px solid #e0e0e0;
  border-radius: 50px;
  font-size: 1rem;
  background: white;
  box-shadow: 0 4px 15px rgba(0, 0, 0, 0.05);
  transition: all 0.3s ease;
}

.search-input:focus {
  outline: none;
  border-color: #3498db;
  box-shadow: 0 4px 20px rgba(52, 152, 219, 0.2);
}

.search-input::placeholder {
  color: #95a5a6;
}

.content-grid {
  display: grid;
  grid-template-columns: 1fr 300px;
  gap: 2rem;
}

.form-section {
  grid-column: 1;
}

.sort-section {
  grid-column: 2;
}

.films-section {
  grid-column: 1 / span 2;
}

.films-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 2rem;
  padding: 1rem 0;
  border-bottom: 2px solid #eaeaea;
}

.films-title {
  margin: 0;
  color: #2c3e50;
  font-size: 1.8rem;
  display: flex;
  align-items: center;
  gap: 0.5rem;
}

.films-count {
  background: #3498db;
  color: white;
  padding: 0.2rem 0.8rem;
  border-radius: 20px;
  font-size: 1rem;
}

.sort-indicator {
  display: flex;
  align-items: center;
  gap: 1rem;
}

.active-sort {
  background: #2ecc71;
  color: white;
  padding: 0.5rem 1rem;
  border-radius: 20px;
  font-size: 0.9rem;
  font-weight: 600;
}

.films-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(350px, 1fr));
  gap: 2rem;
}

.empty-state {
  text-align: center;
  padding: 4rem 2rem;
  background: white;
  border-radius: 20px;
  box-shadow: 0 5px 20px rgba(0, 0, 0, 0.05);
}

.empty-icon {
  font-size: 4rem;
  margin-bottom: 1rem;
  opacity: 0.5;
}

.empty-state h3 {
  margin: 0 0 0.5rem;
  color: #2c3e50;
}

.empty-state p {
  margin: 0;
  color: #95a5a6;
}

.app-footer {
  text-align: center;
  padding: 2rem;
  color: #7f8c8d;
  font-size: 0.9rem;
  border-top: 1px solid #eaeaea;
  margin-top: 3rem;
  background: white;
}

@media (max-width: 1024px) {
  .content-grid {
    grid-template-columns: 1fr;
  }
  
  .films-section {
    grid-column: 1;
  }
  
  .sort-section {
    grid-column: 1;
  }
}

@media (max-width: 768px) {
  .app-header {
    padding: 2rem 1rem 1.5rem;
  }
  
  .app-title {
    font-size: 2rem;
  }
  
  .app-main {
    padding: 0 1rem 2rem;
  }
  
  .films-grid {
    grid-template-columns: 1fr;
  }
  
  .films-header {
    flex-direction: column;
    align-items: flex-start;
    gap: 1rem;
  }
}
</style>