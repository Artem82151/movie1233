<template>
  <div class="film-card">
    <div class="film-header">
      <div class="film-title-wrapper">
        <h3 class="film-title">{{ film.name }}</h3> 
        <div class="film-rating">
          <span class="rating-star">⭐</span>
          <span class="rating-value">{{ film.raiting }}/10</span> 
        </div>
      </div>
      <div class="film-year">🎬 {{ film.year }}</div> 
    </div>
    
    <div class="film-description">
      <p>{{ film.description || 'Нет описания' }}</p> 
    </div>
    
    <div class="video-container">
      <iframe 
        width="560" 
        height="315" 
        src="https://www.youtube.com/embed/gAA0Ijeu1Eg?si=ZpQTqi4IwGVDEWyL&amp;start=935" 
        title="YouTube video player" 
        frameborder="0" 
        allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" 
        referrerpolicy="strict-origin-when-cross-origin" 
        allowfullscreen
      ></iframe>
    </div>
    
    <div class="film-actions">
      <button @click="$emit('delete')" class="delete-btn">
        <span class="btn-icon">🗑️</span>
        Удалить
      </button>
      <button @click="onEstimate" class="estimate-btn">
        <span class="btn-icon">⭐</span>
        Оценить
      </button>
    </div>
  </div>
</template>

<script setup>
import { computed, reactive } from 'vue';

const props = defineProps({
  film: {
    type: Object,
    required: true
  }
})

const emit = defineEmits(['delete']);

// Функция для оценки (заглушка)
const onEstimate = () => {
  alert('Функция оценки фильма!');
}
</script>

<style scoped>
.film-card {
  background: white;
  border-radius: 20px;
  overflow: hidden;
  box-shadow: 0 8px 25px rgba(0, 0, 0, 0.1);
  transition: all 0.3s ease;
  border: 1px solid #e8e8e8;
}

.film-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 15px 35px rgba(0, 0, 0, 0.15);
}

.film-header {
  background: linear-gradient(135deg, #6a11cb 0%, #2575fc 100%);
  padding: 1.5rem 2rem;
  color: white;
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  flex-wrap: wrap;
  gap: 1rem;
}

.film-title-wrapper {
  flex: 1;
  min-width: 200px;
}

.film-title {
  margin: 0;
  font-size: 1.5rem;
  font-weight: 700;
  margin-bottom: 0.5rem;
  color: white;
  text-shadow: 1px 1px 3px rgba(0, 0, 0, 0.2);
}

.film-rating {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  background: rgba(255, 255, 255, 0.2);
  padding: 0.5rem 1rem;
  border-radius: 20px;
  backdrop-filter: blur(10px);
  width: fit-content;
}

.rating-star {
  font-size: 1.2rem;
}

.rating-value {
  font-weight: 600;
  font-size: 1.1rem;
}

.film-year {
  background: rgba(255, 255, 255, 0.2);
  padding: 0.5rem 1rem;
  border-radius: 20px;
  font-weight: 600;
  backdrop-filter: blur(10px);
  display: flex;
  align-items: center;
  gap: 0.5rem;
}

.film-description {
  padding: 1.5rem 2rem;
  background: #f9f9f9;
  min-height: 120px;
}

.film-description p {
  margin: 0;
  color: #555;
  line-height: 1.6;
  font-size: 1rem;
}

.video-container {
  padding: 0 2rem 1.5rem;
}

.video-container iframe {
  width: 100%;
  height: 315px;
  border-radius: 12px;
  border: none;
  box-shadow: 0 5px 15px rgba(0, 0, 0, 0.1);
}

.film-actions {
  padding: 1rem 2rem 2rem;
  display: flex;
  gap: 1rem;
  justify-content: flex-end;
  background: #f9f9f9;
  border-top: 1px solid #eee;
}

.delete-btn, .estimate-btn {
  padding: 0.8rem 1.5rem;
  border: none;
  border-radius: 10px;
  font-weight: 600;
  font-size: 0.95rem;
  cursor: pointer;
  transition: all 0.3s ease;
  display: flex;
  align-items: center;
  gap: 0.5rem;
}

.delete-btn {
  background: linear-gradient(45deg, #ff416c, #ff4b2b);
  color: white;
}

.delete-btn:hover {
  background: linear-gradient(45deg, #ff4b2b, #ff416c);
  transform: translateY(-2px);
  box-shadow: 0 5px 15px rgba(255, 75, 43, 0.3);
}

.estimate-btn {
  background: linear-gradient(45deg, #36d1dc, #5b86e5);
  color: white;
}

.estimate-btn:hover {
  background: linear-gradient(45deg, #5b86e5, #36d1dc);
  transform: translateY(-2px);
  box-shadow: 0 5px 15px rgba(91, 134, 229, 0.3);
}

.btn-icon {
  font-size: 1.1rem;
}

@media (max-width: 768px) {
  .film-header {
    flex-direction: column;
    align-items: stretch;
    gap: 1rem;
  }
  
  .film-title-wrapper {
    min-width: auto;
  }
  
  .film-year {
    width: fit-content;
  }
  
  .video-container iframe {
    height: 200px;
  }
  
  .film-actions {
    flex-direction: column;
  }
  
  .delete-btn, .estimate-btn {
    justify-content: center;
  }
}
</style>