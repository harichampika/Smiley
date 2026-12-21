# Ex07 Smiley Drawing using HTML5 Canvas
## Date:19.11.2026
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
    <title>Smiley Face</title>

    <style>
        body {
            text-align: center;
            background-color: lightblue;
        }
    </style>
</head>

<body>

    <canvas id="myCanvas" width="300" height="300"></canvas>

    <script>
        var canvas = document.getElementById("myCanvas");
        var ctx = canvas.getContext("2d");

        // Face
        ctx.beginPath();
        ctx.arc(150, 150, 100, 0, 2 * Math.PI);
        ctx.fillStyle = "yellow";
        ctx.fill();
        ctx.stroke();

        // Left Eye
        ctx.beginPath();
        ctx.arc(115, 120, 10, 0, 2 * Math.PI);
        ctx.fillStyle = "black";
        ctx.fill();

        // Right Eye
        ctx.beginPath();
        ctx.arc(185, 120, 10, 0, 2 * Math.PI);
        ctx.fill();

        // Smiling Mouth
        ctx.beginPath();
        ctx.arc(150, 150, 50, 0, Math.PI);
        ctx.strokeStyle = "red";
        ctx.lineWidth = 5;
        ctx.stroke();
    </script>

</body>
</html>


```



## OUTPUT

<img width="1910" height="561" alt="Screenshot 2026-12-21 080122" src="https://github.com/user-attachments/assets/2f8ccdc5-7ce8-4688-9b48-3c047aa37f1b" />

## RESULT
Thus the program for creating Smiley using HTML5 Canvas graphics is successfully executed.
