<script setup>
import { ref } from 'vue';
    let nombre=ref("");
    let precio=ref("");
    let emits=defineEmits(['enviar']);
    function enviar(){
        let obj={
            id:Date.now(),
            nombre:nombre.value,
            precio:Number(precio.value)
        }
        emits("enviar", obj);
        nombre.value="";
        precio.value="";
    };
</script>

<template>
    <form @submit.prevent="enviar">
        <label for="nombre">Nombre:</label>
        <input type="text" id="nombre" v-model="nombre" required>
        <br><br>
        <label for="precio">Precio:</label>
        <input type="text" id="precio" v-model="precio" required>
        <br><br>
        <button type="submit">Enviar</button>
    </form>
</template>

<style scoped>

</style>
