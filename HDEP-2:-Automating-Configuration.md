<table>
<tr><td> Status </td><td> Active</td></tr>
<tr><td> Authors </td><td> Aron Ahmadia <aron@ahmadia.net> and Volker Braun</td></tr>
<tr><td> Created </td><td> October 22, 2014</td></tr>
<tr><td> Updated </td><td> October 22, 2014</td></tr>
<tr><td> Discussion </td><td> <a href="https://github.com/hashdist/hashdist/issues/289">https://github.com/hashdist/hashdist/issues/289</a> </td></tr>
<tr><td> Implementation </td><td> N/A </td></tr>
</table>
# Automating Configuration

We suggest the development of a configuration system for automatically specializing build profiles to operating systems and toolchains.

# Proposal

## Rationale

Developer Alice has created a new Package foo.  foo depends on having a BLAS installed, and she'd like to defer the decision of how to obtain BLAS to somebody that knows more than her about how BLAS is made available on the three major platforms (as well as supercomputers).  She also depends on some other packages, and she knows that these packages are installed slightly differently on different operating systems, so again, she wants somebody with more experience in system builds to ensure those packages are provisioned in the correct manner.  In foo's version control repository, Alice creates a file, stack.yaml.  This file represents her knowledge of foo's dependencies, and works with a specific version of hashstack.  stack.yaml looks something like:

```
extends:
 - name: hashstack
   url: https://github.com/hashdist/hashstack.git
   key: git:1a97d560b12d86d8c36f8e574a1ebb3ea00067b7
   file: common.yaml

packages:
  blas:
  gfortran:
  ipython:
  mpi:
```

So far, Alice has followed the instructions in profile-template.  Her stack.yaml file extends the hashstack/common profile and is anchored to a specific hashstack commit.  Unfortunately, if Alice does not specify an operating system platform, neither she nor anybody else using this file can take advantage of the knowledge the various hashstack developers have assembled about provisioning a common BLAS package across operating systems.

Up until now, we have asked Alice to explicitly extend from a given operating system profile for each operating system she would like to support.  Correspondingly, her users must choose an operating system when installing this profile.

Although HashDist excels at the specification of targeted build profiles, it lacks the ability to make decisions on behalf of the user.  We have considered several options for generalizing the build profile, including the caching of a [system-dependent profile](https://github.com/hashdist/hashdist/pull/244), the introduction of a ["default use" section](https://github.com/hashdist/hashdist/pull/244), and the implementation of [profile hooks](https://github.com/hashdist/hashdist/issues/249).  Unfortunately, there are notable deficiencies to each of these proposals.  Caching configuration information removes a vital aspect of the build from explicit version control.  The "default use" section is of great value, but does not provide the logic necessary to make decisions such as: "What is the best default BLAS to use on a given system" or how to set the OS X SDK.  Although profile hooks provide the necessary logic for dispatching on system type, they are undesirable because they break away from the preferred YAML format for storing human-readable build information.

## Interface

### Command Line

We propose the addition of a new build/develop argument, `config`, which allows the user to select a Python configuration script (which, by default, is chosen to be `default`, located in `config/default.py`).  The configuration script returns an ordered list of profile files, located within the `config` directory, which are then inserted implicitly into the beginning of the chosen build profile's `extends` section.  It is required that the configuration script can also be run directly from the command line `python config/default.py` or indirectly with the new hit subcommand `hit config show`, to assist in debugging configuration issues.  Additionally, `config=None` is a valid argument, specifying that the requested profile should be built without modification.

### Configuration Hook

The default configuration hook file should be as minimal as possible.  It is possible that developers of hashstack forks may be interested in specializing this with their own configuration scripts or systems, however, the base system, following the HashStack philosophy, should make the minimal number of decisions on behalf of users, developers, and packagers.

Here is the proposed configuration hook file for default.py:

```
import sys

def config_hook():
  if sys.platform == 'Cygwin':
    return ['Cygwin.yaml']
  elif sys.platform == 'darwin':
    return ['darwin.yaml']
  elif sys.platform == 'linux2':
    return ['linux2.yaml']

if __name__ == '__main__':
	print config_hook():
```

### Configuration Spec

The configuration spec files live in the new top-level `config` subdirectory, and follow the same format as profile files, as they are intended to be used in the same manner.  Since they provide the recommended base configuration for building all profiles on a given platform, they should be as minimal and conservative as possible, with an emphasis on maximizing the likelihood that a new user of the system will be able to successfully build their requested package stack while minimizing the number of decisions made on their behalf.  A number of these files already exist in the top-level directory, but their purpose is confusing to new users.

## Design Considerations

The only work here is in the command-line interface, which will be responsible for importing the requested configuration file and calling config hook, then injecting the returned configuration files into the dependency list of the requested profile.  Within hashstack, there will be some directory reorganization.

## Commentary

It is tempting to allow the build/configuration system to accept command-line arguments in the form of a Python dictionary, increasing the capability of the user to explore the build space without writing a new profile file.  This idea has not been explored in this proposal.
