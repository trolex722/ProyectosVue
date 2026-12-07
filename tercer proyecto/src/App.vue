<script setup>
import { computed, ref, watch } from 'vue';
  let val1=ref(10);
  let val2=ref(20);
  let res=ref(0);
  function sumar(){
    return val1.value+val2.value;
  }
  res=computed(sumar);

  let productos=ref([{nombre:"teclado", precio:300},{nombre:"monitor", precio:2800},
    {nombre:"mouse", precio:250},{nombre:"audifonos", precio:450}]);
  let limite=ref(500);
  let productosF=computed(()=>{
    return productos.value.filter(
      productos=>productos.precio<=limite.value
    )
  });
  watch(limite, (valorn,valora)=>{
    console.log("valor Nuevo"+valorn);
    console.log("valor anterior"+valora);
  });

  let nombre=ref("");
  let horario=ref("");
  let lenguajes=ref([]);
</script>
  
<template>
  <div class="eje1">
    <h3>Operacion</h3>
    <p>Valor1:{{val1}}</p>
    <p>Valor2:{{val2}}</p>
    <p>Resultado:{{ res }}</p>
    <button @click="val1++">Modificar un Valor</button>
  </div>
  <div class="eje2">
    <h3>Productos</h3>
    <p>Limite: {{ limite }}</p>
    <div v-for="producto in productosF">
      <p>Nombre: {{ producto.nombre }}</p>
      <p>Precio: {{ producto.precio }}</p>
    </div>
    <button @click="limite+=50">Aumetar limite</button>
    <button @click="limite-=50">Disminuir Limite</button>
  </div>
  <div class="eje3">
    <form action="" @submit.prevent="functio">
      <label for="">Nombre del alumno</label>
      <input type="text" v-model="nombre">
      <h3>A quehora estudias?</h3>
      <label for="horario">Mañana</label>
      <input type="radio" value="mañana" v-model="horario" checked>
      <label for="horario">tarde</label>
      <input type="radio" value="tarde" v-model="horario">
      <label for="horario">noche</label>
      <input type="radio" value="noche" v-model="horario">
      <h3>lenguajes usados:</h3>
      <label for="lenguajes">Phyton</label>
      <input type="checkbox" value="phyton" v-model="lenguajes">
      <label for="lenguajes">C++</label>
      <input type="checkbox" value="C++" v-model="lenguajes">
      <label for="lenguajes">Java</label>
      <input type="checkbox" value="java" v-model="lenguajes">
    </form>
    
    <p>Nombre del alumno: {{ nombre }}</p>
    <p>Horario de estudio: {{ horario }}</p>
    <p>Lenguajes Usados: {{ lenguajes.join(',') }}</p>
  </div>
</template>

<style scoped>
  .eje1{
    border: 3px, solid, red;
  }
  .eje2{
    border: 3px, solid, blue;
  }

</style>
