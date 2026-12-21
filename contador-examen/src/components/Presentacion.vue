<script setup lang="ts">

import  Contador  from "./Contador.vue";    
const props= defineProps({
    num :{
        type:Number,
        required:true
    }
})

</script>

<template>
    <section>
        <h1>Presentación del Contador</h1>
        <p>Bienvenido a nuestra aplicación.</p>
        <Contador
        :valorInicial="props.num"
        :valorIncrementado="2"
        :valorDecrementado="3"
        ></Contador>
    </section>
</template>