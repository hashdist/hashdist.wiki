# Discussions of September 2013

## User experience

For the remainder, assume `hit` is somehow put in `$PATH`.

For every stack/software profile you use a personal git repository to configure it, which typically has a single file,

```bash
$ pwd
/home/dagss/stacks
$ hit clone --name=myprofile git://github.com/hashdist/profile-template myprofile
$ ls myprofile
.git
profile.yaml
```

although it could contain special overrides/patches etc. (though we recommend pushing these upstream).
The `--name=myprofile` registers `/home/dagss/stacks/myprofile` in a central registry so that we can refer to `myprofile` by name rather than path.

Then, you can do `hit build myprofile` (or just `hit build` if you are in the directory) to build the software stack. A symlink to the resulting read-only profile is created as `myprofile/profile`.

One can use `hit checkout` and similar commands to navigate the *profile repo* and simultaneously do a `hit build`.

## Stack specifications

The `profile.yaml` looks like:
```yaml
# We extend/override an ancestor profile, which can be pointed to either locally
# or in a git repo 
extends:
  - profile: packages/linux.yaml
    url: github:hashdist/hashstack # short-hand for git repo on github
    key: git:944564aed98829110d75e66f52f1b71ae8c74c25

# Any configurable options that the stack configuration can react to.
# This is in addition to options set in parent profile
parameters:
  blas: openblas
  make_ncores: 4

# List of packages to use from the host system, and to build
packages:
  host:
    - python
    - gcc
  build:
    - mpi: mpich/1.4.3  # use 'mpich/1.4.3' concrete package as the 'mpi' package
    - mpi4py/5.4.3
```

The `linux.yaml` file looks similar to this; it mainly sets a bunch of parameters.

## Package specifications

The Hashstack repo looks like this:

```yaml
profiles/linux.yaml
profiles/cygwin.yaml
pkgs/hdf/hdf-1.6.yaml
pkgs/hdf/hdf-1.8.yaml
base/autotools.yaml
base/autotools.py
base/cmake.yaml
base/cmake.py
base/common.py
```

The `linux.yaml` and `cygwin.yaml` sits "under" the `profile.yaml` file above and has the same format (they are profile specs).

The files under `pkgs` are *package recipes*, and the files under `base` are template package recipes one can extend from. A package recipe format is loosely based on the conda `meta.yaml` for the metadata, but has loads of non-conda things in it. Example `pkgs/hdf/hdf-1.8.py`:

```yaml
# metadata
package:
  name: hdf5
  version: 1.8

source:
   url: http://www.hdfgroup.org/ftp/HDF5/current/src/hdf5-1.8.10-patch1.tar.bz2
   key: tar.bz2:fevpwnqvvwpgr5gv2ghlwepeu47sv3hd

requirements:
  build: [python]
  run: [python]

# build information
extends: autotools  # base-recipe in `base` to extend

build-stages:

  - name: configure
    override: true
    with-map:
      szlib: szip
      zlib: zlib
    enable: [myfeature]
    set-env-FLAGS: true  # set CFLAGS, LDFLAGS, etc.

on-import:
  - set: HDFLS
    value: ${ARTIFACT}/bin/hdfls # ARTIFACT is special-cased
  - set: MY_VARIABLE_FROM_PROFILE_PARAMETERS
    value: ${my_variable} # get this from parameters
```

The set of build stages are arbitrary, typical ones are `configure`, `make`, `install`; one can insert ones own stages between these. `base/autotools.yaml` is what provides the basic definition of stages:

```yaml
build-stages:

  - name: configure

  - name: make
    handler: bash
    after: configure
    export-without-hashing:
        MAKE_NCORES: ${make_ncores}
    bash: $MAKE -j$MAKE_NCORES

  - name: install
    handler: bash
    after: make
    bash: $MAKE install
```

Every package spec yaml file can be optionally backed by a corresponding Python file; `base/autotools.py` may look like this:

```python
from hashdist.recipe import stage
import common  # the 'base' directory is at front of sys.path

@stage()
def configure(params, pkg, stage_args):
    line = ['./configure', '--prefix="${ARTIFACT}"']
    with_map = stage_args.get('with-map', {})
    CFLAGS = []
    LDFLAGS = []
    for dep in pkg.deps.values():
        flag_name = with_map.get(dep.name, dep.var)
        line.append('--with-%s="${%s}"' % (flag_name, dep.var))
        CFLAGS.append('-I${%s}/include' % dep.var)
        LDFLAGS.append('-L ${%s}/lib' % dep.var)
        LDFLAGS.append(rpath_flags(profile_config, dep.var))
    for enable in stage_args.get('enable', []):
        line.append('--enable-%s' % enable)

    if stage_args.get('set-env-FLAGS', True):
        line.append('CFLAGS="%s"' % ' '.join(CFLAGS))
        line.append('LDFLAGS="%s"' % ' '.join(LSFLAGS))
    return [line]
```

And `common.py` looks like this:
```python
from hashdist.recipe import stage

def rpath_flags(config, pkgvar):
    if config.platform == 'linux' and config.toolchain == 'gnu':
        return '-Wl,-R -Wl,"${%s}"/lib' % pkgvar
    else:
        raise NotImplementedError()

@stage
def bash(params, pkg, stage_args):
    return [stage_args['bash']]

@stage
def patch(params, pkg, stage_args):
    return ['patch -p1 < ../files/%s' % patch for patch in stage_args['patches']]
```

Rules for the stage handlers:

 * Each function returns a list of bash script lines
 * The "handler" attribute determines which `@stage`-decorated function to run
 * If no "handler" attribute exists, it defaults to the name of the stage (`name: configure` implies `handler: configure` by default)