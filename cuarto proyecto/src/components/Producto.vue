<script setup>
    let props=defineProps({
        producto: Object
    });
    let emit=defineEmits(['agregar']);
    function agProducto(){
        emit('agregar', props.producto);
    }
</script>

<template>
    <div class="producto">
        <img :src="producto.ruta" alt="imagen x">
        <h2>{{ producto.nombre }}</h2>
        <p>${{ producto.precio }}</p>
        <button @click="agProducto">Comprar</button>
    </div>
</template>

<style scoped>
    .producto{
        background-color: lightgray;
        border: 8px, solid, blue;
        border-radius: 8px;
        width: 150px;
        padding: 10px;
        text-align: center;
    }
    button{
        background-color: red;
        color: white;
        border-radius: 2px;
    }
</style>
