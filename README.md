<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>219 Grounds Coffee</title>
  <link rel="stylesheet" href="style.css">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
</head>
<body>

<header>
  <h1>219 Grounds</h1>
  <p>Modern coffee • Crafted daily</p>
</header>

<section class="menu">

  <h2>Coffee</h2>
  <ul>
    <li>Drip Coffee <span>$4 / $5</span></li>
    <li>Cold Brew <span>$4 / $5</span></li>
    <li>Macchiato <span>$4 / $5.5</span></li>
    <li>Cappuccino <span>$4.5 / $5</span></li>
    <li>Espresso Shot <span>$3.5</span></li>
    <li>Double Espresso <span>$4.5</span></li>
    <li>Extra Shot <span>$1</span></li>
    <li>Affogato <span>$7</span></li>
  </ul>

  <h2>219 House Specials</h2>
  <ul>
    <li>Spanish Latte <span>$5.5 / $6</span></li>
    <li>Midnight Chai <span>$5.5 / $6</span></li>
    <li>Caramelo Cloud <span>$5.5 / $6</span></li>
    <li>Lavender Matcha Bloom <span>$5.75 / $6.5</span></li>
    <li>Golden Nectar Latte <span>$5.5 / $6</span></li>
    <li>Electric Strawberry <span>$6</span></li>
  </ul>

  <h2>Not Coffee</h2>
  <ul>
    <li>Golden Ginger <span>$2.5</span></li>
    <li>Vitality Fusion <span>$2.5</span></li>
    <li>Luminous Chamomile <span>$2.5</span></li>
    <li>Immunity Booster <span>$2.5</span></li>
    <li>Chai Latte <span>$5.5 / $6</span></li>
    <li>Hot Cocoa <span>$4 / $4.5</span></li>
  </ul>

</section>

<footer>
  <p>219 Grounds • Hammond, IN</p>
  <p>219-803-9107</p>
</footer>

</body>
</html>

body {
  margin: 0;
  font-family: Arial, Helvetica, sans-serif;
  background: #f7f5f2;
  color: #222;
}

header {
  text-align: center;
  padding: 40px 20px;
  background: #1e1e1e;
  color: #f7f5f2;
}

header h1 {
  font-size: 3rem;
  margin: 0;
}

.menu {
  max-width: 800px;
  margin: auto;
  padding: 30px 20px;
}

.menu h2 {
  border-bottom: 2px solid #ddd;
  padding-bottom: 5px;
  margin-top: 40px;
}

.menu ul {
  list-style: none;
  padding: 0;
}

.menu li {
  display: flex;
  justify-content: space-between;
  padding: 8px 0;
  border-bottom: 1px solid #eee;
}

footer {
  text-align: center;
  padding: 20px;
  background: #eee;
  font-size: 0.9rem;
}

<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>219 Grounds Coffee</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <link rel="stylesheet" href="style.css">
</head>
<body>

<header class="hero">
  <div class="hero-content">
    <h1>219 Grounds</h1>
    <p>Modern coffee • Crafted daily</p>
    <a href="#menu" class="btn">View Menu</a>
  </div>
</header>

<main id="menu" class="menu">

  <section>
    <h2>Coffee</h2>
    <ul>
      <li><span>Drip Coffee</span><span>$4 / $5</span></li>
      <li><span>Cold Brew</span><span>$4 / $5</span></li>
      <li><span>Macchiato</span><span>$4 / $5.5</span></li>
      <li><span>Cappuccino</span><span>$4.5 / $5</span></li>
      <li><span>Espresso Shot</span><span>$3.5</span></li>
      <li><span>Double Espresso</span><span>$4.5</span></li>
      <li><span>Extra Shot</span><span>$1</span></li>
      <li><span>Affogato</span><span>$7</span></li>
    </ul>
  </section>

  <section>
    <h2>219 House Specials</h2>
    <ul>
      <li><span>Spanish Latte</span><span>$5.5 / $6</span></li>
      <li><span>Midnight Chai</span><span>$5.5 / $6</span></li>
      <li><span>Caramelo Cloud</span><span>$5.5 / $6</span></li>
      <li><span>Lavender Matcha Bloom</span><span>$5.75 / $6.5</span></li>
      <li><span>Golden Nectar Latte</span><span>$5.5 / $6</span></li>
      <li><span>Electric Strawberry</span><span>$6</span></li>
    </ul>
  </section>

  <section>
    <h2>Not Coffee</h2>
    <ul>
      <li><span>Golden Ginger</span><span>$2.5</span></li>
      <li><span>Vitality Fusion</span><span>$2.5</span></li>
      <li><span>Luminous Chamomile</span><span>$2.5</span></li>
      <li><span>Immunity Booster</span><span>$2.5</span></li>
      <li><span>Chai Latte</span><span>$5.5 / $6</span></li>
      <li><span>Hot Cocoa</span><span>$4 / $4.5</span></li>
    </ul>
  </section>

  <section>
    <h2>Good Eats</h2>
    <ul>
      <li><span>Turkey Panini</span><span>$8</span></li>
      <li><span>Ham Panini</span><span>$8</span></li>
      <li><span>Veggie Panini</span><span>$7</span></li>
    </ul>
  </section>

  <section>
    <h2>Pastries</h2>
    <ul>
      <li><span>Churro</span><span>$1.5</span></li>
      <li><span>Croissant</span><span>$2</span></li>
      <li><span>Specialty Croissant</span><span>$3</span></li>
      <li><span>Blueberry Muffin</span><span>$2.5</span></li>
    </ul>
  </section>

  <section>
    <h2>Desserts</h2>
    <ul>
      <li><span>Blueberry Nutella Crepe</span><span>$7.5</span></li>
      <li><span>Banana Nutella Crepe</span><span>$7.5</span></li>
      <li><span>Strawberry Nutella Crepe</span><span>$8</span></li>
    </ul>
  </section>

  <section>
    <h2>Ice Cream</h2>
    <ul>
      <li><span>Milk Based (1 scoop / 2 scoops)</span><span>$4.5 / $6.5</span></li>
      <li><span>Water Based</span><span>$4 / $6</span></li>
    </ul>
  </section>

  <section>
    <h2>Popsicles</h2>
    <ul>
      <li><span>Milk Based</span><span>$4</span></li>
      <li><span>Water Based</span><span>$3.5</span></li>
    </ul>
  </section>

