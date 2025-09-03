<template>
  <div class="nav1">
    <AppNavbar />
  </div>
  <div class="announcement">
    <h1>ABOUT US</h1>
    <h3>"Don't be into trends. Don't make fashion own you, but you decide what you are, 
      what you want to express by the way you dress and the way to live."</h3>
    <p> —Gia Versace</p>
  </div>
  <div class="aboutus">
    <img src="@/assets//Images/Model3a.png"/>
    <h3>Across the colourful markets and bustling high streets of Southwestern Nigeria, 
      one question echoes: “Kí lẹ̀ ń tà?” Translating to “what are you selling?” in Yoruba,
      this phrase encapsulates the vibrant spirit at the heart of our brand. At Kilentar, 
      we create timeless designs that honour traditional craftsmanship while embracing contemporary 
      aesthetics. Drawing inspiration from Africa’s rich cultural heritage, each piece tells a story.
      From the rhythms of Nigeria to the masks of Burkina Faso, and the shores of Côte d'Ivoire, we 
      channel the soul of the continent, preserving ancient techniques in every stitch. Relying on 
      traditional dyeing and weaving methods, our one-of-a-kind garments capture the multidimensional 
      experience of the modern woman — feminine yet fierce, traditional yet modern, stylish yet sustainable.
      Every Kilentar design is a tribute to the skilled artisans who breathe life into each creation, 
      infusing them with their passion and heritage along the way.</h3>
  </div>
  <div class="aboutus">
    <div class="didyouknow">
      <h1>DID YOU KNOW?</h1>
      <h3>
      Across the colourful markets and bustling high streets of Southwestern Nigeria, 
      one question echoes: “Kí lẹ̀ ń tà?” Translating to “what are you selling?” in Yoruba,
      this phrase encapsulates the vibrant spirit at the heart of our brand. At Kilentar, 
      we create timeless designs that honour traditional craftsmanship while embracing contemporary 
      aesthetics. Drawing inspiration from Africa’s rich cultural heritage, each piece tells a story.
      From the rhythms of Nigeria to the masks of Burkina Faso, and the shores of Côte d'Ivoire, we 
      channel the soul of the continent, preserving ancient techniques in every stitch. Relying on 
      traditional dyeing and weaving methods, our one-of-a-kind garments capture the multidimensional 
      experience of the modern woman — feminine yet fierce, traditional yet modern, stylish yet sustainable.
      Every Kilentar design is a tribute to the skilled artisans who breathe life into each creation, 
      infusing them with their passion and heritage along the way.</h3>
      <button type="submit">
        Shop this Collection
        <img src="@/assets/Images/arrow.svg"  width="8" height="8"/></button>
    </div>
    <img src="@/assets/Images/Model3a.png"/>
  </div>
</template>

<script>
import AppNavbar from '@/components/AppNavbar.vue'

export default {
  name: 'AboutPage',
  components: { AppNavbar }
}
</script>

<style>
.about { margin-top: var(--navbar-height, 4rem); }

.announcement h3{
  padding: 1rem 15rem;
}
.aboutus{
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  justify-items: center;
  gap: 3rem;
  padding: 4rem;
}
.aboutus img{
  width: 35vw;
  height: 80vh;
}
.aboutus h3{
  padding: 0 4rem;
}
.didyouknow{
  display: flex;
  flex-direction: column;
  gap: 1rem;
  align-items: center;
}
.didyouknow button {
  font-family: "Edu NSW ACT Cursive", cursive;
  font-weight: 500;
  background: #000000;
  color: #FFFFFF;
  padding: 0.5rem 1rem;
  border: none;             
  cursor: pointer;      
  transition: all 0.3s ease;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 0.5rem;
}
.didyouknow button:hover {
  background: #EC7FB5; 
}
.didyouknow button img{
  width: 18px;
  height: 18px;
}

@media (max-width: 1024px) {
  .announcement h3 {
    padding: 1rem 10rem;
  }
  .aboutus {
    gap: 2rem;
    padding: 3rem;
  }
  .aboutus img {
    width: 40vw;
    height: 70vh;
  }
  .aboutus h3 {
    padding: 0 2rem;
  }
}

@media (max-width: 768px) {
  .announcement h3 {
    padding: 1rem 5rem;
    font-size: 1rem;
  }
  .aboutus {
    grid-template-columns: 1fr;
    padding: 2rem;
    gap: 1rem;
  }
  .aboutus img {
    width: 80vw;
    height: auto;
  }
  .aboutus h3 {
    padding: 0 1rem;
    font-size: 1rem;
  }
  .didyouknow button {
    font-size: 0.9rem;
    padding: 0.4rem 0.8rem;
  }
}

@media (max-width: 480px) {
  .announcement h1 {
    font-size: 1.5rem;
  }
  .announcement h3 {
    padding: 1rem 1rem;
    font-size: 0.8rem;
  }
  .announcement p {
    font-size: 0.8rem;
  }
  .aboutus {
    padding: 1rem;
  }
  .aboutus h3 {
    font-size: 0.9rem;
  }
  .didyouknow button {
    font-size: 0.8rem;
    padding: 0.3rem 0.6rem;
  }
}
</style>


