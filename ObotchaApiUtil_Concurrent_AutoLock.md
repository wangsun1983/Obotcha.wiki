# 1.use auto lock to protect resource
```
xxxxx
Mutex m = Mutex::New();
{
    AutoLock l(m); // start lock
    //some operation...
} //lock will be released
```

# 2.force to release autolock
```
xxxxx
Mutex m = Mutex::New();
AutoLock l(m); // start lock
//some operation...
l.release(); //force release auto lock
```