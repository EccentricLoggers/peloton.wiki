> Github.com is only accessible at opts.narwhal node 

ssh ops.narwhal.pdl.cmu.edu

git clone https://github.com/cmu-db/peloton.git

git clone https://github.com/cmu-db/oltpbench.git

> ssh to the hostname of your experiment machine

ssh dgb`x`.narwhal.pdl.cmu.edu

sudo apt-get update 

sudo sh script/installation/packages.sh

export PATH=/usr/local/peloton/bin:$PATH

export LD_LIBRARY_PATH=/usr/local/lib:$LD_LIBRARY_PATH


> To run OLTPBench

sudo apt-get install default-jdk

sudo apt-get install ant

./oltpbenchmark -b tpcc -c config/peloton_tpcc_config.xml

> Other utility

sudo apt-get install tmux

sudo apt-get install vim

> To enable perf

sudo apt-get install linux-cloud-tools-3.13.0-33-generic

sudo apt-get install linux-tools-3.13.0-33-generic

sudo apt-get install linux-tools-common linux-tools-generic

sudo sysctl kernel.perf_event_paranoid=-1

sudo sysctl -w vm.max_map_count=1048576


> PSQL

psql "sslmode=disable" -U postgres -h localhost -p 54321


> If you want to mount SSD device at ~/ssd

sudo mkfs.ext4 /dev/sdd

sudo mount -o discard -t auto /dev/sdd/ ~/ssd/ 

sudo chmod 777 ~/ssd

> Check the logging directory size

\#du -sh pl_log0/

