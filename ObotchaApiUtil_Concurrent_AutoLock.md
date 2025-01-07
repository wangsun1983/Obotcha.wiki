# 1.Use AutoLock to protect resource.
```
xxxxx
Mutex m = Mutex::New();
{
    AutoLock l(m); // start lock
    //some operation...
} //lock will be released
```

# 2.Force to release autolock.
```
xxxxx
Mutex m = Mutex::New();
AutoLock l(m); // start lock
//some operation...
l.release(); //force release auto lock
```