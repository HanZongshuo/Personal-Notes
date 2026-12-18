# 数据结构
## 1. 数组
```
int[] arr = new int[5];
int[] arr2 = {1, 2, 3, 4, 5};
```
![[Pasted image 20261208231948.png]]

动态数组：长度可以自动扩容，自动移动元素

不使用泛型的数组ArrayList不用指定类型，可以放任何东西，而且取出需要转化
```
ArrayList students = new ArrayList();

students.add(new Student("John Smith"));
students.add(new Student("Helen Miller"));
students.remove(0);

students.add("Hello"); // 可以编译，但不安全
students.add(123);     // 可以编译，但不安全

Student student = (Student) students.get(0);
```

使用泛型的动态数组，取出不需要转化，只能存放这个类
```
ArrayList<Student> students = new ArrayList<>();
```

动态数组与固定的列表相互转化：

```
String[] strings = { "John", "Helen" };
ArrayList<String> list = new ArrayList<String>();
for (String string : strings) {list.add(string);}
```

```
ArrayList<String> list = new ArrayList<String>();
# 动态列表转化为Object的普通数组， 通过无参数的方式
Object[] array = list.toArray();

#动态列表转化为指定类型的普通数组 通过传入指定类型的数组
String[] array2 = list.toArray(new String[list.size()]);
```


## 2. List
对于列表而言，add所添加的需要是一个泛型及其子类，不接受父类类型。 remove可以接受任意的引用对象，包括父类，子类等，甚至不相关的类。remove的原理是通过equals（）判断是否存在匹配的元素

```
static class Car {}  
  
static class Ferrari extends Car {}  
  
public static void main(String[] args) {  
  
    List<Ferrari> cars = new ArrayList<>();  
  
    Car f40 = new Ferrari();  
  
    cars.add(new Ferrari()); // 正确  
    //cars.add(f40);        // 编译错误    
    cars.add((Ferrari) f40); // 正确，向下转型  
  
    System.out.println(cars.size());  
  
    System.out.println(cars.remove(f40));  //true
    System.out.println(cars.remove("Hello"));  //false
  
    System.out.println(cars.size());  
}
```

## 3. Set
也是属于一个接口，使用上是根据equals来判断是否有重复元素。 实现方式上有HashSet等多种实现。

## Java21 新增的三个接口
分别是`SequencedCollection<E>`， 具有明确遍历顺序的集合；`SequencedSet<E>`，具有明确遍历顺序且不重复的集合； `SequencedMap<K,V>` 有明确遍历顺序键值对的集合。
![[Pasted image 20261209224108.png]]
![[Pasted image 20261209224118.png]]
Sequenced Map的具体例子：
```
LinkedHashMap<Integer, String> map = new LinkedHashMap<>();

map.put(1, "One"); map.put(2, "Two"); map.put(3, "Three");
map.firstEntry(); map.lastEntry(); //1=One 3=Three

System.out.println(map); // {1=One, 2=Two, 3=Three}
Map.Entry<Integer, String> first = map.pollFirstEntry(); //1=One
Map.Entry<Integer, String> last = map.pollLastEntry(); // 3=Three

System.out.println(map); // {2=Two}

map.putFirst(1, "One"); // {1=One, 2=Two}
map.putLast(3, "Three"); // {1=One, 2=Two, 3=Three}
System.out.println(map); // {1=One, 2=Two, 3=Three}
System.out.println(map.reversed()); // {3=Three, 2=Two, 1=One}
```

TreeSet是有顺序的，但是不允许用户在指定位置添加，它的加入顺序只与插入顺序有关。
# 2. 集成与多态
**Java的多态通过重载和重写两个办法实现。**

在同一个类中创建多个具有相同名称的方法，但是每个方法有不同的参数列表，可以实现不同的功能就是方法重载。
```
public class Calculator {

    public int add(int a, int b) {
        return a + b;
    }

    public int add(int a, int b, int c) {
        return a + b + c;
    }

    public double add(double a, double b) {
        return a + b;
    }
}
```

