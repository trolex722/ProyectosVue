<script setup>
  import { onMounted, onUpdated, ref, watch } from 'vue';
  import Mensaje from './components/Mensaje.vue';
  let msj=ref("");
  let mostrar=ref(true);
  onMounted(()=>{
    msj.value="aplicacion montada";
  });
  onUpdated(()=>{
    msj.value="Aplicacion Actualizada"
  });

  let nombreusuario=ref("");
  onMounted(()=>{
    nombreusuario.value=localStorage.getItem('name') || '';
  });
  watch(nombreusuario, (nuevoNombre)=>{
    localStorage.setItem('name', nuevoNombre);
  });
</script>

<template>
  <div id="upda">
    <Mensaje v-if="mostrar"/>
    <button @click="mostrar=!mostrar">Cambiar Mostrar</button>
    <p>{{ msj }}</p>
  </div>
  <div>
    <input type="text" v-model="nombreusuario">
    <h3>{{ nombreusuario }}</h3>
  </div>
  
</template>

<style scoped>
  #update{
    border: 3px, red, solid;
  }

</style>
