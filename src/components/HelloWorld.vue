<template>
  <div class="announcement">
    <p>ORDERS TAKE SEVEN DAYS TO BE PROCESSED</p>
  </div>
  <div class="part1">
    <nav>
      <div class="nav-left">
        <a href="#">SHOP</a>
        <a href="#">CUSTOMS</a>
        <a href="#">ABOUT</a>
      </div>
      <div class="nav-right">
        <a href="#"><img src="@/assets//Images/search.svg" alt="Search" /></a>
        <a href="#"><img src="@/assets/Images/favorite.svg" alt="Favorites" /></a>
        <a href="#"><img src="@/assets/Images/person.svg" alt="Account" /></a>
        <a href="#"><img src="@/assets/Images/shopping_cart.svg" alt="Cart" /></a>
      </div>
    </nav>
    <div class="endPart">
      <a href="#">Order now</a>
    </div> 
  </div>
  
  <div class="part2">
    <Swiper
      :modules="modules"
      :slides-per-view="3.5"
      :space-between="20"
      :loop="false"
      :grab-cursor="true"
      :centered-slides="false"
      :free-mode="true"
      pagination
      class="mySwiper"
    >
      <SwiperSlide v-for="(slide, index) in slides" :key="index">
        <HoverSwap :src="slide.default" :hover-src="slide.hover" />
        <p class="caption">{{ slide.caption }}</p>
      </SwiperSlide>
    </Swiper>
  </div>

  <div class="part3"></div>

  <div class="part4">
    <Swiper
      :modules="modules"
      :slides-per-view="3.5"
      :space-between="20"
      :loop="false"
      :grab-cursor="true"
      :centered-slides="false"
      :free-mode="true"
      pagination
      class="mySwiper"
    >
      <SwiperSlide v-for="(slide, index) in slides" :key="index">
        <HoverSwap :src="slide.default" :hover-src="slide.hover" />
        <p class="caption">{{ slide.caption }}</p>
      </SwiperSlide>
    </Swiper>
  </div>

  <div class="part5">
    <div class="part5a">
      <img src="@/assets//Images/star.svg"/>
      <h2>Strength & Dignity</h2>
      <p><i>Each piece is designed and crafted with love and care, embodying 
        strength and dignity, created to reflect His beauty and show His glory.</i></p>
      
    </div>
    <div class="part5a">
      <img src="@/assets//Images/florist.svg"/>
      <h2>Quiet Power</h2>
      <p><i>Our outfits embody confidence without noise and elegance without 
        excess through timeless silhouettes and thoughtful details</i></p>
    </div>
    <div class="part5a">
      <img src="@/assets//Images/custom.svg"/>
      <h2>Custom Made</h2>
      <p><i>Beyond our ready pieces, we craft garments tailored to you. 
        Book an appointment to begin your journey.</i></p>
    </div>
  </div>
  <div class="part6">
    <div class="part6a">
      <h1>BISSY &CO</h1>
      <p><i>Sign up to our newletter</i></p>
      <div class="part6b">
        <i class="fa-solid fa-envelope"></i>
      <form class="signup-form">
        <input type="email" placeholder="Email Here" required />
        <button type="submit">SIGN UP</button>
      </form>
      </div>
      
      <div class="social-icons">
        <i class="fab fa-tiktok"></i>
        <i class="fab fa-facebook-f"></i>
        <i class="fab fa-instagram"></i>
        <i class="fab fa-x-twitter"></i>
        <i class="fab fa-youtube"></i>
      </div>
    </div>
    <div>
      <h2>Our Info</h2>
      <div class="footer-links">
        <a href="#">About Us</a>
        <a href="#">Privacy Policy</a>
        <a href="#">Terms & Condition</a>
      </div>
    </div>
    <div>
      <h2>Need Some Help?</h2>
      <div class="footer-links">
        <a href="#">Size Chart</a>
        <a href="#">Contact us</a>
        <a href="#">Return Policy</a>
        <a href="#">FAQ's</a>
      </div>
    </div>
  </div>
</template>

<script>
import { Swiper, SwiperSlide } from "swiper/vue";
import "swiper/css";
// import "swiper/css/navigation";
import "swiper/css/pagination";
import { Pagination } from "swiper/modules";
import HoverSwap from "./HoverSwap.vue";
import '@fortawesome/fontawesome-free/css/all.css';

