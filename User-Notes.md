## What is this?

In all likelihood, you\'re looking at this page because you have just
been given access to the scicomp machine shop, which consists of a
number of research machines that are being collaboratively maintained by
Bill Gropp, Luke Olson, Edgar Solomonik, and Andreas Kloeckner in the
[Scientific Computing Group](http://scicomp.cs.illinois.edu)
within the [Department of Computer
Science](http://www.cs.illinois.edu) at the University of
Illinois.

## Getting in

```
ssh MYNETID@MACHINE
```

should do the trick.

-   If you don't have a UIUC NetID, you were told your user name at
    some point.
-   See below for choices on `MACHINE`.

As of June 2017, off-campus access is restricted to
`porter.cs.illinois.edu`. Once SSH\'d into porter, you can
ssh into the other machines from there. (Make sure to use [agent
forwarding](http://unixwiz.net/techtips/ssh-agent-forwarding.html).)

Here's a snippet for your `$HOME/.ssh/config` that lets you
say `ssh stout` to get to stout from anywhere:

```
Host porter
  HostName porter.cs.illinois.edu
  ForwardAgent yes
  User andreask
Host stout
  ProxyCommand ssh porter -W stout.cs.illinois.edu:22
  ForwardAgent yes
  User andreask
```

Note that you'll need to use `ssh porter`, *not* `ssh porter.cs.illinois.edu` or some such
for the above to have any effect.

### Learning about SSH Keys

[Ubuntu OpenSSH tutorial](https://help.ubuntu.com/community/SSH/OpenSSH/Keys)

Note: This command will typically generate a better/safer/smaller key.

    ssh-keygen -o -a 100 -t ed25519

[Source](https://blog.g3rt.nl/upgrade-your-ssh-keys.html)

Once that's done, you can use `ssh-add` to add a key to your agent, and
`ssh-add -l` to check whether the current machine sees your agent key.

### Adding (inbound, authorized) SSH keys

You won\'t be prevented from editing
`$HOME/.ssh/authorized_keys`, but your changes will be
overwritten periodically. Instead, ask Luke or Andreas to add your key.


## Using the Machines

### Long-running jobs

If you have jobs that need to run for a long time (say, more than a few
hours), here are two things to consider:

*   `tmux` is your friend. It allows you to keep the job running
    even if the terminal closes.

*   Please consider running them with low priority, so that others
    can continue to use the machine interactively. To do so, simply start
    your job with

    ```
    nice (rest of your command)
    ```

    `man nice` can tell you more about this command. To change
    the priority of a job after it has already started, you may use
    `renice`. `man renice` can tell you more about
    this command.

If you need (mostly) exclusive access to a machine for an extended
period of time (say, for timing runs), simply send a message to the
mailing list (see below).

### Changing your shell

Ask Luke or Andreas.

### Sharing Files within the Machine Shop

-   Your home directory is not shared among machines.
-   There is a subdirectory `shared` in your home directory
    that is

    -   identical across all machines.

### Need root privileges?



You\'re generally welcome to have them.

-   Go to Luke\'s or Andreas\'s office to set a password.
-   Use that password with `sudo`.

### Do's and Don'ts while being root

-   Please be somewhat careful to avoid breaking things.
-   If you do suspect that you broke something, come talk to Andreas
    rather sooner than later. If breakage gets caught early, we can much
    more easily roll the machine back to a recent snapshot.
-   To install and remove packages, it\'s recommended to use the
    `aptitude` tool. [aptitude
    documentation](https://aptitude.alioth.debian.org/doc/en/)


-   When you use aptitude, please only keep it running for as long as
    you need to get the job done and then quit. No-one else is allowed
    to use it while you\'re using it.
-   If you need to install or remove software outside of the package
    manager, first do check if there isn\'t a version in Debian that you
    can use. There really often is.
    [Search](https://www.debian.org/distrib/packages#search_packages)
    (Our machines have access to all Debian distributions, including
    stable, testing, unstable, and experimental.)

-   OK, so you really need to install some software outside of the
    package manager? Please make double-triple sure that you do not
    overwrite any directories that are managed by the package manager.
    `/opt` is a good default location for third-party
    software, or even your home directory if possible. Paths you should
    \*\*not\*\* install to include anything under `/usr`
    (including `/usr/local`), `/lib`,
    `/bin`, and `/etc`.

## Mailing List

We use a [mailing
list](http://lists.tiker.net/listinfo/scicomp-machines/) for
updates about the cluster. If you have an account, you should
automatically be subscribed. There\'s an archive there, too.

## Machine Inventory

### High Performance Rack-Mount Machines

#### stout.cs.illinois.edu

-   [2x Haswell-E 8-core
    Xeon](http://ark.intel.com/products/83356/Intel-Xeon-Processor-E5-2630-v3-20M-Cache-2_40-GHz)


-   64 GiB of DDR4 RAM
-   AMD Fiji GPU
-   Located in [DCSS](https://datacenter.illinois.edu/) in the
    Advanced Computation Building, Pod 10 Rack 3, RU 28-31.

-   Port info: DD 30/p4-07 \* swacbdc10/c9 (not sure what these mean)

-   Management Port info: DD 30/p4-08 \* swacbdc10/c11 (not sure what
    these mean)

#### porter.cs.illinois.edu

-   [2x Haswell-E 8-core
    Xeon](http://ark.intel.com/products/83356/Intel-Xeon-Processor-E5-2630-v3-20M-Cache-2_40-GHz)


-   64 GiB of DDR4 RAM
-   2x Nvidia Titan X
-   Located in [DCSS](https://datacenter.illinois.edu/) in the
    Advanced Computation Building, Pod 10, Rack 3, RU 32-35.

-   Port info: DD 30/p4-05 \* swacbdc10/c5 (not sure what these mean)

-   Management Port info: DD 30/p4-06 \* swacbdc10/c7 (not sure what
    these mean)

#### dunkel.cs.illinois.edu

-   [2x Broadwell-EP 12-core
    Xeon](https://ark.intel.com/products/91767/Intel-Xeon-Processor-E5-2650-v4-30M-Cache-2_20-GHz)


-   256 GiB of 2133 DDR4 RAM
-   Located in [DCSS](https://datacenter.illinois.edu/) in the
    Advanced Computation Building, Pod 10, Rack 2, RU 18-21 (previously
    16-19?).

-   Port info: ??? (not sure what these mean)
-   Management Port info: ??? (not sure what these mean)

#### koelsch.d.tiker.net (to become koelsch.cs.illinois.edu)

-   [2x Haswell-E 10-core
    Xeon](https://ark.intel.com/products/81705/Intel-Xeon-Processor-E5-2650-v3-25M-Cache-2_30-GHz)


-   256 GiB of 2133 DDR4 RAM
-   Temporarily located in the numerics lab (4335 Siebel)
-   1x Nvidia Titan V

### Legacy/Small Workstations with GPUs



#### pheasant.cs.illinois.edu



-   Core 2 Quad (Q9400 @ 2.66GHz)
-   4 GiB of RAM
-   2x Nvidia 2075

### quail.cs.illinois.edu



-   i5 750 @ 2.67GHz Quad-core Nehalem
-   16 GiB of RAM
-   1x Nvidia K40c

### grouse.cs.illinois.edu (restricted access)



-   i5 750 @ 2.67GHz Quad-core Nehalem
-   8 GiB of RAM

### partridge.cs.illinois.edu (restricted access)



-   i7 4790 @ 3.60GHz Quad-core Haswell
-   32 GiB of RAM

### appletini.cs.illinois.edu



-   Sandy Bridge Mac Mini
-   8 GiB of of RAM
-   Homebrew is installed
-   Intended as a Mac-based software test platform
-   This machine doesn\'t use the same type of user account signup as
    the rest of the shop. (Apple machines are just special in that way.)
    If you want an account, let Andreas know.

    **Q:** But, but, but: Appletini is neither a bird nor a beer!
    **A:** Apple machines are just special in that
    way.

## Using AMD GPUs

```
export OCL_ICD_VENDORS=/etc/OpenCLwithAMD/vendors
```

(AMD OpenCL is so bad, it will crash other OpenCL workloads, even those
that do not use the AMD GPU)

<https://github.com/RadeonOpenCompute/ROCm-OpenCL-Runtime/issues/56>

## Using Intel OpenCL

Intel OpenCL will segfault if used directly. To get it to actually work, use the following command:
```
source /opt/enable-intel-cl.sh
```
This must be rerun in every shell in which Intel OpenCL is to be used.

## Using Jupyter and iPython notebooks across the network

To run a Jupyter instance on say dunkel, using a browser on say your
laptop, follow these steps:

1.  on dunkel: `jupyter notebook --no-browser`

2.  Note the port number on `localhost:8888`

3.  on your laptop:
    `ssh -N -L 8157:localhost:8888 lukeo@dunkel`

4.  on your laptop: navigate to `localhost:8157` in your
    browser

## Using Paraview in server/client mode

To run Paraview in server/client mode without running X on the server
side, compile it with EGL enabled.

### Compiling Paraview on server with EGL support

1.  Get EGL includes from `libegl1-mesa-dev` or
    <https://www.khronos.org/registry/EGL/>.

2.  Download Paraview source from <https://www.paraview.org/download/>
    (5.4.1 has been tested to work).

3.  In the source directory: `mkdir build && cd build`.


4.  Compile Paraview with configuration
    -

                cmake .. \
                -DBUILD_TESTING=OFF -DPARAVIEW_ENABLE_CATALYST=ON -DPARAVIEW_ENABLE_PYTHON=ON \
                -DPARAVIEW_INSTALL_DEVELOPMENT_FILES=ON -DPARAVIEW_USE_MPI=ON \
                -DVTK_USE_OFFSCREEN_EGL=ON \
                -DVTK_USE_X=OFF -DPARAVIEW_BUILD_QT_GUI=OFF \
                -DCMAKE_INSTALL_PREFIX=/install/prefix



        Modify the options to suite your needs, and be sure to enable
        `VTK_USE_OFFSCREEN_EGL` while disable `VTK_USE_X` and
        `PARAVIEW_BUILD_QT_GUI`. Also set
        `CMAKE_INSTALL_PREFIX` to a path under your home directory where you want it to be
        installed. If EGL
        headers are at a non-standard location, also set

                -DEGL_INCLUDE_DIR:PATH=/path/to/EGL/headers

        Then

                make -j8 && make install

### Connecting to Paraview Server

1.  SSH into the server with port forwarding:
    `ssh -L 11111:localhost:11111 user@server`.

2.  `unset DISPLAY` in case you are using `-X` or
    `-Y` with SSH.

3.  Start Paraview server: `/install/prefix/bin/pvserver`.
    Use `mpirun` if you want rendering with MPI. If something
    went wrong, try adding `--disable-xdisplay-test`.


4.  On the client side, launch Paraview 5.4.1 (must be the same version
    as the server side) and connect to `localhost:11111`.


5.  Go to `About Paraview --> Connection Information` for
    details about the OpenGL renderer.

Note: There are multiple ways to connect to a Paraview server. For more
details see
<https://www.paraview.org/Wiki/Setting_up_a_ParaView_Server#Connecting_Through_a_Firewall>