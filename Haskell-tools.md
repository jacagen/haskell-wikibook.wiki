# GHCup
Can be used to install other tools. 

* [GHCup](https://www.haskell.org/ghcup/)
* [Installing GHCup on Apple Silicon](https://gitlab.haskell.org/haskell/ghcup-hs/-/issues/101)

# Stack

**_I am not using this now, since it does not seem to work well with GHCup on Apple Silicon._**

`stack` seems to be the most modern way to set up a Haskell project (_i.e._ better than Cabal).

I still haven't figured it all out yet.  [Here](https://medium.com/@dogwith1eye/setting-up-haskell-in-vs-code-with-stack-and-the-ide-engine-81d49eda3ecf) is some useful info about setting up stack and making it work with Visual Studio Code, but it seems to be somewhat out-of-date (in that the VSCode extensions have advanced since it was written).

Tentative instructions follow. (They assume you already have Haskell & Stack installed.)

## Set up a new project

`stack new` _project-name_

This creates a child directory for the project.

From inside the newly-created directory:

`stack setup`

# Cabal 
A lower-level (?) project setup, upon which stack is built.

* [Cabal](https://www.haskell.org/cabal/)
* [User guide](https://cabal.readthedocs.io/en/3.6/)

# Haskell Language Server
A server which IDEs (including VSCode) talk to in order to provide editing features.
