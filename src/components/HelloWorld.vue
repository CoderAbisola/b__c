<template>
  <div class="nav1">
<<<<<<< HEAD
    <nav>
      <div class="nav-left1">
        <a href="#">SHOP</a>
        <a href="#">CUSTOMS</a>
        <a href="#">ABOUT</a>
      </div>
      <div class="nav-left2" @click="toggleMenu" ref="toggleRef">
        <img src="@/assets/Images/toc.svg" alt="Menu" />
      </div>

      <div v-show="isMenuOpen" class="menu-overlay"></div>
 
      <div v-show="isMenuOpen" :class="['mobile-menu', { open: isMenuOpen }]" ref="menuRef">
        <div class="sidebar">
          <div class="in-sidebar">
            <img src="@/assets/Images/person2.svg" alt="Menu" />
            <a href="#">Log in</a>
          </div>
          <div class="close-btn" @click="toggleMenu">
          <img src="@/assets/Images/close.svg" alt="Menu" />
          </div>
        </div>
        <a href="#">Shop</a>
        <a href="#">Customs</a>
        <a href="#">About</a>
      </div>

      <div class="nav-center">
        <h1>BISSY &CO</h1>
      </div>
      <div class="nav-right">
        <a href="#"><img src="@/assets//Images/search.svg" alt="Search" /></a>
        <a href="#"><img src="@/assets/Images/favorite.svg" alt="Favorites" /></a>
        <a href="#"><img src="@/assets/Images/shopping_cart.svg" alt="Cart" /></a>
        <a href="#"><img src="@/assets/Images/person.svg" alt="Account" /></a>
      </div>
    </nav>
=======
  <AppNavbar />
>>>>>>> 6803699 (update2)
  </div>
  <div class="announcement">
    <p><i>ORDERS TAKE SEVEN DAYS TO BE PROCESSED</i></p>
  </div>
  <div class="part1">
    
    <div class="endPart">
      <button type="submit">Shop this Look</button>
<<<<<<< HEAD
      <a href="#"></a>
=======
>>>>>>> 6803699 (update2)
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
import { ref, onMounted, onBeforeUnmount } from "vue";
import { Swiper, SwiperSlide } from "swiper/vue";
import "swiper/css";
import "swiper/css/pagination";
import { Pagination } from "swiper/modules";
import HoverSwap from "./HoverSwap.vue";
import '@fortawesome/fontawesome-free/css/all.css';
<<<<<<< HEAD

export default {
  name: "HomePage",
  components: { Swiper, SwiperSlide, HoverSwap },
=======
import AppNavbar from './AppNavbar.vue'


export default {
  name: "HomePage",
  components: { Swiper, SwiperSlide, HoverSwap, AppNavbar },
>>>>>>> 6803699 (update2)
  setup() {
    // Slides for Swiper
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
      {
        default: new URL("@/assets/Images/Model7a.png", import.meta.url).href,
        hover: new URL("@/assets/Images/Model7b.jpg", import.meta.url).href,
        caption: "Green Oyin Maxi Skirt",
      },
      {
        default: new URL("@/assets/Images/Model8a.png", import.meta.url).href,
        hover: new URL("@/assets/Images/Model8b.jpg", import.meta.url).href,
        caption: "Green Oyin Maxi Skirt",
      },
      {
        default: new URL("@/assets/Images/Model9a.png", import.meta.url).href,
        hover: new URL("@/assets/Images/Model9b.png", import.meta.url).href,
        caption: "Green Oyin Maxi Skirt",
      },
      {
        default: new URL("@/assets/Images/Model10a.png", import.meta.url).href,
        hover: new URL("@/assets/Images/Model10b.jpg", import.meta.url).href,
        caption: "Green Oyin Maxi Skirt",
      },
    ];

    // Hamburger menu logic
    const isMenuOpen = ref(false);
    const menuRef = ref(null);
    const toggleRef = ref(null);

    const toggleMenu = () => {
      isMenuOpen.value = !isMenuOpen.value;
    };

    const handleClickOutside = (event) => {
        const clickedOutsideMenu = menuRef.value && !menuRef.value.contains(event.target);
        const clickedOutsideToggle = toggleRef.value && !toggleRef.value.contains(event.target);
        if (clickedOutsideMenu && clickedOutsideToggle) {
        isMenuOpen.value = false;
      }
    };

    onMounted(() => {
      document.addEventListener("click", handleClickOutside);
    });

    onBeforeUnmount(() => {
      document.removeEventListener("click", handleClickOutside);
    });

    return {
      modules: [Pagination],
      slides,
      isMenuOpen,
      toggleMenu,
      menuRef,
      toggleRef,
    };
  },
};
</script>

