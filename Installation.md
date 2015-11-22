### Ubuntu Quick Setup

[Package list](https://github.com/cmu-db/peloton/blob/master/scripts/vagrant/packages.sh)

```
sudo apt-get install g++ pkg-config libtool libtbb-dev libjson-spirit-dev \
libreadline-dev libmm-dev libdw-dev libssl-dev
```

### Vagrant Setup
    
```
# once
$ vagrant up
[...]
$ vagrant ssh
```

### Clone Repository

```
git clone https://github.com/cmu-db/peloton.git
```

### Build Peloton

```  
./bootstrap  

cd build
../configure  

make -j4  
sudo make -j4 install
```

### Update paths

```
export PATH=/usr/local/peloton/bin:$PATH
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/usr/local/lib
```