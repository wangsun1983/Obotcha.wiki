A condition variable is a synchronization primitive that allows multiple threads to communicate with each other. It allows some number of threads to wait (possibly with a timeout) for notification from another thread that they may proceed. A condition variable is always associated with a mutex.
# Example
```
Mutex mMutex = Mutex::New();
Condition c = Condition::New();

Thread t1 = Thread::New([&]{
    AutoLock l(mMutex);
    printf("t1 wait \n");
    c->wait(mMutex);
    printf("t1 is waked up \n");
});
t1->start();

usleep(1000*100);
printf("main thread start wake t1 \n")
c->notify();
```

# Console
```
t1 wait
main thread start wake t1
t1 is waked
```