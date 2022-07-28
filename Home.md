# 001 - For Loops! 
----
## What is a For Loop in Javascript? 
For Loops are control flow statements that allow us to execute code in a loop a set number of times.  

## What are the components of a For Loop?
for(initializer; condition; iterator;)

Our _initalizer_ is the variable we start with in the loop that we make for the loop. Standard practice is to use i as we often will use this as our 'index' value. 

Our _condition_ is the condition that we compare our initializer value to know when the loop stops looping. 

Our _iterator_ is what we do to the initializer value at the end of every loop. If we don't do anything to our 'i' value it'll always stay the same and we'll be stuck in an infinite loop! 

An example of a forloop then might look like the following: 

```
for(let i = 0; i < 5; i++){
   console.log('Do stuff!');
}
```
 
In the above for loop, we create a variable i and set it at 0, as long as i is less than 5 we'll loop through and execute the code within our curly brackets. At the end of loop we'll increase 'i' by 1. 

# Practice:
## Practice #1: 
Copy and paste the following code into p5, before you run it try and predict what will be console logged!
```
for(let i = 0; i < 5; i++){
   console.log(i);
}
```

## Practice #2:
Copy and paste the following code into p5, before you run it try and predict what will be console logged!

```
for(let i = 0; i < 6; i*=2){
   console.log(i);
}
```

## Practice #3:
Copy and paste the following code into p5, before you run it try and predict what will be console logged!

## Practice #4: 
Change the code from practice #1 to console.log() 10 times.

## Practice #5: 
Change the code from practice #1 to console.log() 2 times but don't change the conditional, only change the iterator.

# 002 - Practicality! 
----
So we know how for loops work, how can we use them to do interesting things though? / Make our lives easier? Generally speaking, whenever we have repeated logic we can probably find a way to be more efficient by using a loop. What do I mean by that? Take the following code snippet. 
If we copy the 'w/o For Loop' code into our draw loop we'll get a bunch of boxes within one another. Can we use for loops to make this easier though? Yes! Try replacing our draw loop code with the 'With For Loop' code. 

## Example #1:
w/o For Loop: 
----
```
  background(220)
  rectMode(CENTER)
  noFill()
  rect(width/2, height/2, 20)
  rect(width/2, height/2, 40)
  rect(width/2, height/2, 60)
  rect(width/2, height/2, 80)
  rect(width/2, height/2, 100)
  rect(width/2, height/2, 120)
  rect(width/2, height/2, 140)
```
with For Loop:
----
```
  background(220)
  rectMode(CENTER)
  noFill()
  for(let i = 1; i <= 7; i++){
    rect(width/2, height/2, 20 * i)
  }
```
Let's breakdown what's happening with our code, we start with an i of 1, we want to start at 1 instead of 0 in this case because we're multiplying our width by i when drawing our rect. It'd be a waste of a loop if we multiplied by 0 for the first iteration. While 'i' is less than 7 for each loop we'll draw a rectangle in the same x,y positions but with a greater width. More specifically, for each loop our width will increase by 20. We can double check by following our 'i' value for each iteration. For the first iteration i = 1 and so our width will be 20 * (1), the following iteration i = 2 so our width will be 20 * (2) etc etc. 

## Example #2:
We can apply the same logic of multiplying a constant value by 'i' to create a grid with our for loop as well. If we replace the code in our draw loop with the following code:
```
  background(220);
  for(let i = 0; i < width; i+=50){
    rect(i, 0, 50)
  }
  for(let i = 0; i < width; i+=50){
    rect(i, 50, 50)
  }
  for(let i = 0; i < width; i+=50){
    rect(i, 100, 50)
  }
  for(let i = 0; i < width; i+=50){
    rect(i, 150, 50)
  }
   for(let i = 0; i < width; i+=50){
    rect(i, 200, 50)
  }
  for(let i = 0; i < width; i+=50){
    rect(i, 250, 50)
  }
  for(let i = 0; i < width; i+=50){
    rect(i, 300, 50)
  }
   for(let i = 0; i < width; i+=50){
    rect(i, 350, 50)
  }
```
Yay! We made a grid! Wait, didn't we just talk about reducing repetitive logic? Isn't that like, a bunch of for loops? Can we use for loops to make for loops more efficient? Yes we can! We can nest a for loop inside another for loop. 
```
  background(220);
  for(let i = 0; i < width; i+=50){
     for(let j = 0; j < height; j+=50){
       rect(i, j, 50);
     }
  }
```
Here we have a for loop where 'i' starts at 0 and where we increment by 50 every single loop until we hit our width.. Inside our first for loop is a second for loop that does the same thing except for height. Then within our second loop we use our 'i' and 'j' values to draw our rectangles. In loop outer loop #1, i = 0 and j = 0 and inside our inner loop #1 we draw our first rectangle at (0, 0, 50). Then in our inner loop we increase 'j' by 50 and draw another rectangle at (0, 50, 50). We keep doing this until j > height and then we go the outer loop #2, set our 'i' value to 50 and start our inner loop again drawing to (50, 0, 50) etc etc. 

## Example #3:
----
Quick re-cap, what have we unlocked with for loops? The ability to do repetitive tasks efficiently and quickly, and the ability draw a bunch of things at once. Let's really emphasize that last bit and take things to the next level by combining for loops with arrays. By using an array as a organizational tool, not only can we populate the entire screen with shapes, we can also keep track of the positions of each shape so that we can animate them in unique and interesting ways.

```
const amount = 900;
let arrSpheres = [];


function setup() {
  createCanvas(400, 400);
  for(let i = 0; i < amount; i++){
    arrSpheres.push({
      x: random(width),
      y: random(height),
      d: random(5),
      f: color(random(255), random(255), random(255))
    })
  }
}

function draw() {
 background(220, 65);
  noStroke();
  for(let i = 0; i < arrSpheres.length; i++){
      fill(arrSpheres[i].f)
      arrSpheres[i].y += 0.18 * arrSpheres[i].d;
      if(arrSpheres[i].y > height){
        arrSpheres[i].y = 0;
      }
     ellipse(arrSpheres[i].x, arrSpheres[i].y, arrSpheres[i].d)
  }
}
```
----
Let's break down this code a bit, we set a constant amount variable which holds the number of total particles that we'll be drawing and then we create an empty array as our two global variables. In our set up we can combine what we've learned with for loops and our particle amount variable to fill up our array. It's very important that we don't do this part in the draw loop or we'll be adding 900 new objects to our array every single frame. REPEAT DO NOT DO THIS IN YOUR DRAW LOOP. 

In each element of the array we'll store an object consisting of a random x value, a random y value, a random diameter value and a random fill value. Now in our draw loop we can iterate through the array and draw our ellipses accordingly. Each element of the array will hold the current characteristics of our ellipses. 

##Wrap Up:
That's going to be it this brief write up on for loops and creative coding, there is far more we could go into but I hope this primer help's you get a better grasp of how and when, we can employ for loops in creative coding. For loops truly are the bread and butter of many advanced sketches and getting comfortable with for loops really is a necessity to do a lot of cool things. For loops and arrays are your wax on and wax off! Good Luck! 