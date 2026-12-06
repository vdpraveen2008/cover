# Ex.06 Book Front Cover Page Design
## Date: 06/12/2026

## AIM:
To design a book front cover page using HTML and CSS.

## DESIGN STEPS:

### Step 1:
Create a Django Admin project.

### Step 2:
Create an app in the Django interface.

### Step 3:
Create a folder named 'static' in the app folder.

### Step 4:
Create a new HTML file in the static folder.

### Step 5:
Write the HTML code with relevant CSS properties.

### Step 6:
Choose the appropriate style and color scheme.

### Step 7:
Insert the images in their appropriate places.

### Step 8:
Publish the website in the LocalHost.

## PROGRAM:
~~~
<!DOCTYPE html>
<html>
<head>
<title>Stylish Book Cover</title>

<style>
* {
    box-sizing: border-box;
}

body {
    margin: 0;
    height: 100vh;
    display: flex;
    justify-content: center;
    align-items: center;
    background: #11111b;
    font-family: Arial, sans-serif;
}

.book {
    display: flex;
    width: 350px;
    height: 470px;
    transform: perspective(1000px) rotateY(-10deg);
    box-shadow: 20px 20px 40px #000;
}

.cover {
    width: 290px;
    padding: 25px;
    text-align: center;
    color: white;
    background: linear-gradient(145deg, #17172f, #43245e, #101020);
    border: 1px solid #a855f7;
    position: relative;
    overflow: hidden;
}

.cover::before {
    content: "";
    position: absolute;
    width: 220px;
    height: 220px;
    background: #a855f7;
    filter: blur(100px);
    opacity: 0.4;
    top: 150px;
    left: 30px;
}

.top {
    font-size: 11px;
    letter-spacing: 5px;
    color: #d8b4fe;
    margin-top: 15px;
}

h1 {
    font-size: 34px;
    letter-spacing: 3px;
    margin: 20px 0 5px;
    position: relative;
}

.subtitle {
    font-size: 11px;
    letter-spacing: 3px;
    color: #d8b4fe;
}

img {
    width: 115px;
    height: 135px;
    object-fit: cover;
    position: absolute;
    right: 15px;
    bottom: 55px;
    border: 3px solid #c084fc;
    border-radius: 10px;
    box-shadow: 0 0 20px #a855f7;
}

.author {
    position: absolute;
    bottom: 25px;
    left: 20px;
    font-size: 15px;
    font-weight: bold;
    letter-spacing: 2px;
}

.footer {
    position: absolute;
    top: 180px;
    left: 0;
    width: 100%;
    text-align: center;
    font-size: 10px;
    letter-spacing: 2px;
    color: #c084fc;
}

.spine {
    width: 60px;
    background: linear-gradient(90deg, #211332, #7041a0);
    writing-mode: vertical-rl;
    text-align: center;
    color: white;
    padding: 15px;
    letter-spacing: 4px;
    font-size: 14px;
    border-left: 2px solid #c084fc;
}
</style>
</head>

<body>

<div class="book">

    <div class="cover">

        <div class="top">SPECIAL EDITION</div>

        <h1>MY WORLD</h1>

        <div class="subtitle">
            BEYOND THE LIMITS
        </div>

        <div class="footer">
            DREAM BIG & LIVE FREE
        </div>

        <img src="WhatsApp Image 2026-12-06 at 2.55.19 PM.jpeg" alt="My Photo">

        <div class="author">
            PRAVEEN V D
        </div>

    </div>

    <div class="spine">
        MY WORLD
    </div>

</div>

</body>
</html>
~~~

## OUTPUT:
![alt text](<praveen/Screenshot 2026-12-06 150713.png>)

## RESULT:
The program for designing book front cover page using HTML and CSS is completed successfully.
