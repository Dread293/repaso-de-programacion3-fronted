
<script setup lang="ts">

const props = defineProps({
    valorIncremento: {
        type: Number,
        required: true
    },
    valorDecremento: {
        type: Number,
        required: true
    }
});

const emits = defineEmits([
    'eventoIncremento',
    'eventoDecremento'
]);

function incrementar(): void {
    emits('eventoIncremento', props.valorIncremento);
}

function decrementar(): void {
    emits('eventoDecremento', props.valorDecremento);
}

</script>

<template>
    <div>
        <button @click="incrementar">
            Agregar {{ props.valorIncremento }} libros
        </button>

        <button @click="decrementar">
            Retirar {{ props.valorDecremento }} libros
        </button>
    </div>
</template>
