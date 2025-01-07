A synchronization aid that allows a set of threads to all wait for each other to reach a common barrier point.  CyclicBarriers are useful in programs involving a fixed sized party of threads that must occasionally wait for each other.
# Example
```
Thread t1 = Thread::New([&] {
    printf("t1 start \n");
    barrier->await();
    printf("t1 end \n");
});
  
Thread t2 = Thread::New([&] {
    printf("t2 start \n");
    barrier->await();
    printf("t2 end \n");
});
  
Thread t3 = Thread::New([&] {
    printf("t3 start \n");
    barrier->await();
    printf("t3 end \n");
});
  
t1->start();
t2->start();
t3->start();
```

# Console:
```
t1 start
t2 start
t3 start
t3 end
t1 end
t2 end
```
  