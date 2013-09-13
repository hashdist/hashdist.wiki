# Discussions of September 2013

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
