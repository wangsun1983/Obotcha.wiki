# How to use Obotcha
## 1.how to declare a class and create its instance.
```
DECLARE_CLASS(SampleData) {
public:
  int data1;
  int data2;
};

SampleData instance = SampleData::New();
```
## 2.how to declare a template class and create its instance.
```
DECLARE_TEMPLATE_CLASS(SampleHashSet, T) {
public:
    void add(T val) { 
        hashset.insert(val); 
    }
    ...
}

```

## 3.how to create a instance with class
According to 1's sample class
```
SampleData instance = SampleData::New();
```

## 4.how to create a instance with template class
According to 2's template class
```
DECLARE_CLASS(MyHashTestData) {
public:
  int data1;
  int data2;
};

auto hashset = SampleHashSet<MyHashTestData>::New();
```

## 5.how to declare/use a reflected class member
```

```

[Obotcha API Document](ObotchaApiDocument)


