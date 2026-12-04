# Day 2: Build Your Own Whale 🐳

> **Goal:** Build my own Docker image containing a simple website, run it in a container, and open it in a browser.

## What I set out to do

On Day 1, I ran images that were already made. On Day 2, I wanted to take the next step and make an image of my own. I used a small HTML page as the website, Apache to serve it, and a Dockerfile to describe how to put them together.

By the end of this exercise, I wanted to:

- Understand how a Dockerfile, image, and container fit together.
- Create a simple website and put it in the Apache document folder.
- Build and name a custom image.
- Start a container and make the website available through a browser port.
- Know what to check if the build, container, or webpage does not work.

## 1. What I learned

Day 1 was about running an image that someone else had created. On Day 2, I created my own image using a **Dockerfile**.

| Docker term | Beginner-friendly meaning |
|---|---|
| **Dockerfile** | A recipe containing instructions for building an image. |
| **Image** | The packaged template Docker uses to create a container. |
| **Container** | An instance created from an image. It runs the application. |

I remember it this way: **Dockerfile = recipe, image = packaged result, container = running instance.**

A Dockerfile makes the build repeatable. Docker needs build instructions to know what to start with and which files to include. For this project, the instructions are in a file named `Dockerfile`.

### How the pieces fit together

The website is a file on my computer. The Dockerfile tells Docker to start from an Apache image and copy that website into Apache's document directory. Docker builds those instructions into a new image. When I run that image, Docker creates a container, and Apache serves the copied page from inside it.

```text
index.html + Dockerfile
          |
          | docker build
          v
my-first-website:1.0 (image)
          |
          | docker run
          v
day2-web (container running Apache)
          |
          | port 8080 on my computer -> port 80 in the container
          v
     browser page
```

The image contains the website version that was present at build time. The running container is created from that image; it does not automatically track edits to the original file on my computer.

## 2. Create the project files

I organised the project like this. `Day2.md` is in the repository root, while the website files and screenshots are inside the `Day2` folder.

```text
Docker-Challenge/
├── Day2.md
└── Day2/
    ├── Dockerfile
    ├── index.html
    └── Screenshots/
```

From the repository root in PowerShell, I can open the project folder with:

```powershell
Set-Location .\Day2
Get-Location
Get-ChildItem
```

`Get-Location` shows the folder where commands will run, and `Get-ChildItem` lists its files. I need to run the Docker build from `Day2`, because the final `.` in the build command means "use this current folder as the build context." The Dockerfile and `index.html` both need to be in that context for these instructions to work.

I created `index.html` with a page title, a welcome heading, my name, and a short introduction. HTML elements such as `<h1>` make headings and `<p>` makes paragraphs. This is the page Apache will return when a browser requests the website.

The Dockerfile and the HTML file have different roles: `index.html` is the content I want to show, while the Dockerfile explains how to package that content with a web server.

**Screenshot — project files:**

![Day 2 project folder](Day2/Screenshots/01-project-folder.png)

## 3. Create the Dockerfile

I created a file named exactly `Dockerfile` (without a `.txt` extension) in the same folder as `index.html`.

```dockerfile
FROM httpd:2.4
COPY index.html /usr/local/apache2/htdocs/
```

What the two instructions mean:

- `FROM httpd:2.4` tells Docker to start with the official Apache web-server image. Apache is the software that serves my webpage.
- `COPY index.html /usr/local/apache2/htdocs/` copies my webpage into the folder where this Apache image looks for website files.

Docker knows the destination because the official `httpd` image is already configured to serve files from `/usr/local/apache2/htdocs/`.

The `FROM` instruction is the base of my image: I do not need to install and configure Apache myself. The `COPY` instruction adds my page to that base image at build time. The source path, `index.html`, is relative to the build context, which is why the command should be run from the folder containing both files.

The filename matters: Docker expects `Dockerfile` by default, with no `.txt` extension. If Windows hides file extensions, I can use `Get-ChildItem` in PowerShell to check the actual name.

**Screenshot — Dockerfile and HTML:**

![Dockerfile and index.html](Day2/Screenshots/02-dockerfile-created.png)

## 4. Build my custom image

In the terminal, I made sure I was inside the `Day2` folder and ran:

```powershell
docker build -t my-first-website:1.0 .
```

- `docker build` asks Docker to build an image.
- `-t my-first-website:1.0` gives the image a name and version tag.
- `.` tells Docker to use the current folder as the build context. Docker can find the Dockerfile and the HTML file there.

Docker reads the Dockerfile, uses `httpd:2.4` as the starting image, copies in `index.html`, and saves the result as `my-first-website:1.0`. The first build may download the Apache image; Docker can reuse it for later builds.

The name before the colon, `my-first-website`, identifies the image, and `1.0` is its tag. A tag helps me refer to a particular version. The dot at the end is important: it sends the current folder's files as the build context.

I checked that my image existed and had the expected name with:

```powershell
docker images
```

If the build succeeds, the output from `docker images` should include `my-first-website` with the `1.0` tag. The image is the packaged result; it is not itself the running website. I still need to start a container from it.

If a build fails, I can check the first error in the build output, confirm I am in the `Day2` folder, and verify that the filenames are exactly `Dockerfile` and `index.html`.

**Screenshot — custom image built:**

![Custom Docker image](Day2/Screenshots/03-custom-image-built.png)

## 5. Run the container and open the website

I created and started a container from my image using:

```powershell
docker run -d -p 8080:80 --name day2-web my-first-website:1.0
```

Here is what each part does:

