An ThreadPoolExecutor that executes each submitted task using
 one of possibly several pooled threads, normally configured
 using ExecutorBuilder factory methods.
# 1.Example (Use lambda to sumbmit a task)
**Sample Code:**
```
ThreadPoolExecutor t = ExecutorBuilder::New()->newThreadPool();
int value = 100;
t->submit([&value]() {
    printf("value is %d \n",value);
});
```
**Console:**
```
value is 100
```

# 2.Example (Use class that implements Runnable to sumbit a task and get result)
**Sample Code:**
```
DECLARE_CLASS(MyResult) {
public:
  int value1;
  long value2;
};

DECLARE_CLASS(RunTestObject) IMPLEMENTS(Runnable) {
public:
    void run() {
        MyResult r = MyResult::New();
        r->value1 = 100;
        r->value2 = 123;
        st(ExecutorResult)::Set(r);
    }
};

auto pool = ExecutorBuilder::New()->newThreadPool();
RunTestObject objRun = RunTestObject::New();
Future f1 = pool->submit(objRun);
MyResult r1 = f1->getResult<MyResult>();
printf("value1 is %d,value2 is %d \n",r1->value1,r1->value2);
```
**Console:**
```
value1 is 100,value2 is 123
```
