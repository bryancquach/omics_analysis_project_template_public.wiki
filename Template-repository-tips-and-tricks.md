# Overview

This page highlights some ways to better utilize the template repository that may not be immediately apparent. There are also sections for common troubleshooting issues.

----

# Tips and tricks

## Docker container quickstart

Typing the full Docker command to start an interactive session can get tedious. One way to mitigate this is to create a `start.sh` script in the same subdirectory of `src/docker` that contains your Dockerfile for an image. The `start.sh` would include the `docker run` command configured for the machine on which it would be running. For example, for a Docker image `foobar:202402031756_x86_64` stored in the DockerHub account _biocloud_ that was built from `src/docker/foobar/Dockerfile` in the repo `bquach_omics`, the script might look like this:

```bash
# Example src/docker/foobar/start.sh script
repo=bquach_omics
docker run \
  --rm \
  -p 8888:8888 \
  -v /mnt/c/Users/bquach/projects/${repo}:/${repo} \
  -v ~/.aws:/home/jovyan/.aws:ro \
  -it biocloud/foobar:202402031756_x86_64 \
  /bin/bash
```

Starting a Docker container bash session would then be as simple as calling `bash src/docker/foobar/start.sh` from the repo root directory.

***Note:** This quick start script should not be committed and is intended to be for use within a local repository. You can force git to ignore it by adding `src/docker/*/start.sh` to the `.gitignore` file in the repo root directory.

----

## R Jupyter notebook template

For analyses that make use of literate programming in R, a template repository is provided at `analysis/0_templates/r_analysis_notebook_template.ipynb` that can be copied when starting a new Jupyter notebook. This helps notebooks to have a similar structure across analysts for literate programming tasks. An advantage to this is that it makes familiarizing new users to analyses more efficient (as well as returning to code after not looking at it for awhile). The notebook follows the following general flow:

* Overview describing the purpose of the noteook
* Setting up the notebook environment
* Importing data
* Analysis sections
* Syncing data to S3
* Logging environment details

