Correpondence izel.erdogan@radboudumc.nl


This document is meant for new users to HPC(snellius) environment. 
## Snellius
Before learning any commands, it is important to understand why we use Snellius. Snellius is a high performance  computer that we need to use because a typical PC cannot perform the analyses we do due to insufficient memory and power. For example, a laptop may have 16 cores. On snellius we are able to reserve 32,64,96,128 or more cores -for a certain amount of time- depending on what the analysis/task needs. 

To connect to snellius, you need to download tools that will enable you to connect via ‘SSH tunnel’. This can be mobaxterm or putty for windows, and tabby or putty for Mac(although there are other tools, maybe install for whatever you like by searching for ‘ssh clients for mac’). Hostname is snellius.surf.nl and port is 22.

When you log in to the snellius, it means you are in the interactive linux terminal. In this terminal, the command line ‘bash’ is used. So if you want to know simple commands of bash you can find this here(you will need directory and file operations sections more than others):
Linux Command Line Cheat Sheet by DaveChild 
https://cheatography.com/davechild/cheat-sheets/linux-command-line/

## Budget
The use of snellius is not free. We have a limited computational hours that we can use for a year. The budget is deducted by the duration you used in the job submission. The time your commands took on the interactive terminal is not deducted. This is why it is important to learn about job submissions, and ask a professional before submitting your first couple of jobs. You can run ````accinfo```` and ```accuse``` commands to see account info and who used how much of the budget.
## Folder structure

