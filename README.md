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
canva.html
```
<html>
    <head>
        <title> smiley</title>
    </head>
<body>

<canvas id="Canvas" width="600" height="500"
style="background-color: rgb(255, 244, 170);">
</canvas>

<script>

var c = document.getElementById("Canvas");
var ctx = c.getContext("2d");

ctx.beginPath();
ctx.arc(300, 200, 150, 0, 2 * Math.PI);
ctx.fillStyle = "pink";
ctx.fill();
ctx.stroke();


ctx.beginPath();
ctx.arc(250, 160, 15, 0, 2 * Math.PI);
ctx.fillStyle = "black";
ctx.fill();

ctx.beginPath();
ctx.arc(350, 160, 15, 0, 2 * Math.PI);
ctx.fill();

ctx.beginPath();
ctx.arc(300, 220, 70, 0, Math.PI);
ctx.strokeStyle = "red";
ctx.lineWidth = 5;
ctx.stroke();

ctx.font = "30px Arial";
ctx.fillStyle = "black";
ctx.fillText("ELAKKYA SRI(26005879)", 140, 420);

</script>

</body>
</html>
```


## OUTPUT
![alt text](image.png)


## RESULT
Thus the program for creating Smiley using HTML5 Canvas graphics is successfully executed.
