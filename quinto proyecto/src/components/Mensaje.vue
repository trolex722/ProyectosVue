<script setup>
    import { onMounted, onUnmounted } from 'vue';
    onMounted(()=>{
        console.log("montado");
    });
    onUnmounted(()=>{
        console.log("desmontado");

    });
</script>
<template>
    <h2>Montado y Desmontado</h2>
</template>