<<<<<<< HEAD
<style scoped>
=======
<style>
>>>>>>> 6803699 (update2)
*, body {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

.announcement {
  background: #FFF5E1;
<<<<<<< HEAD
  margin-top: 4rem;
=======
  margin-top: var(--navbar-height, 4rem);
>>>>>>> 6803699 (update2)
  text-align: center;
  padding: 0.5rem;
  font-size: 1rem;
}

.part1 {
  background-image: url('@/assets/Images/IMG1a.jpg');
  background-size: cover;
  background-position: center;
  min-height: 150vh;
  width: 100%;
  display: flex;
  flex-direction: column;
  justify-content: flex-end; 
  align-items: center; 
}
.nav1{
  display: block;
}
.nav1 nav {
  display: flex;
  align-items: center;
  justify-content: space-between;
  position: fixed; 
  top: 0;
  left: 0;
  width: 100%;
  padding: 1rem;
  background: rgba(209, 0, 108, 0.5);
  backdrop-filter: blur(6px);
  z-index: 1000;
}

.nav-left1, .nav-right{
  display: flex;
  align-items: center;
  
}
.nav-center{
  color: #FFFFFF;
  font-family: 'Unbounded', sans-serif;
  font-weight: 400;
  font-size: 1.2rem;
}
.nav-left1 a, .nav-right a {
  text-decoration: none;
  color: #FFFFFF;
  text-shadow: 2px 2px 5px #D1006C;
  transition: all 0.3s ease;
  padding: 0 1rem;
}

nav a:hover {
  text-decoration: underline; 
}

.nav-right img {
  width: 22px;
  height: 22px;
}
.nav-left2{
  display:none;
}
.endPart button {
  font-family: "Edu NSW ACT Cursive", cursive;
  font-weight: 500;
  font-size: 1.2rem;
  background: none; 
  border: 2px solid transparent; 
  color: #FFFFFF;              
<<<<<<< HEAD
  /* font-style: italic; */
=======
>>>>>>> 6803699 (update2)
  padding: 0 1rem;
  margin-bottom: 3rem;
  cursor: pointer;
  border-radius: 8px;       
  transition: all 0.3s ease;
}

.endPart button:hover {
  background: #FFFFFF;
  color: #EC7FB5;
}

.part2,
.part4 {
  background-image: url('@/assets/Images/bgP2.jpeg');
  background-size: cover;
  background-position: center;
}

.mySwiper {
  width: 100%;
  padding: 40px 0;
}

.swiper-slide {
  text-align: center;
  font-size: 16px;
}

.caption {
  margin-top: 1rem;
}

.part3 {
  background-image: url('@/assets/Images/part3c.png');
  background-size: cover;
  background-position: center;
  /* min-height: 150vh; */
  width: 100%;
}

.part5 {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 1rem;
  padding: 4rem 2rem;
  text-align: center;
}
.part5a {
  padding: 2rem;
}
.part5a p {
  padding-inline: 1rem;
}

.part6 {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  justify-items: center;
  gap: 2rem;
  padding: 3rem 2rem;
  color: #FFFFFF;
  font-style: italic;
  background-color: #D1006C;
}

.part6 a {
  display: block;
  text-decoration: none;
  color: #FFFFF0;
  margin-bottom: 0.7rem;
}

.part6 a:hover {
  text-decoration: underline; 
}
.part6 h1, .part6 h2 {
  margin-bottom: 1rem;
  font-size: 1.5rem;
}

.signup-form {
  display: flex;
  gap: 0.5rem;
  align-items: center;
}

.signup-form button {
  font-style: italic;
  height: 2rem;
  border-radius: 5px;
  border: none;
  background: #fff;
  color: #D1006C;
  padding: 0 10px;
  cursor: pointer;
}
.signup-form input {
  font-style: italic;
  height: 2rem;
  border: none;
  border-bottom: 2px solid #FFFFFF; 
  background-color: transparent;
  color: #FFFFFF;
}

.part6a {
  align-items: center;
}
.part6b {
  display: flex;
  padding: 2rem 0;
  align-items: center;
  gap: 5px;
}

.part6b i{
  font-size: 1.3rem;
}
.social-icons {
  margin-top: 1rem;
  display: flex;
  gap: 1rem;
  font-size: 1.5rem;
}

@media (max-width: 1024px) {
<<<<<<< HEAD
  .announcement {
  margin-top: 5rem;
  }
=======
  .announcement { margin-top: var(--navbar-height, 5rem); }
>>>>>>> 6803699 (update2)
  .part1{
    min-height: 60vh;
  }
  .part3 {
<<<<<<< HEAD
=======
    
>>>>>>> 6803699 (update2)
    min-height: 60vh;
    width: 100%;
  }
  .nav-left1 a, .nav-right a {
    font-size: 1.2rem;
    padding: 0.6rem;
  }
}

@media (max-width: 768px) {
  .nav-left2 img{
    width: 2rem;
    /* font-size: 2rem; */
  }

  
  .part1{
    min-height: 60vh;
  }

  .part3 {
    min-height: 60vh;
    width: 100%;
  }

  .part5 {
    grid-template-columns: 1fr;
    padding: 0;
  }

  .part6 {
    grid-template-columns: 1fr;
    text-align: center;
    justify-items: center;
  }
}
/* @media (max-width: 540px) {
  .nav-left1 a, .nav-right a {
  font-size: 1.2rem;
  padding: 0.6rem;
  }
} */

@media (max-width: 480px) {
<<<<<<< HEAD
  .announcement {
  margin-top: 4rem;
  }
=======
  .announcement { margin-top: var(--navbar-height, 4rem); }
>>>>>>> 6803699 (update2)
  .nav-left1{
    display:none;
  }
  .nav-left2{
    display: block;
  }
  .nav-center{
    font-weight: 400;
    font-size: 0.8rem;
  }
  .part5a {
    padding: 2rem;
    font-size: 1.2rem;
  }
  .part5a p {
    padding-top: 0.6rem ;
    font-size: 1.2rem;
  }
  .nav-left1 a, .nav-right a {
  padding: 0 0.4rem;
}
}

/* Slide-in mobile menu */
.mobile-menu {
  position: fixed;
  top: 0;
  left: 0;
  height: 100vh;
  width: 70%;
  max-width: 250px;
  background-color: #FFFFFF;
  padding: 2rem 1rem;
  z-index: 1001;
  display: flex;
  flex-direction: column;
  transform: translateX(-100%);
  transition: transform 0.3s ease-in-out;
}

.mobile-menu.open {
  transform: translateX(0);
}

/* Overlay backdrop */
.menu-overlay {
  position: fixed;
  top: 0;
  left: 0;
  height: 100vh;
  width: 100vw;
  background-color: rgba(0, 0, 0, 0.4);
  z-index: 1000;
}

/* Mobile menu links */
.mobile-menu a {
  color: #313131;
  padding: 1.5rem 0.5rem;
  text-decoration: none;
  font-size: 1.5rem;
  font-weight: 500;
  font-family: "Epunda Slab", serif;
  /* border-bottom: 1px solid rgba(255, 255, 255, 0.2); */
}
.sidebar{
  display: flex;
  justify-content: space-between;
}

.in-sidebar{
  display: flex;
}
</style>