比如上面三个都叫add，但是参数不同。

方法重写： 当子类中存在一个与父类具有相同签名的方法，并重新实现该方法的时候，被称作方法重写。

重写一般发生在父类与子类之间，而重载一般发生在同一个类中。重写方法的调用是在程序运行的时候动态确定的，而不是在编译时确定的（动态多态）；在编译时方法已经被确定，通过方法重载实现的，被称为静态多态。

范型：
```
List<String> names = new ArrayList<>();
List<Integer> numbers = new ArrayList<>();
List<Vehicle> vehicles = new ArrayList<>();
```
通过把原本写死的数据类型变成一个可以指定的参数，让同一个类适用于不同的数据类型，同时保证类型安全。

基本数据类型不可以作为范型参数，比如int，需要采取包装类，如Integer，Character等。可以使用数组，因为数组也是饮用类型，比如```Set<double[]> numbers = new Set<>();```

有些时候我们希望限制T的类型，比如
```
class Box<T extends Number> {
    T value;
}
```
这就要求必须是number或者number的子类

通配符？和范型类参数T在打印的时候作用一致，他们不知道具体的类型，区别在T可以推断出来，而？不能推断。

```
class Building {
    public void paint() {
        System.out.println("Painting building");
    }
}

class House extends Building {
    @Override
    public void paint() {
        System.out.println("Painting house");
    }
}

class Flat extends Building {
    @Override
    public void paint() {
        System.out.println("Painting flat");
    }
}
```

```
import java.util.ArrayList;
import java.util.List;

public class Test {

    // 方法一：使用通配符 ?
    public static void method1(List<? extends Building> list) {

        Building first = list.get(0);

        first.paint();

        // list.add(first);       // 编译错误，由于不知道是什么类型
        // list.add(new House()); // 编译错误，不确定list具体是什么类型，假如list存储的是flat那么列表就会不符合条件。 在这里building，house，flat都不可以。
    }

    // 方法二：使用类型参数 T
    public static <T extends Building> void method2(List<T> list) {

        T first = list.get(0);

        first.paint();

        list.add(first);         // 正确
        // list.add(new House()); // 编译错误
    }

    public static void main(String[] args) {

        List<House> houses = new ArrayList<>();
        houses.add(new House());

        method1(houses); // 输出Painting house
        System.out.println(houses.size()); // 1

        method2(houses);
        System.out.println(houses.size()); // 2
    }
}
```

泛型擦除：
在Java具体编译过程中，会把T替换为Obejct，作用是可以让不同泛型的参数共用一个运行时的类，泛型负责在编译的时候保证类型的安全。

**泛型方法和普通方法进行重载时，必须保证类型擦除后的方法签名仍然不同。**

```
//错误的方法：  类型擦除后方法签名一致
public static <T extends Number> void fun(T i) {}
public static void fun(Number i) {}

//正确的方法：
public static <T extends Number> void fun(T i) {}
public static void fun(String i) {}
```

不允许直接创建泛型数组，因为类型擦除会将T转化为Object，，导致无法确定数组的具体类型。

序列化：
Java中大多数对象可以序列化，转化成字节流并写入文件，对象可以从字节流中重建，字节流可以从文件中读取。
```
public class Person implements Serializable {
private static final long serialVersionUID = 123456789L;
static String country = "CHINA"; // not serialized
private int age;
private String name;
transient double height; // not serialized
// getters and setters
}
```

父类实现了序列化，那么子类自动具备可序列化的能力。
```
class Address {
	String addressLine, city, state;
	public Address(String addressLine, String city, String state {
	 this.addressLine=addressLine;
	 this.city=city; 
	 this.state=state;
	 }
}class Student implements Serializable {
	int id; String name; Address address;
	public Student(int id, String name) {
	this.id = id; this.name = name;
	}
}
//由于Address没有实现序列化，因此Student类不能实现序列化
```
## enum
适用于固定，有限，不可变的常量实例集合（如状态，星期，性别），防止被集成，底层被编译器自动修饰为final，构造方法强制为private。

