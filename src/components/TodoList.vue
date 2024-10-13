<script setup>
import { ref , reactive } from 'vue';
import TickItem from './TickItem';

let items= reactive([]);

let todoText = ref("");

function addItem() {
    let item = reactive({text: todoText.value, done: false, key:items.length});
    items.push(item);
    todoText.value = "";
}

function clear() {
    items.length = 0;
}

</script>

<template>
<textarea v-model="todoText" />
<button @click="addItem">Add</button>
<button @click="clear">Clear</button>
<ul>
    <li class="listed" v-for="item in items" :key="item.key">
        <TickItem :text="item.text" :ticked="item.done" @toggled="item.done = !item.done"/>
    </li>
</ul>
</template>

<style>
textarea {
    display: block;
    width:100%;
    float:none;
    margin:auto;
    max-width: 250px;
}

.listed {
    text-decoration: none;
    text-decoration-style: none;
    list-style-type: none;
}
</style>