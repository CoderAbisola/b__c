<template>
    <div class="nav1">
      <nav ref="navbarRef">
        <div class="nav-left1">
          <a href="/shop">SHOP</a>
          <a href="/customs">CUSTOMS</a>
          <a href="/about">ABOUT</a>
        </div>
  
        <div class="nav-left2" @click="toggleMenu" ref="toggleRef">
          <img src="@/assets/Images/toc.svg" alt="Menu" />
        </div>
  
        <div v-show="isMenuOpen" class="menu-overlay"></div>
  
        <div
          v-show="isMenuOpen"
          :class="['mobile-menu', { open: isMenuOpen }]"
          ref="menuRef"
        >
          <div class="sidebar">
            <div class="in-sidebar">
              <img src="@/assets/Images/person2.svg" alt="Menu" />
              <a href="#">Log in</a>
            </div>
            <div class="close-btn" @click="toggleMenu">
              <img src="@/assets/Images/close.svg" alt="Menu" />
            </div>
          </div>
          <a href="/shop">Shop</a>
          <a href="/customs">Customs</a>
          <a href="/about">About</a>
        </div>
  
        <div class="nav-center">
          <h1>BISSY &CO</h1>
        </div>
  
        <div class="nav-right">
          <a href="#"><img src="@/assets/Images/search.svg" alt="Search" /></a>
          <a href="#"><img src="@/assets/Images/favorite.svg" alt="Favorites" /></a>
          <a href="#"><img src="@/assets/Images/shopping_cart.svg" alt="Cart" /></a>
          <a href="#"><img src="@/assets/Images/person.svg" alt="Account" /></a>
        </div>
      </nav>
    </div>
  </template>
  
  <script>
  import { ref, onMounted, onBeforeUnmount } from "vue";
  
  export default {
    name: "AppNavbar",
    setup() {
      const isMenuOpen = ref(false);
      const menuRef = ref(null);
      const toggleRef = ref(null);
      const navbarRef = ref(null);
  
      const toggleMenu = () => {
        isMenuOpen.value = !isMenuOpen.value;
      };
  
      const handleClickOutside = (event) => {
        const clickedOutsideMenu =
          menuRef.value && !menuRef.value.contains(event.target);
        const clickedOutsideToggle =
          toggleRef.value && !toggleRef.value.contains(event.target);
  
        if (clickedOutsideMenu && clickedOutsideToggle) {
          isMenuOpen.value = false;
        }
      };
  
      onMounted(() => {
        document.addEventListener("click", handleClickOutside);
        const updateNavbarHeight = () => {
          const navEl = navbarRef.value;
          if (navEl) {
            const height = navEl.offsetHeight;
            document.documentElement.style.setProperty("--navbar-height", `${height}px`);
          }
        };
        updateNavbarHeight();
        window.addEventListener("resize", updateNavbarHeight);
      });
  
      onBeforeUnmount(() => {
        document.removeEventListener("click", handleClickOutside);
        window.removeEventListener("resize", () => {});
      });
  
      return {
        isMenuOpen,
        toggleMenu,
        menuRef,
        toggleRef,
        navbarRef,
      };
    },
  };
  </script>
  

  