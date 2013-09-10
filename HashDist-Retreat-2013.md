Logistics
-----

Sept. 10 - 13, Austin, TX


Plans
-----

Right now hashdist is usable by a few folks, we want to make sure we are able to push that number out to many more.  Funding wise, we are on the hook for making a hashdist-built system work on some HPC machines and getting a DSL for configuration.  For the long term, we need to analyze how we are going to push out further stages of work.


* Sync up Dag's plans and intentions with Andy, Chris, and Aron
* Discuss new critical features:
  * harden use of profiles
  * [DSL for Configuration](wiki/Domain-Specific-Language-for-Package-Configuration)
* Build hashstack (previously python-hpcmp2) on various resources
  * HPC: Stampede, Garnett
  * Mac OS X
  * Windows
* See how to tackle some of the many [issues](https://github.com/hashdist/hashdist/issues)

Notes
-----

### High Priority Tasks

* DSL discussion
* Local package caches (source cache)
* full build of "python-hpcmp2"
* Determine marketing strategy
  * what do we name things
  * How many repositories do we need? (Just One)
  * Everything works from the start
* Switch --depth=1 for commits
* Reuse as much into a build commits
* Relocatability is only imposed for binary distribution into arbitrary paths
* Remove imposing exec(), HPC systems have no dynamic process management from MPI)


Results
-------