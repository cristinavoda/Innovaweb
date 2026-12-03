<template>
  <section class="hero-section">
    <video
      class="background-video"
      autoplay
      muted
      loop
      playsinline
      preload="metadata"
      poster="./images/img.png"
      aria-hidden="true"
    >
      <source
        src="/videos/Video%20Project%209.mp4"
        type="video/mp4"
      />
    </video>
  </section>
</template>

<script>
export default {};
</script>

<style scoped>
.hero-section {
  position: relative;
  width: 100%;
  height: 100vh;
  overflow: hidden;
}

.background-video {
  object-fit: cover;
  width: 100%;
  height: 100%;
  object-position: 80% center;
  margin-top: -60px;
  z-index: -1;
  
  
}




@media (max-width: 768px) {
  .hero-section {
    height: 75vh;
    width: 100%;
  }


}

</style>
