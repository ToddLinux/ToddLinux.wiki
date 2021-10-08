* package: a bundle of files, every package comes with name and version
* package source: source for creating a package; one package might require multiple package sources
* environments:
    * host environment: initial machine used for the first builds (usually a virtual machine running on it's own "host"-the real hardware)
    * chroot environment: environment installed on the host used to combat shared object hell and build target
    * target environment: machine running the final build os