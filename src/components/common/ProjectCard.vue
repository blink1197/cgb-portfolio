<template>
    <div class="card col-11 col-md-5 col-lg-3 bg-transparent text-white mb-4 mb-md-0">
        <img :src="project.image" class="card-img-top p-5">
        <div class="card-body">
            <h5 class="card-title">{{ project.title }}</h5>
            <p class="card-text">{{ project.description }}</p>
        </div>
    </div>

</template>

<script setup>
import { defineProps } from 'vue';

defineProps({
    project: Object
})
</script>