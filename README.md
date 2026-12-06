# Ex07 Smiley Drawing using HTML5 Canvas
## Date:
## AIM:
To design a web application to draw a smiley face using HTML5 Canvas and JavaScript.
## DESIGN STEPS:
### Step 1:
Create an HTML5 web page with a Canvas element for drawing the smiley face.

### Step 2:
Set the width and height of the Canvas and define its drawing area.

### Step 3:
Use JavaScript to obtain the Canvas context and draw the circular face using the arc() method.

### Step 4:
Use different colors and drawing methods to create the face, eyes, nose and smiling mouth.

### Step 5:
Use CSS to create an attractive webpage and properly align the Canvas.

### Step 6:
Validate the HTML and CSS code and execute the web application in Localhost.

## PROGRAM
```
<!DOCTYPE html>
<html>
<head>
    <title>JS Drawing</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

    <h2>JavaScript Drawing Application</h2>

    <label>Shape:</label>

    <select id="shape">
        <option value="freehand">Freehand</option>
        <option value="line">Line</option>
        <option value="rectangle">Rectangle</option>
        <option value="circle">Circle</option>
    </select>

    <button id="clear">Clear</button>

    <br><br>

    <canvas id="canvas" width="600" height="400"></canvas>

    <script src="script.js"></script>

</body>
</html>

```
```
body {
    text-align: center;
    font-family: Arial;
}

h2 {
    color: black;
}

canvas {
    border: 1px solid black;
    cursor: crosshair;
}

```
```
const canvas = document.getElementById("canvas");
const ctx = canvas.getContext("2d");

const shape = document.getElementById("shape");
const clear = document.getElementById("clear");

let drawing = false;
let startX, startY;
let snapshot;

canvas.addEventListener("mousedown", function(e) {
    drawing = true;
    startX = e.offsetX;
    startY = e.offsetY;

    snapshot = ctx.getImageData(
        0, 0, canvas.width, canvas.height
    );
});

canvas.addEventListener("mousemove", function(e) {
    if (!drawing) return;

    const x = e.offsetX;
    const y = e.offsetY;

    if (shape.value === "freehand") {
        ctx.beginPath();
        ctx.moveTo(startX, startY);
        ctx.lineTo(x, y);
        ctx.stroke();
        startX = x;
        startY = y;
    }

    else {
        ctx.putImageData(snapshot, 0, 0);

        ctx.beginPath();

        if (shape.value === "line") {
            ctx.moveTo(startX, startY);
            ctx.lineTo(x, y);
            ctx.stroke();
        }

        else if (shape.value === "rectangle") {
            ctx.strokeRect(
                startX, startY,
                x - startX, y - startY
            );
        }

        else if (shape.value === "circle") {
            let radius = Math.sqrt(
                (x - startX) ** 2 +
                (y - startY) ** 2
            );

            ctx.arc(
                startX, startY,
                radius, 0, 2 * Math.PI
            );
            ctx.stroke();
        }
    }
});

canvas.addEventListener("mouseup", function() {
    drawing = false;
});

canvas.addEventListener("mouseleave", function() {
    drawing = false;
});

clear.addEventListener("click", function() {
    ctx.clearRect(
        0, 0, canvas.width, canvas.height
    );
});

```


## OUTPUT

![alt text](<Screenshot 2026-12-06 111028.png>)

## RESULT
Thus the program for creating Smiley using HTML5 Canvas graphics is successfully executed.
