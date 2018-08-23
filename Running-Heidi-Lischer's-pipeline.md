### 08/23/2018
So far, we have been able to successfully run the pipeline until the end of the step 2. In order to do it, we've changed the original script, commenting out the lines that referred to mate-pair reads (since we only have paired-end). 

By the end of the step 2, we've got the blocks and the superblocks built. Now we are going to run the _de novo_ assembly step, where reads that aligned to the superblocks will be assembled together. 

In order to run this assembly step we need to install the _de novo_ assembler AllPathsLG into the instance.     