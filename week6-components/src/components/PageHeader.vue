<script setup>
defineProps({
    title: {
        type: String,
        required: true
    },
    count: {
        type: Number,
        default: 0
    }
});
</script>

<template>
    <header class="page-header">
        <h1>{{ title }}</h1>
        <div class="count-badge">현재 상영작: {{ count }}</div>
    </header>
</template>