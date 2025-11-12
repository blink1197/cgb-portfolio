<script setup>
import projects from '../../data/projects.json';
import ProjectCard from './ProjectCard.vue';
</script>

<template>
    <section class="container pt-5" id="projects">
        <div class="row p-3 p-md-5">
            <div class="text-center mx-auto">
                <h1 id="section-title" class="pt-md-3">My Projects</h1>
                <p id="section-text">Things I've built to solve problems explore ideas, and grow as a developer.</p>
                <div class="d-flex justify-content-center my-5 gap-3 gap-md-5 flex-wrap">
                    <ProjectCard v-for="(project, index) in projects" :key="index" :project="project" />
                </div>
            </div>
        </div>
    </section>
</template>