# Python 
## Python 3.7
Python 3.7 is required to build this project. Your distribution may provide such package. In other case you will need to compile and install this version of Python by yourself. Try [this](https://tecadmin.net/install-python-3-7-on-ubuntu-linuxmint/), good luck.

## Python modules
You will need python modules
```
pip install black isort pre-commit codespell mypy types-requests
```

## Poetry
[Install instructions](https://python-poetry.org/docs/#osx--linux--bashonwindows-install-instructions).

# Package managers
## Debian
```
sudo apt install -y bash binutils bison bzip2 coreutils diffutils findutils gawk gcc g++ grep gzip m4 make patch perl sed tar texinfo xz-utils zlib1g-dev flex libssl-dev mkisofs
```

## Red Hat
```
sudo dnf install -y bash binutils bison bzip2 coreutils diffutils findutils gawk gcc g++ grep gzip m4 make patch perl sed tar texinfo xz zlib-devel flex openssl-devel
```
`mkisofs` missing.