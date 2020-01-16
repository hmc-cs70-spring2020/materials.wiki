## Background

C++ works slightly differently on every computer system -- even slight changes in versions of the standard library, for example, can lead to big differences in observable behavior. To make sure that the behavior you see matches what we see when we test your code, we will use [Docker](https://www.docker.com) to run a small virtual machine. The custom CS70 Docker virtual machine will have all of the libraries and tools you need to complete all of your assignments this semester.

The lab macs in the CS department computer labs (Beckman B102, B105, and B111) already have the CS70 Docker set up. 

In this part of the assignment you'll practice accessing Docker from within Visual Studio Code (VS Code), the source code editor we will use in this course. You'll gain a bit more experience with VS Code and Github in Part 6.

## To complete this part of the assignment

- **Log into** one of the computers in the CS department computer labs using the Guest account. Notice the folder on the desktop labeled "CS70".
- **Launch the Docker app** to start it running, you do not need to sign in.
- **Open VS Code** and open a new terminal (see "Terminal" in the top menu bar) to bring up a terminal window inside VS Code where you can run commands on the computer.
- **Run docker** from the VS Code terminal with the command: <!-- `run-cs70-docker` -->
```
docker run -v "$(pwd):/home/student/cs70/" --rm -it harveymudd/cs70-student:spring2020 /bin/zsh
```
- **Run** `cs70-message` inside of the docker image, and put the resulting text in the appropriate answer slot on the Gradescope assignment "Homework 00: Written Questions". 
- **Exit docker** by typing `exit` at the Docker command prompt or by pressing Control-d.


## Helpful Hints
* Working in the computer labs is best because (1) the tools you need are already set up and (2) the computer monitors make it easier to pair program. However, if you want to install VS Code, see [here](https://code.visualstudio.com/download). For Docker, see our [[Docker Tutorial|DockerTutorial]].
<!--
* The command `run-cs70-docker` that starts docker is actually an alias for a much longer command! The lab macs have been set up with this alias for your convenience. If you are curious about the longer command, or are running docker elsewhere, see the "Run Docker" section of the [[Docker tutorial|DockerTutorial]].
-->

## Next Step

Move on to the next step of this assignment.

[[Part 4: GitHub Classroom| Homework-00-Part-04-Github-Classroom]]
