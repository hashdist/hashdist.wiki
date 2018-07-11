We propose to add a new configuration file format to Hashdist that addresses the problem of combinatorial explosion. 

An example::

```
rules:
  when package == "hdf5":
    source: "http://www.hdfgroup.org/ftp/HDF5/current/src/hdf5‐${version}.tar.bz2"
    recipe: "configure‐make‐install"
    CFLAGS: ["‐O2"]
    CC: "gcc"
  when system== "darwin":
    toolchain: "llvm"
  when toolchain == "clang":
    CC: "clang"
  when toolchain == "intel":
    CC: "icc"
  when cluster == "phoenix":
    # override forthis cluster...
    append INCLUDE:["/opt/science/local/include"]
  when version in 1.8.x:
    append CFLAGS:["‐DSOME_WORKAROUND=1"]
```

By declaring defaults and then override these with more specific rules for specific situations,the amount of manual duplication of configuration is much reduced, and it is easier to quickly get an overview of the available editions and how they differ in nature.

The configuration file format will be based on the popular YAML format (http://yaml.org) in order to avoid having to develop a new parser. While the central theme is explained above,the exact specification and features of the file format must be developed while the format is continuously tried out in a real setting. As before, we will use python‐hpcmp as the testbed to ensure that the solution is pragmatic and works in a real setting.
