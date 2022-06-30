# NUS CS2030 Wiki Page

Welcome to the Wiki Page of CS2030 Programming Methodology!

## Introduction

<details>
<summary><strong> What do I do here?  </strong></strong> </summary>

Well, the main reason for the creation of this website is to facilitate Peer Learning.

We hope to make CS2030 a more collaborative environment for CS2030 Students to learn from one another.

</details>

<details>
<summary><strong> How can I contribute?</strong> </summary>

There are 3 parts of the Peer Learning Component, which takes up a certain percentage of your entire CS2030 Grade.

They are:

- 💭 Discussions done on our Github Forum 
- 📖 Contribution to Github Wikis
- 💬 Discussions and participations done in Lab

</details>

## Development Environment

### Using Dockers
For this semester, we will be coding with Java 11 and vim, in a unix environment (time to get familiar with linux). For the labs, you will be coding in special SOC servers with everything pre-installed. For your personal practice at home, however, we recommend using the docker image provided by the course. It will contain everything you need to get started (you can skip "Setting up Unix" and "Setting up Java"). 

- [Setting Up Docker Desktop](https://github.com/nus-cs2030/2223-s1/wiki/Setting-Up-Docker-Desktop)

### Setting up Unix
Alternatively, you can try setting up your own unix environment depending on your personal PC's OS.
- [For Windows Users](https://github.com/nus-cs2030/2223-s1/wiki/Setting-Up-Unix-For-Windows)
- [For Mac Users](https://github.com/nus-cs2030/2223-s1/wiki/Setting-Up-Unix-For-Mac)

We recommend Ubuntu 20.04 as the unix environment for CS2030. Since Linux is already a unix based OS, Linux users need not do anything to setup the unix environment.

### Setting up Vim
To write any programs (java, python, c), all you need is a text editor! An Integrated Development Environment (IDE) such as Visual Studio Code, Eclipse, or IntelliJ may help you configure everything properly for java code to build and run, but in CS2030 we want you to look "under the hood" to understand what is going on. Therefore programs will be written with `Vim`, which is a basic text editor for the most seasoned programmers.

- [Setting Up Vim](https://github.com/nus-cs2030/2223-s1/wiki/Setting-Up-Vim)

### Setting up Java
With Vim, you can now write Java code and save them as `.java` files. However, to run a Java program you will need to compile it to byte code, then to machine language. The Java Virtual Machine (JVM) will then run the compiled program. The CS2030 docker container will already have Java set up.

For students not using docker, refer to the guide below to setup Java in your unix environment:

-[Setting Up Java](https://github.com/nus-cs2030/2223-s1/wiki/Setting-Up-Java)

### Setting up CheckStyle
In CS2030, we are training you to be professional software programmers, which often includes following a specific coding style as dictated by the company that hires you. The CS2030 style guide is available at [our Java Style Guide wiki page](https://github.com/nus-cs2030/2122-s2/wiki/Java-Style-Guide), but since we are programmers, why not automate everything to save you time down the line? The `.vimrc` already configured `vim` to follow some of these guidelines, but your can more proactively check for style violations with this: 

-[Setting Up CheckStyle](https://github.com/nus-cs2030/2223-s1/wiki/Setting-Up-CheckStyle)

### Using the JDB Debugger
Learning to program in a language is not just about knowing the syntax. You will also have to learn about how to debug your programs (because no matter how good you are, you will have bugs in your programs). While the compiler can catch compile errors for you, bugs that can pass compilation checks and run are more insidious.

JDB is the debugging tool for java programs. You should learn how to use it to effectively do the following:
1. Attach a debugging session to your class.
2. Set a breakpoint in your code.
3. Step through a debugging session and inspect variables.

Refer to this site for an [in depth tutorial](https://www.tutorialspoint.com/jdb/jdb_quick_guide.htm). The workings of JDB will not be covered in lecture, but it will be useful for your project.

## Miscellaneous Guides

To be able to access your lab nodes from home, you can follow this guide [here](https://github.com/nus-cs2030/2021-s2/wiki/Setting-Up-Sunfire) to be able to set up as such.

## On Academic Integrity
Academic integrity is treated very seriously at NUS and any students found to have violated academic integrity will be put up for disciplinary actions. We know that CS2030 is a difficult module, but we hope that the learning gained will be valuable to you for life. Any form of cheating destroys all that learning opportunity for you and your classmates.

- We encourage you to discuss design and concepts, but do not copy and paste code and submit as your own. 
- Do not test the codecrunch submission system with someone else's code. It will be registered as an official submission of your own work and it violates academic integrity.
- Do not put your solutions up to github or any public repository that can be indexed by search engine.

## Final Note
If you have any questions, be sure to reach out on the github issues page! There will be TAs and classmates to help. With that said, we encourage you to exhaust all the following options before posting a question:
1. Google for the answer (This is an important skill).
2. Experiment on your own. Many students ask questions like "Is it possible to do <functionality> with <java class>?". Well you can fire up Jshell and quickly test it out, or write a short program for it. Don't be afraid to code!

If you are able to help a classmate, be sure to contribute to their learning as well. Explaining something to someone else is the best way to learn.
