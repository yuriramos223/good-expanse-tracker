<script setup>
import { computed, ref } from 'vue';

const expenses = ref([
    { id: 1, title: 'Cafe', value: 6, category: 'food' },
    { id: 2, title: 'Onibus', value: 4.5, category: 'transport' },
    { id: 3, title: 'Lanche', value: 12, category: 'food' },
]);

const filter = ref('all');

const filtered = computed(() => {
    if (filter.value === 'all') {
        return expenses.value;
    }
    return expenses.value.filter((item) => item.category === filter.value);
});

const menuOpen = ref(false)

function toggleMenu(){
  menuOpen.value = !menuOpen.value
}
</script>

<template>
     <div class="app">
        <div class="header">
            <h1>Controle de Gastos Rapido</h1>
             <button class="menu-btn" @click="toggleMenu">☰</button>
              <nav :class="{ active: menuOpen }">
                <a href="#" @click.prevent="filter = 'all'">Tudo</a>
                <a href="#" @click.prevent="filter = 'food'">Comida</a>
                <a href="#" @click.prevent="filter = 'transport'">Transporte</a>
                <a href="#" @click.prevent="filter = 'other'">Outros</a>
              </nav>
        </div>
       </div> 
</template>

<style scoped >

* {
  box-sizing: border-box;
}

body {
  margin: 0;
  font-family: Arial, sans-serif;
  background: #f4f4f4;
}

.app {
  max-width: 1200px;
  margin: 0 auto;
  padding: 24px;
}

.header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  border-bottom: 2px solid #5d0341;
  padding-bottom: 10px;
}

.header h1 {
  color: #5d0341;
  margin: 0;
  font-size: 13px;
}

nav {
  display: flex;
  gap: 10px;
}

nav a {
  text-decoration: none;
  color: #5d0341;
}

.menu-btn {
  display: none;
  font-size: 25px;
  background: none;
  border: none;
}

@media (max-width: 600px) {
  .header h1{
    color: #5d0341;
    margin: 0;
    font-size: 15px;
  }

  nav {
    display: none;
    flex-direction: column;
    position: absolute;
    top: 60px;
    right: 24px;
    background: white;
    padding: 8px;
    border-radius: 8px;
    border: 1.5px solid #5d0341;
    width: 150px;
  }

  nav.active {
    display: flex;
  }

  nav a {
    padding: 8px 0;
  }

  .menu-btn {
    display: block;
    cursor: pointer;
    color: #5d0341;
  }
}
</style>