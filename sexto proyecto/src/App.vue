<script setup>
  import { onMounted, ref, watch } from 'vue';
  import Formulario from './components/Formulario.vue';
  import Tarjeta from './components/Tarjeta.vue';
  let productos=ref([]);
  function recibir(datos){
    console.log(datos)
    productos.value.push(datos)
  }
  function recibirId(dato){
    productos.value=productos.value.filter(
      producto => producto.id !=dato
    );
  };
  onMounted(()=>{
    let datosRecibidos=localStorage.getItem('productos');
    if (datosRecibidos){
      productos.value=JSON.parse(datosRecibidos);
    }
  });
  watch(productos, (nuevoValor)=>{
    localStorage.setItem('productos', JSON.stringify(nuevoValor));
  }, {deep:true});
</script>
  
<template>
  <Formulario @enviar="recibir"/>
  <Tarjeta v-for="producto in productos" :key="producto.id" :prod="producto" @enviar-id="recibirId"/>
</template>

<style scoped>

</style>
