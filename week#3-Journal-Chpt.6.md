Week #3 Journals                                       chapter #6 A++ textbook

Memory Management ( canvas) - responsible to find and allocated the main memory 

Due to the growth of technology. The expansion of the Internet accessibility grew to however as the memory increased the speed tended to slow down by a slight few. As a programmer views when memory is lost. Due to an electrical power failure, so does the content working at the time. 
1 . 1 Basic memory management- The operating system is in charge of making new room for memory to be available. Not only that, being able to locate that memory is really important. 
Partitioning: From the breakdown of the word it means to pull apart and create new space for that “memory” to be able to settle in. This creates a new section to allow the OS to perform various tasks.
Fixed partitioning(static): The physical layer that allows the user to divide the memory , This memory is either splitted evenly or adjusted to the OS request. *keep in mind that it can’t overlap. *Static means that you are physically changing it , configure it. 
Variable Partitioning(dynamic): It coordinates due to the strict need of incoming memory of the RAM /main memory .
“The partition size will be equal to the incoming process “ .
Virtual Memory: Virtual memory gives direction and is sided with a “map”, When a program address and ram address don’t correlate or have enough address space we use the map to help send unused data to a disk. This keeps the data and when needed it’s sent back. Since we are using RAM it could take time for it to reach on time but it will reach on. 
Paging : It’s an OS that retrieves data from a secondary storage(HDD) that was found from a computer storage . in which physical 
The Physical memory is divided to fit the related size of a page frame and page, Since the RAM is limited compared to HDD ,our activities increase this help efficient management work smoothly. 
1 . 2 Memory management Requirements. Organizing and to locate memory at any given time as well being able to “free & reuse when no longer needed”. 
Relocation: When swapping memory  into or out port not all the time it would be freed spaced up to the disk or main memory  so we have to relocate it into another space in the meantime
Protection: Making sure the programs don’t overlap each other .When relocating a piece of memory either traffic way you have to keep in mind the .The distance between each other due to the address and you don’t want it to get mixed up 
Sharing : Even though processor data don’t interfere with each other we  want it at time to share so you aren’t left with copies. The sharing must be controlled by the OS not compromised the system 

(Logical) Contiguous Organization: Its I-D linear addresses that are organized into modules. This refers to(“Read-only,Execute-only”).It could be “unmodified” or slightly modified. In order to do so the OS and hardware work together support the basic procedure ,procedure & sharing within one another. 
Each module is different so they require different degrees & protection. 
Sharing modules on a processor are possible once it lets it share at a desired speed.


(Physical)Non- contiguous Organization: There two types of memories one is Main memory & Secondary memory. Easily referred as current memory  & fast but costly $$$.Other is for storage data for Long-Term basis , : 

Process Management   (canvas) ;  A CPU not only executes programs but runs other tasks and helps operate referred to as “Processors” =Program of execution. In order to get those tasks done , they also need tools such as Memory files, I/O devices, and CPU time. 
For example, Processor jobs include: System Task, Time shared user, Batch job 
  
Process is the unit of systems -> Systems collect the processes -> OS processes-> execute the system code and what's left goes to user processes -> * “All Processes can execute concurrently “.  - ???????? Am lost here
OS are responsible for processor management
Create & get rid off the user and system 
The act or discontinuation of processes 
The “provision of mechanism” deals with the processing of data & execution(aborting or restarting.” 

The Concept Process = The process of the Processor” sets of instructions  to perform  a series of tasks. 
The Programs are executable files that are found in  secondary memory -->In order to execute the performance they need to be loaded into the primary memory. This process to get it from Point A to Point B is called “process.
Process v Program   
Program= Group of instructions as to where the process is the activity  
Process = Executing Programs
Process Management The OS system assists the computer System software , on the hardware performance process management functions. 
OS keep track of active process & allocate  its destination according to it’s policies 
OS maintains many data structure efficiently  
Process management looks for it’s program execution to allocate to the process when it’s created.
Single processors may be shared among several processors used with scheduling algorithms to determine when to stop work on One process to a different one . 
     The OS ,process management functions       
Process creation ->  Termination of process- > Controlling the process-> Process scheduling-> Dispatching-> Interrupt/ Exceptional handling -> switching between processes -> process synchronization -> Inter-process communication support ->  Management process control block

Process State= Between the long process that occur 5 execution status occur 
Executing = process currently running & controls the CPU
Waiting: Process currently running but had to wait for CPU to be available 
Blocked: Process currently waiting for I/O or wait for arrival of input or output to be sent.
Suspended: Process currently running BUT some reason OS has not place a process
Ready!: Process in memory that executes given CPU time.

Implementation Of Process = The OS keep a invisible table chart called (PCB)process control block as goes by Switch Frame & Process Table ,
Each entry identifies a process information that could be 
Process state > Program counter >Stack pointer > Memory allocation > Status on open files > accounting> scheduling info.
Everything about the process MUST BE SAVED so when the switch occurs from running state to ready state it can  be synchronized . 
The  following is shows information stored in a PCB(process control block) & more quick on what it does 
Process state : The 5 execution statues occurs =
Executing ,waiting , blocked ,suspended, ready
Process Number: Each process identifies Process No. (Process ID)
Program counter: Indicated the address of instructions to be executed for this process
CPU register: Vary on the # and types 
Memory management info -which includes base & bounds registers or page table 
I/O status: Composed I/O request ,I/O devices found on this process , list of open files 
Processors scheduling - Process priority ,pointers to scheduling queues or any scheduling parameters
LIST OF OPEN FILES 


Threads  = Enables the program to split into logically separate pieces and have pieces run independently of each other until needed to reunite to  communicate 
Multiple threads=composed of several independent sub-processes (work on common data)
Sharing  resources can help effectively if the scheduler is aware of the programs going to be running. The algorithm can’t know but the programmer does. 
> threads are helpful in this case to organize the execution of a program . // when the scheduler gives the heavyweight processor CPU time. 
