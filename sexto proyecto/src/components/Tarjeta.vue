<script setup>
    let p=defineProps({
        prod:Object
    });
    let emitId=defineEmits(['enviarId']);
    function enviarId(){
        emitId('enviarId', p.prod.id);
    }
</script>

<template>
  <h2>{{ prod.nombre }}</h2>
  <h3>${{ prod.precio }}</h3>
  <button @click="enviarId">Eliminar</button>
</template>

<style scoped>

</style>
