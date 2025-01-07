If the spin lock is currently unlocked, the calling thread acquires the lock immediately.  If the spin lock is currently locked by another thread, the calling thread spins, testing the lock until it becomes available, at which point the calling thread acquires the lock.
# Example
```
SpinLock l = SpinLock::New();
Thread t1 = Thread::New([&l]{
    printf("t1 start \n");
    l->lock();
    printf("t1 acquire lock \n");
    usleep(200*1000);
    l->unlock();
    printf("t1 release lock \n");
});

t->start();
usleep(100*1000);
printf("main start to wait for getting lock\n");
l->lock();
printf("main finish getting lock\n");
```

# Console
```
t1 acquire lock
main start to wait for getting lock
t1 release lock
main finish getting lock
```
