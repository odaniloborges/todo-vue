<script setup>
    import { defineProps } from 'vue';

    const props = defineProps({
    cadastraTarefa: Function,
    estado: Object
});
</script>

<template>
    <form @submit.prevent="props.cadastraTarefa">
        <div class="row">
            <div class="col">
            <input :value="props.estado.tarefaTemp" @change="evento => props.estado.tarefaTemp = evento.target.value" type="text" class="form-control" placeholder="Adicionar nova tarefa">
            </div>
            <div class="col-md-2">
            <button type="submit" class="btn btn-primary mb-3">Adicionar</button>
            </div>
            <div class="col-md-2">
            <select @change="props.estado.filtro = $event.target.value" class="form-control">
                <option value="todas">Todas as Tarefas</option>
                <option value="pendentes">Tarefas Pendentes</option>
                <option value="concluidas">Tarefas Concluídas</option>
            </select>
            </div>
        </div>
    </form>
</template>