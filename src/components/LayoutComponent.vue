<script setup>
import {ref} from 'vue';

const title = ref('');
const value = ref('');
const category = ref('');

function addExpense() {
    if (!title.value.trim() || !value.value.trim()) {
        alert('Preencha tudo');
        return;
    }
    expenses.value.push({
        id: Date.now(),
        title: title.value,
        value: value.value,
        category: category.value || 'other',
    });
    title.value = '';
    value.value = '';
    category.value = '';
}

function clearAll() {
    if (!confirm('Tem certeza?')) {
        return;
    }
    expenses.value = [];
}
</script>

<template>
    <div class="layout">
            <div class="panel">
                <h2>Nova despesa</h2>
                <input v-model="title" class="input" placeholder="Descricao" />
                <input v-model="value" class="input" placeholder="Valor" />
                <input v-model="category" class="input" placeholder="Categoria" />
                <div class="row">
                    <button class="small-btn" @click="addExpense">Add</button>
                    <button class="small-btn" @click="clearAll">Limpar tudo</button>
                </div>
            </div>
    </div>       
</template>

<style scoped>

* {
  box-sizing: border-box;
}

body {
  margin: 0;
  font-family: Arial, sans-serif;
  background: #f4f4f4;
}

.layout {
  display: grid;
  grid-template-columns: 1fr 2fr;
  gap: 18px;
  margin: 2vw 1vw 2vw 39vw;
}

.panel {
  background: rgb(255, 252, 250);
  border: 3px solid #5d0341;
  padding: 70px 180px;
}

.panel h2 {
  margin: 0 0 8px 0;
  font-size: 13px;
}

.input {
  width: 100%;
  padding: 6px;
  font-size: 12px;
  border: 1px solid #999;
  margin-bottom: 6px;
}

.row {
  display: flex;
  gap: 6px;
}

@media (max-width:600px){
  .layout {
  display: grid;
  grid-template-columns: 1fr 2fr;
  gap: 18px;
  margin: 15px 20px 15px 40px;
}
}
</style>