ssh ops.narwhal.pdl.cmu.edu

git clone https://github.com/EccentricLoggers/peloton.git

git clone https://github.com/eric-haibin-lin/oltpbench.git

> ssh to the hostname of your experiment machine.

ssh dgb`x`.narwhal.pdl.cmu.edu

sudo apt-get update 

sudo apt-get install default-jdk

sudo apt-get install tmux

sudo apt-get install vim

sudo apt-get install ant

sudo sh peloton/scripts/installation/packages.sh

export PATH=/usr/local/peloton/bin:$PATH

export LD_LIBRARY_PATH=/usr/local/lib:$LD_LIBRARY_PATH

sudo mkfs.ext4 /dev/sdd

sudo mount -o discard -t auto /dev/sdd/ ~/ssd/ 


\#du -sh pl_log0/

sudo chmod 777 ~/ssd
