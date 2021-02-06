Docker - System Level Virtualization

Docker Config:

Add and remove user from docker group (note: Admits an exploit for gaining root access, not recommended outside of sandbox environments.)
sudo usermod -aG docker username
sudo usermod -d docker username

# Install docker machine
docker machine version

# Install docker compose

* Check github for latest releases (of compose and machine) as documentation may be out of date (for compose and machine edge releases, only?)

* Download Bret Fischer's docker repo

* Visual Studio Code is great

* Extensions: Install docker extension

* Customizing your bash shell
  - Autocompletion
  - Zsh, other stylistic options, etc (checkout bretfisher.com/shell)
1. Install Docker, Docker Machine, Docker Compose

---

Creating and Using Containers:
* Docker CLI and Enginee
* Creating Nginx (web server) container
* Learn common container management commands
* Learn Docker networking basics
** Requirements: Have latest Docker installed

* Checking docker installation
  - docker --version (verified sli can talk to engine)
  - docker info (most config values of the engine)
  - docker (Yeilds a list of commands that can be used with docker, but not all of them. To organize them, use management commands)
    - 'docker container run' vs the old 'docker run' -> docker management_command subcommand
* Nginx webserver
* Image vs Containers
  - Image - is the binaries, libraries, and source code for the application that we want to run
  - Container - is a running instance of an image running as process
  - Image Registries - are for containers what git is for source code, most popular is DockerHub
* run/stop/remove
* container logs and processes

docker container run --publish 80:80 nginxyo
1. look for the latest docker image of 'nginx' from DockerHub and downloads it
2. Started a new container from that image
3. Opened port 80 on the host IP
4. Routes that trafic to the contrain IP, port 80
** Note: You'll get a "bind" error if the left number (host port) is being used by anything else, even another container. You can use any port you want on the left, like 8080:90 or 888:90, then use localhost:888 when testing

docker container run --publish 80>80 --detach nginx (detach tells docker to run a container in the background, and it returns the unique container id. Everytime you run another container, you get a unique container id.)

docker container ls
docker container stop container_id
  - (only need enough of the container id to yeild an unique id string)
container id is unique and created for us, the name is also required to be unique. Unless specified the names are generated randomly from adjectives and notable hackers/scientists.
docker container run --publish 80:80 --detach --name webhost nginx
docker container logs webhost
docker container top CONTAINER
docker container --help

docker container run (always starts a new container)
docker container start (to start an existing stopped one)

docker container rm container_id
docker container rm -f container_id
docker container ls -a

What happens when your run 'docker container run'
1. Looks for that image locally in the image cache, doesn't find anything
2. Then looks in remote image (defaults to Docker Hub)
3. Downloads the altest version (nginx:latest by defualt)
4. Creates a necontainer based on that image and prepares to start
5. gives it a virtual IP on a private network inside docker engine
6. Opens up port 80 on host and forwards to port 80 in container


