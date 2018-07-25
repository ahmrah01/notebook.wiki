***
### Week No. 1
***

* Guidelines on testing your code:

> **Try test cases that are qualitatively different from what you used to design your algorithm.** In the case of our rectangle example, the two examples we used to build the algorithm were both fairly similar, but the third example (which we used to show the flaw) was noticeably different—the rectangles overlapped in a very different way.

> **Try to find corner cases—inputs where your algorithm behaves differently.** If your algorithm takes a list of things as an input, try it with an empty list. If you count from 1 to N (inclusive), try N=0 (you will count no times) and N=1 (you will count only one time).

> **Try to obtain statement coverage** — that is, between all of your test cases, each line in the algorithm should be executed at least once. We will discuss various forms of test case coverage later in the course.

> **Examine your algorithm and see if there are any apparent oddities in its behavior** (such as it always answers “true”, it never answers “0” even though that seems like a plausible answer), and think about whether or not you can get a test case where the right answer is something that your algorithm cannot give as its answer.

* **float** is a 32 bit IEEE 754 single precision Floating Point Number1 bit for the sign, (8 bits for the exponent, and 23* for the value), i.e. float has **7 decimal digits** of precision; **double** is a 64 bit IEEE 754 double precision Floating Point Number (1 bit for the sign, 11 bits for the exponent, and 52* bits for the value), i.e. double has **15 decimal digits** of precision. 

* Functions

> Whenever you have a complex line in your algorithm—something that you cannot translate directly into a few lines of code—you should call another function to perform the work of that step.

* Below is the rectangle intersection function:

``` c
struct rect_tag {
   float left;
   float bottom;
   float top;
   float right;
};

 typedef struct rect_tag rect_t;

 float minimum(float f1, float f2) {
   // compare f1 to f2
   if (f1 < f2) {
     // if f1 is smaller than f2, then f1 is your answer
     return f1;
   }
   else {
     // otherwise, f2 is your answer
     return f2;
   }
 }

 float maximum(float f1, float f2) {
   // compare f1 to f2
   if (f1 > f2) {
     // if f1 is larger than f2, then f1 is your answer
     return f1;
   }
   else {
     // otherwise, f2 is your answer
     return f2;
   }
 }

 // To find the intersection of two rectangles, r1 and r2:
 rect_t intersection(rect_t r1, rect_t r2) {
   // Make a rectangle (called ans) with
   rect_t ans;
   // left: maximum of r1's left and r2's left
   ans.left = max(r1.left, r2.left);
   // bottom: maximum or r1's bottom and r2's bottom
   ans.bottom = max(r1.bottom, r2.bottom);
   // right: minimum of r1's right and r2's right
   ans.right = minimum(r1.right, r2.right);
   // top: minimum of r1's top and r2's top
   ans.top = minimum(r1.top, r2.top);
  // The rectangle called ans is your answer
   return ans;
 }
```

* Top-down design

> The process of taking large, complex pieces, and separating them out into their own function—known as top-down design —is crucial as you write larger and larger programs.

* Composability

> The ability to put things together and have them work as expected is called composability and is important to building not only programs, but other complex systems. If you put a for loop inside of an if statement, you do not need to worry about any special rules or odd behaviors: you only need to know how a for loop and an if statement work, and you can reason about the behavior of their combination.

* EMACS basics
  - Ctrl-x 2      -> splits screen horizontally (3 to split side by side)
  - Ctrl-x o      -> switch between buffers
  - Ctrl-x Ctrl-f -> open an existing file or create a new one
  - Ctrl-x Ctrl-c -> exit
  - Ctrl-x Ctrl-s -> save a file
  - Ctrl-s        -> search (as you type)
  - Ctrl-l        -> redraw the screen
  - Ctrl-a        -> go to start of line (e for end of line)    
  
  Here's the GNU official cheat sheet: [Cheat Sheet](https://www.gnu.org/software/emacs/refcards/pdf/refcard.pdf)

* Git
  - [Cheat Sheet](https://git-scm.com/book/en/v2)

  