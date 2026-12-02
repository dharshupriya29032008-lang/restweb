# Ex.07 Restaurant Website
## Date:02-12-2026

## AIM:
To develop a static Restaurant website to display the food items and services provided by them.

## DESIGN STEPS:

### Step 1:
Requirement collection.

### Step 2:
Creating the layout using HTML and CSS.

### Step 3:
Updating the sample content.

### Step 4:
Choose the appropriate style and color scheme.

### Step 5:
Validate the layout in various browsers.

### Step 6:
Validate the HTML code.

### Step 7:
Publish the website in the given URL.

## PROGRAM:
administration.html
```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Administration - Spice Garden</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

<header>
    <div class="logo">SPICE GARDEN</div>
    <nav>
        <a href="index.html">HOME</a>
        <a href="menu.html">MENU</a>
        <a href="administration.html">ADMINISTRATION</a>
        <a href="contact.html">CONTACT US</a>
    </nav>
</header>

<section class="admin-section">
    <h1>OUR ADMINISTRATION TEAM</h1>
    <p>Meet the people behind our success</p>

    <div class="admin-container">

        <div class="person">
            <img src="https://randomuser.me/api/portraits/men/32.jpg" alt="Arun Kumar">
            <h3>Arun Kumar</h3>
            <p>Managing Director</p>
        </div>

        <div class="person">
            <img src="https://randomuser.me/api/portraits/women/44.jpg" alt="Priya Sharma">
            <h3>Priya Sharma</h3>
            <p>Restaurant Manager</p>
        </div>

        <div class="person">
            <img src="https://randomuser.me/api/portraits/men/46.jpg" alt="Rahul Kumar">
            <h3>Rahul Kumar</h3>
            <p>Head Chef</p>
        </div>

        <div class="person">
            <img src="https://randomuser.me/api/portraits/women/68.jpg" alt="Anjali">
            <h3>Anjali</h3>
            <p>Assistant Manager</p>
        </div>

        <div class="person">
            <img src="https://randomuser.me/api/portraits/men/75.jpg" alt="Vikram">
            <h3>Vikram</h3>
            <p>Kitchen Supervisor</p>
        </div>

        <div class="person">
            <img src="https://randomuser.me/api/portraits/women/65.jpg" alt="Meena">
            <h3>Meena</h3>
            <p>Customer Relations Officer</p>
        </div>

    </div>
</section>

<footer>
    <p>© 2026 Spice Garden Restaurant | Designed by Priyadharshini S</p>
</footer>

</body>
</html>
```
contact.html
```

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Contact Us - Spice Garden</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

<header>
    <div class="logo">SPICE GARDEN</div>
    <nav>
        <a href="index.html">HOME</a>
        <a href="menu.html">MENU</a>
        <a href="administration.html">ADMINISTRATION</a>
        <a href="contact.html">CONTACT US</a>
    </nav>
</header>

<section class="contact-section">

    <h1>CONTACT US</h1>
    <p>We would love to hear from you!</p>

    <div class="contact-container">

        <div class="contact-box">
            <h3>Our Address</h3>
            <p>Spice Garden Restaurant</p>
            <p>Anna Nagar, Chennai, Tamil Nadu</p>
        </div>

        <div class="contact-box">
            <h3>Phone Number</h3>
            <p>+91 98765 43210</p>
        </div>

        <div class="contact-box">
            <h3>Email Address</h3>
            <p>spicegarden@gmail.com</p>
        </div>

        <div class="contact-box">
            <h3>Opening Hours</h3>
            <p>Monday - Sunday</p>
            <p>10:00 AM - 10:00 PM</p>
        </div>

    </div>

    <div class="message-box">
        <h2>Visit Us Today!</h2>
        <p>Enjoy delicious food and a wonderful dining experience with us.</p>
    </div>

</section>

<footer>
    <p>© 2026 Spice Garden Restaurant | Designed by Priyadharshini S</p>
</footer>

</body>
</html>
```
index.html
```

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Spice Garden Restaurant</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

    <header>
        <div class="logo">SPICE GARDEN</div>

        <nav>
            <a href="index.html">HOME</a>
            <a href="menu.html">MENU</a>
            <a href="administration.html">ADMINISTRATION</a>
            <a href="contact.html">CONTACT US</a>
        </nav>
    </header>

    <section class="banner">
        <div class="banner-content">
            <h1>Welcome to Spice Garden</h1>
            <p>Delicious Food, Wonderful Memories</p>
            <a href="menu.html" class="btn">EXPLORE OUR MENU</a>
        </div>
    </section>

    <section class="about">
        <h2>Welcome to Our Restaurant</h2>
        <p>
            Experience the authentic taste of delicious food
            prepared with fresh ingredients and traditional spices.
            We bring you the perfect combination of taste,
            quality and hospitality.
        </p>
    </section>

    <section class="special">
        <h2>Why Choose Us?</h2>

        <div class="features">
            <div class="feature">
                <h3>Fresh Ingredients</h3>
                <p>We use fresh and quality ingredients.</p>
            </div>

            <div class="feature">
                <h3>Best Taste</h3>
                <p>Enjoy delicious food prepared by our chefs.</p>
            </div>

            <div class="feature">
                <h3>Friendly Service</h3>
                <p>We make every dining experience special.</p>
            </div>
        </div>
    </section>

    <footer>
        <p>© 2026 Spice Garden Restaurant | Designed by Priyadharshini S</p>
    </footer>

</body>
</html>
```
menu.html
```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Our Menu - Spice Garden</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

<header>
    <div class="logo">SPICE GARDEN</div>
    <nav>
        <a href="index.html">HOME</a>
        <a href="menu.html">MENU</a>
        <a href="administration.html">ADMINISTRATION</a>
        <a href="contact.html">CONTACT US</a>
    </nav>
</header>

<section class="menu-section">
    <h1>OUR SPECIAL MENU</h1>
    <p>Discover the delicious taste of Spice Garden</p>

    <div class="menu-container">

        <div class="food">
            <h3>Chicken Biryani</h3>
            <p>Traditional spicy chicken biryani</p>
            <h4>₹220</h4>
        </div>

        <div class="food">
            <h3>Veg Biryani</h3>
            <p>Fresh vegetable flavoured rice</p>
            <h4>₹160</h4>
        </div>

        <div class="food">
            <h3>Paneer Butter Masala</h3>
            <p>Paneer cooked in creamy gravy</p>
            <h4>₹190</h4>
        </div>

        <div class="food">
            <h3>Masala Dosa</h3>
            <p>Crispy dosa with potato filling</p>
            <h4>₹90</h4>
        </div>

        <div class="food">
            <h3>Idli Sambar</h3>
            <p>Soft idli served with sambar</p>
            <h4>₹60</h4>
        </div>

        <div class="food">
            <h3>Chicken Fried Rice</h3>
            <p>Delicious rice with chicken</p>
            <h4>₹180</h4>
        </div>

        <div class="food">
            <h3>Veg Fried Rice</h3>
            <p>Rice mixed with fresh vegetables</p>
            <h4>₹140</h4>
        </div>

        <div class="food">
            <h3>Butter Naan</h3>
            <p>Soft naan with butter</p>
            <h4>₹50</h4>
        </div>

        <div class="food">
            <h3>Gobi Manchurian</h3>
            <p>Crispy cauliflower in spicy sauce</p>
            <h4>₹130</h4>
        </div>

        <div class="food">
            <h3>Chicken 65</h3>
            <p>Spicy and crispy chicken starter</p>
            <h4>₹180</h4>
        </div>

        <div class="food">
            <h3>Chocolate Brownie</h3>
            <p>Rich chocolate dessert</p>
            <h4>₹100</h4>
        </div>

        <div class="food">
            <h3>Fresh Lime Juice</h3>
            <p>Refreshing fresh lime drink</p>
            <h4>₹50</h4>
        </div>

    </div>
</section>

<footer>
    <p>© 2026 Spice Garden Restaurant | Designed by Priyadharshini S</p>
</footer>

</body>
</html>
```
style.css
```
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: Arial, sans-serif;
    background-color: #fff8ed;
    color: #39251c;
}

/* Header */
header {
    background-color: #39251c;
    color: white;
    padding: 22px 7%;
    display: flex;
    justify-content: space-between;
    align-items: center;
    flex-wrap: wrap;
}

.logo {
    font-size: 25px;
    font-weight: bold;
    color: #f4a340;
}

nav a {
    color: white;
    text-decoration: none;
    margin: 10px;
    font-size: 14px;
}

nav a:hover {
    color: #f4a340;
}

/* Banner */
.banner {
    height: 450px;
    background:
        linear-gradient(rgba(0,0,0,0.5), rgba(0,0,0,0.5)),
        url("https://images.unsplash.com/photo-1517248135467-4c7edcad34c4");
    background-size: cover;
    background-position: center;
    display: flex;
    align-items: center;
    justify-content: center;
    text-align: center;
    color: white;
}

.banner-content h1 {
    font-size: 45px;
    margin-bottom: 15px;
}

.banner-content p {
    font-size: 20px;
    margin-bottom: 25px;
}

.btn {
    background-color: #e88728;
    color: white;
    padding: 13px 25px;
    text-decoration: none;
    border-radius: 5px;
    display: inline-block;
}

.btn:hover {
    background-color: #bd6014;
}

/* About section */
.about {
    text-align: center;
    padding: 65px 10%;
}

.about h2,
.special h2 {
    color: #9b4d20;
    font-size: 30px;
    margin-bottom: 20px;
}

.about p {
    font-size: 17px;
    line-height: 1.8;
}

/* Features */
.special {
    text-align: center;
    padding: 45px 8%;
    background-color: #f3e2cc;
}

.features {
    display: flex;
    justify-content: center;
    gap: 25px;
    flex-wrap: wrap;
    margin-top: 30px;
}

.feature {
    background-color: white;
    padding: 30px;
    border-radius: 10px;
    width: 250px;
    box-shadow: 0 3px 10px rgba(0,0,0,0.1);
}

.feature h3 {
    color: #a64b20;
    margin-bottom: 15px;
}

.feature p {
    line-height: 1.6;
}

/* Footer */
footer {
    background-color: #39251c;
    color: white;
    text-align: center;
    padding: 22px;
}


/* Menu Page */

.menu-section {
    padding: 55px 7%;
    text-align: center;
    background-color: #fff8ed;
}

.menu-section h1 {
    color: #9b4d20;
    font-size: 35px;
    margin-bottom: 12px;
}

.menu-section > p {
    margin-bottom: 35px;
}

.menu-container {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 25px;
}

.food {
    background-color: white;
    padding: 30px 20px;
    border-radius: 10px;
    box-shadow: 0 3px 12px rgba(0,0,0,0.12);
    border-bottom: 4px solid #e88728;
}

.food h3 {
    color: #713b20;
    margin-bottom: 12px;
}

.food p {
    margin-bottom: 15px;
    line-height: 1.5;
}

.food h4 {
    color: #e88728;
    font-size: 20px;
}

@media (max-width: 700px) {
    .menu-container {
        grid-template-columns: repeat(2, 1fr);
    }
}

/* Administration Page */

.admin-section {
    padding: 55px 7%;
    text-align: center;
    background-color: #fff8ed;
}

.admin-section h1 {
    color: #9b4d20;
    font-size: 32px;
    margin-bottom: 15px;
}

.admin-section > p {
    margin-bottom: 35px;
}

.admin-container {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 30px;
}

.person {
    background: white;
    padding: 25px;
    border-radius: 10px;
    box-shadow: 0 3px 12px rgba(0,0,0,0.12);
}

.person img {
    width: 130px;
    height: 130px;
    border-radius: 50%;
    object-fit: cover;
    margin-bottom: 15px;
}

.person h3 {
    color: #713b20;
    margin-bottom: 8px;
}

.person p {
    color: #e88728;
}

@media (max-width: 700px) {
    .admin-container {
        grid-template-columns: repeat(2, 1fr);
    }
}

/* Contact Page */

.contact-section {
    padding: 60px 8%;
    text-align: center;
    background-color: #fff8ed;
    min-height: 600px;
}

.contact-section h1 {
    color: #9b4d20;
    font-size: 35px;
    margin-bottom: 15px;
}

.contact-section > p {
    margin-bottom: 35px;
}

.contact-container {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    gap: 25px;
}

.contact-box {
    background: white;
    padding: 30px;
    border-radius: 10px;
    box-shadow: 0 3px 12px rgba(0,0,0,0.12);
    border-left: 5px solid #e88728;
}

.contact-box h3 {
    color: #9b4d20;
    margin-bottom: 15px;
}

.contact-box p {
    line-height: 1.8;
}

.message-box {
    margin-top: 40px;
    padding: 30px;
    background-color: #f3e2cc;
    border-radius: 10px;
}

.message-box h2 {
    color: #9b4d20;
    margin-bottom: 15px;
}

@media (max-width: 600px) {
    .contact-container {
        grid-template-columns: 1fr;
    }
}
```
## OUTPUT:

<img width="1882" height="847" alt="Screenshot 2026-12-02 214756" src="https://github.com/user-attachments/assets/ed228139-c42b-4454-b895-b7eed322b9b9" />


## RESULT:
The program for designing software company website using HTML and CSS is completed successfully.
