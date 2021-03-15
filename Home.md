# Popcorn compiler on Alpine

The goal of this project is to run the Popcorn compiler on Alpine Linux.

## Installation

1. Install the following packages:
```
apk add --no-cache \
	zsh curl git htop wget tmux nano ripgrep fd tree ranger ninja make cmake tar xz zip bash gawk grep mercurial autoconf patch \
	flex bison subversion texinfo \
	libexecinfo-dev \
	python3 py3-pip \
	python2 \
	build-base alpine-sdk linux-headers musl-dev coreutils
```

2. Download and install musl-based cross compilers from [musl.cc](http://musl.cc/):
```
cd /opt
wget https://musl.cc/x86_64-linux-musl-cross.tgz
wget http://musl.cc/aarch64-linux-musl-cross.tgz
tar -xvzf /opt/x86_64-linux-musl-cross.tgz
tar -xvzf /opt/aarch64-linux-musl-cross.tgz
ln -sf /opt/x86_64-linux-musl-cross/bin/x86_64-linux-musl-g++ /bin/x86_64-linux-gnu-g++
ln -sf /opt/aarch64-linux-musl-cross/bin/aarch64-linux-musl-gcc /bin/aarch64-linux-gnu-gcc
ln -sf /opt/x86_64-linux-musl-cross/bin/x86_64-linux-musl-gcc /bin/x86_64-linux-gnu-gcc
ln -sf /opt/aarch64-linux-musl-cross/bin/aarch64-linux-musl-ar /bin/aarch64-linux-gnu-ar
ln -sf /opt/x86_64-linux-musl-cross/bin/x86_64-linux-musl-ar /bin/x86_64-linux-gnu-ar
ln -sf /opt/aarch64-linux-musl-cross/bin/aarch64-linux-musl-ranlib /bin/aarch64-linux-gnu-ranlib
ln -sf /opt/x86_64-linux-musl-cross/bin/x86_64-linux-musl-ranlib /bin/x86_64-linux-gnu-ranlib
ln -sf /opt/aarch64-linux-musl-cross/bin/aarch64-linux-musl-as /bin/aarch64-linux-gnu-as
ln -sf /opt/x86_64-linux-musl-cross/bin/x86_64-linux-musl-as /bin/x86_64-linux-gnu-as
```
3. Clone the git repository and build the compiler:
```
git clone https://github.com/systems-nuts/popcorn-compiler-alpine
cd popcorn-compiler-alpine
./install_compiler.py --install-all
```
4. Compile IS from [NAS Parallel Benchmarks](https://www.nas.nasa.gov/publications/npb.html) as an example:
```
git clone https://gitlab.com/khordadi/npb-gold
cd npb-gold
make A
cd is
make 
./is_x86-64
```