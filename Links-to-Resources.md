### Docker

### `docker run` with `--init`
  * [Docker docs: Specify an init process](https://docs.docker.com/engine/reference/run/#specify-an-init-process)
  * [SO: How to use --init parameter in docker run](https://stackoverflow.com/questions/43122080/how-to-use-init-parameter-in-docker-run)
  * [baseimage-docker (A good explanation of why you'd want to)](https://phusion.github.io/baseimage-docker/)
  * [tini](https://github.com/krallin/tini)
  * [Choosing an init process for multi-process containers](https://ahmet.im/blog/minimal-init-process-for-containers/)
  * [s6](https://skarnet.org/software/s6/index.html)
  * [Docker and the PID 1 zombie reaping problem](https://blog.phusion.nl/2015/01/20/docker-and-the-pid-1-zombie-reaping-problem/)
  * [Container cannot connect to Upstart #1024](https://github.com/moby/moby/issues/1024#)

### s6
* Github repos
  * [s6](https://github.com/skarnet/s6)
  * [s6-rc](https://github.com/skarnet/s6-rc)
* s6 Documentation
  * [S6](https://skarnet.org/software/s6/index.html)
  * [Service directories](http://skarnet.org/software/s6/servicedir.html)
  * [The s6-svc program](http://skarnet.org/software/s6/s6-svc.html)
* s6 Overlay Documentation
  * [s6-overlay 3.x +](https://github.com/just-containers/s6-overlay)
  * [s6-overlay README 2.2.0.3](https://github.com/just-containers/s6-overlay/blob/51467be3d14568e821d018fbb6ffeaf79479ef80/README.md)
  * [init.txt](https://github.com/just-containers/s6-overlay/blob/master/doc/init.txt)
  * [Binary not found in PATH when using with-contenv #388](https://github.com/just-containers/s6-overlay/issues/388)
* Trouble shooting
  * [Accessing environment variables from within scripts](https://github.com/just-containers/s6-overlay/issues/46)
* Basics articles
  * [S6 Made Easy, with the S6 Overlay](https://tutumcloud.wordpress.com/2015/05/20/s6-made-easy-with-the-s6-overlay/)
     * [Docker and S6 – My New Favorite Process Supervisor](https://tutumcloud.wordpress.com/2014/12/02/docker-and-s6-my-new-favorite-process-supervisor/)
     * [The 5 Most Important Things I’ve Learned From Using Docker](https://tutumcloud.wordpress.com/2014/10/28/the-5-most-important-things-ive-learned-from-using-docker/)
  * [Basic setup for s6 and s6-overlay in Docker](http://www.greg-gilbert.com/2017/05/basic-setup-for-s6-and-s6-overlay-in-docker/)
  * [Managing multi-process applications in containers using s6](https://kreuzwerker.de/en/post/managing-multi-process-applications-in-containers-using-s6)
  * [Multiprocess Containers with S6 Overlay](https://www.tonysm.com/multiprocess-containers-with-s6-overlay/)
* s6-rc
  * [s6-rc FAQ](https://skarnet.org/software/s6-rc/faq.html)
  * [The s6-rc-compile program](https://skarnet.org/software/s6-rc/s6-rc-compile.html)
  * [Writing a service script](https://github.com/just-containers/s6-overlay#writing-a-service-script)
  * [Logging](https://github.com/just-containers/s6-overlay#logging)
  * [How to setup a local s6-rc database and plug it into the supervision tree](https://forum.artixlinux.org/index.php/topic,3067.0.html)
  * [Gentoo's s6-rc page (esp. Managed Services)](https://wiki.gentoo.org/wiki/S6-rc)
* Other
  * [Building a skarnet.org s6 Init System](https://danmc.net/posts/s6-1/)
  * [Add online docs as man pages](https://qbsd.io/getting-started-with-s6-rc-on-freebsd.html)
  * [SO: s6 overlay s6-svc supervisor not listening](https://stackoverflow.com/a/65865358)

### Execline
* [The execlineb program](https://skarnet.org/software/execline/execlineb.html)
* [Getting Started with Execline Scripting](https://danyspin97.org/blog/getting-started-with-execline-scripting/)
* [Execline 101](http://www.troubleshooters.com/linux/execline.htm)
* System Path and other Environment Variables
   * [Accessing environment variables from within scripts](https://github.com/just-containers/s6-overlay/issues/46)
   * [Execline 101 - Command Line Arguments](http://www.troubleshooters.com/linux/execline.htm#cmdargs)
   * [SE: Add a path in $PATH globally for every user](https://unix.stackexchange.com/questions/104727/add-a-path-in-path-globally-for-every-user)
   * [SE: What do the scripts in /etc/profile.d do?](https://unix.stackexchange.com/questions/64258/what-do-the-scripts-in-etc-profile-d-do)