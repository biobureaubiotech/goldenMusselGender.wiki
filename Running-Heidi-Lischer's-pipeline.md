#### 08/23/2018
So far, we have been able to successfully run the pipeline until the end of the step 2. In order to do it, we've changed the original script, commenting out the lines that referred to mate-pair reads (since we only have paired-end). 

By the end of the step 2, we've got the blocks and the superblocks built. Now we are going to run the _de novo_ assembly step, where reads that aligned to the superblocks will be assembled together. 

In order to run this assembly step we need to install the _de novo_ assembler AllPathsLG into the instance. Problem: can't compile it on Ubuntu. I have already tried to do it on a local machine and on our virtual machine at GCloud. However, the compilation shows many errors regarding ambiguity and redundance (error file is at the local computer). I have already tried to run the compilation using both gcc 7.3 and gcc 4.8, but still struggling with the same problem. 

If I still cannot make it work until Friday, I'm afraid we will need to try a different assembler, since Heidi Lischer's pipeline allow other assemblers to be used.    

##### Instructions to access terminal as superuser at the local computer at SENAI

1. To login as admin (root), run:
    ```console 
    rpgisi21@instance:~$ su administrador
    ``` 
2. To run commands at terminal as admin (root), run:
    ```console 
    administrador@KT38375:~$ sudo -i
    ``` 
3. Once the terminal look like it:  
    ```console 
    root@DKT38375:~#
    ``` 
    You now you are already running commands as a superuser (root/admin)

#### 08/24/2018
Fixing compilation of Allpaths-lg.  
Procedure: 
1. To redirect the compilation output to the file original_output.txt, run 
```console
root@DKT38375:~# make CMAKE_CXX_FLAGS="-fpermissive" &> original_output.txtAKE_CXX_FLAGS="-fpermissive" &> original_output.txt  
```

2. To select only the error lines to the file errors.txt, run 
```console
root@DKT38375:~# cat original_output.txt | grep error > errors.txt   
```
 
3. Evaluate the file errors.txt and fix the problems 

PS: replacing align by Align has been solving our problems. With the Vim editor, we can accomplish it by typing the command:  
```console
:%s/\<align\>/Align/gc
``` 
#### 08/27/2018
Today I kept fixing the AllPaths-LG's source code. After working on it from 8h30 am to 12pm, I stopped at the error:
```console
paths/KmerPathInterval.cc:84:10: error: ‘ulonglong big_tagged_rpint::<unnamed union>::data1_’ is private within this context  
```   