export default {
  name: "HomePage",
  components: { Swiper, SwiperSlide, HoverSwap },
  setup() {
    const slides = [
      {
        default: new URL("@/assets/Images/Model1a.png", import.meta.url).href,
        hover: new URL("@/assets/Images/Model1b.png", import.meta.url).href,
        caption: "Ano Layered Raffia Skirt",
      },
      {
        default: new URL("@/assets/Images/Model2a.jpg", import.meta.url).href,
        hover: new URL("@/assets/Images/Model2b.jpg", import.meta.url).href,
        caption: "Green Oyin Maxi Skirt",
      },
      {
        default: new URL("@/assets/Images/Model3a.png", import.meta.url).href,
        hover: new URL("@/assets/Images/Model3b.png", import.meta.url).href,
        caption: "Green Oyin Crop Top",
      },
      {
        default: new URL("@/assets/Images/Model4a.png", import.meta.url).href,
        hover: new URL("@/assets/Images/Model4b.jpg", import.meta.url).href,
        caption: "Green Oyin Maxi Skirt",
      },
      {
        default: new URL("@/assets/Images/Model5a.png", import.meta.url).href,
        hover: new URL("@/assets/Images/Model5b.jpg", import.meta.url).href,
        caption: "Green Oyin Maxi Skirt",
      },
      {
        default: new URL("@/assets/Images/Model6a.png", import.meta.url).href,
        hover: new URL("@/assets/Images/Model6b.png", import.meta.url).href,
        caption: "Green Oyin Maxi Skirt",
      },
    ];

    return {
      modules: [Pagination],
      slides,
    };
  },
};

</script>

<style scoped>
*, body {
  margin: 0;
  padding: 0;
}

.announcement {
  text-align: center;
  padding: 0.5rem;
}

.part1 {
  background-image: url('@/assets/Images/aaa.jpg');
  background-size: cover;
  height: 150vh;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
}

.part1 nav {
  display: flex;
  align-items: flex-start;
  justify-content: space-between;
}
part1 nav {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 1rem 2rem;
}

.nav-left {
  padding: 25px;
}

.nav-center {
  display: flex;
  flex-direction: column;
  padding: 15px;
}

.nav-right {
  padding: 25px;
}

.Bname {
  color: #FFFFF0;
  font-size: 2.5rem;
  text-shadow: -1px -1.5px 0 #D1006C;
}

nav a {
  text-decoration: none;
  color: #FFFFFF;
  text-shadow: 2px 2px 5px #D1006C;
  font-size: 1.2rem;
  padding: 15px;
}

nav a:hover {
  text-decoration: underline; 
}

.part2 {
  background-image: url('@/assets/Images/bgP2.jpeg');
  background-size: cover;
}

.part3 {
  background-image: url('@/assets/Images/part3.jpg');
  background-size: cover;
  height: 150vh;
}

.endPart {
  /* display: grid;
  grid-template-columns: 1fr 1fr; */
  display: flex;
  justify-content: center;
}


.endPart a{
  padding: 4rem;
  text-decoration: none;
  font-size: 2rem;
  font-style: bold;
  color: #FFFFFF;
}
.endPart a:hover{
  text-decoration: underline;
}
.mySwiper {
  width: 100%;
  padding: 40px 0;
  display: flex;
  gap: 5px;
}

.swiper-slide {
  text-align: center;
  font-size: 16px;
}

.caption {
  margin-top: 10px;
  font-weight: 500;
}

.part4{
  background-image: url('@/assets/Images/bgP2.jpeg');
  background-size: cover;
}
.part5 {
  
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 1rem;
  padding: 4rem 2rem;
  text-align: center;
}
.part5a{
  padding: 2rem;
}
.part5a p{
  padding-inline:1rem;

}
.part6{
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 1rem;
  padding: 3rem 2rem;
  color: #FFFFFF;
  font-style: italic;
  background-color: #D1006C;
  display: flex;
  justify-content: space-between;
  height: 50vh;
}


.part6 a{
  display: block;
  text-decoration: none;
  color: #FFFFF0;
  margin-bottom: 0.5rem;
  border-bottom: 2px solid transparent;
  /* transition: border-bottom 0.2s ease; */
}

.part6 a:hover {
  text-decoration: underline; 
}
.part6 h1, .part6 h2 {
  margin-bottom: 1rem;
  font-size: 1.5rem;
}

.signup-form button{
  font-style: italic;
  height:1.5rem;
  border-radius: 5px;
  border: #FFFFFF;
  color:#D1006C;
  padding-inline: 10px;
}
.signup-form input{
  font-style: italic;
  height:2rem;
  background-color: blue;
  border: none;
  border-bottom: 2px solid #FFFFFF; 
  background-color: transparent;
  color: #FFFFFF;
}
.part6a{
  align-items: center;
}
.part6b{
  display: flex;
  padding:2rem;
  align-items: center;
  gap: 5px;
}

@media (max-width: 768px) {
  .part5{
    grid-template-columns: 1fr;
  }
  .part6{
    grid-template-columns: 1fr;
  }
}
</style>

