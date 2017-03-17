# RTFD
I essentially followed the steps at this [tutorialspoint](https://www.tutorialspoint.com/zookeeper/zookeeper_installation.htm)

## Running zookeeper
I ended my WORKDIR in /opt/zookeeper-3.4.9 so the command I needed to run was

`bin\zkServer.sh` instead of using `start`. I used `start-foreground`. Using `start` seemed to run and then the Docker container would stop. I am sure I will read why in the future.

With my limited experience in docker I tried

`ENTRYPOINT ["bin/zkServer.sh start-foregroud"]`

However anyone who uses Docker will tell you this is wrong.

Instead from the [Docker Best Practices](https://docs.docker.com/engine/userguide/eng-image/dockerfile_best-practices/#entrypoint) I ended up with the following.

`ENTRYPOINT ["bin/zkServer.sh"]`

`CMD ["start-foreground"]`

## Opening the ports
I had originally put EXPOSE for my ports in the Dockerfile, however that doesn't expose the ports and I read up on that on the [networking post](https://www.ctl.io/developers/blog/post/docker-networking-rules/) from Century Link.

In the end I add `-p 2181:2181` to my `docker run` command.