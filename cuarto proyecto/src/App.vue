<script setup>
import { computed, ref } from 'vue';
  import Producto from './components/Producto.vue';
  let total=computed(()=>{
    let sum=0;
    let i;
    for (i=0; i<carrito.value.length; i++){
      sum+=carrito.value[i].precio;
    }
    return sum;
  });
  let carrito=ref([]);
  let productos=ref([{id:1, ruta:"producto.ico", nombre:"Teclado", precio:450},
    {id:2, ruta:"producto.ico", nombre:"Mouse", precio:350},{id:3, ruta:"producto.ico", nombre:"Monitor", precio:2800},
    {id:4, ruta:"producto.ico", nombre:"Audifonos", precio:500}
  ]);
  function agregarProducto(prod){
    carrito.value.push(prod);
  }
</script>

<template>
  <div class="catalogo">
    <Producto v-for="producto in productos" :key="producto.id" :producto="producto" @agregar="agregarProducto"/>
  </div>
  <h3>Contenido del carrito</h3>
  <p v-for="prodx in carrito" :key="prodx.id">{{ prodx.nombre }}--{{ prodx.precio }}</p>
  <h2>Total:{{ total }}</h2>
</template>

<style scoped>
  .catalogo{
    display: grid;
    grid-template-columns:minmax();
    gap: 10px;
  }
</style>
