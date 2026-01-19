<script></script>

<template>
  <footer class="footer">
    <div class="divFooterPrincipal">
      <div>
        <header class="headerFooter">
          <img class="imgFooterLogo" src="../assets/img/RoseLogo.webp" />
          <h1 class="h1Footer">Roseluxé</h1>
        </header>
      </div>
      <div class="listFooter">
        <h2 class="titleFooter">Map</h2>
        <ul class="listU">
          <li class="lisFooter"><a href="#Home">Home</a></li>
          <li class="lisFooter"><a href="#About">About</a></li>
          <li class="lisFooter"><a href="#Services">Services</a></li>
          <li class="lisFooter"><a href="#Catalog">Catalog</a></li>
        </ul>
      </div>
      
      <div class="list2">
        <h3 class="titleFooter">Socials</h3>
        <ul class="listU2">
          <li class="lisFooter2"><i class="fa-brands fa-facebook-f"></i></li>
          <li class="lisFooter2"><i class="fa-brands fa-instagram"></i></li>
          <li class="lisFooter2"><i class="fa-brands fa-x-twitter"></i></li>
          <li class="lisFooter2"><i class="fa-brands fa-tiktok"></i></li>
          <li class="lisFooter2"><i class="fa-brands fa-whatsapp"></i></li>
        </ul>
      </div>
    </div>
    <p class="pFooter">Roseluxé© Sin derecho de autor</p>
  </footer>
</template>

<style scoped>
.footer {
   width: 100%;
  padding: 30px 0;
  background-color: #f5a9b0;
}

.divFooterPrincipal {
  display: flex;
  justify-content: center;
  gap: 150px;
}

.imgFooterLogo {
  width: 26px;
  margin-top: 5px;
}

.headerFooter {
  display: flex;
  gap: 5px;
}

.h1Footer {
  font-family: "Playfair Display", serif;
  font-size: 24px;
}

.titleFooter {
  font-family: "Poppins", system-ui;
}

.listFooter {
  display: flex;
  flex-direction: column;
  gap: 9px;
}

.listU {
  display: flex;
  flex-direction: column;
  gap: 7px;
  list-style: none;
  font-family: "Poppins", system-ui;
}

.lisFooter a {
  text-decoration: none;
  color: #000;
}

.list2 {
  display: flex;
  flex-direction: column;
  gap: 9px;
}

.listU2 {
  display: flex;
  gap: 9px;
}

.lisFooter2 {
  font-size: 25px;
  display: flex;
}

.pFooter {
  color: #000;
  font-family: "Poppins", sans-serif;
  font-size: 12px;
  width: 100%;
  text-align: center;
}
</style>
