# Day 2: Build Your Own Whale 🐳

> **Goal:** Build my own Docker image containing a simple website, run it in a container, and open it in a browser.

## 1. What I learned

Day 1 was about running an image that someone else had created. On Day 2, I created my own image using a **Dockerfile**.

| Docker term | Beginner-friendly meaning |
|---|---|
| **Dockerfile** | A recipe containing instructions for building an image. |
| **Image** | The packaged template Docker uses to create a container. |
| **Container** | An instance created from an image. It runs the application. |

I remember it this way: **Dockerfile = recipe, image = packaged result, container = running instance.**

A Dockerfile makes the build repeatable. Docker needs build instructions to know what to start with and which files to include. For this project, the instructions are in a file named `Dockerfile`.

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

I created `index.html` with my name, a welcome heading, a short introduction, and an emoji. This is the page Apache will display in the browser.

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

I checked that my image existed with:

```powershell
docker images
```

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

I checked that the container was running with:

```powershell
docker ps
```

Then I opened this address in my browser:

[http://localhost:8080](http://localhost:8080)

If the page appears, the image, container, Apache server, and port mapping are working together.

**Screenshot — running container:**

![day2-web container running](Day2/Screenshots/04-container-running.png)

**Screenshot — website in the browser:**

![Website running at localhost:8080](Day2/Screenshots/05-website-running.png)

## 6. Troubleshooting and useful checks

I learned that it is easier to find a problem when I check each part separately.

| Problem or question | What I can check or do |
|---|---|
| Docker command is not working | Make sure Docker Desktop is running, then use `docker version` to check the client and server. |
| Docker cannot find my files | Run `Get-Location` and `Get-ChildItem`. Make sure I am inside `Day2` and that the files are named `Dockerfile` and `index.html`. |
| The container name is already in use | Run `docker ps -a` to find the existing `day2-web` container. Start it with `docker start day2-web`, or remove it if I no longer need it. |
| The website does not open | Check `docker ps`, `docker port day2-web`, and `docker logs day2-web`. Confirm the port mapping is `8080:80`. |
| Port 8080 is already in use | Try another free computer port, for example `-p 8081:80`, then visit `http://localhost:8081`. |

### An important lesson: stop is not delete

I ran:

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
