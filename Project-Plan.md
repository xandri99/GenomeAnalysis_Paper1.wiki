# Overview of the Project

## What is the aim of your project? What question(s) do you want to answer with your research?

## What type of analyses will you perform in order to answer these questions? And in which order? Which software will you use? Are there any time bottlenecks? If so, can you identify any analyses that will require longer times?

## What is the time frame for your project? Can you define some time checkpoints for when you should have finished certain analyses? When do you need to have finished running all the softwares so you can start to analyze the data?

## What types of data will you be handling? How much space do you need in order to store the data? (You might not know that in advance, but pay attention to this as you work and manage your available space!)

## How will you organize your data? (see “Project Organization”)


# Analysis & Schedule
| Day    | Deadline | Process                 | Data Used                         | Software       | Estimated Time | Status   |
| ------ | -------- | ----------------------- | --------------------------------- | -------------- | -------------- | -------- |
| 23/03  | 23/03    | Seminar                 | -                                 | -              | 2h             | Completed|
| 25/03  | 29/03    | Write Project Plan      | -                                 | -              | 5h             | On-going |
| 28/03  | -        | Read Quality Control    | ?                                 | FastQC         | 10min          | Pending  |
| 30/03  | -        | Reads Preprocessing     | ?                                 | Trimmomatic    | 50min          | Pending  |
| 4/04   | -        | DNA Assembly            | ?                                 | Spades & Canu  | 6.5h           | Pending  |
| 7/04   | -        | Assembly Evaluation     | Data from the Assembles done      | Quast          | 15min          | Pending  |
| 10/04  | -        | Annotations             | Using the Assembly Data           | Prokka         | 5min           | Pending  |
| 14/04  | -        | Aligner                 | ?                                 | BWA            | 45min          | pending  |
| 18/04  | -        | Differential Expression | ?                                 | Htseq          | 7h             | Pending  |
| 24/04  | -        | Differential Expression | ?                                 | Deseq2         | unknown        | Pending  |
| 30/04  | 17/05    | Work on Github          | -                                 | Github         | 10h            | On-going |
| 10/05  | 17/05    | Prepare Slide Show      | All data                          | Google Slides  | 3h             | Pending  |


sosmosmosm


             +-----------------+        
             |     Seminar     |        
             +-----------------+        
                    |                      
                    |                      
                    v                      
             +-----------------+        
             | Write Project  |        
             |      Plan       |        
             +-----------------+        
                    |                      
                    |                      
                    v                      
 +----------------+ +---------------+   
 | Read Quality   | | DNA Assembly  |   
 |    Control     | |               |   
 +----------------+ +---------------+   
                    |                      
                    |                      
                    v                      
           +------------------+          
           | Assembly         |          
           |   Evaluation     |          
           +------------------+          
                    |                      
                    |                      
                    v                      
             +-------------+             
             |  Annotations |             
             +-------------+             
                    |                      
                    |                      
                    v                      
             +------------+              
             |   Aligner  |              
             +------------+              
                    |                      
                    |                      
                    v                      
 +----------------+ +----------------+  
 | Differential   | | Differential   |  
 |   Expression   | |   Expression   |  
 |      (1)       | |      (2)       |  
 +----------------+ +----------------+  
                    |                      
                    |                      
                    v                      
             +----------+                
             | Work on  |                
             |  Github  |                
             +----------+                
                    |                      
                    |                      
                    v                      
        +----------------------+         
        | Prepare Slide Show   |         
        |  for Presentation    |         
        +----------------------+         

# Data management plan
