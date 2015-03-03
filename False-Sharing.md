##1 Introduction

The primary trend of processor design is multicore CPUs the last ten years. The reason for this is the need to increase the performance of computers. The use of multi-core technology achieves higher performance, while avoiding the growth of energy consumption.  
The presence of multiple cores provides software developers to use parallelization. Programmers need to efficiently distribute the functionality of their applications through the available computing resources, organize parallel execution of tasks.

##2 Сache  

Modern multi-core processors have a multi-level organization of cache. Distinguish cache first, second and third levels.   
*The first-level cache (L1)* works directly with the processor core, has the lowest access time.  
*The second level cache (L2)* also belongs to a particular processor core. This cache is larger and slower than the first-level cache.  
*The third-level cache (L3)* is the largest and slow, but still it is much faster than main memory. L3 cache shared by all CPU cores (in the architecture of processors Intel).  

__*Cache line*__ - is the smallest unit of information that can be transferred between main memory and cache. The size of the cache line may vary for different processors, but in most x86 processors it is 64 bytes. Each cache line has a special status flag to track data modification operations.  

The presence of the cache memory increases the processing speed, but complicates the system work with multi-threading. Cache per core is filled with the data needed for the thread executing on this core. If streams simultaneously run on different cores, share data and modify them, there is a need for synchronization mechanisms that ensure priority access to shared data consistency and content of local caches of all cores. When a read operation, the data is simply copied into the cache for each core. But when write operation the changes made by one thread should get into the caches of other cores if their threads requested access to the data.    
__*Cache coherency*__ - cache's property for maintain the integrity of data stored in local caches of all cores. There are special cache coherence protocol to implement cache coherency.  

##3 False sharing  
False sharing occurs when threads on different processors modify variables that reside on the same cache line. This invalidates the cache line and forces an update, which hurts performance.  

![](https://pp.vk.me/c624716/v624716821/2233d/rDqEhhloSQ0.jpg)  

False cache line sharing difficult to detect and negatively affects the performance of the application.