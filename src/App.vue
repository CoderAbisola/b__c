<template>
<<<<<<< HEAD
  <!-- <img alt="Vue logo" src="./assets/logo.png"> -->
  <HelloWorld msg="Welcome to Your Vue.js App"/>
</template>

<script>
import HelloWorld from './components/HelloWorld.vue'

export default {
  name: 'App',
  components: {
    HelloWorld
  }
}
</script>

<style>
</style>
=======
  <router-view />
  
</template>

<script>
export default { name: 'App' }
</script>

<style>
*, body {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

.announcement {
  background: #FFF5E1;
  margin-top: var(--navbar-height, 4rem);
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
  /* font-style: italic; */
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
  .announcement { margin-top: var(--navbar-height, 5rem); }
  .part1{
    min-height: 60vh;
  }
  .part3 {
    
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
  .announcement { margin-top: var(--navbar-height, 4rem); }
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
>>>>>>> 6803699 (update2)