Any output from code cells that you want saved can be copied into a Markdown cell as a [code block](https://www.markdownguide.org/extended-syntax/#fenced-code-blocks). With code cell clearing enabled for data security purposes, if you do not do this then your code cell output will be removed when pushed to GitHub.

---

## Script templates

To aid in the usability and documentation of scripts that are intended to be used/relevant to multiple analyses, there are script templates for bash, Python, and R scripting available in `src/`:

* `src/bash/script_template.sh`
* `src/python/script_template.py`
* `src/r/script_template.R`

All of these scripts provide the template code for command line argument parsing and usage doc creation to encourage better scripting and documentation practice. Because scripts created within this repo are intended to be executed using Docker containers, it is important to ensure that the Dockerfile for the image that will be used with a script includes the needed software package for the argument parser. In Python and bash this is included with the programming language installation, but for R [argparse](https://cran.r-project.org/package=argparse) needs to be installed. The [template Dockerfile](https://github.com/bquach_rtiintl/omics_analysis_project_template/blob/main/src/docker/dockerfile_template/Dockerfile) includes code for this.

---

## `0000` subdirectory templates

The nested directory structure for analysis types and iterations can become cumbersome to create manually. Luckily, all analysis iterations follow the same basic structure:

```
analysis/1_munging/0000
├── 0001
│   ├── code
│   ├── figures
│   ├── serialized
│   └── tables
└── README.md
```

In `analysis/`, the `1_munging`, `2_eda`, and `3_modeling_and_inference` subdirectories each have a subdirectory `0000`. This can be used to quickly and programmatically create a new analysis iteration directory structure. For instance, if you wanted to create a new analysis type `analysis/1_munging/0001`, you could do so with the command

```bash
# From base directory of the repo
cp -r analysis/1_munging/0000 analysis/1_munging/0001
```

If you just need to create a new iteration within an existing analysis type, the `0000` template directory can still be used. For example, if we wanted to add iteration `0002` to `analysis/1_munging/0001`, you would use the following command

```bash
cp -r analysis/1_munging/0000/0001 analysis/1_munging/0001/0002
```

Executing both of the above example commands would result in the following subdirectory structure:

```
analysis/1_munging/0001
├── 0001
│   ├── code
│   ├── figures
│   ├── serialized
│   └── tables
├── 0002
│   ├── code
│   ├── figures
│   ├── serialized
│   └── tables
└── README.md
```

----
----
# Troubleshooting

## Jupyter Lab running within a local Docker container will not load in the browser

On a Windows local machine running WSL (Windows Subsystem for Linux), you may occasionally see something like this when trying to open a Jupyter Lab session in a web browser: <br />

![image](https://github.com/bquach_rtiintl/omics_analysis_project_template/assets/88448803/47c584ad-c384-476c-9023-084d75364348)

<br />

Does this happen despite you specifying `docker run -p` correctly and double checking your port number in the URL is correct? If so, it may be a network issue with WSL interacting with the host Windows system. The issue can be more likely to arise after awakening a machine from sleep or suspend mode. To resolve this issue, follow these steps:

1. Close all your WSL command line sessions.
1. Open Windows _*PowerShell*_.
1. In PowerShell type `wsl --shutdown` to terminate WSL. You may get a Docker Desktop notification that the WSL integration stopped unexpectedly. If so, use the prompt to close the Docker WSL integration.
1. After WSL terminates, restart Docker Desktop.
1. Start a new WSL session.
1. Retry starting your Docker container and opening Jupyter Lab.

---

## Writing to host directory mounted in Docker container fails due to Jupyter permissions

On some systems, the user permissions are more strict which causes Jupyter within a Docker container to throw an error when trying to create or write to a file that is mounted from the host file system. Several potential solutions are described here.

### Run Docker container as user `root`

One solution for this is to add the `--allow-root` option to your `jupyter lab` command when starting Jupyter within the Docker container and running the container as `root` using `-u root`. For example:

```sh
docker run \
  -p 8888:8888 \
  -u root \
  -v /foo/bar/my_git_repo:/my_git_repo \
  --rm \
  -t docker_user/docker_image:docker_tag \
  jupyter lab /my_git_repo --allow-root
```

A more permanent solution would be to edit the [Jupyter server config file](https://jupyter-server.readthedocs.io/en/latest/other/full-config.html) so that `ServerApp.allow_root` is set to `True`. This can be done within the Dockerfile for an image to make the change permanent. See `src/docker/dockerfile_template/Dockerfile` for an example of using `sed` to do this programmatically. Note that even with this Dockerfile modification, `-u root` still needs to be passed to `docker run`.

The above solutions can sometimes cause problems with user and group permissions when writing to a host filesystem that is mounted to a Docker container. For instance, any new directory or file created on the host filesystem from within a container will be owned by `root`, which may prevent them from being writeable by users without root privileges outside of the Docker environment. Modifying any directories or files created during a Docker run would require running another Docker container as `root` with the host file system mounted so that you can access the directories and/or files from within Docker.

### Run Docker container with same user and group IDs as host system

In some cases you can provide user and group IDs to `docker run` with the `-u` option as follows:

```sh
# Get your user and group ID
uid=$(id -u <user name>)
gid=$(id -g <user name>)

# Start Jupyter Lab in Docker
# Note that this will cause issues with access to parts of the Docker container filesystem that are
# owned by other users such as "root" or "jovyan".
docker run \
  -p 8888:8888 \
  -v /foo/bar/my_git_repo:/my_git_repo \
  --rm \
  -u ${uid}:${gid} \
  -t docker_user/docker_image:docker_tag \
  jupyter lab /my_git_repo

```

At container startup you may get error messages regarding the user and group IDs not being found. This is only an issue if you need to have specific user or group privileges to access specific applications or directories within the container. Any output written to the host file system with this approach though should have the proper host system ownership attributed to your user and group ID. __This is the main benefit of using this approach.__

---
---

## Dealing with C/C++ related compilation errors when installing software or building from source

When an error is thrown during installation for software/packages that involve C/C++, a common cause is related to the `ld` command, the [GNU linker](https://ftp.gnu.org/old-gnu/Manuals/ld-2.9.1/html_mono/ld.html). Here is an example of an error you might get that involves `ld`:

```bash
error: linking with `cc` failed: exit status: 1
  |
  = note: LC_ALL="C" PATH="/opt/conda/lib/rustlib/x86_64-unknown-linux-gnu/bin:/opt/conda/bin:/opt/conda/condabin:/opt/conda/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin" 
VSLANG="1033" "cc" "-Wl,--version-script=/tmp/rustcjUMvbq/list" "-Wl,--no-undefined-version" "-m64" "/tmp/rustcjUMvbq/symbols.o"
"/home/jovyan/TreeTerminus/target/release/deps/gsl_sys-0b4c23e60141db1a.gsl_sys.1b1ebaf5cc33b8e9-cgu.0.rcgu.o" 
"/home/jovyan/TreeTerminus/target/release/deps/gsl_sys-0b4c23e60141db1a.44rxn70ssv6il1lv.rcgu.rmeta" "-Wl,--as-needed" 
"-L" "/home/jovyan/TreeTerminus/target/release/deps" 
"-L" "/opt/conda/lib/rustlib/x86_64-unknown-linux-gnu/lib" "-Wl,-Bdynamic" "-lgsl" "-lgslcblas" 
"-Wl,-Bstatic" "/home/jovyan/TreeTerminus/target/release/deps/liblibc-367ad717d858c39c.rlib" 
"-L" "/opt/conda/lib/rustlib/x86_64-unknown-linux-gnu/lib" "-Wl,-Bdynamic" "-lstd-66d8041607d2929b" "-Wl,-Bstatic" 
"/opt/conda/lib/rustlib/x86_64-unknown-linux-gnu/lib/libcompiler_builtins-13fc9d1ed9c7a2bc.rlib" 
"-Wl,-Bdynamic" "-lgcc_s" "-lutil" "-lrt" "-lpthread" "-lm" "-ldl" "-lc" "-Wl,--eh-frame-hdr" "-Wl,-z,noexecstack" 
"-L" "/opt/conda/lib/rustlib/x86_64-unknown-linux-gnu/lib" 
"-o" "/home/jovyan/TreeTerminus/target/release/deps/libgsl_sys-0b4c23e60141db1a.so" "-shared" 
"-Wl,-z,relro,-z,now" "-Wl,-O1" "-nodefaultlibs"
  = note: /usr/bin/ld: cannot find -lgsl: No such file or directory
          /usr/bin/ld: cannot find -lgslcblas: No such file or directory
          collect2: error: ld returned 1 exit status
```

Alot of this error message may look unintelligible. The critical pieces of the message are:

```bash
"-L" "/opt/conda/lib/rustlib/x86_64-unknown-linux-gnu/lib" "-Wl,-Bdynamic" "-lgsl" "-lgslcblas" 
```

```bash
  = note: /usr/bin/ld: cannot find -lgsl: No such file or directory
          /usr/bin/ld: cannot find -lgslcblas: No such file or directory
          collect2: error: ld returned 1 exit status
```

Essentially what is happening is that the `-L` and `-l` options are being used for the [`cc` command](https://www.computerhope.com/unix/ucc.htm), the Linux C code compiler command. Sometimes you may see a similar issue but with `gcc`. The `-L` and `-l` option provides a way to tell the C compiler that code from a [library](https://www.computerhope.com/jargon/l/library.htm) (definition 1 in the hyperlink) is needed for code compilation. In the above example, the `gsl` and `gslcblas` libraries are passed to `cc` using `-l` to specify these as necessary libraries for compilation. `"-L" "/opt/conda/lib/rustlib/x86_64-unknown-linux-gnu/lib"` is specifying the directory containing `gsl` and `gslcblas` files. Unfortunately, this location does not have those files.

So how do we resolve this? Two possibilities to consider:
* The libraries are not installed on your system. If this is the case then they need to be installed, which is usually done with something like `apt-get install` on Ubuntu systems or `mamba`/`conda` if you're using Conda environments. Once you install the libraries you can re-run the install for the software/package that was giving you issues to see if the install process moves pass that error (either finishing successfully or throwing a different error that suggests that the initial error was resolved).
* The libraries are installed already but not in the directory location that the compiler is told to look. Note that subdirectories of a directory are not searched within by `cc`. For Dockerfile builds in this template repo this is a common issue among library files across `/opt/conda/include`, `/usr/include`, `/usr/lib/x86_64-linux-gnu/`, and `/opt/conda/lib`. A solution for this is to create a symbolic link that connects a directory recognized by the compiler to the file locations for the library. In the example above, library files `gsl` and `gslcblas` are both already installed and located in `/opt/conda/lib`, but `cc` is looking in `/opt/conda/lib/rustlib/x86_64-unknown-linux-gnu/lib`:

    ```bash
    ls /opt/conda/lib/ | grep "gsl"
      libgsl.a
      libgslcblas.a
      libgslcblas.so
      libgslcblas.so.0
      libgslcblas.so.0.0.0
      libgsl.so
      libgsl.so.25
      libgsl.so.25.1.0
    ```

    The solution here is to create a symbolic link using `ln -sf <files to link> <location to put the symbolic links>`:

    ```bash
	ln -sf /opt/conda/lib/libgsl* /opt/conda/lib/rustlib/x86_64-unknown-linux-gnu/lib/
	```

    After doing this retry the install and see if you move past the error.

<br /><br /><br />

---


TODO: Docker bug fix for installing `omixjutsu` when `lpsymphony` and `IHW` installation fails.