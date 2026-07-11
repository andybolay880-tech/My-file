# My-file<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Gabby's Bakery</title>

<style>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family:Arial, sans-serif;
}

body{
    background:#fff8f3;
    color:#333;
}

header{
    background:#a45a32;
    color:white;
    text-align:center;
    padding:30px;
}

header img{
    width:180px;
    margin-bottom:15px;
}

header h1{
    font-size:48px;
}

header p{
    font-size:20px;
    margin:10px 0;
}

.button{
    display:inline-block;
    margin:10px;
    padding:12px 25px;
    background:#fff;
    color:#a45a32;
    text-decoration:none;
    border-radius:6px;
    font-weight:bold;
}

section{
    padding:50px 10%;
}

h2{
    color:#a45a32;
    margin-bottom:20px;
}

.hero img,
.gallery img{
    width:100%;
    border-radius:10px;
}

.menu{
    display:grid;
    grid-template-columns:repeat(auto-fit,minmax(220px,1fr));
    gap:20px;
}

.item{
    background:white;
    padding:20px;
    border-radius:10px;
    box-shadow:0 2px 8px rgba(0,0,0,.1);
}

.gallery{
    display:grid;
    grid-template-columns:repeat(auto-fit,minmax(220px,1fr));
    gap:20px;
}

.gallery img{
    height:220px;
    object-fit:cover;
}

form{
    display:flex;
    flex-direction:column;
}

input, textarea{
    padding:12px;
    margin:10px 0;
}

button{
    padding:12px;
    background:#a45a32;
    color:white;
    border:none;
    cursor:pointer;
}

footer{
    background:#a45a32;
    color:white;
    text-align:center;
    padding:20px;
}
</style>

</head>

<body>

<header>

<img src="logo.png" alt="Gabby's Bakery Logo">

<h1>Gabby's Bakery</h1>

<p>Fresh Baked Treats Made Daily</p>

<a href="#order" class="button">Order Now</a>

<a href="#contact" class="button">Contact Us</a>

</header>

<section class="hero">

<h2>Welcome</h2>

<img src="https://images.unsplash.com/photo-1517433670267-08bbd4be890f?w=1200" alt="Fresh baked goods">

<p>
Welcome to Gabby's Bakery! We bake fresh cakes, cookies,
cupcakes, breads, and pastries every day with love.
</p>

</section>

<section>

<h2>Menu</h2>

<div class="menu">

<div class="item">
<h3>Chocolate Cake</h3>
<p>$25</p>
</div>

<div class="item">
<h3>Dozen Cookies</h3>
<p>$15</p>
</div>

<div class="item">
<h3>Cupcakes</h3>
<p>$3 Each</p>
</div>

<div class="item">
<h3>Bread & Pastries</h3>
<p>Contact for Pricing</p>
</div>

</div>

</section>

<section>

<h2>About Us</h2>

<p>
Gabby's Bakery was started with a passion for homemade baking and
bringing smiles to every customer. We specialize in handcrafted
cakes, cookies, cupcakes, breads, and pastries made with fresh,
quality ingredients. Every order is baked with care and attention
to detail.
</p>

</section>

<section>

<h2>Gallery</h2>

<div class="gallery">

<img src="https://images.unsplash.com/photo-1578985545062-69928b1d9587" alt="Cake">

<img src="https://images.unsplash.com/photo-1509440159596-0249088772ff" alt="Bread">

<img src="https://images.unsplash.com/photo-1519864600265-abb23847ef2c" alt="Cupcakes">

<img src="https://images.unsplash.com/photo-1486427944299-d1955d23e34d" alt="Pastries">

</div>

</section>

<section id="contact">

<h2>Contact Us</h2>

<p><strong>Phone:</strong> (555) 123-4567</p>

<p><strong>Email:</strong> info@gabbysbakery.com</p>

<p><strong>Address:</strong> 123 Main Street, Your City, ST 00000</p>

<p><strong>Hours:</strong> Mon-Sat: 8:00 AM - 6:00 PM</p>

<p><strong>Facebook:</strong> @GabbysBakery</p>

<p><strong>Instagram:</strong> @GabbysBakery</p>

</section>

<section id="order">

<h2>Place an Order</h2>

<form>

<input type="text" placeholder="Your Name" required>

<input type="text" placeholder="What would you like to order?" required>

<input type="date" required>

<textarea placeholder="Special Requests"></textarea>

<button type="submit">Submit Order</button>

</form>

</section>

<footer>

<p>© 2025 Gabby's Bakery | Fresh & Ready</p>

</footer>

</body>
</html>
