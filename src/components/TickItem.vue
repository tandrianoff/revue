<template>
<p>{{ props.text }}</p>
<button class="toggle" @click="toggle">
    <span v-if="props" :class="toggleClass" >{{ props.ticked ? "O":"X" }}</span>
</button>
<p>{{ randomAmt }}</p>
</template>

<script setup>
import { defineProps, computed , defineEmits } from 'vue';

const emit = defineEmits(['toggled']);

const props = defineProps({
    text: String,
    ticked: Boolean
});

let randomAmt = computed(() => {
    return Math.floor(Math.random()*100);
});

let toggleClass = computed(() => {
    return {gbg:props.ticked, rbg:!props.ticked}
});

function toggle() {
    emit('toggled');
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