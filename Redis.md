# Building Redis 3.0.7

The following build instructions have been tested with Redis 3.0.7 release on RHEL7,SLES12 on IBM z Systems.

### Step 1 : Install the Dependencies
Following are the build dependencies for Redis.

*   gcc
*   which
*   tcl
*   make (RHEL7) or gmake(SLES12)
*   gcc-c++
*   git (RHEL7) or git-core(SLES12)


**Dependencies Installation Notes:**

**SLES12:**

All the above mentioned dependencies on SLES12 can be installed using below command.

        zypper install packagename

  For Example:

        zypper install gcc
        zypper install git-core

**RHEL7**
 All the above mentioned dependencies on SLES12 can be installed using below command.

        yum install package_name

   For Example:

        yum install gcc-c++
        yum install make

**Ubuntu**
 All the above mentioned dependencies on Ubuntu can be installed using below command.

        apt-get install package_name

   For Example:

        apt-get install gcc g++ make tcl git 
      
## Step 2 : Clone Redis Git repository
Clone the Redis git repository and checkout 3.0.7 branch.

        git clone --branch 3.0.7 https://github.com/antirez/redis.git

## Step 3 : Build, Install and Test Redis
* To avoid build, dependency, compiler and cache related issues it is advisable to use ```make distclean``` rather than ```make``` . Below command builds Redis.

            make distclean.

* To test Redis and install it, run the following commands.

            make test
            make install

## Step 4 : Start Redis Server
By default Redis Server runs on 6379 port. You can run the service in background by using below command.

        redis-server &

### Step 5 : Verify Installation
You can verify Installation of Redis by using Redis client command line -  ```redis-cli``` and running few commands.

For example:

        bash-4.2#redis-cli
        127.0.0.1:6379> ping
        PONG
        127.0.0.1:6379> set foo bar
        OK
        127.0.0.1:6379> get foo
        "bar"
        127.0.0.1:6379> exit



### References:
https://github.com/antirez/redis/blob/unstable/README.md

http://redis.io/