What is often suggested is project based structure. However in many cases the data you collected or downloaded will be used by more than that project or by others doing other projects in the group. This is why I suggest dataype based structure: for example summary statistics, This can co-exist with project_name based folders by the way. MEaning you dont have to have a datatype folderif that data is specific to that project. You can still have the project folder where you run your analyses and have your intermediate data, but this dta will be used as a symbolic link to the actual data folder. 
![image](https://github.com/izeler/beginner_essentials_snellius/assets/80532023/dce83309-28c1-47b3-b4a9-becb89bb49e8)
![image](https://github.com/izeler/beginner_essentials_snellius/assets/80532023/0f7a98a0-1655-4418-8fd6-96abdeb1f5f2)


## R & Python
Using programs like R and python on snellius requires us to load a specific module so that the environment for that program to run is created. This is done by command:
module load <modulename>
    
For example:
```
module load 2022
module load Python/3.10.4-GCCcore-11.3.0
```

Below are the links from Surfsara wiki page showing which modules you have to load in your interactive terminal before using R and python. 
    
R tutorial
https://servicedesk.surf.nl/wiki/display/WIKI/R

Python tutorial
https://servicedesk.surf.nl/wiki/display/WIKI/Python
    
## Errors
Pretty much all the time we get errors. Errors can be simple e.g.syntax error, R/python version error or more complex e.g. a problem in our data. In either case, please pay attention to what the error says carefully, because often the solution is in that message or at least it is the starting point of the solution while debugging your code. If it is an error you have not seen before, simply google it. Often you will find a solution in websites like stackoverflow.
## Submitting jobs
Often we need to submit a job to perform our analyses/tasks. Submitting a job means: instead of running the commands on the interactive terminal, you send the commands to a s part of the snellius to run this task in the background. This is needed for many reasons. Firstly, the interactive terminal we use is limited in memory and power. When we submit a job, we are able to allocate the memory and the power needed for the task. Secondly, some tasks will take long time where internet connection can break or laptop may close. When you submit a job, the task does not get interrupted because of this issues. But there are many issues that can cause a job to be cancelled. It can be a simple error in your script such as syntax error or the time reserved may not be enough for this task to be completed. Or it can be that you forgot to load the modules necessary for the program you need.
    

More advanced tutorials on submitting jobs on Surf wiki
https://servicedesk.surf.nl/wiki/display/WIKI/Creating+and+running+jobs


Job scripts start with !/bin/bash line to inform the computer that it is bash language
```bash    
#!/bin/bash
#SBATCH --nodes=1  # number of nodes your analysis requires(usually 1 node is enough since it has 128 cores)
#SBATCH --cpus-per-task=32 # number of cores 
#SBATCH --partition=genoa  # partition of type of nodes (on snellius we have rome, genoa, fat_genoa, fat_rome fat has more memory )
#SBATCH --time=01:00:00 (time in hh:mm:ss format)
```
In the time flag it is also possible to indicate the amount of days with dd-hh:mm:ss. Therefore be careful that you do not use hh-mm:ss for example because the amount of hours would then be translated into days due to ‘-’.
See the link above to find out about convenient slurm commands to control/view your jobs
Convenient SLURM Commands – FASRC DOCS (harvard.edu)
## Group folder / project space

Since students(master’s, bachelor’s) tend to stay for short periods of time, it is FAIRer not to give writing rights to student in the project space. When students leave the folders owned by them may become unusable.
The contact person of the project space can  transfer this data from scratch into the project space. This way the owner is the contact person who is in charge of the data.


The group folder is structured so that it does not become a mess in the future. Therefore please do not make a directory in the group folder for test data during intermediate data analyses or to transfer someone data. 
If you need to send some colleague data or file, please copy-paste them into a folder you create in the scratch since scratch folders will accessible by you and your colleague assuming they have snellius account.
For example:
```
cp path/to/the/file.txt $TMPDIR
```
You can also benefit from scratch folder for job submissions as it is faster. Read more here:
https://servicedesk.surf.nl/wiki/display/WIKI/Copy+input+data+to+scratch


## Making a symbolic link
As a general rule, the data that will be used by many people should be stored in group folder and be used from there. Symbolic links to the group folder makes is easier to use the data from the group folder.
```bash  
ln -s [OPTIONS] FILE LINK
```
If both the FILE and LINK are given, ln will create a link from the file specified as the first argument (FILE) to the file specified as the second argument (LINK).
    
If only one file is given as an argument or the second argument is a dot (.), ln will create a link to that file in the current working directory . The name of the symlink will be the same as the name of the file it points to.
ln -s source_file symbolic_link
Replace source_file with the name of the existing file for which you want to create the symbolic link and symbolic_link with the name of the symbolic link.
The symbolic_link parameter is optional. If you do not specify the symbolic link, the ln command will create a new link in your current directory:
In the following example, we are creating a symbolic link named my_link.txt to a file named my_file.txt:
ln -s my_file.txt my_link.txt
To verify that the symlink was successfully created, use the ls command:
ls -l my_link.txt
Creating a symbolic link for a directory:
ln -s /path/dir ~/symb_dir


## File formats
When one downloads GWAS data from publicly available source such as PGC, you may encounter different file formats. Often they are in zipped formats which can end with .gz, .tar, or .zip. After uploading this data on snellius, you would need to unzip them to be able to view it (e.g. head command) or execute it. Commands to unzip are different for every format.
```For .gz (don’t forget the -k if you want to keep the file you downloaded):
gunzip -k filename.gz
For .tar:
tar -xzf filename.tar
For .zip:
unzip filename.zip
```
## Big file transfer
Often rsync or rclone is used for transfering data to a remote host location using sftp.
When transfering big data, you may want to submit this as a job since it can take days and should proceed uninterrupted. For this purpose you can generate ssh keys and copy the key to the remote connection to establish paswordless ssh or sftp connection. 
Follow these instructions:
https://www.digitalocean.com/community/tutorials/ssh-essentials-working-with-ssh-servers-clients-and-keys




## Job parallelization
When we submit jobs, we often use 1 core (even if you reserve 32 cores) if we don’t parallelize. Parallelization makes sure the tasks are distributed to cores reserved. For example, if you will run an analysis on 22 chromosomes with the same command, you can submit a parallel job that will run on 22 cores instead of 1 which will clearly save time and budget. 
For job parallelization there are certain variables you need to provide at the beginning of the job script. 
An example of running an analysis by dividing into 32 cores for one hour in 1 node:

```bash  
#!/bin/bash
#SBATCH --nodes=1
#SBATCH --ntasks=32
#SBATCH --cpus-per-task=1
#SBATCH --partition=genoa
#SBATCH --time=01:00:00

module load 2022
module show R/4.1.0-foss-2022a

for chr in `seq 1 22`; do
  $HOME/my_R_script.R $chr &
done
wait
```  
The ‘wait’ at the end makes sure all the cores wait for each other to finish their own jobs. If wait is not there, the job will be finished as soon as one of the cores finish their task so the other tasks in other cores will not be finalized.


More advanced examples:
https://servicedesk.surf.nl/wiki/display/WIKI/Methods+of+parallelization

## Checking if the job is running in parallel

First, get which node your job is running with ```squeue``` and log into that node with ```ssh <nodename>```.
When you are logged into the node run ```top -u <username>``` to see how many cores you are using in real time.

# README rules


Include metadata first:
* Administrative metadata: resource, PI, collaborators, funder, period
* Descriptive or citation metadata: authors, title, abstract, keywords, persistent identifier, related publications,
* Structural metadata:analysis, collection method, sampling procedure, sample size, categories, variable

In the case of data collection the elaborated documentation may be stored elsewhere, or in a workflow management software. In this case, attaching links and resources in the readme to the elaborate documentation should be considered. 

In the case of using/ downloading data from elsewhere, 

## Data folder readme

* Signature: Name, date created
* Downloaded on [date] by [name surname & email] from [paste the download link]
* Restrictions: if there are any restrictions mention it at the top with capital letters and include correspondence email to the data owner. e.g. ---RESTRICTIONS OF USE---
* Resource: article identifier, website link, abstract of the article, correspondance
* Filenames in the folder - explanation
* Sample size
* In the case of data collection by the person who created this readme: everything about data collection, or refer to a link where you have all the documentation, link has to be readable by everybody.(future users to come after you as well)
* Log every change/creation of new files
* Possible passwords for zipped folders 
* If you ever delete data, mention with the reason
* Do not change the date, copy or move data with -p argument the keep the original date.
* In the case of data collection, describe all the variables, ancestry, QC steps,  filtration with rationale.
* When there is a newer version of the same dataset is released, create old folder containing all the data and related content to it.
* When formatting data for different softwares, create a folder for each software and keep the data separate. Describe the format changes with the code in the readme.
* In the case of using a web interfaced software for intermediate data include all the parameters of the software. 
* When reformatting include the command used. (e.g. awk, sed, gsub or combinations with regex). Often re-formatting is re-used, hence this saves a lot of time.



