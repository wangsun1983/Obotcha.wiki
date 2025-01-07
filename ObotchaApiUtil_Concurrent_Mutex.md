The mutex class is a synchronization primitive that can be used to protect shared data from being simultaneously accessed by multiple threads.mutex offers
recursive ownership semantics by default.
# Example
```
DECLARE_CLASS(TestRun) IMPLEMENTS(Runnable) {
public:
    _TestRun(Mutex mutex) {
        mutex_t = mutex;
    }

    void run() {
        printf("TestRun start \n");
        AutoLock l(mutex_t);
        printf("TestRun acquire lock and start sleep \n");
        sleep(5);
        printf("TestRun finish sleep \n");
    }

private:
    Mutex mutex_t;
};

Mutex mutex = Mutex::New("test");
Thread mThread1 = Thread::New(TestRun::New(mutex));
mThread1->start();
usleep(1000 *100);
printf("main thread start acquire lock \n");
mutex->lock();
printf("main thread acquired lock \n");
```

# Console
```
TestRun start
TestRun acquire lock and start sleep
main thread start acqure lock
TestRun finish sleep
main thread acquired lock
```