<script setup>
import { ref } from 'vue';
import TickItem from './TickItem';

let items= [];

let todoText = ref("sadf");

function addItem() {
    items.push(todoText.value);
    todoText.value = "gre";
}

</script>

<template>
<input :value="todoText.value" />
<button @click="addItem">Add</button>
<button>Clear</button>
<ul>
    <li v-for="item in items" :key="item">
        <TickItem :text="item" />
    </li>
</ul>
</template>

<style>
</style>