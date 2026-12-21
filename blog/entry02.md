# Entry 2
##### 12/17/26

# How I've been learning C++
### Setting up
The set up isn't directly related to my learning but I still think it's useful to talk about. After I installed VScode as my IDE, I needed a compiler and I chose to install clang. A compiler turns the code you wrote into readable commands for the computer to run. Then I installed the SDL2 library which is just a bunch of prebuilt code and classes I can use. When I thought about C++, all these things I had to install did not cross my mind and that was really bad because I took a long time to set up everything. The hardest part was syncing everything because things kept bugging out and the bugs were really specific and unique to me so it was hard to find a solution online. I definitely learned an important lesson to not ignore the time it takes to set up. 
### Simple stuff
Some simple stuff I learned is having to use `#include` followed by `<SOMETHING>` so that you can use things on every file. It goes right on top of a file and some examples of things that need to be included is iostream which stands for input and outputstream, strings, classes, and vectors. I also learned the way to print things which is `std::cout << "SOMETHING ";`. When making variables, you can separate the different data types you want to store. And I learned about using vectors which are literally arrays.
### Common classes
Two common classes are the window class and the event manager class. The window class is my favorite because SDL2 already prepares one and what it does is literally just display what you coded on a window or screen. The event manager works to record inputs made by the user and transforms them into data so I can use it. There's other classes too, and the other one that's pretty important is the renderer. It confuses me why they don't just make the renderer a part of the window class because what it does is render the things I code. The simplest way I can define it is the window class is a canvas, and the renderer class is the brush that draws out whatever you set it to draw out. Here's how my favorite class works:
```C++
SDL_Window* window = SDL_CreateWindow( // creates an instance of window class
        "My SDL2 Game", 
        SDL_WINDOWPOS_CENTERED,
        SDL_WINDOWPOS_CENTERED,
        800,
        600,
        SDL_WINDOW_SHOWN
    );
```
As you can see, they have the class prebuilt for you so all you need to do is make an instance as you can see with the first line, then add some parameters that make your window how you want it to be like how big it is and if it's centered or not. not sure why theres two of the same parameter making it centered but if it aint broke dont fix it. 
### Structs and Enum Classes
Structs and Enum Classes were the next time I learnt and they are kinda like classes but more simpler. It's like the while loop because the for loop can do everything the while loop can but the while loop can be better for its simplicity. Here's what Structs and Enum classes look like and the comments explaining what they actually are:
```C++
// Enum classes are like a user-defined data types and this one contains emotions
enum class Emotions {
    Angry,
    Happy,
    Sad,
    Scared,
    Confused
};
// Structs are also like user-defined data types that group variables together and this one groups variables for a person's name, money, and emotion
struct Person {
    std::string name;
    int money;
    Emotions emotion; // Uses the enum class as a property
};
int main() {
    Person alice = {"Alice", 150, Emotions::Happy}; // creates a person named alice with 150 bucks and an emotion of happiness
}
```
Structs and Enum classes are commonly used together and you can see it in the example. 

# EDP
In the Engineering Design Process, I am at step 2: Research the problem. Right now, I am researching by learning by C++. I haven't made my game or started it yet so I think step 2 is a good place to say where im at.

# Skills
### Embracing Failure
Normally, I'm pretty good at embracing failure and learning from my mistakes, but trying to install and get every application to work was so annoying to me. There were so many bugs and when I fixed one, another one would appear. It took way longer than I thought trying to install things, so I thought about giving up. I thought about it more and I figured that if it took so long, then eventually I'll be able to debug everything. That gave me the relief I needed to go through because the hardest part for me of failing is spending all this time to get nothing back so knowing I got knowledge from my mistakes motivated me. 
### How to read
When learning new code, the parts of it aren't very clear. Sometimes, it's long and there's multiple different lines. Take creating an instance of a window in the example above for example. When I first saw it, I questioned what were the things that I could change and what were things that I couldn't. The parameters were pretty obvious because there's parentheses and commas but the asterisk confused me as I didn't get why it was there. After some testing and pattern recognition, I figured out what each part of the code did. Learning how to read the code is very important as many documentations are not very specific and how will someone be able to learn if they can't read what they are writing. 
[Previous](entry01.md) | [Next](entry03.md)

[Home](../README.md)


