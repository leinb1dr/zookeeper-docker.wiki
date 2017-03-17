# Installing Java on Debian Jessie
I decided to use Debian and the latest release was Jessie at the time of writing.
I thought it would be easy...

## Getting the java8-installer
There were two ways I found to do this and only one worked for me.
I found the following sources that helped me on my way.

### Failed attempt
I tried to use what I found on https://github.com/dockerfile/java/tree/master/oracle-java8

However Ubuntu != Debian and the Docker file there did not help.

First I ran into an error that "add-apt-repository" was not a command. This was solved by adding apt-get install -y software-properties-common

Answer found here: http://unix.stackexchange.com/questions/45879/how-to-add-repository-from-shell-in-debian

In the end I have up on a 404 from the "add-apt-repository -y ppa:webupd8team/java"

### Successful attempt
After getting frustrated on the 404 I came across this GitHub repo from [William-Yeh](https://github.com/William-Yeh/docker-java8). I was able to follow a link from his Docker file to [webpub8](http://www.webupd8.org/2014/03/how-to-install-oracle-java-8-in-debian.html).

This gave me enough information to build the portion of my docker file to run java.