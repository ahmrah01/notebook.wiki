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

***
### Week No. 2
***

* Compilation

![Courtesy: Coursera](https://d3c33hcgiwev3.cloudfront.net/imageAssetProxy.v1/77RYpbmcEeeZcg6zWBk5EA_a1a84fd101dc9181bf4fb6586f9055f3_Compilation-Process.png?expiry=1532649600000&hmac=0pBHmPPtJTi0c4VRGJo7S3d93k64mVQR6J6S5DGFH08)

> The first step, in the upper left is the preprocessor, which takes your C source file and combines it with any header files that it includes, as well as expanding any macros that you might have used. If you wrote your own header file, you would include it by placing its name in quotation marks (e.g., #include "myHeader.h"). (This is not a formal rule, but a very common convention.). angle brackets (<>) are used for standard C header files.

> Header files primarily contain three things: function prototypes, macro definitions, and type declarations. The *function prototype* tells the compiler that the function exists somewhere in the program, as well as the return and argument types of the function and allows for the number and type of arguments and return value to be checked without having the entire function definition available. In the case of printf, stdio.h provides the prototype. The actual implementation of printf is inside the C standard library. 

> The simplest use of a *macro* definition is to define a constant. This directive (from stdlib.h) tells the preprocessor to define the symbol EXIT_SUCCESS to be 0. Whenever the preprocessor encounters the symbol EXIT_SUCCESS, it sees that it is defined as a macro and expands the macro to its definition. In this case, the definition is just 0, so the preprocessor replaces EXIT_SUCCESS with 0 in the source it passes on to the later stages of compilation. Note that the preprocessor splits the input into identifiers, and checks each identifier to see if it is a defined macro, so EXIT_SUCCESS_42 will NOT expand to 0_42, but rather will not be considered a macro and preprocessor will leave it alone (unless it is defined elsewhere). Another advantage of using macro defined constants is portability. While 0 may indicate success on your platform—the combination of the type of hardware and the operating system you have—it may mean failure on some other platform.

* How to find if N is a prime number?
  ```c
  if (N < 2) return 0;
  for (i=2; i<N;i++)
    if (N % i == 0) return 0;
  return 1;
  ```
* Like many UNIX commands, **man** takes arguments on the command line to specify exactly what it should do. In the case of man, these arguments (typically) specify which page (or pages) you want it to display for you. In the example above, we gave the man command two arguments: -S3 and printf. The -S3 argument tells man to look in section 3 of the manual, which is dedicated to the C library.

* More about Macros
```c
#define SQUARE(x) x * x
```
> What happens if we attempt SQUARE(z-y)? If this were a function, we would evaluate z-y to a value and copy it into the stack frame for a call to SQUARE, however, this is a macro expansion, so the preprocessor works only with text. It expands the macro by replacing x in the macro definition with the text z-y, resulting in z-y * z-y. Note that this will compute z- (y*z) -y, which is not z-y squared. Use this instead:
```c
#define SQUARE(x) ((x) * (x))
```

* More about Header files
> Another example of type declarations in standard header files are the integer types in stdint.h. As mentioned previously, integers come in different sizes, and the size of an int varies from platform to platform. Often programmers do not care too much about the size of an int, but sometimes using a specifically sized int is important. stdint.h defines types such as int32_t (which is guaranteed to be a 32-bit signed int on any platform), or uint64_t (which is always a 64-bit unsigned int).
> **int printf(const char *, ...)** - The prototype for printf contains a few features that we have not seen yet. You can think of const char * as being the type for a literal string, and the ... means that printf takes a variable number of arguments.

* Compilation Errors
[Cheat Sheet](http://aop.cs.cornell.edu/errors/index.html)
> Programs are usually compiled with no optimizations for testing and debugging (the code transformation makes the program very difficult to debug), and then re-compiled with optimizations once they are ready for release/use. Typically, real programs compiled with gcc are compiled with -O3 when they are optimized. gcc provides a variety of other options to control optimization at a finer level of detail.

* Assembler
> The important thing to understand about this step is that it results in an object file. The object file contains the machine-executable instructions for the source file that you compiled, but is not yet a complete program. The object file may reference functions that it does not define (such as those in the C library, or those written in other files). You can request that gcc stop after it assembles an object file by specifying the **-c** option.

> This ability to stop is important for large programs, where you will split the code into multiple different C files. Splitting the program into large files is primarily useful for splitting into manageable pieces. However, each source file can be individually compiled to an object file, and those object files can then be linked together (as we will discuss in the next section). If you change the code in one file, you can recompile only that file (to generate a new object file for it), and re-link the program without recompiling any of the other source files.

* Linking
> The final step of the process is to link the program. Linking the program takes one or more object files and combines them together with various libraries, as well as some startup code, and produces the actual executable binary. The object files refer to functions by name, and the linker’s job is to resolve these references—finding the matching definition. If the linker cannot find the definition for a name (called a “symbol”) that is used, or if the same symbol is defined multiple times, it will report an error.

> The C library is one such example, which is linked in by default. For other libraries, you must specifically request that the linker link with the library with the **-l** command line option, specifying the name of the library right after the l.

* Make
> [Link](https://www.gnu.org/software/make/manual/)

* Valgrind
[Link](http://valgrind.org/docs/manual/)

* Compile Options
```
-Wall -Wsign-compare -Wwrite-strings -Wtype-limits -Werror
```

> Recent versions of gcc also support an option -fsanitize=address which will generate code that includes extra checking to help detect a variety of problems at runtime. Using this option is also strongly recommended during your development cycle. However, we will note that (at least with gcc 4.8.2 and valgrind 3.10.0) you cannot run a program built with this option in valgrind. The two tools detect different, but overlapping sets of problems, so use of both is a good idea—they just have to be used separately.

***
### Week No. 3
***

* White Box Testing
