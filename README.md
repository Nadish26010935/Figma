# Ex09 Event Registration Web Application
## Date:18/12/2026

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
HTML:
```
    <!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="iphone" ><img class="nigga" src="img/nigga-1.png" />
<div class="rectangle" ></div>
<div class="div" ></div>
<div class="text-wrapper" >LOGIN</div>
<div class="text-wrapper-2" >REGISTER</div></div>
</body>
</html>


    <!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="iphone" ><img class="nigga" src="img/nigga-1.png" />
<div class="rectangle" ></div>
<div class="div" ></div>
<div class="rectangle-2" ></div>
<div class="rectangle-3" ></div>
<div class="rectangle-4" ></div>
<div class="text-wrapper" >CRICKET</div>
<div class="text-wrapper-2" >FOOTBALL</div>
<div class="text-wrapper-3" >RELAY 400</div>
<div class="text-wrapper-4" >100M RUN</div>
<div class="text-wrapper-5" >VOLLEYBALL</div></div>
</body>
</html>


    <!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="iphone" ><img class="nigga" src="img/nigga-1.png" />
<div class="rectangle" ></div>
<div class="div" ></div>
<div class="rectangle-2" ></div>
<div class="rectangle-3" ></div>
<div class="text-wrapper" >NAME</div>
<div class="text-wrapper-2" >REG.NO</div>
<div class="text-wrapper-3" >BLOOD</div>
<div class="text-wrapper-4" >PHONE</div>
<div class="text-wrapper-5" >ENTER YOUR NAME</div>
<div class="text-wrapper-6" >ENTER YOUR REG.NO</div>
<div class="text-wrapper-7" >ENTER YOUR BLOOD GROUP</div>
<div class="text-wrapper-8" >ENTER YOUR PHONE NUMBER</div></div>
</body>
</html>

<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Registration Complete</title>
  <link rel="stylesheet" href="globals.css" />
  <link rel="stylesheet" href="style.css" />
</head>
<body>
  <div class="iphone">
    <img class="confirmation-icon" src="img/confirmation-1.png" alt="Registration confirmation illustration" />
    
    <div class="thanks-for-register">
      THANKS FOR <br /> REGISTERING
    </div>
    
    <a href="index.html" class="return-button">
      <div class="rectangle"></div>
      <div class="text-wrapper">RETURN TO HOME</div>
    </a>
  </div>
</body>
</html>

```

CSS:
```
@import url("https://cdnjs.cloudflare.com/ajax/libs/meyer-reset/2.0/reset.min.css");
* {
 -webkit-font-smoothing: antialiased;
 box-sizing: border-box;
}
html,
body {
 margin: 0px;
 min-height: 100%;
}
/* a blue color as a generic focus style */
button:focus-visible {
 outline: 2px solid #4a90e2 !important;
 outline: -webkit-focus-ring-color auto 5px !important;
}
a {
 text-decoration: none;
}
/* @FONTWARNING[{"type": "restricted", "family": "Inter-Regular", "weight": "400", "style": "normal", "allowsCrossO
@font-face {
 font-family: "Inter-Regular";
 sr

 .iphone {
                background-color: #ffffff;
                width: 100%;
                min-width: 393px;
                min-height: 852px;
                position: relative;
}
.iphone .nigga {
 position: absolute
;
 top:
0
;
 left:
0
;
 width: 393px
;
 height: 852px
;
 aspect-ratio: 0.67
;
 object-fit: cover
;
}
.iphone .rectangle {
 top: 323px
;
 position: absolute
;
 left: 36px
;
 width: 321px
;
 height: 75px
;
 background-color: #d9d9d9
;
 border:
1px solid
;
 border-color: #000000
;
 box-shadow:
0px
4px
4px #00000040
;
}
.iphone .div {
 top: 533px
;
 position: absolute
;
 left: 36px
;
 width: 321px
;
 height: 75px
;
 background-color: #d9d9d9
;
 border:
1px solid
;
 border-color: #000000
;
 box-shadow:
0px
4px
4px #00000040
;
}
.iphone .text-wrapper {
 position: absolute
;
 top: 332px
;
 left: 116px
;
 width: 273px
;
 font-family:
"Inter-Regular
", Helvetica
;

```
## OUTPUT:



## RESULT:
The program to design, develop and deploy a web application for event registration using Figma UI tool is completed successfully.
