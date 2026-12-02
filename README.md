# Ex.07 Restaurant Website
## Date:2/12/2026
## reg no : 26012370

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
```

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Royal Taste Restaurant</title>

    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Georgia', serif;
            scroll-behavior: smooth;
        }

        body {
            background-color: #fffaf3;
            color: #333;
        }

        /* Navigation */
        header {
            background: #251b16;
            color: white;
            padding: 20px 8%;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        header h1 {
            color: #d9a441;
            font-size: 28px;
        }

        nav a {
            color: white;
            text-decoration: none;
            margin-left: 25px;
            font-size: 16px;
        }

        nav a:hover {
            color: #d9a441;
        }

        /* Home Section */
        .hero {
            height: 85vh;
            background:
            linear-gradient(rgba(0,0,0,0.5), rgba(0,0,0,0.5)),
            url('https://images.unsplash.com/photo-1517248135467-4c7edcad34c4?auto=format&fit=crop&w=1600&q=80');
            background-size: cover;
            background-position: center;
            display: flex;
            justify-content: center;
            align-items: center;
            text-align: center;
            color: white;
        }

        .hero h2 {
            font-size: 55px;
            margin-bottom: 20px;
        }

        .hero p {
            font-size: 20px;
            margin-bottom: 30px;
        }

        .btn {
            background: #d9a441;
            color: #251b16;
            padding: 14px 30px;
            text-decoration: none;
            border-radius: 5px;
            font-weight: bold;
        }

        .btn:hover {
            background: white;
        }

        /* About Section */
        section {
            padding: 70px 10%;
            text-align: center;
        }

        section h2 {
            font-size: 35px;
            color: #8b5e2e;
            margin-bottom: 20px;
        }

        .about p {
            font-size: 18px;
            line-height: 1.8;
            max-width: 800px;
            margin: auto;
        }

        /* Menu Section */
        .menu {
            background: #f4eadc;
        }

        .menu-items {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
            gap: 25px;
            margin-top: 35px;
        }

        .food {
            background: white;
            border-radius: 12px;
            overflow: hidden;
            box-shadow: 0 4px 12px rgba(0,0,0,0.1);
            transition: 0.3s;
        }

        .food:hover {
            transform: translateY(-8px);
        }

        .food img {
            width: 100%;
            height: 180px;
            object-fit: cover;
        }

        .food h3 {
            margin: 15px;
            color: #51351e;
        }

        .food p {
            padding-bottom: 15px;
            color: #d19a35;
            font-size: 18px;
            font-weight: bold;
        }

        /* Contact Section */
        .contact p {
            font-size: 18px;
            margin: 12px;
        }

        /* Footer */
        footer {
            background: #251b16;
            color: white;
            text-align: center;
            padding: 25px;
        }

        footer span {
            color: #d9a441;
        }

        /* Mobile Responsive */
        @media (max-width: 700px) {
            header {
                flex-direction: column;
                gap: 15px;
            }

            nav a {
                margin: 8px;
                font-size: 14px;
            }

            .hero h2 {
                font-size: 36px;
            }

            .hero p {
                font-size: 16px;
            }
        }
    </style>
</head>

<body>

    <header>
        <h1>Royal Taste</h1>

        <nav>
            <a href="#home">Home</a>
            <a href="#about">About</a>
            <a href="#menu">Menu</a>
            <a href="#contact">Contact</a>
        </nav>
    </header>

    <div class="hero" id="home">
        <div>
            <h2>Welcome to Royal Taste</h2>
            <p>Experience the Art of Delicious Food</p>
            <a href="#menu" class="btn">Explore Menu</a>
        </div>
    </div>

    <section class="about" id="about">
        <h2>About Our Restaurant</h2>
        <p>
            Welcome to Royal Taste, where delicious food meets
            elegant dining. We serve freshly prepared dishes
            made with quality ingredients and passion.
            Enjoy unforgettable flavours and wonderful moments
            with your family and friends.
        </p>
    </section>

    <section class="menu" id="menu">
        <h2>Our Special Menu</h2>

        <div class="menu-items">

            <div class="food">
                <img src="https://images.unsplash.com/photo-1568901346375-23c9450c58cd?w=600" alt="Burger">
                <h3>Classic Burger</h3>
                <p>₹199</p>
            </div>

            <div class="food">
                <img src="https://images.unsplash.com/photo-1579584425555-c3ce17fd4351?w=600" alt="Sushi">
                <h3>Fresh Sushi</h3>
                <p>₹299</p>
            </div>

            <div class="food">
                <img src="https://images.unsplash.com/photo-1473093295043-cdd812d0e601?w=600" alt="Pasta">
                <h3>Italian Pasta</h3>
                <p>₹249</p>
            </div>

            <div class="food">
                <img src="https://images.unsplash.com/photo-1565299624946-b28f40a0ae38?w=600" alt="Pizza">
                <h3>Special Pizza</h3>
                <p>₹349</p>
            </div>

        </div>
    </section>

    <section class="contact" id="contact">
        <h2>Contact Us</h2>
        <p>📍 Location: Thanjavur, Tamil Nadu</p>
        <p>📞 Phone: +91 98765 43210</p>
        <p>✉ Email: royaltaste@gmail.com</p>
        <p>Opening Hours: 10:00 AM – 10:00 PM</p>
    </section>

    <footer>
        <p>© 2026 <span>Royal Taste Restaurant</span>. All Rights Reserved.</p>
    </footer>

</body>
</html>
```

## OUTPUT:

![alt text](<Screenshot 2026-12-02 175518.png>)
![alt text](<Screenshot 2026-12-02 175529.png>)


## RESULT:
The program for designing software company website using HTML and CSS is completed successfully.