</main>

<footer>
  <p>219 Grounds • Hammond, IN</p>
  <p>219-803-9107</p>
</footer>

</body>
</html>

* {
  box-sizing: border-box;
}

body {
  margin: 0;
  font-family: "Helvetica Neue", Arial, sans-serif;
  background: #f6f4f1;
  color: #222;
}

.hero {
  height: 70vh;
  background: linear-gradient(rgba(0,0,0,.6), rgba(0,0,0,.6)),
              url("coffee.jpg") center / cover no-repeat;
  display: flex;
  align-items: center;
  justify-content: center;
}

.hero-content {
  text-align: center;
  color: #fff;
}

.hero h1 {
  font-size: 3.5rem;
  margin-bottom: 10px;
}

.btn {
  display: inline-block;
  margin-top: 20px;
  padding: 12px 30px;
  background: #c7a17a;
  color: #000;
  text-decoration: none;
  font-weight: bold;
}

.menu {
  max-width: 900px;
  margin: auto;
  padding: 40px 20px;
}

.menu section {
  margin-bottom: 50px;
}

.menu h2 {
  border-bottom: 2px solid #ddd;
  padding-bottom: 8px;
  margin-bottom: 15px;
}

.menu ul {
  list-style: none;
  padding: 0;
}

.menu li {
  display: flex;
  justify-content: space-between;
  padding: 10px 0;
  border-bottom: 1px solid #eee;
}

footer {
  text-align: center;
  padding: 25px;
  background: #1e1e1e;
  color: #fff;
}

<header class="hero">
  <nav class="nav">
    <img src="logo.png" alt="219 Grounds Logo" class="logo">
  </nav>

  <div class="hero-content">
    <h1>219 Grounds</h1>
    <p>Modern coffee • Crafted daily</p>
    <a href="#menu" class="btn">View Menu</a>
  </div>
</header>

<section class="about">
  <h2>Welcome to 219 Grounds</h2>
  <p>
    A modern coffee spot in Hammond, Indiana serving handcrafted drinks,
    house specials, and fresh eats in a clean, welcoming space.
  </p>
</section>

<section class="gallery">
  <img src="gallery1.jpg" alt="Coffee drink">
  <img src="gallery2.jpg" alt="Latte art">
  <img src="gallery3.jpg" alt="Pastries">
</section>

.nav {
  position: absolute;
  top: 20px;
  left: 20px;
}

.logo {
  width: 90px;
}

.about {
  text-align: center;
  padding: 60px 20px;
  max-width: 700px;
  margin: auto;
}

.gallery {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 15px;
  padding: 20px;
}

hero.jpg
gallery1.jpg
gallery2.jpg
gallery3.jpg
logo.png

html {
  scroll-behavior: smooth;
}

body {
  animation: fadeIn 0.8s ease-in;
}

@keyframes fadeIn {
  from {
    opacity: 0;
  }
  to {
    opacity: 1;
  }
}

.btn {
  display: inline-block;
  margin-top: 20px;
  padding: 12px 30px;
  background: #c7a17a;
  color: #000;
  text-decoration: none;
  font-weight: bold;
  transition: transform 0.2s ease, box-shadow 0.2s ease;
}

.btn:hover {
  transform: translateY(-3px);
  box-shadow: 0 8px 20px rgba(0,0,0,0.25);
}

.menu li {
  transition: background 0.2s ease, padding-left 0.2s ease;
}

.menu li:hover {
  background: rgba(0,0,0,0.03);
  padding-left: 10px;
}

.gallery img {
  width: 100%;
  height: 280px;
  object-fit: cover;
  border-radius: 6px;
  transition: transform 0.3s ease;
}

.gallery img:hover {
  transform: scale(1.05);
}

.menu section,
.about,
.gallery {
  animation: slideUp 0.8s ease forwards;
}

@keyframes slideUp {
  from {
    opacity: 0;
    transform: translateY(40px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}
.gallery img {
  width: 100%;
  height: 280px;
  object-fit: cover;
  border-radius: 6px;
}




index.html
style.css
logo.png
hero.jpg
gallery1.jpg
gallery2.jpg
gallery3.jpg