```
enum Color { Black, Blue, Green, Red }
enum Shape { Rectangle, Circle, Square }
enum StudentType { BS, MS, PhD }

Color color = Color.Black;  //声明一个类型为Color的变量color，把Black赋值给它
Shape shape = Shape.Circle;
show(shape, color);

private static void show(Shape shape, Color color) { ... }
```

```
public enum HttpStatus {
    OK(200, "Success"),
    NOT_FOUND(404, "Page Not Found"),
    SERVER_ERROR(500, "Internal Server Error");

    private final int code;
    private final String description;

    HttpStatus(int code, String description) {
        this.code = code;
        this.description = description;
    }

    public int getCode() { return code; }
    public String getDescription() { return description; }
}

// 调用极其清晰：
System.out.println(HttpStatus.NOT_FOUND.getCode());        // 404
System.out.println(HttpStatus.NOT_FOUND.getDescription()); // Page Not Found
```

## Record的用法
用来简洁的定义数据载体，自动生成构造方法，访问器，equals，hashCode(),toString等。

```
public record Student(String name, int age, double score) {
}
```


## Interface
接口不关心代码具体做什么，只定义可以做什么。 
```
public interface Shape {
    public double area();       // 计算面积
    public double perimeter();  // 计算周长
}
```
只要一个类声明自己实现了Shape接口，就必须承诺实现area() 和 perimeter()这两个方法。

## Reflection
缺点：会带来更高的性能开销；引起一些安全隐患，可能暴露内部类。
获取反射信息的入口来自于java.lang.reflect.Method

**Which expression obtains a Class object without creating an instance of Person?**
错误答案： Person.getClass() `getClass()` 是一个实例方法，而不是静态方法，因此必须通过对象调用。正确做法是`Class<?> c  = Person.class`。

通过完整类名字符串获取class对象的方式是：Class.forName(),通过类型是Person.class, 通过实例是obj.getClass().

注释可以被保留下来的办法（`@Overide`）,需要在定义annotation的时候使用```
`@Retention(RetentionPolicy.RUNTIME) 定义在RUNTIME才行。`

What is the purpose of field.setAccessible(true)? ：作用是取消Java反射中的权限检查，允许访问私有属性。

对于同一个方法：E get(int index);
`getParameterTypes()` 方法返回的类型是 `Class<?>[]`。 因为参数有多种类型，因此返回列表
`getReturnType()` 范型在编译过程中被泛化成为`Object.class`
`getGenericReturnType()` 获得泛化的类型，也就是E。




在加载这个类，或者第一次引用静态成员的时候加载java的类。比如
```
public class Person {

    public static int count = 10;

    static {
        System.out.println("Class initialized");
    }

    public Person() {
        System.out.println("Constructor called");
    }

    public static void hello() {
        System.out.println("Hello");
    }
}

Person p = new Person();   //加载这个类
System.out.println(Person.count); //访问静态变量

```
与其他的语言相比，java不需要一开始就加载所有的类，可以根据程序需要加载对应的类，是的反射成为可能。

- `getTypeParameters()`：获取类声明的泛型参数，返回 `TypeVariable<?>[]` 数组。
    
- `getModifiers()`：获取类的修饰符，返回 `int` 类型的数值。
    
- `Modifier.toString(int)`：将修饰符的整数表示转换为可读的字符串。
    
- `getCanonicalName()`：获取类或类型的规范名称，返回 `String`。

反射获得方法的API：
![[Pasted image 20261213214220.png]]
![[Pasted image 20261213214231.png]]

## 函数式编程
限制副作用：（修改全局变量或者静态变量，修改传入数组，向控制台打印东西等），限制副作用使得函数的行为更好预测。
一等函数：把函数视作一个对象，使函数可以像普通数组一样被赋值或者作为参数传递 。
lamda表达式的形式：``(x) -> x * x``

```
@FunctionalInterface
public interface IntBinaryOperator {
	int applyAsInt(int left, int right)
}

