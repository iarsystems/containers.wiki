There are scenarios in which a customized container image is necessary for adding tools, scripts and resources.

# The simplest: a new Dockerfile
In a new Dockerfile, a pre-exisitng image can be used as base image. As an example, for Arm:
```dockerfile
FROM ghcr.io/iarsystems/arm:9.60.4-st

RUN apt update && apt install python
```
Then build your new custom image.

