<script setup>
  import { ref } from 'vue';
  const titulo="Edad del mundo"
  let edad=ref(20);
  let codigo="<em>Texto nuevo</em>" 
  function cambiarEdad(){
    edad.value=19;
  }
  function cambiarMostrar(){
    if(mostrar.value)
      mostrar.value=false;
    else
      mostrar.value=true;
  }
  setInterval(()=>{
    edad.value++;
  }, 1000);
  let mostrar=ref(true);

  let calif=ref(70);
  const titulo2="Calificacion:"
  let mostrar2=ref(false);

  let listaAlumnos=ref(["jesus", "jorge", "josue", "diego", "godoy", "ana"]);
  let productos=ref([{id:1,nombrep:"teclado",precio:450,existencia:10},
    {id:2,nombrep:"monitor",precio:1500,existencia:5},
    {id:3,nombrep:"audifinos",precio:890,existencia:17}]);
  

</script>

<template>
  <h3 v-text="titulo"></h3>
  <div v-html="codigo"></div>
  <p>Edad: {{ edad }}</p>
  <button @click="edad++">cambiar</button>
  <button @click="edad--">reducir edad</button>
  <p v-if="mostrar">Texto condicional</p>
  <p v-else>Texto Alternativo</p>
  <button @click="cambiarMostrar">camviar</button>
  <div></div>
  <div class="calificaciones">
    <h3 v-text="titulo2"></h3>
    <p>{{ calif }}</p>
    <button @click="calif++">aumentar calificacior</button>
    <button @click="calif--">reducir calificacion</button>
    <p v-show="mostrar2">Texto Visible</p>
    <p v-if="calif>=90 && calif<=100">Muy bien</p>
    <p v-else-if="calif>=80 && calif<=89">bien</p>
    <p v-else-if="calif>=70 && calif<=79">aprobo</p>
    <p v-else="calif>=0 && calif<=69">tas bien wey</p>
  </div>

  <div class="lista">
    <ul>
      <li v-for="(alumno, index) in listaAlumnos" :key="alumno">{{index}}-{{ alumno }}</li>
    </ul>
    <div v-for="producto in productos" :key="producto.id">
      <h3>{{ producto.nombrep }}</h3>
      <p>${{  producto.precio }}</p>
      <p>stock: {{ producto.existencia }}</p>
    </div>
  </div>

</template>

<style scoped>
  .calificaciones{
    border: 5px, solid, red;
    text-align: center;
    margin-top: 10px;
  }
  .lista{
    border: 5px, solid, rgb(38, 0, 255);
    margin-top: 10px;
  }

</style>
