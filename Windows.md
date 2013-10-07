# Overview

HashDist is currently being developed to support common, modern operating systems, including Windows, OS X, and Linux.  Recall that there are two components to HashDist. The `hit` tool only relies on Python and Git and has been ported to Windows via the Cygwin environment.  The HashStack represents the collection of all packages that we currently know how to build.  Many, but not all packages from the HashStack have also been ported to Windows via Cygwin.

Windows development has currently been focused on 64-bit Cygwin, and is still quite new, but we'd love some users to test it out and report any issues.  We'd also love to see MinGW or UWIN ports!  Please let us know if you're interested in seeing this as well, and how you would like to get involved.

# Installation Instructions (Cygwin 64)

Download Cygwin's [setup-x86_64.exe](http://cygwin.com/setup-x86_64.exe 
) and install Git, wget, Make and Python using the GUI installer.  Make sure that you setup-x86_64.exe is accessible from the Cygwin command line and on the PATH.  You may need to run your terminal in administrator mode in order for this to work.

## CPython workaround 

~~Although a patch is currently in review by the Cygwin maintainers, if you want a functioning Cygwin 64 Python you currently need to patch the (currently) broken CPython install on Cygwin.~~  As of Oct 3, python-2.7.5-3 is available in the official Cygwin repositories.  Please make sure that the output of `cygcheck.exe -c python` shows that your Python installation is at 2.7.5-3 or greater and that the uuid test passes.

    wget http://bugs.python.org/file31377/uuid.patch 
    patch -d /usr/lib/python2.7 -p2 < uuid.patch 

### UUID Test

Test your Python with the following command: 

    python -c "import uuid; print(uuid.uuid4())" 

It should print out a UUID string that looks something like: 5036a1d1-f92c-424c-8c50-911068179022 

## Build Proteus and HashStack on Cygwin 

If you've got a functional Git, Python, and Make, HashStack will 
bootstrap the rest of your dependencies: 

```
#clone proteus and checkout pre-1.0 branch 
git clone -b cygwin-hack https://github.com/erdc-cm/proteus.git 
cd proteus 
make stack # will clone hashstack and checkout the right branch, bootstrap Cygwin, then call update 
make install # will build and locally install Proteus 
make check 
make parallel_check 
```

If you'd like to perform a manual check after installation 
```
cd proteus 
PATH=$PWD/cygwin/bin:$PATH 
PYTHONPATH=$PWD/cygwin/lib/python2.7/site-packages mpirun -np 4 python 
test/test_meshParitionFromTetgenFiles.py 
```