<script setup>
import {computed, ref} from 'vue';

function removeExpense(id) {
    expenses.value = expenses.value.filter((item) => item.id !== id);
}

const total = computed(() => {
    return expenses.value.reduce((sum, item) => sum + Number(item.value || 0), 0);
});

const filtered = computed(() => {
    if (filter.value === 'all') {
        return expenses.value;
    }
    return expenses.value.filter((item) => item.category === filter.value);
});

const filter = ref('all');

const expenses = ref([
    { id: 1, title: 'Cafe', value: 6, category: 'food' },
    { id: 2, title: 'Onibus', value: 4.5, category: 'transport' },
    { id: 3, title: 'Lanche', value: 12, category: 'food' },
]);
</script>

<template>
    <div class="panel">
                <h2 class="maior">Lista do dia</h2>
                <table class="table">
                    <thead>
                        <tr class="titulo">
                            <th>Descrição</th>
                            <th>Categoria</th>
                            <th>Valor</th>
                            <th></th>
                        </tr>
                    </thead>
                    <tbody>
                        <tr v-for="item in filtered" :key="item.id">
                            <td>{{ item.title }}</td>
                            <td>{{ item.category }}</td>
                            <td>{{ item.value }}</td>
                            <td>
                                <button class="small-btn" @click="removeExpense(item.id)">X</button>
                            </td>
                        </tr>
                    </tbody>
                </table>

                <div class="summary">
                    Total do dia: <span class="total">{{ total }}</span>
                </div>
            </div>
</template>

<style scoped>
* {
  box-sizing: border-box;
}

body {
  margin: 0vw;
  font-family: Arial, sans-serif;
  background: #f4f4f4;
}

.panel{
    margin: 10vw;
}

.table {
  width: 100%;
  border-collapse: collapse;
  font-size: 16px;
}

.table th,
.table td {
  border-bottom: 1px solid #eee;
  padding: 6px;
  text-align: left;
}

.summary {
  margin-top: 12px;
  font-size: 16px;
  color: #555;
}

.small-btn {

background-color: #f4f4f4;
border-color: #5d0341;
border-radius: 4px;
cursor: pointer;
}

.titulo {

color: #5d0341;

}

.maior {

color: #5d0341;

}

.total {

color: #5d0341;

}

@media (max-width:600px){
.table {
  width: 100%;
  border-collapse: collapse;
  font-size: 13px;
}

.table th,
.table td {
  border-bottom: 1px solid #eee;
  padding: 6px;
  text-align: left;
}

.summary {
  margin-top: 12px;
  font-size: 13px;
  color: #555;
}

.small-btn {

background-color: #f4f4f4;
border-color: #5d0341;
border-radius: 4px;
cursor: pointer;
}
}
</style>