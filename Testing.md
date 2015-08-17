### Build Peloton in Debug Mode

```
./bootstrap

cd build  
../configure --enable-debug  

make -j4  
sudo make -j4 install
```

### Test terminal

```
initdb ./data  
cp ../postgresql.conf ./data  

pg_ctl -D ./data start  
createuser -s -r postgres  

psql postgres  
help  

pg_ctl -D ./data stop
```

### Compile

```
make check -j4						// Build and execute tests  
cd tests; make check-build -j4		// Only build the tests
```