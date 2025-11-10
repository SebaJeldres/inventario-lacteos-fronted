<script setup>
import ApiFetcher from './components/ApiFetcher.vue'; 
// Asegúrate de que no haya otros componentes que no quieras
</script>

<template>
  <div id="app">
    <h1>Inventario Lácteos Frontend</h1>
    <ApiFetcher /> 
    </div>
</template>

<style>
/* Puedes limpiar o ajustar los estilos predeterminados aquí */
#app {
  font-family: Avenir, Helvetica, Arial, sans-serif;
  text-align: center;
  color: #2c3e50;
  margin-top: 60px;
}
</style>