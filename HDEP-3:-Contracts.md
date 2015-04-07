Contracts
=========

Today you can only refer to concrete recipes like "openblas"
or "ATLAS" or "host-accelerate". To spec a generic stack reusable between systems
you either need a separate file per platform (as typically done today), or
some features to do something like

```
if platform == 'darwin':
    use accelerate as blas
else:
    use openblas as blas
```

...and so on. But going this route doesn't allow people to "plug in" new
alternatives by simply adding package spec -- it is not modular and composable.

We propose to add a concept of a "contract". A contract is a bit like a virtual dependency in Debian, but is parametrizable.

A contract has a name, a specific set of parameters,
and optionally assertions that checks the contract. (However the main 'contract'
is verbal in documentation of what the contract 'means', we can never hope to
write assertions that cover everything. Assertions are very much an in-principle
and best-effort thing.)


Example:
```
contract blas:
  parameters:
    multithreading: bool
    efficiency: int # 0 for reference BLAS, 1 for a "cool" BLAS, 2 for native known-to-be-best
  checks:
    - why: |
        We consider it part of the "blas" contract that you have a pkg-config
        available for BLAS.
      handler: bash
      bash: |
        pkg-config blas
    - why: |
        We consider it part of the "blas" contract that you can write a C
        program that does DGEMM and link it with $BLASCFLAGS and $BLASLDFLAGS:
      ...
```

(A longer-term idea is to also have a "probes" section where you can put code that, e.g., extracts a version number -- then that code can be run both in a host environment to probe for software, and on built-from-source software as an extra assertion. But that's for the future.)

Once a contract is defined, a build spec can elect to declare that it satisfies a contract:

```
extends: [base_package]
satisfies: [blas]
default_priority: 100
when: blas.efficiency <= 1
sources:
- key: tar.gz:l4pzq2qzackjawfvpddbyk3fwtpdetyz
  url: https://github.com/xianyi/OpenBLAS/archive/v0.2.13.tar.gz

.. may use ${blas.multithreading}

```

Now:

- If a package has "blas" as a dependency then the package to be used can be passed as an argument in profile.yaml:

```
packages:
  numpy:
    blas: mkl  # Explicitly side-step BLAS dependency; the blas contract is not
               # used at all, instead we pass the mkl package as the blas to use
```

- If no blas is provided, then we fall back to attempting to fullfill the blas contract:

```
packages:
  numpy:
    # no blas passed => use the blas contract
```

- Any package that `satisfies` the BLAS contract can be used. In practice, after eliminating packages that are eliminated by constraints, the one with top `default_priority` is used. (E.g., accelerate is given very high priority but is eliminated with platform is not Darwin).

- It is possible to pass parameters to (really: put constraints on) a contract in the same way as packages:

```
packages:

  blas:
    efficiency: 1  # adds constraint that our BLAS should have efficiency 1
  numpy:
    # no blas passed, so we will satisfy this with a blas with efficiency=1
```

- We probably only instantiate a single package per contract to start with, so that dolfin and numpy are guaranteed to end up with same blas below:

```
packages:
  numpy:
    # no blas
  dolfin:
    # no blas
```

We may want to lift this requirement in the future, but this is better seen as part of generic multi-instantiation of packages (think LLVM for both Julia and Numba..) and is left out of this spec.