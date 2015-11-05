Installing Moksha under [Arch Linux](https://www.archlinux.org/) is potentially a fairly simple task and consists of installing the dependencies and then compiling and installing Moksha. 

# Installing Dependencies
To install Moksha's dependencies run:

```sh
alias inst=`sudo pacman -S`
inst efl elementary evas_generic_loaders doxygen libjpeg-turbo xcb-util-keysyms
wget -cqO- https://download.enlightenment.org/releases/e_dbus-1.7.10.tar.bz2 | tar -xv
cd e_dbus-1.7.10
./autogen.sh --prefix=/usr && make && sudo make install
```

# Compiling and Installing Moksha
After getting the dependencies, merely run:

```sh
JEF=https://github.com/JeffHoogland/moksha/archive
wget -c $JEF/0.1.0.tar.gz | tar -xz --transform=s/moksha-0.1.0/moksha/
cd moksha
./autogen.sh --prefix=/usr && make && sudo make install
```