# Ex08 Event Registration Web Application
## Date:21/12/2026


## AIM:
To design, develop and deploy a web application for event registration using Figma UI tool.

## UI DESIGN TOOL:
Figma

## DESIGN STEPS:

### Step 1:
Use frames to represent screens or sections.

### Step 2:
Add column grids for consistent spacing and alignment.

### Step 3:
Insert shapes, text, buttons, and icons.

### Step 4:
Use Auto Layout for flexible, responsive design.

### Step 5:
Define color, text, and effect styles globally for consistency.

### Step 6:
Name layers logically and group related elements.

### Step 6:
Link frames to show navigation or interactions.

### Step 7:
Select the specific frame while generating code using Anima plugin.

## CODE:
```
page2.html
<html>
<head>
    <title>Food Category</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <div class="header">
        <h2>SAVEETHA ENGINEERING COLLEGE</h2>
        <h3>SECTION 1216</h3>
    </div>

    <h3 class="heading">FOOD CATEGORY</h3>

    <div class="categories">
        <a href="welcome.html">IDLY</a>
        <a href="welcome.html">DOSA</a>
        <a href="welcome.html">PONGAL</a>
        <a href="welcome.html">POORI</a>
    </div>
</body>
</html>

page 3.html
<html>
<head>
    <title>Welcome</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <div class="header">
        <h2>SAVEETHA ENGINEERING COLLEGE</h2>
        <h3>SECTION 1216</h3>
    </div>

    <h2 class="welcome">WELCOME</h2>

    <form action="thankyou.html">
        <div class="login">
            <label>USERNAME</label>
            <input type="text" placeholder="ENTER USERNAME">

            <label>PASSWORD</label>
            <input type="password" placeholder="ENTER PASSWORD">
        </div>

        <button type="submit">LOGIN</button>
    </form>
</body>
</html>

page4.html

<html>
<head>
    <title>Thank You</title>
    <link rel="stylesheet" href="style.css">
</head>
<body class="lastpage">

    <h2>THANK YOU</h2>

    <a href="food.html">ORDER AGAIN...</a>

</body>
</html>

style.css
body {
    background-color: #f3d5eb;
    font-family: Georgia, serif;
    text-align: center;
    margin: 20px;
}

.header {
    display: flex;
    justify-content: space-around;
    align-items: center;
    background-color: #eac6e5;
    padding: 10px;
    color: #34305a;
}

.heading {
    margin-top: 45px;
}

.categories {
    margin-top: 30px;
}

.categories a {
    display: block;
    background-color: #e1f0d5;
    width: 120px;
    padding: 10px;
    margin: 8px auto;
    text-decoration: none;
    color: black;
}

.welcome {
    margin-top: 35px;
}

.login {
    margin: 25px;
}

.login label {
    font-size: 13px;
    margin: 10px;
}

.login input {
    background-color: #e1f0d5;
    border: none;
    padding: 10px;
    margin: 10px;
}

.lastpage {
    background-color: #c36acb;
    color: white;
    padding-top: 100px;
}

.lastpage a {
    display: block;
    color: white;
    text-decoration: none;
    margin-top: 100px;
}

```

## OUTPUT:
![alt text](<Screenshot (40).png>)

## RESULT:
The program to design, develop and deploy a web application for event registration using Figma UI tool is completed successfully.
