VSXu wishes to take part in the Google Summer of Code program, in 2014.
Currently, there are two mentors available for this program: jaw, saidinesh5. If you have queries about anything, feel free to talk to us via. #vsxu on freenode or our [Google Groups](https://groups.google.com/forum/#!forum/vovoid-vsxu).

### Checklist for students:

1. Read Google's instructions for participating.
2. Come up with project that you're interested in . ( You can use the ideas list below as a starter . If you think you have a more interesting/useful idea to work on, feel free to talk to us about it. )
3. Write a first draft proposal and get someone to review it for you . ( Here is [How to write a good GSoC Proposal](http://www.quora.com/Google-Summer-of-Code-GSoC/How-to-write-a-good-GSoC-proposal). All proposals should be sent to our google groups, so that we can easily keep track of them.  )
4. Submit it using Google's web interface.

The KDE project has a nice hints page for students which you might want to read up: http://community.kde.org/GSoC 

**Note:** In order for us to consider your application, kindly send us a patch or a pull request by fixing any of the issues you find in VSXu. You can find  a few issues we currently have in  at our [issue tracker](https://github.com/vovoid/vsxu/issues?milestone=4&state=open).


Ideas List for Google Summer of Code 2014.
------------------------------------------
**Project**: Porting VSXu to SDL2

**Brief explanation**: VSXu currently uses GLFW to manage windowing and input. We wish to port VSXu to [SDL2 library](http://libsdl.org/) so that we can increase the portability of code, and reduce a lot of additional dependencies.

**Expected results**: VSXu Artiste, VSXu Player and VSXu server should finally be able to run using SDL2, and all the GLFW dependencies should be removed.

**Bonus tasks**: Move the Audio Module to make use of SDL2 as well.

**Knowledge Prerequisite**: C++, OpenGL(can be picked up as the project progresses).

**Mentor**: saidinesh5 or jaw

**Difficulty**: Easy.

***

**Project**: Implement a crowd-sourced (wiki-like) automatic documentation system for VSXu's modules and parameters

**Brief explanation**: [Read more here] (https://github.com/vovoid/vsxu/issues/138)

**Expected results**: A working documentation system with export -> crowdsourcing -> import

**Bonus tasks**: Make the site fit in with the design of VSXu.com (CSS)

**Knowledge Prerequisite**: A little C++, HTML, PHP

**Mentor**: jaw

**Difficulty**: Medium

***
**Project**: Implement a Video File Input and Output module.

**Brief explanation**: VSXu needs to be able to get input from a Video File, preferably using libav, and also be able to stream output to a file/multiple files. A current reference implementation is already done by saidinesh5 and can be used as a guideline for this project. The project also needs to be able to read Audio from the Video file.

**Expected results**: A Video IO module which can handle majority of video files and give VSXu access to the raw image frames and audio output.

**Knowledge Prerequisite**: C++, OpenGL(can be picked up as the project progresses), Multithreaded programming.

**Mentor**: saidinesh5

**Difficulty**: Medium.

***

**Project**: Implement a V8 module.

**Brief explanation**: Each module in VSXu is currently coded beforehand in C++ and can be used in VSXu, without any change in the functionality it offers. We want to be able to write VSXu modules in Javascript, so that their functionality can be changed at run time easily, without the need for a recompilation. A basic reference implementation for this is already done by jaw. So you can use that as a starting point.

**Expected results**: A V8 module, which can at the very least perform basic arithmetic tasks, and declare all the input and output variables it uses to the engine.

**Bonus tasks**: Expose more of engine's functionality to the module via. Javascript bindings. (Mesh data type handling, OpenGL calls)

**Knowledge Prerequisite**: C++, OpenGL(can be picked up as the project progresses), .

**Mentor**: jaw

**Difficulty**: Hard.

***

