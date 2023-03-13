# Running the pyCSEP jupyter notebook

## Install Docker on your computer

Retrieve a Docker client from the Docker home page:
[Docker Home Page](https://docker.com)

## Clone this repo on your computer

$ git clone https://github.com/sceccode/create_pycsep_docker

## Create a "target" subdirectory

After cloning this repository, create a subdirectory called ./target
This directory will be the place that output files are saved on your computer.

## Run the "run_pycsep_jup.sh script

From a terminal windown on your computer, run the script "./run_pycsep_jup.sh

```
(base) maechlin@Philip-James-MacBook create_pycsep_docker % ./run_pycsep_jup.sh 
Unable to find image 'sceccode/pycsep_jup:latest' locally
latest: Pulling from sceccode/pycsep_jup
76769433fd8a: Pull complete 
a4547ba0a6da: Pull complete 
5d6f0ecb2e14: Pull complete 
4f4fb700ef54: Pull complete 
6c7e491f130a: Pull complete 
adedd508310d: Pull complete 
5050fb91a787: Pull complete 
a5310220d448: Pull complete 
b613d1ae90a6: Pull complete 
46292024d69f: Pull complete 
Digest: sha256:3ba9f2f4466dd1206dd8e466c9655ebb6e5fa5562a2baf0a5aba9566cfc8a7a5
Status: Downloaded newer image for sceccode/pycsep_jup:latest
[I 23:53:49.400 NotebookApp] Writing notebook server cookie secret to /home/csepuser/.local/share/jupyter/runtime/notebook_cookie_secret
[I 23:53:49.651 NotebookApp] Serving notebooks from local directory: /home/csepuser/target
[I 23:53:49.651 NotebookApp] Jupyter Notebook 6.5.2 is running at:
[I 23:53:49.651 NotebookApp] http://3f8a8afe67c2:8888/?token=ff003b06a352844e0cf9ff5fdbe9d602603dd7819637047c
[I 23:53:49.651 NotebookApp]  or http://127.0.0.1:8888/?token=ff003b06a352844e0cf9ff5fdbe9d602603dd7819637047c
[I 23:53:49.651 NotebookApp] Use Control-C to stop this server and shut down all kernels (twice to skip confirmation).
[C 23:53:49.654 NotebookApp] 
    
    To access the notebook, open this file in a browser:
        file:///home/csepuser/.local/share/jupyter/runtime/nbserver-1-open.html
    Or copy and paste one of these URLs:
        http://3f8a8afe67c2:8888/?token=ff003b06a352844e0cf9ff5fdbe9d602603dd7819637047c
     or http://127.0.0.1:8888/?token=ff003b06a352844e0cf9ff5fdbe9d602603dd7819637047c
```

## Open a browser on your computer

Open a browser on your computer then paste the notebook URL into your browser address.

## Paste the URL into your browser address:

Copy the URL given in the last line above: In this case above, the correct URL was: (http://127.0.0.1:8888/?token=ff003b06a352844e0cf9ff5fdbe9d602603dd7819637047c). When you run the docker image, the URL you see will be different. Then paste this URL into your browser address.

## Click on the jupyter notebook

When you see the juypter notebook appear in your browser, click on the notebook to view the pyCSEP training materials.


## Information about the Docker Images and Notebooks:

A Docker container created from this pycsep requires that a subdirectory, called "target" exists where the docker
pycsep is invoked. This ./target subdirectory will be mounted in the image, and output results will be written
there, so they are exchanged with the docker image.

## Command to run notebook inside container is:

The run_pycsep_jup.py script, starts the docker image with commands that will open a ports between the container and the host computer. It starts the Docker container with a command like this: docker run -it -p 8888:8888 image:version

The Dockefile contains instructions to start the jupyter notebook with the following commands, inside the Container : jupyter notebook --ip 0.0.0.0 --no-browser --allow-root

When the docker images starts, it prints a URL in the terminal window. The user then can copy that url and paste it into a browser on their computer, and jupyter notebook, with pycsep installed is available and accessible in their browser. The inputs and results are exchanged between the notebook and the users computer through the a subdirectory called ./target which is directory that is accessible both inside the container, and on the users computer.
