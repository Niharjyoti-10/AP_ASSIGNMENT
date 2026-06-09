## QUESTION
Assignment 15: Write a multithreaded C program using POSIX threads (pthread) where multiple threads increment a shared global counter variable many times. First implement the program without any synchronization and observe the incorrect output caused by a race condition. Then modify the program using a mutex (pthread_mutex_t) to protect the critical section and produce the correct final counter value. Your program must demonstrate thread creation using pthread_create(), synchronization using pthread_mutex_lock() and pthread_mutex_unlock(), and thread completion using pthread_join(). Also explain briefly why the race condition occurs and how the mutex solves the problem.


Ans- A race condition occurs when multiple threads access and modify the shared counter variable 
simultaneously without synchronization. The statement counter++ is not executed as a single 
operation; it involves reading, incrementing, and writing the value back. When several threads 
perform these steps at the same time, some updates may be lost, resulting in an incorrect final 
counter value. A mutex solves this problem by allowing only one thread to access the critical 
section at a time using pthread_mutex_lock() and pthread_mutex_unlock(). This ensures safe 
access to the shared variable and produces the correct final counter value.