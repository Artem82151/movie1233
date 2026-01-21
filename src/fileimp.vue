
<template>
    <div>
        <button @click="sortsv('raiting-ask')">От
            худших к лучшим фильмам</button>
        <button @click="sortsv('raiting-desk')"
            style="background: #20b2aa; color: #fff; border: none; padding: 10px 16px; border-radius: 4px; font-size: 16px; cursor: pointer;">От
            лучших к худшим фильмам</button>
        <button @click="sortsv('year-ask')">От
            cтарых к новым</button>
        <button @click="sortsv('year-desk')">От
            новых к старым</button>
        <button @click="sortsv('none')">Сбросить
            сортировку</button>
    </div>


</template>
<script setup>

// Это самый простой способ — просто укажите список событий, которые компонент может генерировать:
// <script setup>
// const emit = defineEmits(['open', 'close'])

const emits = defineEmits(['sort-сhange'])

function sortsv(sortType) {
    emits('sort-сhange', sortType)
}
</script>
