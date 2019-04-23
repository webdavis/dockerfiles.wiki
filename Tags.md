# Tags

The `Makefile` is the orchestrator here.

<a name="default"></a>
## Default Tags

Let's say we want to generate a Docker image for the `ykman` (YubiKey Manager) tool. If we
want to do that our directory tree should look like this:

    $ tree ykman
    ykman
    └── entrypoint
        ├── Dockerfile
        └── entrypoint.sh

> Note: to follow along in this example, go ahead and delete the `tag` file from ykman's
> directory.

The tag is generated using the file hierarchy relative to where the `Dockerfile` resides.
In this case `entrypoint` is the default tag. Now let's build the image, like so:

    $ make ykman/entrypoint

Now list out the Docker images:

    $ sudo docker image ls -a
    REPOSITORY          TAG                 IMAGE ID            CREATED             SIZE
    webdavis/ykman      entrypoint          2baf3d50e087        25 seconds ago      81.8MB
    webdavis/ykman      latest              2baf3d50e087        25 seconds ago      81.8MB

Notice there is also a `latest` tag. To generate a latest tag for an image, add the
`image:tag` to the `LATEST` list in the `Make_latest.mak` file, like so:

```make
LATEST = \
        ... \
	ykman:entrypoint \
        ...
```

In this case `ykman:entrypoint` will be also be tagged as `latest`.

## Versioned Tags

The following line in the `Makefile` uses Shell commands to dynamically generate version
numbers for images.

```make
$(if $(wildcard $(CURDIR)/$(1)/tag),${docker} tag ${img} ${repo}:`$(file < $(CURDIR)/$(1)/tag)`)
```

### What's happening here?

It's best explained with an example.

---

To tag an image with a version number, date, commit hash, or some computationally derived
string place a `tag` file in the directory where the `Dockerfile` resides, and put a shell
command in the first line of the `tag` file. Picking up where we left off in [Default
Tags](#default), the directory tree should look like the following:

    $ tree ykman
    ykman
    └── entrypoint
        ├── Dockerfile
        └── entrypoint.sh

Let's create a `tag` file, like so:

    $ touch ykman/entrypoint/tag

Now let's put a compound Shell command in the `tag` file that gets the current version
number of `ykman` from the image.

    $ vim ykman/entrypoint/tag

```sh
sudo docker run --rm -ti webdavis/ykman:entrypoint ykman --version | sed -n 2p | awk '{ print $NF }' | sed 's/\r$//g'
```

Our directory tree should now look like this:

    $ tree ykman
    ykman
    └── entrypoint
        ├── Dockerfile
        ├── entrypoint.sh
        └── tag

And just to double check, we use the `cat` command to verify that the `tag` file has the
following contents:

    $ cat ykman/entrypoint/tag
    sudo docker run --rm -ti webdavis/ykman:entrypoint ykman --version | sed -n 2p | awk '{ print $NF }' | sed 's/\r$//g'

### What is this command doing?

Well, the compound Shell command gets the version of `ykman` and strips all of the text
from output except the version number. At the time of this writing, the version number is
`2.1.0`. Let's try it out. If you already have the image built, great. If not, then go
back to [Default Tags](#default) section, and follow the instructions to generate it. Now
run the builder:

    $ make ykman/entrypoint

Listing out the Docker images we now have the following tagged images for
`webdavis/ykman`:

    $ sudo docker image ls -a
    REPOSITORY          TAG                 IMAGE ID            CREATED             SIZE
    webdavis/ykman      2.1.0               2baf3d50e087        25 seconds ago      81.8MB
    webdavis/ykman      entrypoint          2baf3d50e087        25 seconds ago      81.8MB
    webdavis/ykman      latest              2baf3d50e087        25 seconds ago      81.8MB

If you take a look at the
[ykman](https://github.com/webdavis/dockerfiles/tree/master/ykman) directory, you'll
notice that this is its current setup.
