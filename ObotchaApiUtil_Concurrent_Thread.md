# How to start a thread
## 1. Start a thread by lambda function   
```
int value = 100;
Thread t1 = Thread::New([&value]() {  
    value = 1;  
});
t1->start();
```

## 2. Start a thread by createing a new Class implements from Thread
```
DECLARE_CLASS(MyTest) IMPLEMENTS(Thread) {
public:
  _MyTest() {
    ...
  }

  void run() {
    ...//do some action
  }
};

auto my_thread = MyTest::New();
my_thread->start();
```   
## 3. Start a thread by creating a Runnable class
```
DECLARE_CLASS(Run1) IMPLEMENTS(Runnable) {
public:
  void run() {
      ...//do some action
  }
};

Run1 r1 = Run1::New();
Thread t = Thread::New(r1);
t->start();
```

# How to wait a thread until complete
## 1. wait indefinitely
```
Thread t1 = Thread::New([&value]() {  
    //do some actions
});
t1->start();
...
t1->join();
```

## 2. wait for specified time
*example:wait 100ms,if ret is -1,it means wait timeout*
```
Thread t1 = Thread::New([&value]() {  
    //do some actions
});
t1->start();
...
auto ret = t1->join(100); //wait 100ms
```

