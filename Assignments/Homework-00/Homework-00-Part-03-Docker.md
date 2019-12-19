## Background

C++ works slightly differently on every computer system -- even slight changes in versions of the standard library, for example, can lead to big differences in observable behavior. To make sure that the behavior you see matches what we see when we test your code, we will use [Docker](https://www.docker.com) to run a small virtual machine on top of your computer. The CS70 virtual machine will have all of the libraries and tools you need to complete all of your assignments this semester. 

## To complete this part of the assignment

- **Install Docker** by [downloading](https://www.docker.com/products/docker-desktop) it from their website.
- **Download VS Code** if you don't already have it on your computer: [here](https://code.visualstudio.com/download)
- **Run docker** from the VS Code terminal with the command `docker run -v "$(pwd):/home/student/cs70/" --rm -it harveymudd/cs70-student:fall2019 /bin/zsh`
- **Run** `cs70-message` inside of the docker image, and put the resulting text in the appropriate answer slot on Gradescope. 
- **Exit Docker** by typing `exit` at the Docker command prompt or by pressing Control-d.



## Helpful Hints
* Please [see here](https://github.com/hmc-cs70-fall2019/Materials/wiki/DockerTutorial) for a tutorial on using docker for this course.

* Some versions of Windows 10 have a Docker application that doesn't work well. If you're running Windows 10 personal, you can visit the Help Desk to get your OS upgraded. Alternatively, you can work with a partner whose laptop runs Docker, or you can use one of the lab machines. 
* On the lab macs, the command `cs70` will start docker. You may want to save the command on your computer, too, so that you don't have to remember how to type the whole thing every time you start working on CS70.

## Next Step

Move on to the next step of this assignment.

[[Part 4: GitHub Classroom| Homework-00-Part-04-Github-Classroom]]
