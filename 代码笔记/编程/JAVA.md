# 数据结构
## 1. 数组
```
int[] arr = new int[5];
int[] arr2 = {1, 2, 3, 4, 5};
```

动态数组
```
ArrayList<Integer> list = new ArrayList<>();
list.add(10);
```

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


#### 所有员工的通用属性与行为（父类提取：`Employee`）

- **每周工作时长**：固定 40 小时（`hours = 40`）。
    
- **年假天数**：默认 10 天（`vacationDays = 10`）。
    
- **年终奖金**：根据年薪的一定比例发放（`getBonus(double percentage)`）。
    
- **休假申请表格颜色**：不同职位颜色不同（需根据职位重写 `getVacationFormColor()`）。
    

#### 2. 各职位的特有属性与行为（子类扩展与特化）

- **基础员工（Basic Employee）**：
    
    - 无特殊技能，继承基类的默认规则。
        
- **秘书（Secretary）**：
    
    - 特有技能：能够记录听写（`takeDictation(String text)`）。
        
- **法务秘书（Legal Secretary）**：
    
    - **继承自秘书**（具备普通秘书的一切能力）。
        
    - 特有技能：撰写法律摘要（`fileLegalBriefs()`）。
        
    - 薪资特化：比普通秘书**多拿 10% 的薪水**（重写薪资计算）。
        
- **市场营销专员（Marketer）**：
    
    - 特有技能：投放广告/营销宣传（`advertise()`）。
        
- **律师（Lawyer）**：
    
    - 特有技能：提起诉讼（`sue()`）。
        
    - 年假特化：**多 5 天年假**，总共 15 天（重写年假天数）。

```
public abstract class AbstractEmployee {
    private String name; //父类这个变量是私有的，子类需要通过super来赋值

    public AbstractEmployee(String name) { this.name = name; } //这里是父类给出的构造方法

    // 1. 共有通用行为（所有子类完全复用，无需重写）
    public int getHours() { return 40; }
    public int getVacationDays() { return 10; }

    // 2. 依赖抽象方法的高层通用逻辑（模板方法机制）
    public double bonus(double rate) { return getSalary() * rate; }
    public String toString() { return name + " (" + position() + ")"; }

    // 3. 必须由子类特化实现的纯抽象契约，构造时三个必须全部满足否则报错
    public abstract String position();
    public abstract double getSalary();
    public abstract String getVacationForm();
}
```

通用员工类
```
public class Employee extends AbstractEmployee {
	public Employee(String name) { 
	super(name);
	}
	
	@Override
	public String position() {
		return "employee"; 
	}
	@Override
	public double getSalary() { 
		return 38000; 
	}
	@Override
	public String getVacationForm() { 
	return "blue"; 
	}
}
```

律师类代码
```
public class Lawer extends AbstractEmployee {
    public Lawer(String name) {
        super(name);
    }

    @Override
    public double getSalary() {
        return 61000.0;
    }

    @Override
    public String position() {
        return "lawer";
    }

    @Override
    public String getVacationForm() {
        return "orange";
    }

    @Override
    public int getVacationDays() {
        return 15;
    }

    public void sue() { //其余的子类不具备这个能力 
        System.out.println("I see you in court!");
    }
}
```


# Class 9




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