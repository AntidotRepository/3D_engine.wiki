# Threads process

Thread 1:
-> Calculate 3D position of each object
   Role: Make any modification (translation, rotation,...)
         Calculate position of camera. (Try to handle it as an object?)
Thread 2:
-> Make projection of the 3D world in a 2D world (the screen)
   Role: Calculate coordinates of each vertex in the screen. Find a way to calculate only visible vertices.

Thread 3:
-> Fill all triangles with respective color. Be careful of the depth buffer.

Thread 4:
-> Print on screen. Should have (nearly) only one function... The one to draw!

Thread 5:
-> Handle user events.