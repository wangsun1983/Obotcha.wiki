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
};

DECLARE_CLASS(MyHashTestData) {
public:
  int data1;
  int data2;
};

auto hashset = SampleHashSet<MyHashTestData>::New();
```

## 3.how to declare/use a reflected class member
```
DECLARE_CLASS(SampleData) {
public:
    int data_a;
    DECLARE_REFLECT_FIELD(SampleData,data_a)
};

SampleData data = SampleData::New();
data->data_a= 1;

//get value
Field f = data1->getField("data_a");
if(f->getIntValue() != 1 || f->getType() != st(Field)::Type::Int) {
    TEST_FAIL("Reflect Reflect Field Read test1");
    break;
}

//set value
f = data1->getField("data_a");
f->setValue(100);
```
## 4.how to declare/use a reflected class method
```
//TODO
```

[Obotcha API Document](ObotchaApiDocument)


