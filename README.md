# Ex.06 Book Front Cover Page Design
## Date:18/12/2026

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
```
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Book Cover Template</title>
  <!-- Google Fonts for classic serif and clean sans-serif pairing -->
  <link href="https://fonts.googleapis.com/css2?family=Cinzel:wght@600;800&family=Montserrat:wght@300;500&display=swap" rel="stylesheet">
  <style>
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      background-color: #1a1a1d;
      display: flex;
      justify-content: center;
      align-items: center;
      min-height: 100vh;
      font-family: 'Montserrat', sans-serif;
    }

    /* Standard 6x9 Book Ratio (400px x 600px on screen) */
    .book-cover {
      width: 400px;
      height: 600px;
      background: linear-gradient(135deg, #0f2027 0%, #203a43 50%, #2c5364 100%);
      color: #f4f1ea;
      position: relative;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      padding: 45px 35px;
      box-shadow: 
        -12px 0 20px rgba(0, 0, 0, 0.5), /* Spine shadow */
        0 20px 50px rgba(0, 0, 0, 0.7);  /* Drop shadow */
      overflow: hidden;
      border-radius: 2px 6px 6px 2px;
    }

    /* Subtle Spine Crease Effect */
    .book-cover::before {
      content: "";
      position: absolute;
      top: 0;
      left: 14px;
      width: 2px;
      height: 100%;
      background: rgba(255, 255, 255, 0.08);
      box-shadow: -2px 0 4px rgba(0, 0, 0, 0.4);
    }

    /* Decorative Inner Border */
    .inner-frame {
      position: absolute;
      top: 18px;
      left: 24px;
      right: 18px;
      bottom: 18px;
      border: 1px solid rgba(212, 175, 55, 0.35);
      pointer-events: none;
    }

    /* Top Tagline */
    .tagline {
      text-align: center;
      font-size: 0.7rem;
      letter-spacing: 3px;
      text-transform: uppercase;
      color: #d4af37; /* Gold accent */
      font-weight: 500;
    }

    /* Title Section */
    .title-group {
      text-align: center;
      z-index: 1;
    }

    .title {
      font-family: 'Cinzel', serif;
      font-size: 2.6rem;
      font-weight: 800;
      line-height: 1.15;
      letter-spacing: 2px;
      text-transform: uppercase;
      margin-bottom: 15px;
      text-shadow: 0 4px 10px rgba(0, 0, 0, 0.4);
    }

    .divider {
      width: 60px;
      height: 2px;
      background-color: #d4af37;
      margin: 0 auto 15px auto;
    }

    .subtitle {
      font-size: 0.85rem;
      font-weight: 300;
      letter-spacing: 1.5px;
      color: #cfd8dc;
      line-height: 1.5;
    }

    /* Center Geometric Graphic */
    .artwork {
      width: 110px;
      height: 110px;
      margin: 0 auto;
      border: 2px solid #d4af37;
      transform: rotate(45deg);
      display: flex;
      justify-content: center;
      align-items: center;
      position: relative;
    }

    .artwork::after {
      content: "";
      width: 75px;
      height: 75px;
      border: 1px solid rgba(244, 241, 234, 0.4);
    }

    /* Author Section */
    .author-group {
      text-align: center;
      z-index: 1;
    }

    .author-prefix {
      font-size: 0.65rem;
      letter-spacing: 2px;
      text-transform: uppercase;
      color: #90a4ae;
      margin-bottom: 4px;
    }

    .author-name {
      font-family: 'Cinzel', serif;
      font-size: 1.2rem;
      letter-spacing: 3px;
      text-transform: uppercase;
      color: #f4f1ea;
    }
  </style>
</head>
<body>

  <div class="book-cover">
    <div class="inner-frame"></div>

    <div class="tagline">International Bestseller</div>

    <div class="title-group">
      <h1 class="title">The Silent Horizon</h1>
      <div class="divider"></div>
      <p class="subtitle">A Journey Beyond the Edge of Time</p>
    </div>

    <div class="artwork"></div>

    <div class="author-group">
      <p class="author-prefix">Written By</p>
      <p class="author-name">A. R. Sterling</p>
    </div>
  </div>

</body>
</html>

```

## OUTPUT:
<img width="707" height="902" alt="WhatsApp Image 2026-12-21 at 10 25 46 AM" src="https://github.com/user-attachments/assets/a9c7f7b1-feeb-47c4-b689-c1733d81024b" />



## RESULT:
The program for designing book front cover page using HTML and CSS is completed successfully.