private Matrix getMat(Matrix rhs, IntBinaryOperator operator) {
	int[][] res = new int[cells.length][cells[0].length];
	for (int r = 0; r < cells.length; r++) {
		for (int c = 0; c < cells[0].length; c++) {
		int temp1 = cells[r][c];
		int temp2 = rhs.cells[r][c];
		res[r][c] = operator.applyAsInt(temp1, temp2);
		}
	}
	return new Matrix(res);
}

public Matrix add(Matrix rhs) {
	return getMat(rhs, (x, y) -> x + y);
}
public Matrix subtract(Matrix rhs) {
	return getMat(rhs, (x, y) -> x - y);
}
```

closure： 一个函数不仅包含自身的代码，还能够捕获其定义环境中的外部变量。
```
static Function<Integer, Integer> closure(int n) {
    return (x) -> x + n;
}
Function<Integer, Integer> f = closure(3);
for (int i = 1; i < 10; i++) {
    System.out.print(f.apply(i) + " "); //4，5，6，7...12
}
```
即使closure方法已经结束，返回的函数仍然会记得n的值为3.

stream只会被调用一次，然后就会消失
```
Stream<Integer> stream = Stream.of(1,2,3,4,5);
int n = stream.reduce(0, (a,b)->a+b);
Stream<Integer> stream2 = stream.map( (i)-> i+1 ); //error。因为流用过一次就不存在了
```

## 线程

在单核系统中，调度器为每个线程分配很短的时间片，通过快速切换让人感觉在同时运行。
1方法：
```
class MyThread extends Thread {
    @Override
    public void run() {
        System.out.println("Thread is running");
    }
}
```
2方法：实现runnable接口
```
class MyRunnable implements Runnable {
    @Override
    public void run() {
        // 线程执行的任务
    }
}

Runnable runnable = new Runnable() {。//匿名类
    @Override
    public void run() {
        System.out.println("Running");
    }
};

Runnable r = new MyRunnable();
Thread t = new Thread(r);
t.start();

Runnable runnable = () -> {。//Lambda表达式
    System.out.println("Running");
};

Thread thread = new Thread(runnable);
thread.start();
```

线程等待：
有时候需要一个线程等待另一个线程执行完毕在继续自己的任务，这时候可以使用join方法。
```
Thread t = new Thread(() -> {
    try {
        Thread.sleep(5000);
    } catch (InterruptedException e) {
        // 异常处理
    }
    System.out.println("New thread has finished its work");
});

t.start();   //t线程开始

System.out.println("This is the main thread");

try {
    t.join();  //当前运行的线程暂停，直到t线程执行完毕
} catch (InterruptedException e) {
    // 异常处理
}

