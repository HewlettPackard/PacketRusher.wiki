## Installation 
This is the full installation guide, you may refer to the [README](https://github.com/HewlettPackard/PacketRusher/blob/main/README.md) for a quick start guide.

### Requirements
- Ubuntu 20.04-24.04
  - All Linux distibutions with kernel >= 5.4 should work, but untested.
  - Linux 6.6 or more recent for the eBPF user plane: older kernels use gtp5g or the userspace backend.
  - There might be issues with frankenstein kernel from RHEL/CentOS/Rocky, feel free to open a bug if you encounter one!
- Windows is not supported (Windows does not support SCTP)
- Go 1.26.2 or more recent
- Root privilege
- Secure boot disabled, only to install the optional gtp5g kernel module

A container workflow is described in [docker/README.md](https://github.com/HewlettPackard/PacketRusher/blob/main/docker/README.md).

### Install dependencies
- The Linux kernel's headers are only needed to build the optional gtp5g kernel module:
```bash
$ sudo apt install build-essential linux-headers-generic make git wget tar linux-modules-extra-$(uname -r)
```
## Install Go
You may also need to install golang toolchain from Go's official website, as the golang toolchain is probably too old in package repositories of your linux distribution:
```bash
# Warning this command will remove your existing local Go installation if you have one
$ wget https://go.dev/dl/go1.26.2.linux-amd64.tar.gz && sudo rm -rf /usr/local/go && sudo tar -C /usr/local -xzf go1.26.2.linux-amd64.tar.gz
```

### Add go binary to the executable PATH variable
You can do this by adding the following line to your `$HOME/.profile` or `/etc/profile` (for a system-wide installation):
```bash
export PATH=$PATH:/usr/local/go/bin
```
Note - Changes made to a profile file may not apply until the next time you log into your computer. To apply PATH changes immediately without logging out or rebooting, run the following command:
```bash
$ source $HOME/.profile
```

### Download PacketRusher source code
You now need to clone the PacketRusher repository, and to export the directory where PacketRusher was cloned as an environment variable.
```bash
$ git clone https://github.com/HewlettPackard/PacketRusher # or download the ZIP from https://github.com/HewlettPackard/PacketRusher/archive/refs/heads/master.zip and upload it to your Linux server
$ cd PacketRusher && echo "export PACKETRUSHER=$PWD" >> $HOME/.profile && source $HOME/.profile
```

### Build free5gc's gtp5g kernel module (optional)
- User-plane tunnels work without it: PacketRusher carries them with eBPF programs, or in userspace. See [Usage](https://github.com/HewlettPackard/PacketRusher/wiki/Usage#user-plane-tunnels).
- To use the gtp5g backend, install the dependencies mentioned earlier, and have Secure boot disabled if you are unable to install the custom Kernel module.
```bash
$ cd $PACKETRUSHER/lib/gtp5g
$ make clean && make -j && sudo make install
```

### Build PacketRusher CLI
We can now build PacketRusher!
```bash
$ cd $PACKETRUSHER
$ go mod download
$ go build -o packetrusher ./cmd
$ ./packetrusher --help
```

You can now edit the configuration in $PACKETRUSHER/config/config.yml. See the [configuration](https://github.com/HewlettPackard/PacketRusher/wiki/Configuration) wiki page for more details.

Afterwards, you can run a basic scenario using `sudo ./packetrusher ue` while in the $PACKETRUSHER folder.   
More complex scenarios are possible using `sudo ./packetrusher multi-ue`, see `./packetrusher multi-ue --help` for more details.

See the [usage](https://github.com/HewlettPackard/PacketRusher/wiki/Configuration) wiki page for more examples.