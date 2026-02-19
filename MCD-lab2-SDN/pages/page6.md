
# Chapter 6

# Clean up your lab resources

## 6.1 Remove all Docker containers

If you want to repeat the lab, you can remove all the Docker containers while keeping the Docker images on the EC2
instance by running the following commands:

```bash
$ docker stop $(docker ps -a -q)
$ docker rm $(docker ps -a -q)
```
## 6.2 Remove lab resources

If you are done with all lab steps and just want to finish, please go ahead and delete the AWS EC2 instance from your AWS account.

**Congratulations!** You have successfully implemented an virtual SDN overlay on top of the AWS network, and used the Frenetic to control the default network routing between the nodes in your topology.

<!--
<a href="#" class="previous">&laquo; Previous</a>
<p align = "right"><a href="#" class="next">Next &raquo;</a></p>-->