- `docker run` creates and starts a container.
- `-d` runs it in the background.
- `--name day2-web` gives the container an easy-to-remember name.
- `-p 8080:80` connects port `8080` on my computer to port `80` inside the container, where Apache listens.
- `my-first-website:1.0` is the image used to create the container.

The port format is **computer port : container port**. This mapping lets my browser reach Apache inside the container.

The container gets the name `day2-web`, so I can use that name in later commands instead of looking up its generated ID. The `-d` option runs it in the background and returns me to the terminal. Port `80` is the web-server port inside the container; I publish it as `8080` on my computer so it does not need to use the same port number.

I checked that the container was running with:

```powershell
docker ps
```

`docker ps` lists running containers. I can check that `day2-web` appears and that its port mapping includes `8080->80`. To include stopped containers too, I can use `docker ps -a`.

Then I opened this address in my browser:

[http://localhost:8080](http://localhost:8080)

If the page appears, the image, container, Apache server, and port mapping are working together.

When I visit `localhost:8080`, the request reaches port `8080` on my computer. Docker forwards it to port `80` in the container, where Apache serves `index.html`. Seeing my custom text in the browser confirms that the image was built from the intended files and the port is reachable.

**Screenshot — running container:**

![day2-web container running](Day2/Screenshots/04-container-running.png)

**Screenshot — website in the browser:**

![Website running at localhost:8080](Day2/Screenshots/05-website-running.png)

## 6. Troubleshooting and useful checks

I learned that it is easier to find a problem when I check each part separately.

I can work through the setup in layers:

1. **Docker available?** Run `docker version` and confirm it shows both client and server information.
2. **Correct files and folder?** Run `Get-Location` and `Get-ChildItem` from PowerShell.
3. **Image built?** Run `docker images` and look for `my-first-website:1.0`.
4. **Container running?** Run `docker ps`; use `docker ps -a` if it is not listed.
5. **Port published?** Run `docker port day2-web`.
6. **Apache output or errors?** Check `docker logs day2-web`.
7. **Browser request working?** Open `http://localhost:8080` and confirm the page is the expected one.

| Problem or question | What I can check or do |
|---|---|
| Docker command is not working | Make sure Docker Desktop is running, then use `docker version` to check the client and server. |
| Docker cannot find my files | Run `Get-Location` and `Get-ChildItem`. Make sure I am inside `Day2` and that the files are named `Dockerfile` and `index.html`. |
| The container name is already in use | Run `docker ps -a` to find the existing `day2-web` container. Start it with `docker start day2-web`, or remove it if I no longer need it. |
| The website does not open | Check `docker ps`, `docker port day2-web`, and `docker logs day2-web`. Confirm the port mapping is `8080:80`. |
| Port 8080 is already in use | Try another free computer port, for example `-p 8081:80`, then visit `http://localhost:8081`. |

### An important lesson: stop is not delete

Stopping and removing a container are different operations. I can stop the website without deleting its container:

```powershell
docker stop day2-web
```

This **stops** the container, but it does not delete it or remove the image. The stopped container can still be seen with `docker ps -a`. I can start it again with:

```powershell
docker start day2-web
```

These commands do different jobs:

| Command | Meaning |
|---|---|
| `docker stop day2-web` | Stops the container. |
| `docker start day2-web` | Starts the stopped container again. |
| `docker rm day2-web` | Deletes the stopped container. |
| `docker rmi my-first-website:1.0` | Deletes the image, once no container is using it. |

If I want to start the same container again, `docker start day2-web` reuses that container. If I want to use an image I just rebuilt, I need a new container because the existing container was created from the previous image version.

## 7. What happens when I change the HTML file?

Docker copied `index.html` into the image when I built it. Editing the copy on my computer does not automatically update the existing image or container.

To see my changes, I need to:

1. Edit and save `index.html`.
2. Rebuild the image:

   ```powershell
   docker build -t my-first-website:1.0 .
   ```

3. Remove the old container and create a new one from the updated image:

   ```powershell
   docker rm -f day2-web
   docker run -d -p 8080:80 --name day2-web my-first-website:1.0
   ```

4. Refresh `http://localhost:8080` in the browser.

The rebuild updates the image tag, but a container that is already running continues to use the image it was created from. Removing that old container and running a new one makes the updated image take effect. The `docker rm -f` command force-removes the named container, so I should use it only when I am ready to replace that container.

### My reflection

The biggest thing I learned was how the pieces fit together: I wrote a webpage, used a Dockerfile to package it with Apache, built an image, and ran a container from that image. I also understood port mapping and learned that stopping a container does not delete it. Finally, I learned that changing my local HTML file means I must rebuild the image and recreate the container before the website uses the new version.

## References

- [Docker Docs — Dockerfile overview](https://docs.docker.com/build/concepts/dockerfile/)
- [Docker Docs — Build, tag, and publish an image](https://docs.docker.com/get-started/docker-concepts/building-images/build-tag-and-publish-an-image/)
- [Docker Docs — Running containers](https://docs.docker.com/engine/containers/run/)
- [Docker Docs — Build and share your own images](https://docs.docker.com/learn/paths/build-and-share-your-own-images/)
- [DigitalOcean — Apache Web Server Dockerfile](https://www.digitalocean.com/community/tutorials/apache-web-server-dockerfile)
- [Stack Overflow — Uploading HTML files to Apache in Docker](https://stackoverflow.com/questions/72896348/how-to-upload-html-files-to-apachewebserver-running-on-docker)

---

**Day 2 takeaway:** A Dockerfile tells Docker how to build an image, and the image is used to run a container. I can now package and launch my own simple website with Docker. 🐳
