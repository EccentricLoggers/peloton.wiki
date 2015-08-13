## Installation


### Ubuntu Quick Setup

```
sudo apt-get install g++ pkg-config libtool libtbb-dev libjson-spirit-dev libreadline-dev libmm-dev libdw-dev libssl-dev
```

### OS X Quick Setup

```
brew install automake tbb json_spirit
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

### Build Peloton with Debug Enabled

```
./bootstrap

cd build  
../configure --enable-debug  

make -j4  
sudo make -j4 install
```

### Update paths

```
export PATH=$PATH:/usr/local/peloton/bin  
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/usr/local/lib
```