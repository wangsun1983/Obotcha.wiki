A synchronization aid that allows one or more threads to wait until
 a set of operations being performed in other threads completes.
# Example
```
CountDownLatch latch = CountDownLatch::New(1);
Thread t1 = Thread::New([&latch]{
   printf("t1 thread start \n");
   usleep(100*1000);
   printf("t1 thread start countDown \n");
   latch->countDown();
   printf("t1 thread finish countDown \n");
});
t1->start();
printf("main thread start wait\n");
latch->await();
printf("main thread finish wait\n");
```

# Console
```
t1 thread start
main thread start wait
t1 thread start countDown
t1 thread finish countDown
main thread finish wait
```