<script setup>
  let nombreEstudiante="Jorge Oswaldo";
  let edad= "20";
  let carrera="ing. sistemas"
  let ruta="orga.jpeg"
  import Encabezado from './components/Encabezado.vue';
</script>

<template>
  
  <h1>Datos del estudiante</h1>
  <p class="parrafo">Nombre:{{ nombreEstudiante }}</p>
  <p class="parrafo">Edad: {{ edad }}</p>
  <p class="parrafo">carrera: {{ carrera }}</p>
  <img :src="ruta" alt="orga">
</template>

<style scoped>
  h1{
    color: blue;
    text-align: center;
    font-size: 2rem;
  }

  .parrafo{
    color: rebeccapurple;
    text-align: left;
  }
</style>
