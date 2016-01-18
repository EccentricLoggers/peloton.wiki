## Ubuntu Quick Setup

1. Install the packages in this [package list](https://github.com/cmu-db/peloton/blob/master/scripts/vagrant/packages.sh)
>```
>wget https://raw.githubusercontent.com/cmu-db/peloton/master/scripts/vagrant/packages.sh
>sudo sh ./packages.sh
>```

2. Now, go to the [Build Peloton](https://github.com/cmu-db/peloton/wiki/Installation/_edit#build-peloton) step.

## OSX/Windows Quick Setup

1. Install Virtualbox and Vagrant (if needed).

       [Virtualbox Download](https://www.virtualbox.org/wiki/Downloads)  
       [Vagrant Download](https://www.vagrantup.com/downloads.html)  
       [Vagrant OSX Tutorial](http://coolestguidesontheplanet.com/getting-started-vagrant-os-osx-10-9-mavericks)   
       [Vagrant Windows Tutorial](http://www.sitepoint.com/getting-started-vagrant-windows/)

2. Copy over the Peloton Vagrant file to the location where you would like to setup Vagrant.
>```
>cd ~/git/
>wget https://raw.githubusercontent.com/cmu-db/peloton/master/scripts/vagrant/Vagrantfile
>```   

3. Boot the vagrant box
>```
>vagrant up
>```

4. Connect to the vagrant box
>```
>vagrant ssh
>```

5. Now, go to the [Build Peloton](https://github.com/cmu-db/peloton/wiki/Installation/#build-peloton) step.

### Vagrant Reload

In case you wish to [reload](https://docs.vagrantup.com/v2/cli/reload.html) the virtual machine so that any changes made in the Vagrantfile take effect, use this command:
>```
>vagrant reload --provision
>```

## Build Peloton

Before building `peloton`, make sure that you have installed all its software dependencies by following the instructions given above in `Ubuntu Quick Setup` or `OSX/Windows Quick Setup` depending on your machine. 

1. Run bootstrap 
>```  
>./bootstrap  
>```

2. Go the build directory and run configure
>```
>cd build
>../configure  
>```

3. Build and install Peloton
>```
>make -j4  
>sudo make -j4 install
>```

4. Update paths in `.zshrc` or `.bashrc` or your favorite shell's startup file :
>```
>export PATH=/usr/local/peloton/bin:$PATH
>export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/usr/local/lib
>```