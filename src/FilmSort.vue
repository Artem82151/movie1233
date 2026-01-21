
<template>
    <div class="sort-container">
    <div class="sort-title">Сортировка фильмов</div>
    <div class="sort-buttons">
      <button 
        @click="onSort('raiting-ask')"
        :class="{ active: value === 'raiting-ask' }"
        class="sort-btn"
      >
        <span class="btn-icon">⬆️</span>
        Рейтинг (по возрастанию)
      </button>
      
      <button 
        @click="onSort('raiting-desk')"
        :class="{ active: value === 'raiting-desk' }"
        class="sort-btn"
      >
        <span class="btn-icon">⬇️</span>
        Рейтинг (по убыванию)
      </button>
      
      <button 
        @click="onSort('year-ask')"
        :class="{ active: value === 'year-ask' }"
        class="sort-btn"
      >
        <span class="btn-icon">📅⬆️</span>
        Год (по возрастанию)
      </button>
      
      <button 
        @click="onSort('year-desk')"
        :class="{ active: value === 'year-desk' }"
        class="sort-btn"
      >
        <span class="btn-icon">📅⬇️</span>
        Год (по убыванию)
      </button>
      
      <button 
        @click="onSort('none')"
        :class="{ active: value === 'none' }"
        class="sort-btn reset-btn"
      >
        <span class="btn-icon">🔄</span>
        Сбросить сортировку
      </button>
    </div>
  </div>

</template>
<script setup>
    const value = defineModel({
        required: true,
        type: String,
        default: 'none',
    });

    const props = defineProps({
        disabled: {
            type: Boolean,
            default: false,
        },
    });

    function onSort(sortType) {
        value.value = sortType;
    }
</script>


