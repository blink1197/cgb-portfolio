<script setup>
import Contact from './components/common/Contact.vue';
import Landing from './components/common/Landing.vue';
import Projects from './components/common/Projects.vue';
import Tools from './components/common/Tools.vue';
import Footer from './components/layout/Footer.vue';
import Navbar from './components/layout/Navbar.vue';


</script>

<template>
    <header>
        <Navbar />
    </header>

    <main>
        <Landing />
        <Projects />
        <Tools />
        <Contact />
    </main>

    <Footer />

</template>

<style scoped></style>
