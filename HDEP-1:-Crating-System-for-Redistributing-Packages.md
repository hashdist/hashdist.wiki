<table>
<tr><td> Status </td><td> Active</td></tr>
<tr><td> Authors </td><td> Aron Ahmadia <aron@ahmadia.net> and Volker Braun</td></tr>
<tr><td> Created </td><td> 22 October, 2014</td></tr>
<tr><td> Updated </td><td> 6 November, 2014</td></tr>
<tr><td> Discussion </td><td> <a href="https://github.com/hashdist/hashdist/issues/288">https://github.com/hashdist/hashdist/issues/288</a> </td></tr>
<tr><td> Implementation </td><td> N/A </td></tr>
</table>

# Crating System for Redistributing Packages

We propose the design and implementation of a new tarball format for conda-like package installations that are relocated in an absolute-to-absolute manner.

# Proposal

## Rationale

There are two primary modes for distributing scientific software.  Source distributions provide all of the source files, whereas binary distributions provide a fully-assembled version of the software, avoiding the need for the end user to compile the software themselves.  Typically, installation of packages via binary distribution is much swifter, and therefore in many cases more desirable.  However, there are a number of issues which complicate binary distribution.

First, binary distributions are toolchain-specific.  Frequently, the built binary is linked against a specific version of the system libraries and often with object code specific to the target CPU architecture. Although forward-compatibility is likely (binaries linked against older versions of the same system library and CPU architecture tend to work on newer ones), there are few guarantees in place that binaries built on one system will work on another.  There are three potential ways to mitigate this.  The first is to hash and check the toolchain itself, guaranteeing that binaries can only be reused on toolchain-identical systems.  A second, more general approach would be to create a hash of the most general aspect of the toolchain (for example, a package built using the OS X.6 SDK for a general x86_64 architecture should work with all OSX_6_x86_64 architectures).  A third option is to defer this problem to a package manager such as [conda](http://conda.pydata.org/docs/).  The remainder of this proposal does not discuss toolchain or architecture relocatability issues.

Second, binary builds tend to hardcode absolute paths into their installations.  I (Aron) made [a first attempt at mitigating this for OS X](https://github.com/hashdist/hashdist/pull/207), by focusing on converting absolute paths into relative ones. This was later followed by [Dag's more general implementation](https://github.com/hashdist/hashdist/pull/226) that went into <#D> master.  Unfortunately, this approach does not have the broad applicability several of us had envisioned.  Of the roughly 300 packages in the <#S> repository, 85 have been marked non-relocatable, including Python, forcing us to build this application on every new installation of HashDist.

We propose to introduce a new object for relocating build artifacts between computers, the Crate (or HashCrate when needed to avoid confusion).  The Crate is a generalization of a <#D> build artifact that explicitly relaxes the "no processing on install" requirement.  Instead, the Crate will be locally built and "installed" to a hardcoded absolute path that is both long (and therefore easily renamed) and easily identified.  Before storage, the Crate's absolute paths will be renamed to a common prefix path.  On import to a new <#> build store, the Crate's contents will be renamed a third time to the final installation path.

## Terminology

* **Crate (noun)** - An archived build store object with all absolute paths prefixed using a common variable string
* **crate (verb)** - Transform a build spec to a Crate.  Note that this can copy an existing build store object (instead of building a new one) if it has a sufficiently long absolute install name path.
* **uncrate (verb)** - Transform a Crate to a build store object.  Unpacks and processes all strings containing the variable string to the installed name path.  Note that uncrating does not destroy the Crate object.
* **path rectification (verb)** - The act of rewriting absolute paths in the artifact text files and binaries.

## Interface

### Command Line

By default, build profiles will only generate local build artifacts.  A new command line command, `crate`, will ensure that all cratable build artifacts in a profile are crated.

## Design Considerations

TBD.

## Crate Format

This needs to be fully fleshed out.  For now, the crate variable string will be 127 characters long and of the repeating form:

"/hashdist1hashdist2hashdist3"

This is designed for close compatibility with the [Conda package format](http://conda.pydata.org/docs/spec.html#package-metadata), and the intention that <#> crates will eventually be compatible.

## Commentary

We've tried to avoid a [post-import stage](https://github.com/hashdist/hashstack/pull/238#issuecomment-48000478) up until now.  Although the idea of binary- and text-patching install paths in built artifacts is distasteful, it appears to be a reasonably robust approach that the Conda developers have had success with.