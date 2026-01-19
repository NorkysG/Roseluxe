<script setup>
import Nav from "../components/Nav.vue";
import Section from "../components/Section.vue";
import Products from "../components/Products.vue";
import Models from "../components/Models.vue";
import SkinCare from "../components/SkinCare.vue";
import Footer from "../components/Footer.vue";
</script>

<template>
  <Nav />
  <main class="containerMain">
    <div class="containerImg">
      <video class="imgHome" src="/Video.mp4" autoplay muted loop></video>
    </div>
  </main>
  <Section />
  <Products />
  <Models />
  <SkinCare />
  <Footer />
</template>

<style scoped>
.containerMain {
  display: flex;
  width: 100%;
}

.containerImg {
  width: 100%;
}

.imgHome {
  width: 100%;
  height: 560px;
  flex-shrink: 0;
  object-fit: cover;
}
</style>
