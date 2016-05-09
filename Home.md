# Write Ahead Logging
## Accomplished Goals

+ Multi-thread logging and recovery for concurrent txns
+ Single-thread checkpoint creation and recovery
+ Lightweight logging during transaction execution, only log committing txns
+ Cooperate log recovery and checkpoint recovery 
+ Truncate/minimize log files by checkpoint

## Logging Module Design

<img width="700" alt="screen shot 2016-05-06 at 12 30 40 am" src="https://cloud.githubusercontent.com/assets/5545640/15064410/f2f4eda4-1321-11e6-95ce-4b6e383d89d4.png">


Logging manager controls all backend loggers and frontend loggers. It provides interfaces to query and manage these loggers. During Peloton startup, logging manager reads configuration file for log settings. Such as which logging protocol should be used.

The backend loggers are thread-local instances. It is responsible of collecting all logs generated in the work thread.

The frontend logger is a global singleton instance. Logging manager ensures all newly created backend loggers are linked to the frontend loggers. Then the frontend logger continuously collects logs from all registered backend loggers and flush log records to log file or other persistent store.

## Logging Module Workflow and Important Interfaces

<img width="940" alt="screen shot 2016-05-05 at 8 30 17 pm" src="https://cloud.githubusercontent.com/assets/5545640/15061183/3d0a1206-1300-11e6-8248-a8530ed91f42.png">

## Recovery Protocol  
1. **Recover Checkpoint** 
2. **Find min PCID of logs**
3. **Recover transactions in log between Checkpoint id and persistent commit id**
4. **Rebuild Indexes**

## Benchmark Result

![image](https://cloud.githubusercontent.com/assets/5545640/15093991/753acbdc-1465-11e6-8575-b822275837c5.png)

![image](https://cloud.githubusercontent.com/assets/5545640/15093995/7bc5b28c-1465-11e6-9aaa-c32ee00b923f.png)

![image](https://cloud.githubusercontent.com/assets/5545640/15093996/7f581b6a-1465-11e6-8e88-a9b049288677.png)

![image](https://cloud.githubusercontent.com/assets/5545640/15093998/82456d46-1465-11e6-87b7-5238040417ea.png)

![image](https://cloud.githubusercontent.com/assets/5545640/15094001/8ad06466-1465-11e6-883e-09057e6e0a6a.png)

<img width="698" alt="screen shot 2016-05-07 at 3 08 15 pm" src="https://cloud.githubusercontent.com/assets/5545640/15094004/9096214c-1465-11e6-863e-c8eb883b44d3.png">
