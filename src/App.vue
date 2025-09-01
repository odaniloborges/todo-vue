<script setup>
import { reactive } from 'vue';
import Cabecalho from './components/Cabecalho.vue';
import Formulario from './components/Formulario.vue';
import ListaDeTarefas from './components/ListaDeTarefas.vue';

  const estado = reactive({
    filtro: 'todas',
    tarefaTemp: '',
    tarefas: [
      { titulo: 'Tarefa 1', concluida: false },
      { titulo: 'Tarefa 2', concluida: false },
      { titulo: 'Tarefa 3', concluida: true },
    ],

  });

  const getTarefasPendentes = () => {
    return estado.tarefas.filter(tarefa => !tarefa.concluida);
  };

  const getTarefasConcluidas = () => {
    return estado.tarefas.filter(tarefa => tarefa.concluida);
  };

  const getTarefasFiltradas = () => {
    const {filtro} = estado;
    switch (filtro) {
      case 'pendentes':
        return getTarefasPendentes();
      case 'concluidas':
        return getTarefasConcluidas();
      default:
        return estado.tarefas;
    }
  }

  const cadastraTarefa = () => {
    const tarefaNova = {
      titulo: estado.tarefaTemp,
      concluida: false
    };
    estado.tarefas.push(tarefaNova);
    estado.tarefaTemp = '';
  };
</script>

<template>
  <div class="container">
    <Cabecalho :getTarefasPendentes="getTarefasPendentes" />
    <Formulario :cadastraTarefa="cadastraTarefa" :estado="estado" />
    <ListaDeTarefas :getTarefasFiltradas="getTarefasFiltradas" :estado="estado" />
  </div>
</template>