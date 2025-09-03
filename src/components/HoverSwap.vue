<template>
  <div class="hover-container">
    <img
      :src="src"
      alt="Main"
      class="main-img"
    />
    <img
      :src="hoverSrc"
      alt="Hover"
      class="hover-img"
    />
  </div>
</template>

<script>
export default {
  name: "HoverSwap",
  props: {
    src: {
      type: String,
      required: true,
    },
    hoverSrc: {
      type: String,
      required: true,
    },
  },
};
</script>

<style scoped>
.hover-container {
  position: relative;
  width: 100%;
  overflow: hidden; /* critical for clean zoom */
  cursor: pointer;
}

.main-img,
.hover-img {
  width: 100%;
  height: auto;
  display: block;
  transition: opacity 0.4s ease-in-out, transform 0.8s ease-in-out; 
  transform: scale(1);
}

.hover-img {
  position: absolute;
  top: 0;
  left: 0;
  opacity: 0;
}

.hover-container:hover .hover-img {
  opacity: 1;
  transform: scale(1.05);
}

.hover-container:hover .main-img {
  opacity: 0;
  transform: scale(1.05);
}
</style>
