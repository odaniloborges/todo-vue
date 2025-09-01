<script setup>
    import { defineProps } from 'vue';

    const props = defineProps({
    getTarefasFiltradas: Function,
    estado: Object
    });
</script>

<template>
    <ul class="list-group mt-4">
    <li class="list-group-item" v-for="tarefa in props.getTarefasFiltradas()">
        <input @change="evento => tarefa.concluida = evento.target.checked" :checked="tarefa.concluida" :id="tarefa.titulo" type="checkbox">
        <label :class="{ done: tarefa.concluida }" class="ms-3" :for="tarefa.titulo">
        {{ tarefa.titulo }}
        </label>
    </li>
    </ul>
</template>

<style scoped>
    .done {
        text-decoration: line-through;
        color: gray;
    }
</style>