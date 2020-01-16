## Compile C++ Programs using Docker in VS Code
Once you have cloned the repository for homework in your machine (see [[here|Git* Help Wiki]] for more information), you are ready to edit and run your code in VS Code. You do not want to compile and run your code on your own machine since it may not have the same libraries/compilers as the ones used for grading. Istead you will compile and run inside Docker, which has all of the necessary C++ libraries, data files, etc.

The lab macs in the CS department computer labs (Beckman B102, B105, B111) already have Docker installed. Jump down this page to [running Docker](#run-docker).

### Install Docker

While you are encouraged to work on CS 70 assignments in the CS department computer labs, you may want to try installing Docker on your own computer. Install Docker by [downloading](https://www.docker.com/products/docker-desktop) it from their website.

The course instructors can't guarantee they'll be able to help troubleshoot your own installation, but here are some known issues we've seen:

If your OS is Windows 10, you might get an error message:
![Docker installation error message](https://github.com/hmc-cs70-spring2020/materials/blob/master/images/DockerInstallFail.png)

You may be able to upgrade your operating system with the help of the Help Desk on the first floor of Sprague. Otherwise, you can always use the CS department's lab machines. 

On Windows 10, you will need to open the Docker Desktop app and sign into Docker before it will start up. You can do so by clicking on the Docker icon in the lower right hand tray and selecting the Sign in / Create Docker ID option.

You may also need to setup a shared drive with Docker. Right click on the lower right hand tray's Docker icon and select Settings. Click on the Shared Drive option and select which drive you would like to be your home directory. This should be the same one where your git repositories are saved to.


### Run Docker
Next, open the C++ code file, say `palindrome.cpp`, in VS Code editor.

![](https://github.com/hmc-cs70-spring2020/materials/blob/master/images/VSCode1.png)

1. Run the Docker app if it's not already running (you don't need to sign in).

2. Run Docker in the VS Code command line window:
```
docker run -v "$(pwd):/home/student/cs70/" --rm -it harveymudd/cs70-student:spring2020 /bin/zsh
```
It will take some time for this command to run as the Docker image is being downloaded to the machine. If the above command runs successfully, you will enter the Docker image environment:

![](https://github.com/hmc-cs70-spring2020/materials/blob/master/images/VSCode2.png)

Notice your command prompt has changed to `cs70 DOCKER`. Everything you enter at this command prompt will run inside Docker.

![](https://github.com/hmc-cs70-spring2020/materials/blob/master/images/DockerLaunch.png)

3. Compile and run code inside of docker

```
cs70 DOCKER > clang++ palindrome.cpp -o palindrome
cs70 DOCKER > ./palindrome
```

For more information on compiling the C++ code, please [[see here|CompilingHowTo]].

4. Edit the palindrome code in VS Code, compile and run again in Docker.

Once you have finished working on the code, exit the docker environment.
 
5. Exit docker
```
cs70 DOCKER > exit
```

Do not forget to commit and push your changes to your GitHub repo using the VS Code Interface. More information on working with GitHub in VS Code is available [[here|Using-Git-with-VSCode]]. 

Note: You should use Docker command prompt only for compiling and running your code. 
