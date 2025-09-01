<script setup>
    import { defineProps } from 'vue';

    const props = defineProps({
    getTarefasPendentes: Function,
    estado: Object
    });
</script>

<template>
    <header>
        <h1 class="p-5 mb-4 mt-4 bg-light rounded-3">Minhas Tarefas</h1>
        <p>
        Você tem {{ props.getTarefasPendentes().length }} tarefas pendentes
        </p>
    </header>
</template>
