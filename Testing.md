### Build Peloton in Debug Mode

```
./bootstrap

cd build  
../configure --enable-debug  

make -j4  
sudo make -j4 install
```
### Build and Run tests

```
make check -j4
```