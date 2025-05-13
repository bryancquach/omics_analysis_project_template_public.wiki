# Overview

To ensure cross-platform and cross-team consistency in software versions and environments used for analyses, repositories created from this template rely on the use of Docker containers for executing analysis tasks. This page provides resources on building and using Docker images within the template repository structure. The following are some topic areas covered:
* Brief overview of Docker.
* Constructing Dockerfiles that can run [Jupyter Lab](https://jupyter.org/) on your laptop or from an AWS EC2 instance.
* Constructing Dockerfiles for containers that have a fixed version of R, R packages, and Python packages. Without some of the specific syntax mentioned in this guide, _**software versions can unintentionally change if containers are built at varying timepoints from the same Dockerfile.**_
* Building Docker images for the [x86-64](https://en.wikipedia.org/wiki/X86-64) CPU architecture that can also be run with Mac OS laptops that use [ARM64](https://en.wikipedia.org/wiki/AArch64) architecture.
* Starting a Docker container with the repository directory structure mounted for reading and writing.
* Starting a Docker container that can utilize pre-configured AWS credentials on the host machine.
* Code linting Python and R scripts with the `code_linter` Docker container.

## What is Docker?

Docker is a software platform for containers, more technically known as [operating-system level virtualization](https://en.wikipedia.org/wiki/Container_(virtualization)). Containers are virtual environments that run like other processes on a host system. They are similar to virtual machines but more lightweight and less demanding on host system CPU and memory resources. _**A container houses all the software and library dependencies needed to run a specific application, software, or script.**_

### Benefits of containers
* **Flexible:** Everything from simple scripts to elaborate applications can be containerized.
* **Lightweight:** Containers use and share host resources without incorporating demanding intermediary resource management layers between the container and the host.
* **Interchangeable:** Applications built on containers can be upgraded and updated on-the-fly.
* **Portable:** You can build container images locally, deploy them to the cloud, and run them on any computer that has Docker installed regardless of the host operating system. 
* **Scalable:** Multiple copies of a Docker container can be created quickly and used simultaneously.
* **Stackable:** Docker containers can be used together as interacting entities to form a composite application or software.

### Terminology: image vs. container

This guide will use the terms _image_ and _container_ extensively. As defined in the Docker documentation:
>A container is launched by running an image. An image is an executable package that includes everything needed to run an application--the code, a runtime, libraries, environment variables, and configuration files.
>
>A container is a runtime instance of an image--what the image becomes in memory when executed.

For more information about Docker, see the [Docker User Guide](https://github.com/RTIInternational/biocloud_docker_tools/wiki/Docker-User-Guide) within the non-enterprise RTI GitHub account. Note that the linked guide also includes information on using Docker containers in a framework that extends beyond the structure of this template repository. The information below will be more pertinent for using Docker containers within the template repository framework.

---
## Constructing Dockerfiles

<details>

<summary>Expand for section details</summary><br />

As you read through this section, an overarching concept that may help demistify Dockerfiles is that they are essentially a sequential list of command line linux commands for installing and configuring software. There is some Dockerfile specific syntax, usually at the beginning of a line like `RUN` or `COPY`, but it may be helpful to think of the file as an automated list of commands you would otherwise run interactively in a linux environment.

Dockerfiles are version controlled within the repository under `src/docker/*` with each Docker image having its own subdirectory. Dockerfiles used within the template repository structure are designed with analysis modularization in mind. In other words, analyses are broken down into smaller tasks that each use their own Docker image. For example, you may have a different Docker container for executing a WDL RNA-seq read mapping workflow, running quality control, statistical testing for differential gene expression, and conducting gene set enrichment analysis. Although usually not strictly necessary, it can simplify Dockerfile building and manuscript development to use consistent software versions across Docker images for a repository (e.g., using the same version of R across images). It is also recommended to create a separate git branch for each Dockerfile that can be merged back into the main development branch after the Docker image is successfully built.

The general Docker image development process from within a repo is:

1. Checkout a new git repo branch called `docker_<docker_image_name>` that branches from the base development branch.
1. Create a Docker image directory at `src/docker/<docker_image_name>`.
1. Identify all the software needed for your analysis that will go into the Docker image.
1. Create a Dockerfile at `src/docker/<docker_image_name>/Dockerfile` that incorporates your software requirements.
1. Use `docker build` or `docker buildx build` to create a Docker image from the Dockerfile.
1. Verify that all software was installed and can be loaded successfully.
1. Push Docker image to DockerHub.
1. Update `src/docker/README.md` with details on your Docker image and software of note.
1. Commit and push Dockerfile and README changes.
1. Submit a pull request to merge the Docker git repo branch back into the base development branch.

### Dockerfile location

Each Docker image you plan to build should get its own subdirectory within `src/docker/` that contains the Dockerfile for the image. For example, a Docker image for differential expression analysis named `dge_analysis` would have the subdirectory `src/docker/dge_analysis`. Dockerfiles should always be named `Dockerfile`, so this organization scheme prevents name conflicts.

### Including JupyterLab and Python

When literate programming is needed for an analysis, having JupyterLab as part of a Docker image can be useful. For those that use RStudio and R Markdown, that environment should also be implementable within Docker, but this wiki does not cover how to set that up (though it should be conceptually similar). A template Dockerfile is provided at `src/docker/dockerfile_template/Dockerfile` with example code for creating a Dockerfile that includes JupyterLab. The template makes use of a [parent/base image](https://docs.docker.com/glossary/#parent-image) from [Docker Stacks minimal-notebook](https://jupyter-docker-stacks.readthedocs.io/en/latest/) that has JupyterLab and Python3 already configured in an Ubuntu environment. Full details on what else is installed on the parent image can be found [here](https://jupyter-docker-stacks.readthedocs.io/en/latest/using/selecting.html). The recommended operating system for repo Docker images is Ubuntu since it is a well-supported and popular Linux distribution, and this simplifies the installation of Docker, and R if desired. As a general recommendation, the same version of Ubuntu should be used across all the images in your repository. This helps to ensure that the same software and packages are available across images, reducing a potential source of errors.

Jupyter Notebooks within Jupyter Lab have default settings that you may wish to permanently change. This can be done by modifying the `src/docker/jupyter_settings/overrides.json` JSON file with specifications for the desired parameters. The template Dockerfile at `src/docker/dockerfile_template/Dockerfile` uses a `COPY` command to store this file within the Docker image environment so that those settings load each time a container is created. Descriptions of parameter options for various extensions enabled in Jupyter Lab can be found at `https://github.com/jupyterlab/jupyterlab/blob/4.0.x/packages/<EXTENSION NAME>/schema/tracker.json` where `<EXTENSION NAME>` is the name of the Jupyter Lab extension of interest. In the `overrides.json` file the extension names are after `@jupyterlab/` but before the `:`.


### Integrating R with JupyterLab

Although JupyterLab by default includes a [kernel](https://docs.jupyter.org/en/latest/projects/kernels.html) for making Python notebooks, installing a kernel for R requires additional steps. The template Dockerfile at `src/docker/dockerfile_template/Dockerfile` includes a section for installing R, along with several R packages that are included in the [Docker Stacks r-notebook](https://jupyter-docker-stacks.readthedocs.io/en/latest/using/selecting.html). One of these packages is [IRkernel](https://github.com/IRkernel/IRkernel) which is needed to link R with Jupyter. The code to configure IRkernel is also included in the Dockerfile template. The installation of R uses the [mamba package manager](https://mamba.readthedocs.io/en/latest/), and the R packages are installed using [devtools](https://devtools.r-lib.org/). This approach simplifies the process of specifying and installing specific versions of R and R packages. Mamba installs R using the [r-base](https://anaconda.org/conda-forge/r-base) conda-forge package, so any version of R supported by that package can be specified and installed.

### Installing specific versions of R and Python packages

For reproducible research purposes, it is recommended to always specify the version of the packages you are installing. **_Otherwise, the same Dockerfile built at different timepoints may produce Docker images with unknowingly differing versions of software._** Because R and Python are two of the more commonly used languages for bioinformatics and data science work, the template Dockerfile at `src/docker/dockerfile_template/Dockerfile` includes sections for specifying package versions for these two languages. As mentioned above, the approach for doing this for R packages is to take advantage of `devtools`:

```bash
Rscript -e 'devtools::install_version( \
  package = "<INSERT PACKAGE NAME HERE>", \
  version = "<INSERT PACKAGE VERSION HERE>", \
  repos = "<INSERT PACKAGE REPOSITORY URL HERE>" \
)'

# Example:
# Rscript -e 'devtools::install_version( \
#   package = "tidymodels", \
#   version = "1.1.1", \
#   repos = "https://mirrors.nics.utk.edu/cran/" \
# )'

```

The above code snippet is the backbone of this approach. As long as you know the package name (lettercase matters!), version, and source code repository (`https://mirrors.nics.utk.edu/cran/` for CRAN packages), it behaves similarly to `install.packages()` from the end-user perspective. Sometimes it can be unclear up front what version of R you need to specify in the Dockerfile. This can be resolved by pulling the [Docker Stacks minimal-notebook image](https://hub.docker.com/r/jupyter/minimal-notebook/tags?page=1&name=ubuntu) for the version of Ubuntu you want, starting a container from it, then using mamba to check compatible R versions:

```bash
### Example of identifying R version for Ubuntu 22.04 ###

# Get Docker image for Ubuntu 22.04
docker pull jupyter/minimal-notebook:x86_64-ubuntu-22.04

# Start bash session as sudo user on interactive Docker container from pulled Docker image
docker run --platform linux/amd64 -u root --rm -it jupyter/minimal-notebook:x86_64-ubuntu-22.04 /bin/bash

# List compatible R versions in conda-forge channel from within Docker container bash session
mamba search conda-forge::r-base

```

You may run into a simlar problem with knowing what R package version you can specify, or whether you need to install dependencies as well. The best way to figure this out is to do an interactive, exploratory installation session within Docker. You have a few options for how to do this:

1. **Use the Docker Stacks minimal-notebook image pulled from DockerHub for identifying the R version to install.** For this option, start an interactive bash session as the sudo/root user using the pulled Docker image. Interactively run all the commands inside the bash session (i.e., copy and paste without Dockerfile prefixes like `RUN`) from the "Including R" section of the Dockerfile template at `src/docker/dockerfile_template/Dockerfile`. This installs R pre-requisites, R, and a core set of R packages. At this point you can start R and use `install.packages` or similar to test install the package you want. The R function `utils::packageVersion` will give you the version of an installed package. This should give you the information you need to modify the "Adding R packages" section of the template Dockerfile.

1. **Use a [Docker Stacks r-notebook](https://hub.docker.com/r/jupyter/r-notebook/tags) from DockerHub for the R version you plan to install.** This is similar to the previous option except after you start a bash session in the Docker container, you can immediately start an R session to install packages and check versions. The caveat is that the Docker Stack r-notebook differs slightly from the template Dockerfile in the R pre-requisites and core R packages installed. This may increase the chances that you miss a needed dependency that causes your Dockerfile to fail to build. If this happens you can simply switch to the first option for identifying package versions and dependencies.

1. **Use a `bryancquach/dockerfile_dev` image from DockerHub**. You would use this image similar to the prior options, but different tags of this image correspond to different stages of installation progress in the Dockerfile template. For example, `bryancquach/dockerfile_dev:ubuntu-22.04_r-notebook_x86_64_202402051232` includes all software and configuration up to but not including the point in the template where you install your desired R packages (specifically within an Ubuntu 22.04 environment). This can save up to an hour of initial interactive build time when testing installation of software.

For Python packages, the code snippet below specifies how to install specific versions of packages using mamba:

```bash
RUN mamba install --quiet --yes '<INSERT PACKAGE NAME HERE>=<INSERT PACKAGE VERSION HERE>'

# Example:
# RUN mamba install --quiet --yes 'scikit-learn=1.4.0'

```

By default the [conda-forge](https://anaconda.org/conda-forge) package channel (i.e., package database) is the only one mamba will search. If your package is only available through another channel, the channel can be added using the following command:

```bash
RUN conda config --append channels <CHANNEL NAME> --file /opt/conda/.condarc

# Example:
# RUN conda config --append channels bioconda --file /opt/conda/.condarc
```

### Including the AWS CLI

The AWS command line interface (CLI) enables users to programmatically access AWS resources. Incorporating this into a Dockerfile is fairly straightforward assuming Python and the necessary Linux packages are already installed. The template Dockerfile at `src/docker/dockerfile_template/Dockerfile` includes a section for installing the CLI.

</details>

---
## Building an image

<details>

<summary>Expand for section details</summary><br />

The general workflow for building a Docker image is as follows:
1. Run `git pull` from the main develop branch of your repository to make sure the codebase is updated.
1. Create and switch to a new git branch `docker_<IMAGE NAME>` where `<IMAGE NAME>` is the Docker image name. Remeber to use only lowercase alphanumeric and underscore characters.
1. Create directory `src/docker/<IMAGE NAME>/`.
1. Construct the initial Dockerfile. Commit changes to the repo branch.
1. Use `docker build` or `docker buildx build` to build a Docker image.
1. Check the build logs for any build errors. More complex issues can be debugged by running an interactive Docker session from Docker Stacks minimal-notebook or r-notebook as described in the previous section. Retry the image build and repeat as needed.
1. Verify that all explicitly installed packages will load. This could be done interactively by starting a container from the image. For R environments, this can be better accomplished by modifying and running `src/docker/dockerfile_template/test_r_build.R`.
1. Update `src/docker/README.md`.
1. Push image to DockerHub. Commit changes to the repo branch.
1. Submit pull request to merge the Docker development branch back into the main develop branch.

To build an x86-64/amd64 architecture compatible Docker image, use the following build command _from a machine using the x86-64 architecture_:

```sh
# Working dir must be src/docker
image_name=<IMAGE NAME>
docker build \
  --rm \
  --file ${image_name}/Dockerfile \
  --tag <DOCKERHUB USERNAME>/${image_name}:<TAG> \
  . \
    > ${image_name}/build_stdout.log \
    2> ${image_name}/build_stderr.log
```

The format for `<TAG>` should be `yyyymmddhhmm_x86_64` where the prefix is the timestamp, and the suffix is the computer architecture on which Docker will be run. For example, the tag `202302241705_x86_64` signifies an image built on February 24, 2023 at 17:05 that is compatible with the x86-64 architecture. Note that some computers use the ARM64 architecture, such as some newer models of Apple computers, but these are able to run Docker containers from x86-64 images by using the `docker run --platform linux/amd64` option. On Macs this runs an emulator, Rosetta, to solve the architecture conflict issue. Check the [Docker Desktop installation instructions for Macs with Apple silicon chips](https://docs.docker.com/desktop/install/mac-install/) to ensure that your Docker environment is configured appropriately, mainly that Rosetta is installed. The `<DOCKERHUB USERNAME>` is the DockerHub account that holds/that you want to hold the repository for your image. **_Naming conventions should be only lowercase alphanumeric and underscore characters._** The `build_*.log` files keep a log of your build progress and should be checked after building for any errors. A built image should also be tested by starting a container from it with an interactive bash session, then starting R and/or Python3 and checking that all the packages you specified to install will load.

You can also explicitly specify x86-64 architecture Docker image building using `buildx` as follows:

```sh
# Working dir must be src/docker
image_name=<IMAGE NAME>
docker buildx build \
  --rm \
  --file ${image_name}/Dockerfile \
  --tag <DOCKERHUB USERNAME>/${image_name}:<TAG> \
  --load \
  --platform linux/amd64 \
  . \
    > ${image_name}/build_stdout.log \
    2> ${image_name}/build_stderr.log
```

This can be helpful if you are not using an x86-64 machine. More info about `buildx` can be found [here](https://docs.docker.com/engine/reference/commandline/buildx_build/). Depending on your compute environment, you may need to create a new [builder](https://docs.docker.com/build/builders/). You will know because `docker buildx build` will raise an error telling you that you need to [select a builder](https://docs.docker.com/build/builders/#selected-builder). If needed, you can create a builder using [`docker buildx create`](https://docs.docker.com/engine/reference/commandline/buildx_create/).

For R-based images, once an image is built, the template script `src/docker/dockerfile_template/test_r_build.R` can be copied and updated for a specific image then run as follows:

```sh
# Working dir must be src/docker
image_name=<IMAGE NAME>
docker run \
  --rm \
  -v <PATH TO REPO BASE DIRECTORY>/src/docker/${image_name}:/scratch
  -t <DOCKERHUB USERNAME>/${image_name}:<TAG> \
  Rscript /scratch/test_r_build.R \
    > ${image_name}/build_test_stdout.log \
    2> ${image_name}/build_test_stderr.log

```

Check the log output to verify that the versions of software installed in your image are as expected.

</details>

---

## Starting a container

The process to start a Docker container varies depending on the intended use and compute environment. This section covers the following:

* Running a container non-interactively for situations like calling a script or command-line tool.
* Running a container with an interactive bash session within the container.
* Starting Jupyter Lab within a container locally or on an AWS EC2 instance.
* Starting Jupyter Lab on a ParallelCluster compute node AWS EC2 instance.
* Starting a container with access to host machine AWS credentials.
* Starting a container with access to the host machine network settings.

---

### Non-interactive use

<details>
<summary>Expand for details</summary><br />

When you want to treat a Docker container as a command line executable, use `docker run` _without_ the `-i` option. The general syntax for this is:

```bash
# From host machine command line
repo_name=<GIT REPOSITORY NAME>
docker run \
  --rm \
  --memory <MEMORY VALUE><MEMORY UNIT> \
  --cpus <NUMBER OF CPUS> \
  -v <HOST MACHINE REPO PATH PREFIX>/${repo_name}:/${repo_name} \
  -t <DOCKERHUB USERNAME>/<IMAGE NAME>:<IMAGE TAG> \
  <COMMAND LINE EXECUTABLE>
```

In the above code snippet, the `-t <DOCKERHUB USERNAME>/<IMAGE NAME>:<IMAGE TAG>` and `<COMMAND LINE EXECUTABLE>` components form the backbone of the command. The other options only need to be used if needed. For `--memory`, `<MEMORY VALUE>` is a numeric value for how much host machine memory Docker can use and `<MEMORY UNIT>` is one of `b`, `k`, `m`, `g`, to indicate bytes, kilobytes, megabytes, or gigabytes, respectively. For `--cpus`, `<NUMBER OF CPUS>` is an integer that dictates how many host machine CPUs Docker can use. More sophisticated resource management options are detailed [here](https://docs.docker.com/config/containers/resource_constraints/).

The `-v` option is needed when you want to make data or code on the host machine accessible inside the Docker container. `<HOST MACHINE REPO PATH PREFIX>` is the full directory path on the host machine where your git repository is located. For example, if your git repo named `git_repo1` was cloned to your computer into `/shared/` then `-v /shared/git_repo1:/git_repo1` would mirror your repository directory to `/git_repo1` inside the Docker container. All files and subdirectories within `/shared/git_repo1` would be visible inside the Docker container. Any files written to `/git_repo1/` by code executed inside the Docker container will become accessible on the host machine under `/shared/git_repo1`.

The Docker image specification `-t <DOCKERHUB USERNAME>/<IMAGE NAME>:<IMAGE TAG>` is the same as described for `docker buildx build --tag` in the previous section about building Docker images. `<COMMAND LINE EXECUTABLE>` is a string for the command-line call that Docker makes inside the container.

#### Example

The code snippet below is an example of converting a SAM file to BAM format by running the SAMtools `view` command. Suppose SAMtools is run using tag/version `202401251430_x86_64` of a container available on DockerHub through user `rtibiocloud` and container repository `samtools`. Also assume the following would be the specifications for the example:

* Input file: example.sam
* Input file location on host machine: /shared/git_repo1/data/raw/
* Desire output file path and filename on host machine: /shared/git_repo1/data/processed/example.bam
* CPU requirement: 1 CPU
* RAM requirement: 1 GB

Given this information the command to run SAMtools `view` would be:

```bash
# Docker example command
repo_name=git_repo1
docker run \
  --rm \
  --memory 1g \
  --cpus 1 \
  -v /shared/${repo_name}:/${repo_name} \
  -t rtibiocloud/samtools:202401251430_x86_64 \
  samtools view -b -o /${repo_name}/data/processed/example.bam /${repo_name}/data/raw/example.sam
```

In this example the input data is visible to the Docker container through `/${repo_name}` and the output file is written there as well. On the host machine the output file will then be visible under `/shared/${repo_name}`. 

Non-interactive use of Docker containers is also useful for custom scripts that you write for a specific analysis in `analysis/*/*/*/code/` or that you store in `src/`. For example, suppose you had a repository named `git_repos1`. If you had a custom Python script at `/shared/git_repos1/src/python/my_script.py` that accepts a single text file as input and for which the Docker container `xyz/my_container:202401251520_x86_64` had all the dependencies, you could run the script as follows:

```bash
# Docker example command
repo_name=git_repo1
docker run \
  --rm \
  -v /shared/${repo_name}:/${repo_name} \
  -t xyz/my_container:202401251520_x86_64 \
  python3 /${repo_name}/src/python/my_script.py /${repo_name}/data/processed/input.txt
```

</details>

---

### Interactive use

<details>
<summary>Expand for details</summary><br />

#### Starting a bash session

To start an interactive bash session within a Docker container, the `-i` option is needed:

```bash
# From host machine command line
repo_name=<GIT REPOSITORY NAME>
docker run \
  --rm \
  --memory <MEMORY VALUE><MEMORY UNIT> \
  --cpus <NUMBER OF CPUS> \
  -v <HOST MACHINE REPO PATH PREFIX>/${repo_name}:/${repo_name} \
  -i \
  -t <DOCKERHUB USERNAME>/<IMAGE NAME>:<IMAGE TAG> \
  /bin/bash
```

The placeholders have the same definitions as described for the non-interactive mode. Here `/bin/bash` is the command that the container executes which will start an interactive bash session within your command-line terminal.

#### Launching Jupyter Lab locally from within Docker

For Docker containers with Jupyter Lab included, starting a Jupyter Lab session on your local machine can be accomplished by calling:

```bash
# From host machine command line
repo_name=<GIT REPOSITORY NAME>
docker run \
  --rm \
  -p <HOST MACHINE PORT NUMBER>:8888 \
  --memory <MEMORY VALUE><MEMORY UNIT> \
  --cpus <NUMBER OF CPUS> \
  -v <HOST MACHINE REPO PATH PREFIX>/${repo_name}:/${repo_name} \
  -t <DOCKERHUB USERNAME>/<IMAGE NAME>:<IMAGE TAG> \
  jupyter lab /<repo_name>
```

The placeholders have the same definitions as described for the non-interactive mode. The `-p` option is crucial here to allow Jupyter to send data to a network port on the host machine, which allows you to open the Jupyter Lab interface on your web browser. By default Jupyter uses port 8888 for user access to the browser interface, so `-p <HOST MACHINE PORT NUMBER>:8888` tells Docker to forward any data being sent from port 8888 inside the container by Jupyter Lab to `<HOST MACHINE PORT NUMBER>` on the host machine. `<HOST MACHINE PORT NUMBER>` can be any port number not in use by the host machine. When starting a Jupyter Lab session, part of the command line output will look something like this:

```
[C 2024-01-26 19:55:15.292 ServerApp]

    To access the server, open this file in a browser:
        file:///home/jovyan/.local/share/jupyter/runtime/jpserver-7-open.html
    Or copy and paste one of these URLs:
        http://3d53dae88af1:8888/lab?token=78fad80fe07c915ba923499e039b563c87b69fa855592fea
        http://127.0.0.1:8888/lab?token=78fad80fe07c915ba923499e039b563c87b69fa855592fea
```

The URLs are what are used to open the Jupyter Lab interface, however the network port 8888 is included in the URL by default. If we were to set `<HOST MACHINE PORT NUMBER>` to be 8895, then you would need to substitute 8888 with 8895 in the URLs to become `http://3d53dae88af1:8895/lab?token=78fad80fe07c915ba923499e039b563c87b69fa855592fea` and `http://127.0.0.1:8895/lab?token=78fad80fe07c915ba923499e039b563c87b69fa855592fea`. Note that for simplicity if you use `-p 8888:8888` then the URLs do not need to be modified before pasting into the web browser.

</details>

---

### Providing Docker with AWS credentials

<details>

<summary>Expand section for details</summary><br />

If your Docker image has the AWS CLI installed and the host machine where Docker is run has an AWS account configured already, you can pass AWS credentials to the Docker container using the `-v` option for `docker run`. When AWS is configured on a computer, the configuration information is typically stored in the user's home directory within a subdirectory named `.aws`. We can mount this directory to the Docker container to replace the corresponding directory within the container. For Docker images built from one of the Docker Stacks minimal-notebook parent images, the default user is `jovyan`, so the code syntax for mounting the AWS directory would be `-v ~/.aws:/home/jovyan/.aws:ro`. The `:ro` suffix signifies to Docker to make the directory read-only within the container. 

</details>

---

### Using Docker with a remote Cromwell server

<details>

<summary>Expand section for details</summary><br />

This section is only pertinent if you need to submit WDL workflow jobs to a Cromwell server on a remote machine. General details on Cromwell job submission outside of Docker can be found [here](https://researchtriangleinstitute.sharepoint.com/sites/OmicsGroup/_layouts/15/Doc.aspx?sourcedoc={a2b17bca-8f68-4450-a563-f80609bd497a}&action=edit&wd=target%28Computing%20Infrastructure.one%7Ca745a153-ea3f-4b6e-8f16-9163bfe64932%2FWDL%5C%2FCromwell%20Guide%7C80665feb-2dbf-481d-92d8-cf8c8e7d30dc%2F%29&wdorigin=703). WDL workflow runs can be submitted as jobs to a remote Cromwell server from within Docker as well. However, for this to work the container needs to be able to access your host machine network configuration using the `docker run` option `--add-host`. The syntax for this is `--add-host host.docker.internal:host-gateway`. This option allows Docker containers to see any network tunnels connecting your host machine to a remote Cromwell server. With this option specified, the URL used to access the Cromwell server from within a Docker container becomes `host.docker.internal:8000` (assuming that the network tunnel between the server and your machine is on port 8000). In the [Cromwell job submission wiki](https://researchtriangleinstitute.sharepoint.com/sites/OmicsGroup/_layouts/15/Doc.aspx?sourcedoc={a2b17bca-8f68-4450-a563-f80609bd497a}&action=edit&wd=target%28Computing%20Infrastructure.one%7Ca745a153-ea3f-4b6e-8f16-9163bfe64932%2FWDL%5C%2FCromwell%20Guide%7C80665feb-2dbf-481d-92d8-cf8c8e7d30dc%2F%29&wdorigin=703) linked above, `host.docker.internal:8000` would replace the `localhost:8000` addresses within the `curl` commands (but not the `ssh` commands).

</details>

---

### Accessing Jupyter on AWS ParallelCluster

<details>

<summary>Expand section for details</summary><br />

Using Jupyter Lab on an EC2 instance within a [ParallelCluster](https://aws.amazon.com/hpc/parallelcluster/) configuration requires a few additional steps to be accessible via your web browser. *_You cannot be on the RTI VPN when using Jupyter Lab via EC2_*. Assuming Docker is installed on your EC2 instance, the general setup process is outlined here with details in the subsequent subsections. You can have Docker automatically installed within your ParallelCluster environment through the use of [custom bootstrap scripts](https://docs.aws.amazon.com/parallelcluster/latest/ug/custom-bootstrap-actions-v3.html).

1. [Obtain the IPv4 address for your local machine](https://www.iplocation.net/).
1. Log into the [AWS EC2 console](https://us-east-1.console.aws.amazon.com/ec2/home).
1. Add your IP address or an IP address range to the list of machines permitted for incoming traffic for the ParallelCluster head node security group.
1. Repeat the previous step for the compute node security group if you plan on running Jupyter on the compute node. 
1. Start the head node EC2 instance of your ParallelCluster configuration. If you plan on running Jupyter on a compute node, submit an interactive bash session job to the job scheduler on the head node (e.g., SLURM).
1. From a bash session on the head node (or on the compute node through an interactive job), start Jupyter Lab within a Docker container with an appropriate host port number specified.
1. Modify the Jupyter Lab URL with the correct host port number and replace the domain name (e.g., 127.0.0.1) with the public IP address of the head node (or compute node). Replace https with http. Paste the modified URL in your web browser.

---

#### Launching Jupyter from a ParallelCluster head node

ParallelCluster EC2 instances have firewalls setup for inbound internet traffic as part of [security groups](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-security-groups.html), so by default your local machine web browser cannot access EC2 instances. Since Jupyter Lab is accessed via a web browser, this prevents the use of Jupyter Lab. To resolve this, your local machine IP address needs to be added to a whitelist. This is done as follows:
* Open the security groups page. A link can be found from the EC2 console on the left sidebar:

  ![image](https://github.com/bquach_rtiintl/omics_analysis_project_template/assets/88448803/1919f4c2-7109-4320-adfc-db3ce3579de5)

* Find the head node security group for your ParallelCluster configuration. This can be done by searching `<PARALLELCLUSTER NAME>-HeadNodeSecurityGroup` where `<PARALLELCLUSTER NAME>` is the name of your ParallelCluster configuration. For example, if the name were `bquach-omics` then the query term would be `bquach-omics-HeadNodeSecurityGroup`.
* With the security group selected from the search results, open the "Inbound rules" tab and select "Edit inbound rules":

  ![image](https://github.com/bquach_rtiintl/omics_analysis_project_template/assets/88448803/0f435d6f-9c61-4a52-9bc9-725adf639e34)

* Create a new inbound rule of type "Custom TCP" with source as "Custom" and a port range of 8888 to 8899. Having a port range instead of a single port helps ensure there is always a port available for immediate use which can be beneficial if multiple people are running Jupyter Lab at the same time. A wider range can be specified if needed. In the box circled in red in the below screenshot, enter the IPv4 address for your local machine identified using [this IP finder](https://www.iplocation.net/). You should _not_ be on a VPN while doing this, since this will alter your IP address. Note that this IP address changes based on what internet network you are connected to. So another inbound rule will need to be added if you change locations (e.g., work from home, a coffee shop, and from an RTI office). Additionally, if you change your home Internet Service Provider (ISP), your IP address will change, and the inbound rule for your home location IP will need to be updated.

  ![image](https://github.com/bquach_rtiintl/omics_analysis_project_template/assets/88448803/f27bc16d-6fb5-4e9d-a07d-05c8e3e4ecc3)

  AWS makes use of [CIDR blocks](https://en.wikipedia.org/wiki/Classless_Inter-Domain_Routing) to specify IP address ranges, so a drop down menu of CIDR numbers appended to your IP address will be made available when you enter it into the box. For example, entering `136.56.15.87` as shown below gives the suggestion to complete the IP address as `136.56.15.87/32`. The `/32` signifies that the IP range is simply one value--the IP address provided.

  ![image](https://github.com/bquach_rtiintl/omics_analysis_project_template/assets/88448803/2311c248-bf91-433c-bb5f-54467847b18f)

  In cases where your IP address at a location may not be static (e.g., when at an RTI office), it can be better to specify an IP range so that you do not have to add a new rule for every IP address you may get assigned. The range can be specified using a smaller CIDR value than `/32`, and AWS will give you viable alternative values if available. You can get smaller CIDR values as potential options to select by changing the last part of the IP address to `0`. Starting from the end of the IP, the more parts of the IP address you set to `0`, the more CIDR value options you will get. In the below screenshot instead of inputting `136.56.15.87`, `136.56.15.0` is provided instead. This gives the additional option using CIDR value `/24`. This value specifies an IP address range of 256 addresses, `136.56.15.0` to `136.56.15.256`. The calculation for the number of IPv4 addresses a CIDR value specifies is 2<sup>(32-\<CIDR VALUE\>)</sup>. In this example 2<sup>(32-24)</sup> = 2<sup>8</sup> = 256.

  ![image](https://github.com/bquach_rtiintl/omics_analysis_project_template/assets/88448803/d573ef40-5ef8-4123-8339-343d3d760e23)

* Once the security group inbound rules are saved and updated, start your head node instance. It is recommended to change your instance temporarily to an instance type that meets your CPU and RAM needs, but note that this instance will incur on-demand costs while running. Login to the instance and start a Jupyter Lab session within a Docker container using the same command as described in prior sections:

  ```bash
  # From host machine command line
  repo_name=<GIT REPOSITORY NAME>
  docker run \
    --rm \
    -p <HOST MACHINE PORT NUMBER>:8888 \
    --memory <MEMORY VALUE><MEMORY UNIT> \
    --cpus <NUMBER OF CPUS> \
    -v <HOST MACHINE REPO PATH PREFIX>/${repo_name}:/${repo_name} \
    -t <DOCKERHUB USERNAME>/<IMAGE NAME>:<IMAGE TAG> \
    jupyter lab /<repo_name>
  ```

  `<HOST MACHINE PORT NUMBER>` should be a value in the host port range you specified for the security group inbound rule. Running this command should result in one of the STDOUT sections being something like this:

  ```
  [C 2024-01-26 19:55:15.292 ServerApp]

    To access the server, open this file in a browser:
        file:///home/jovyan/.local/share/jupyter/runtime/jpserver-7-open.html
    Or copy and paste one of these URLs:
        http://3d53dae88af1:8888/lab?token=78fad80fe07c915ba923499e039b563c87b69fa855592fea
        http://127.0.0.1:8888/lab?token=78fad80fe07c915ba923499e039b563c87b69fa855592fea
  ```

  Modify the last Jupyter Lab URL by replacing `127.0.0.1` with the public IPv4 address of your head node instance. This can be found from the EC2 console when looking at the "Details" tab of the selected instance as shown below.

  ![image](https://github.com/bquach_rtiintl/omics_analysis_project_template/assets/88448803/4ecade01-95db-4138-a1a5-ca56899089ce)

  If the EC2 instance IP is `59.24.107.21` and you set `<HOST MACHINE PORT NUMBER>` to `8890`, then the modified URL would be `http://59.24.107.21:8890/lab?token=78fad80fe07c915ba923499e039b563c87b69fa855592fea`. Note that HTTP is used and not HTTPS. If everything is configured correctly, entering the modified URL into your web browser should result in a Jupyter Lab session opening as it typically would on your local machine.

---

#### Launching Jupyter from a ParallelCluster compute node

The process for running Jupyter Lab from a ParallelCluster compute node EC2 instance is similar to running Jupyter Lab from a head node. Refer to that section for most of the details. Only major differences from that process are noted below. The main differences are that the compute node security group, in addition to the head node security group, needs inbound rules updated, and a compute node needs to be started using an interactive job submission through a job scheduler. If a [custom bootstrap script](https://docs.aws.amazon.com/parallelcluster/latest/ug/custom-bootstrap-actions-v3.html) has not been implemented to install Docker on new compute nodes, this needs to be done first.

To locate the compute node security group, from the security group page of the EC2 console, search `<PARALLELCLUSTER NAME>-ComputeSecurityGroup` where `<PARALLELCLUSTER NAME>` is the name of your ParallelCluster configuration. For example, if the name were `bquach-omics` then the query term would be `bquach-omics-ComputeSecurityGroup`. 

Once logged into a bash session on the ParallelCluster head node, an interactive bash session job needs to be initiated to spin up a compute node. Assuming that SLURM is the job scheduler, the command would be:

```bash
srun \
  --pty \
  --mem=<MEMORY VALUE><MEMORY UNIT> \
  --time=<HH:MM:SS> \
  --cpus-per-task=<NUMBER OF CPUS> \
  --nodes=1 \
  --partition=<PARTITION NAME> \
  /bin/bash
```

More details about `srun` options can be found [here](https://slurm.schedmd.com/srun.html). Use the `sinfo` command to see a list of partitions that can be used for `<PARTITION NAME>`. The `--nodes=1` option is specified when you want to prevent anyone else submitting jobs to the compute node EC2 instance that you will be using. You can view the status of your SLURM job using `squeue`, and you can see if your compute node has started initializing through the EC2 console. The process can sometimes take 10-20 minutes. If using a partition with spot EC2 instances and 30 minutes passes with no indication of instance initialization progress, consider switching to a partition that uses on-demand EC2 instances. Once the interactive job starts, your head node bash session will become a compute node bash session. At this point you can execute a `docker run` command to start Jupyter Lab. As before, the URL you enter into your web browser will need to be modified with the correct host port number and the public IPv4 address of the compute node EC2 instance (locate this through the EC2 console by searching the EC2 instance list using the name of your ParallelCluster configuration).

</details>

---

### Using Jupyter on the RTI Bio Research Machine (the "Analytics Sandbox")

<details>

<summary>Expand section for details</summary>

The [sandbox server](https://github.com/rti-international/Bio-research-machine) is a computing environment where users do not have `root` user administrative privileges. The constraints can sometimes cause issues with Docker containers that write to the host filesystem and that are not run as a `root` user. A [workaround for directory and file permission issues](https://github.com/rti-international/Bio-research-machine/issues/183#issuecomment-2155082777) on the sandbox is to use the `/shared` directory since default group ownership in the directory is set to `rti`, and all users are assigned to this group. Note however, that files inactive for 30 days in this directory will be deleted automatically.

To avoid issues with Docker writing to the sandbox file system with permissions that prevent users from modifying host system files outside a Docker container, the container can be run as `root` and `rti` group ID can be provided to `docker run -u`. If issues persist, the utility script `src/bash/docker_bash_quickstart.sh` can be used to modify files or file permissions.

```sh
# Get group ID for 'rti'
gid=$(getent group rti | cut --delimiter ':' --fields 3)

repo_name=<repository name>
host_port=<host port number>

# Start Jupyter Lab in Docker
docker run \
  -p ${host_port}:8888 \
  -v /<host system path to repo>/${repo_name}:/${repo_name} \
  --rm \
  -u root:${gid} \
  -t <Docker user>/<Docker image>:<image tag> \
  jupyter lab --allow-root /${repo_name}
```

</details>



---
## Code linting for Python and R

<details>

<summary>Expand for section details</summary><br />

To promote consistent code styling for R and python scripts. The `code_linter` Docker image is provided to check code style and syntax errors for Python and R code in `src/{python,r}/`. The code style for R is based on the [tidyverse style guide](https://style.tidyverse.org/). The Python code style is adapted from [Google's style guide](https://google.github.io/styleguide/pyguide.html).

An example template of how to run R code linting:

```
docker run \
  --rm \
  -v /shared/bquach/<repository name>:/<repository name> \
  -t <docker image name>:<docker image tag> \
  lint.R \
    --config /<repository name>/src/r/.lintr \
    /<repository name>/<path to .R file>
```

An example of how to run python code linting:

```
docker run \
  --rm \
  -v /shared/bquach/<repository name>:/<repository name> \
  -t <docker image name>:<docker image tag> \
  pylint <repository name>/<path to .py file>
```

</details>