System.out.println("All threads have finished");
```

但是当多个线程尝试对同一个变量进行修改的时候就有可能出现后面的修改覆盖前面的修改，因此需要采用synchronized关键字，让同一时刻只有一个线程执行两个同步方法中的一个。
也就是说每一次要采取原子操作的形式，

生产者代码：
```
while ( true ) {
	Picture currentPicture = takePhoto();
	synchronized(someObject) { //获取someObject的锁
		while ( picture != null ) {
			try {someObject.wait(); //当picture不为空的时候解开锁
		}catch (InterruptedException e) { throw new RuntimeException(“...", e); }
		}
		picture = currentPicture;someObject.notify();
	}
}
```
线程被唤醒，不代表已经获得了需要的条件，因为它所等待的条件可能发生了改变，也有可能是虚假唤醒。

![[Pasted image 20261215231421.png]]

## JDBC PreparedStatement
创建预编译的SQL语句，使用？作为占位符。优点在于可以吧SQL语句与参数分离，防止通过参数进行SQL注入攻击，也可以重复使用同一个SQL语句，只需要修改参数。

JPA Java 持久化api，允许开发人员直接操作java对象，不需要大量编写sql语句。
ORM是一种技术，JPA是一种规范，**Hibernate 是该规范的一种具体实现**

# 算法部分

5 种树的类型
Binary tree： 每个节点最多有两个子节点
N-ary tree：每个节点最多N个子节点
Full Tree(Perfect Binary Tree): 所有层都填满
Perfect Tree：每个节点有两个或者0个子节点
Complete Tree：除了最后一层，其余的都填满。最后一层的节点必须从左到右。
Perfect Binary Tree: 每个非叶子节点都要有两个孩子，所有叶子节点在同一层

前序遍历，中序遍历和后续遍历
[【有挂！！】二叉树遍历秒解，前序遍历、中序遍历、后序遍历_哔哩哔哩_bilibili](https://www.bilibili.com/video/BV1hw4m1q7DF/?spm_id_from=333.337.search-card.all.click&vd_source=dfd5ab52d1797f02d8cd2499a5d71f61)

## Lab  3 
1. 证明：对于一棵非空二叉树，拥有两个非空孩子的节点数加 1，等于叶子节点数。

 - (n_0)：没有孩子的节点（叶子）
- (n_1)：恰好有一个孩子的节点
- (n_2)：有两个孩子的节点（perfect nodes） 
- 
-  对于总节点N 来说：$N=n_0+n_1+n_2$ ，每个 (n_1) 节点贡献 1 条边，(n_2) 节点贡献 2 条边，叶子节点贡献 0 条边。N个节点总共N-1条边，因此$N-1=n_1+2n_2$ . 得到n0 = n2 + 1.

1. 证明在二元树有N个节点，会有N+1个空子树。
首先每个树会有两个子树，那么对于N个节点则会有2N个位置，其中有N-1个位置被父节点占据（根节点不会被父节点占据），则还剩下2N - （N-1） = N + 1个位置。所以会有N+1个空子树。
2. 证明一个完美二元树有L个叶子节点，则总结点数为2L-1个节点。
由于N = n0 + n2，n0 = n2+1，n0也就是L，n0+n2也就是 L + L - 1也就是2L - 1个节点

二叉搜索树的不变式是：对于二叉搜索树中的每一个节点，假设键值为k，其左子树全部节点<k<右子树全部节点


### Binary Search Tree
构造代码
```
public class BinaryNode<T> {  
    private T data;  
    private BinaryNode<T> left, right;  
  
public BinaryNode(T data) {  
       this(data,null,null);  
    }  
  
public BinaryNode(T data, BinaryNode<T> left, BinaryNode<T> right) {  
       this.data = data;  
       this.left = left;  
       this.right = right;  
    }  
      
    //////////////// accessors  
    public T data() {  
       return data;  
    }  
      
    public BinaryNode<T> left() {  
       return left;  
    }  
      
    public BinaryNode<T> right() {  
       return right;  
    }  
      
    //////////////// utility methods  
    public boolean isLeaf() {  
       return left == null && right == null;  
    }
  }
}
```

最大与最小深度代码
```
public int height() {  
    return height(this);  
}  
  
private int height(BinaryNode<T> t) {  
    if ( t == null )  
       return -1;  
    return 1 + Math.max(height(t.left), height(t.right));  
}

//最小深度
public int lowness() {  
    return lowness(this);  
}  
  
private int lowness(BinaryNode<T>t){  
    if(t.left == null && t.right == null){  
       return 0;  
    }  
    if(t.left == null){  
       return 1 + lowness(t.right);  
    }  
  
    if(t.right == null){  
       return 1 + lowness(t.left);  
    }  
    //左右孩子都在  
    return  1 + Math.min(lowness(t.left),lowness(t.right)); }
```
大小代码
复杂度始终是O(n)，需要遍历所有的节点
```
public int size() {  
    return size(this);  
}  
  
private int size(BinaryNode<T>t){  
    if(t == null){  
       return 0;  
    }  
    return 1 + size(t.left) + size(t.right);  
}
```

叶子节点个数
复杂度同样是O(n)，遍历所有的
```
public int leaves() {  
    return leaves(this);  
}  
  
private int leaves(BinaryNode<T> t){  
    if(t == null) return 0;  
    if(t.left == null  && t.right == null) return 1;  
    return leaves(t.left) + leaves(t.right);  
}
```

结构是否相同
```
public boolean isomorphic(BinaryNode<T> t) {
		return isomorphic(this,t);
	}
	
	private boolean isomorphic(BinaryNode<T> t1, BinaryNode<T> t2){
		if(t1 == null){
			return t2 == null;//t1是空的时候检查2是不是空的
		}
		
		if(t2 == null){ //这里明确1不是空了，如果2空则false
			return false;
		}
		
		return isomorphic(t1.left,t2.left)&&isomorphic(t1.right,t2.right);
	}
```

斐波那契树
```
public static BinaryNode<Integer> fibonacci(int n) {  
    if(n == 0 || n == 1){  
       return new BinaryNode<>(n);  
    }  
    return new BinaryNode<>(n,fibonacci(n-1),fibonacci(n-2));  
}
```

高度平衡二叉树
```
private boolean balanced1(BinaryNode<T>t){  
    if(t== null){  
       return true;  
    }  
    //平衡的条件是左右子树都平衡，当前节点的左右高度差在1之内  
    return balanced1(t.left) && balanced1(t.right) &&Math.abs(height(t.left) - height(t.right))<=1;  
}
```

### Week 4
在节点的基础上，增加键值对进行匹配。
```
public class Node<K, V> {
	K key;
	V value;
	Node<K, V> left;
	Node<K, V> right;
}
```

检查是否是二叉搜索树
最坏情况下的时间复杂度是O(n),需要检查完所有节点；最好为O(1)，当根节点就不满足条件

思路就是通过保存一个节点信息，然后通过中序遍历看节点大小是否为严格递增的。左中右的顺序

```
public boolean isBST2() {  
    BinaryNode<T> last = new BinaryNode<>(null);  
    return isBST2(root,last);  
}  
  
private boolean isBST2(BinaryNode<T> node, BinaryNode<T> last){  
    if(node == null) return true;  
    if(!isBST2(node.left,last)) return false;  
    if(last.element != null && node.element.compareTo(last.element)<=0){  
        return  false;  
    }  
    last.element = node.element;  
    return isBST2(node.right,last);  
}
```


```
//BST是否包含某个节点
public boolean contains( T x ) {  
    return contains( x, root );  
}  
  
private boolean contains( T x, BinaryNode t ) {  
    if(t == null) return false;  
    if(x.compareTo(t.element)<0){  
        return contains(x,t.left);  
    }else if(x.compareTo(t.element)>0){  
        return contains(x,t.right);  
    }else{  
        return true;  
    }  
}

//插入节点
public void add( T x ) {  
    root = add( x, root );  
}  
  
private BinaryNode add( T x, BinaryNode t ) {  
    if(t == null){  
        return new BinaryNode(x);  
    };  
    int compareResult = x.compareTo(t.element);  
    if(compareResult<0){  
        t.left = add(x,t.left);  
    }else if(compareResult>0){  
        t.right = add(x,t.right);  
    }  
    return t;  
}

//寻找最小，最大值
public T findMin( ) throws EmptyTreeException {  
    if( isEmpty( ) )  
        throw new EmptyTreeException( );  
    return findMin( root ).element;  
}  
  
private BinaryNode findMin( BinaryNode t ) {  
    if( t.left == null )  
        return t;  
    return findMin( t.left );  
}  
  
public T findMax( ) throws EmptyTreeException {  
    if( isEmpty( ) )  
        throw new EmptyTreeException( );  
    return findMax( root ).element;  
}  
  
private BinaryNode findMax( BinaryNode t ) {  
    while( t.right != null )  
        t = t.right;  
    return t;  
}

//删掉目标元素
public void remove( T x ) {  
    root = remove( x, root );  
}  
  
private BinaryNode remove( T x, BinaryNode t ) {  
    if(t==null) return t;  
    int compareResult = x.compareTo(t.element);  
    if(compareResult<0){  
        t.left = remove(x,t.left);  
    }else if(compareResult>0){  
        t.right = remove(x,t.right);  
    }else if(t.left != null && t.right != null){  //找到目标元素，左右孩子都不是空的
        t.element = findMax(t.left).element;  
        t.left = remove(t.element,t.left);  
    }else{  
        t = (t.left!=null)? t.left: t.right;  
    }  
    return t;  
}
```

前驱与后驱节点

```
public T predecessor( T x ) {  
    return predecessor(x,root,null);  
}  
  
private T predecessor(T x, BinaryNode t, BinaryNode p){  
    if(t == null){  
        return null;  
    }  
    int compareResult = x.compareTo(t.element);  
    //当前的节点大于x，那么不可能为前驱节点，继续向左  
    if(compareResult <0){  
        return predecessor(x,t.left,p);  
    }  
    //保持候选，继续递归  
    if ( compareResult > 0 )  
        return predecessor(x, t.right, t); 
//这里表示找到了目标节点，如果没有左子树，那么久使用p记录的值 
    if(t.left == null){  
        return p == null ? null : p.element;  //防止p是null无法访问element的属性
    }  
    //如果存在左子树，那么就找左子树最大值即可
    return findMax(t.left).element;  
}
```


### Mid-term exam
```
public static boolean valueIndex(int[] A){  
    int l = 0, r = A.length - 1;  
    while(l<=r){  
        int mid = l + (r-l)/2;  
        if(A[mid] < mid){  
            l = mid + 1;  
        }else if(A[mid] > mid){  
            r = mid-1;  
        }else{  
            return true;  
        }  
    }  
    return false;  
}

```

```
public class UndoableStack <T>{  
    private enum  Action{PUSH,POP}  
  
    private Stack<T> stackItem;  
    private Stack<Action> stackAction;  
    private Stack<T> stackPop;  
  
    public UndoableStack(){  
        stackItem = new Stack<>();  
        stackAction = new Stack<>();  
        stackPop = new Stack<>();  
    }  
  
    public boolean isEmpty(){  
        return stackItem.isEmpty();  
    }  
  
    public void push(T item){  
        stackItem.push(item);  
        stackAction.push(Action.PUSH);  
    }  
  
    public T pop(){  
        T item = stackItem.pop();  
        stackAction.push(Action.POP);  
        stackPop.push(item);  
        return item;  
    }  
  
    public T peek(){  
        return stackItem.peek();  
    }  
  
    public void undo(){  
        if(stackAction.isEmpty())  
            return;  
        Action action = stackAction.pop();  
        if(action == Action.PUSH)  
            stackItem.pop();  
        else            stackItem.push(stackPop.pop());  
    }  
}
```

这种做法的缺点在于stackAction 和stackPop会一直增长，随着使用时间增长，数量会一直增加。那么解决办法就是使用一个circleStack，设定一个保存最多多少条记录的机制。

```
private Optional<Integer> isLeaningLeft(BinaryNode root) {
    if (root == null)
        return Optional.of(-1);//创建有个装着-1的盒子

    if (root.left == null && root.right == null)
        return Optional.of(0); //创建一个装着0的盒子

    Optional<Integer> left = isLeaningLeft(root.left);
    if (!left.isPresent())
        return Optional.empty();//左子树检查失败，返回空盒子

    Optional<Integer> right = isLeaningLeft(root.right);
    if (!right.isPresent())
        return Optional.empty();

    if (left.get() <= right.get()) //取出盒子里的值
        return Optional.empty();

    return Optional.of(left.get() + 1);
}
```
[红黑树 - 定义, 插入, 构建_哔哩哔哩_bilibili](https://www.bilibili.com/video/BV1Xm421x7Lg/?spm_id_from=333.337.search-card.all.click&vd_source=dfd5ab52d1797f02d8cd2499a5d71f61) 红黑树