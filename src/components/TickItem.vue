<template>
<p>{{ props.text }}</p>
<button class="toggle" @click="toggle">
    <span class="gbg" v-if="state">O</span>
    <span class="rbg" v-if="!state">X</span>
</button>
</template>

<script setup>
import { ref, defineProps } from 'vue';

const props = defineProps(['text']);

let state = ref(false);

function toggle() {
    state.value = !state.value;
}

</script>

<style>

p {
    display: inline-block;
    margin-right: 10px;
    font-family:'Times New Roman', Times, serif;
    font-weight: bold;
}

span { 
    padding: 10px;
    border-radius: 10px;
}

button.toggle {
    padding: 0px;
    margin: 10px;
    border-style: none;
}

.gbg {
    background-color: green;
}

.rbg {
    background-color: red;
}
</style>