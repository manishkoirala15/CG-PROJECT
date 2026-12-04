Computer Graphics Lab 1: Introduction to Graphics Programming in C Course: Computer Graphics University: Pokhara University Name: Manish Koirala Roll No.: 240115 Date: November 29, 2026

Objectives
To understand graphics mode and how to initialize and close it in C.
To learn the screen coordinate system and basic drawing functions of graphics.h.
To draw pixels, lines, rectangles, circles, ellipses, arcs, and text using different colours.
To understand how basic geometric shapes can be combined to create graphical designs.
Theory Computer graphics is the creation and display of images using a computer. A screen displays images using tiny dots called pixels. The number of pixels across and down is called the resolution, for example, 640 × 480.
A normal C program runs in text mode, where it displays characters. To draw shapes and images, the program must switch to graphics mode, where individual pixels can be controlled. Screen Coordinate System In computer graphics, the origin (0, 0) is located at the top-left corner of the screen. The x-coordinate increases towards the right, while the y-coordinate increases downwards. (0,0) 

Basic Steps of a Graphics Program

Include the graphics.h header file.

Initialize graphics mode using initgraph().

Draw shapes using graphics functions.

Wait for a key press using getch().

Close graphics mode using closegraph().

Software and Technology Used Item Details IDE Dev-C++ Programming Language C Compiler MinGW GCC Graphics Library WinBGIm (Windows BGI) Header File graphics.h Library File libbgi.a Operating System Microsoft Windows

Dev-C++ IDE was used to write, compile, and execute the C programs. The WinBGIm graphics library was used to perform graphics operations and display the graphical outputs.

Important Functions Used Function Purpose initgraph() Initializes graphics mode closegraph() Closes graphics mode setbkcolor() Sets the background colour cleardevice() Clears the graphics screen setcolor() Sets the drawing colour putpixel() Plots a pixel line() Draws a line rectangle() Draws a rectangle circle() Draws a circle ellipse() Draws an ellipse arc() Draws an arc setfillstyle() Sets the fill pattern and colour floodfill() Fills a closed shape outtextxy() Displays text at a specified position getmaxx() Returns the maximum x-coordinate getmaxy() Returns the maximum y-coordinate getch() Waits for a key press

Program 1: Basic Shapes Source Code: Available in firstlab.md.

Shapes Used: Pixel, Line, Rectangle, Circle, Ellipse, and Arc.

Output: Available in the screenshots folder.

Program 2: Simple House Design Source Code: Available in firstlab.md.
Shapes Used: Square, Rectangle, Triangle, Circle, and Lines.

Output: Available in the screenshots folder.

Steps to Run the Programs

Open the Dev-C++ IDE.

Create a new C source file or open the existing program.

Include the required header files, including graphics.h.

Compile the program.

Run the program and observe the graphics output window.

Save the output screenshots inside the screenshots folder.

Conclusion 
In this lab, we learned how to initialize and close graphics mode in C and understood the screen coordinate system. We explored different functions of the graphics.h library to draw pixels, lines, rectangles, circles, ellipses, arcs, and text using different colours.