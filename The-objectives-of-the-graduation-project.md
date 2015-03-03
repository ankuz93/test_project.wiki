### Aims and objectives

1. To consider the cause of the false cache line sharing on multicore CPUs;
2. Analyze and compare existing tools to detect false sharing of the cache line;
3. Detect a false shaing in a real system;
4. To assess the impact of false sharing on system performance.

***
### About False Sharing

  False sharing is a well-known problem occurring in multiprocessor systems. It results in performance degradation on multi-threaded programs running on multiprocessor environments. 
The memory system must guarantee cache coherence. False sharing occurs when threads on different processors modify variables that reside on the same cache line. This invalidates the cache line and forces an update, which hurts performance. 

Read more about the causes of the false cache line sharing [here](https://github.com/ankuz93/test_project/wiki/False-Sharing).