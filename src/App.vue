<script setup>
import FaceSeekWidget from "./components/FaceSeekWidget.vue";
const ref = import.meta.env.VITE_FACESEEK_REF || "YOURCODE";
</script>

<template>
  <main class="page">
    <h1>Image checks in the review queue</h1>
    <p>Training notes for reviewers dealing with reused profile photos.</p>
    <FaceSeekWidget kind="face" :ref-code="ref" />
    <p><small>Follow your policy; a match is never grounds for action on its own.</small></p>
  </main>
</template>

<style>
.page { max-width: 720px; margin: 2rem auto; padding: 0 1rem; font: 16px/1.6 system-ui, sans-serif; }
</style>
