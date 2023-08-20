# How to create a thread
1. Create thread with lambda function   
```
int value = 100;
Thread t1 = createThread([&value]() {  
    value = 1;  
});
t1->start();
```