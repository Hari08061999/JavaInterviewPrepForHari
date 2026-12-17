# Core Java Interview Questions (consolidated from prep folder)

1947 unique questions from the notes in this folder, near-duplicates merged and grouped by topic and sub-topic. Within each group, questions raised in more source files come first (the number in brackets is how many sources raised it).

Spring/Spring Boot questions are in Spring_SpringBoot_Questions.md; LeetCode-style DSA problems are excluded; scenario-based questions are in Scenario_Based_Questions.md. Answers are not included. Sub-topic grouping is keyword-based, so a few questions may sit in a neighbouring sub-topic.

## OOP Concepts (137)

1. What is the difference between interface and abstract class? [9]
2. What is method overloading vs overriding? [8]
3. Why composition over inheritance [4]
4. Inheritance and its types [3]
5. Explain Polymorphism [3]
6. What is Method Hiding? [3]
7. Can you override a static method (in interface)? [3]
8. What is super keyword in java? [3]
9. What are access modifiers in java? [3]
10. Why multiple inheritance is not supported in Java [2]
11. Polymorphism and its types [2]
12. Explain Constructor and this keyword [2]
13. Explain OOPS concepts [2]
14. What is the use of this and super keywords? [2]
15. Diamond problem example [2]
16. What is a Constructor in Java? Types of constructors? [2]
17. What is encapsulation and abstraction? [2]
18. What is a class? [2]
19. What is an object? [2]
20. What is encapsulation? [2]
21. What is constructor in java? [2]
22. Differences between traditional programming language and object oriented programming language? [2]
23. Can one interface extend another interface? [2]
24. Can we create an object of an interface? If yes, how? [2]
25. What is the diamond problem in Java, and how does Java solve it? [2]
26. Interface vs Abstract class (what changed after Java 8?) [2]
27. Can we override a static method? Why? [2]
28. Why static members are not inherited
29. Abstraction
30. Constructor & who calls it
31. Encapsulation with example
32. What is OOPs in Java?
33. Can we override a private method?
34. What is abstraction and how is it different from encapsulation?
35. What is a constructor and can it be overloaded?
36. OOP principles Abstraction, Encapsulation, Inheritance, Polymorphism (real examples).
37. What are the main features of Java (OOP principles)?
38. Can we use static methods in a Constructor?
39. What is polymorphism? Give examples.
40. What is a Marker Interface? Why use it?
41. What is Cloneable? What are deep clones vs shallow clones?
42. What is the difference between Shallow Copy and Deep Copy?
43. How to call one constructor from the other constructor?
44. What is method in java?
45. What is 'IS-A' relationship in java?
46. What is 'HAS-A' relationship in java?
47. What all access modifiers are allowed for top class?
48. What access modifiers can be used for class?
49. Explain what access modifiers can be used for methods?
50. Explain what access modifiers can be used for variables?
51. Explain about abstract classes in java?
52. Can we create constructor in abstract class?
53. What are abstract methods in java?
54. What are nested classes in java?
55. What are inner classes or non static nested classes in java?
56. What is the purpose of nested class in java?
57. Explain about static nested classes in java?
58. How to instantiate static nested classes in java?
59. Explain about method local inner classes or local inner classes in java?
60. Explain about features of local inner class?
61. Explain about anonymous inner classes in java?
62. Explain restrictions for using anonymous inner classes?
63. Is this valid in java? Can we instantiate interface in java?
64. Explain about member inner classes?
65. How to instantiate member inner class?
66. Will the compiler create a default constructor if I have a parameterized constructor in the class?
67. Can we have a method name same as class name in java?
68. Can we override constructors in java?
69. Can we override static methods in java?
70. Define interface in java?
71. What is the purpose of interface?
72. Explain features of interfaces in java?
73. Explain about field hiding in java?
74. Explain about procedural programming language or structured programming language and its features?
75. Explain about object oriented programming and its features?
76. List out benefits of object oriented programming language?
77. What is inheritance?
78. Explain importance of inheritance in java?
79. What is covariant return?
80. What are the pillars of oops ?
81. How do you create an object in java ?
82. What are the different ways to create objects in Java (new, newInstance, clone(), deserialization, Constructor newInstance)?
83. What is differ b/w class and object in java ?
84. Explain the concept of inheritance ?
85. Explain the differ b/w method overloading & method overriding in java ?
86. Differ b/w public, private, protected & default in java ?
87. How do you achieve abstraction in java ?
88. What is differ b/w default & parameterized constructor in java ?
89. What is java interface ?
90. Explain the differ b/w abstract classes and interfaces in java ?
91. Can you implement multiple interfaces in java ?
92. What is a Class and an Object in Java?
93. What is the difference between static and instance members?
94. What is Encapsulation and why is it important?
95. What is the difference between a JavaBean and a POJO?
96. Can a constructor be inherited? What is constructor chaining?
97. Why does Java not support multiple inheritance through classes? Explain the Diamond Problem.
98. What is Method Overriding? Rules for overriding?
99. What is Method Overloading? Rules for overloading?
100. What is Upcasting and Downcasting?
101. Abstract Class vs Interface — Key Differences?
102. What is the Diamond Problem and how does Java handle it?
103. What are Enums in Java? How are they OOP?
104. What is an Inner Class? What are the types?
105. What is Coupling and Cohesion?
106. What is the difference between Association, Aggregation, and Composition?
107. What are the four pillars of OOP?
108. Can static methods be overridden? (method hiding)
109. Can an abstract class have a constructor?
110. Why are interface fields implicitly public static final?
111. What are Data Abstraction and Encapsulation? (with examples)
112. Explain OOP principles.
113. Explain OOP Principles (with real examples)
114. Explain OOP concepts
115. What are the different ways to create an object in Java?
116. How does cloning work in Java?
117. What is a marker interface, and what are some real-world examples of its usage?
118. Is it possible to declare a constructor as final in Java? Why or why not?
119. What is a final class in Java, what restrictions does it impose, and in what real-world scenarios would you intentionally design a class as final?
120. What is covariant method overriding in Java?
121. What are the four OOP principles, and how can you explain them using real-world examples?
122. What are abstract classes, and in which scenarios should they be used?
123. What is the difference between an abstract class and an interface, and when would you choose one over the other?
124. Can an interface implement a class, and why is that not allowed in Java?
125. If new functionality must be added for all branches, how would you implement it without breaking existing code?
126. Is method overriding resolved at compile time or runtime in Java? Explain how dynamic method dispatch works internally.
127. Explain the four OOP pillars: Encapsulation, Inheritance, Polymorphism, Abstraction
128. Explain Encapsulation (data hiding using private + getters/setters)
129. Explain Abstraction (abstract classes vs interfaces)
130. Explain Inheritance (code reuse using extends)
131. Explain Polymorphism: overloading (compile-time) vs overriding (runtime)
132. Abstraction vs Encapsulation (real project example)
133. How is multiple inheritance achieved in Java?
134. Can a constructor be overridden?
135. Explain OOP concepts with real-world examples
136. Explain OOPs principles with real project examples
137. How is the diamond problem resolved at interface level

## Core Java Basics (155)

### String, StringBuilder & Immutability (39)

1. What is an immutable class? [10]
2. Why is String immutable? [8]
3. String vs StringBuilder vs StringBuffer. [7]
4. How can we create a String object in Java? [3]
5. If we write String str = new String("sample"); how many objects are created internally and why? [3]
6. Why is String immutable and where does it help in real applications? [2]
7. Difference between String, StringBuilder, and StringBuffer with practical use cases [2]
8. How can we design our own immutable class? [2]
9. What is the String Constant Pool? [2]
10. What is the String pool and how does it work? [2]
11. What is Immutability? How do you create an Immutable class? [2]
12. What are the key rules to create an immutable class?
13. Why use immutable classes?
14. Give common examples of immutable classes in Java.
15. Where are immutable classes used in real projects?
16. What is immutability and why is it important?
17. Why does String override equals() but Object doesn’t compare content?
18. What is the difference between creating a String with a literal and with the new operator?
19. What are the advantages of the String pool?
20. Difference between Character Constant and String Constant in java?
21. Can we use Switch statement with Strings?
22. What is the purpose of the toString() method in java ?
23. What is java string ?
24. How do you create and manipulate strings in java ?
25. What is difference b/w String, StringBuilder, and StringBuffer in java ?
26. Is the Date class mutable? How can you make it immutable?
27. What is the role of public, static, and void keywords in public static void main(String[] args)?
28. What happens if we declare a StringBuffer as final, and can its value still change?
29. Have you used StringBuffer, and in which scenarios is it appropriate?
30. Why should we avoid using String concatenation (+) instead of StringBuilder.append() in loops?
31. What is immutability in Java, and why is it important in real-world applications?
32. How do you create a truly immutable class in Java, and what rules must be followed?
33. Why should we not prefer StringBuffer in most modern Java applications?
34. Will using String objects for millions of records create memory or performance issues, and why?
35. If a top-level class is declared as private and it contains a public static void main(String[] args) method, can this main method be executed by the compiler or JVM?
36. Why are Strings immutable in Java? Explain this design decision from both security and performance perspectives.
37. Why is String immutable in Java (security and performance)?
38. How many objects does new String("abc") create?
39. How do you improve Java application performance (StringBuilder, caching, proper collections)?

### Object Class, equals(), hashCode() & Cloning (23)

1. What is the difference between == and equals()? [7]
2. equals() vs hashCode(). [5]
3. What happens if we override equals() but not hashCode() and vice versa? [2]
4. How to write equals() and hashCode() correctly? [2]
5. What is the difference between final, finally, and finalize? [2]
6. Why must equals() and hashCode() be consistent?
7. When should we override equals() and hashCode()?
8. Can two different objects have the same hashCode? What happens then?
9. Explain differ b/w final, finally, and finalize in java ?
10. What is the purpose of the clone() method in java ?
11. What is the purpose of the equals() methods in java ?
12. What is the purpose of the hashcode() method in java ?
13. What is the purpose of the equals() method in java ?
14. Why is equals() + hashCode() critical in real systems?
15. Why is it important to override hashCode() when overriding equals()?
16. What are equals() and hashCode() methods in a Java class, how are they used internally by collections, and why are they critical in real-world systems?
17. Why override hashCode() when equals() is overridden?
18. Can two objects have the same hashCode but not be equal?
19. What happens if hashCode changes after putting an object in HashMap?
20. What would happen if we override equals() but not hashCode()?
21. Role of Object class in Java
22. Why equals() and hashCode() must be overridden together
23. Why must equal objects always have the same hash code?

### Keywords: static, final, transient, this, super (28)

1. What is the difference between the final keyword and final variables? [2]
2. What is the purpose of the static keyword in java ? [2]
3. What does final mean in Java?
4. What is transient keyword?
5. Volatile vs Transient
6. What is the difference between static and non-static members?
7. What is a static block in Java?
8. Can we have multiple static blocks in a single class?
9. Execution order of static blocks and main() method
10. What is the static keyword? Static variables and methods?
11. What are static blocks and static initializers in Java?
12. Why main() method is public, static and void in java?
13. Explain about instanceof operator in java?
14. What is final access modifier in java?
15. Can Static methods access instance variables in java?
16. How do we access static members in java?
17. Explain the importance of import keyword in java?
18. Explain the scope or life time of class variables or static variables?
19. Explain about static imports in java?
20. What is static method in java ?
21. What is the purpose of the final keyword in java ?
22. What is the purpose of the instanceof operator in java ?
23. What is the purpose of volatile keyword in java ?
24. Can you make array volatile in Java?
25. What is the final keyword applied to class, method, and variable?
26. What do the modifiers abstract, final, static, synchronized, transient, volatile and native do?
27. static keyword in terms of memory allocation
28. Why static is not allowed on local variables

### Data Types, Wrappers, Autoboxing & Operators (10)

1. What is Autoboxing and Unboxing? [3]
2. What is the output of System.out.println(Double.MIN_VALUE > 0.0d);? [3]
3. What are primitive data types in Java? [2]
4. Explain wrapper classes in java? [2]
5. Difference between '>>' and '>>>' operators in java?
6. Explain different types of wrapper classes in java?
7. Explain enumeration in java?
8. Explain restrictions on using enum?
9. Explain about Varargs in java?
10. What is the difference between int[] a and int a[] ?

### Platform: JDK/JRE/JVM, Packages & Access Modifiers (23)

1. What is the difference between JDK, JRE, and JVM? [2]
2. What is a package in Java? [2]
3. Platform independence in Java.
4. How does Java achieve platform independence internally?
5. What are access modifiers in Java (private, protected, public, default)?
6. What are packages in java?
7. Can we have more than one package statement in source file?
8. Can we define package statement after import statement in java?
9. Explain naming conventions for packages?
10. Explain the differ b/w JDK, JRE, JVM.
11. How do you import packages in java ?
12. Where should heavy initialization go?
13. What happens when you compile and run a Java program?
14. What is difference between C++ and Java?
15. Explain about main() method in java?
16. Can we have multiple classes in single file?
17. What is java ?
18. What are the main features of java ?
19. What is the purpose of import statement in java ?
20. What is the purpose of the getClass() method in java ?
21. What are the main features of Java, and how do they make it different from other programming languages?
22. How do you compile and run a Java program from the command line, and what exactly happens during the compilation and execution phases?
23. What is a POJO?

### Arrays (Basics) (8)

1. What is a java array ?
2. How do you declare and initialize array in java ?
3. What is the length of an array in java ?
4. How do you check the equality of two arrays in java?
5. Can you pass the negative number as an array size?
6. What is an anonymous array? Give example?
7. What are jagged arrays in java? Give example?
8. While creating the multidimensional arrays, can you specify an array dimension after an empty dimension?

### Variables, Types, Operators & Control Flow (22)

1. What is the output of ('j' + 'a' + 'v' + 'a')?
2. What is the output of (80 + 80 + "hi" + 80 + 80)?
3. Explain the difference between break and continue statements.
4. What is difference between length and length() method in java?
5. What is ASCII Code?
6. What is Unicode?
7. What are constants and how to create constants in java?
8. What does null mean in java?
9. What are identifiers in java?
10. What are reference variables in java?
11. Difference between object and reference?
12. Can we pass objects as arguments in java?
13. What is type conversion in java?
14. Explain about Automatic type conversion in java?
15. Explain about narrowing conversion in java?
16. What is the scope or life time of instance variables?
17. In java how do we copy objects?
18. What are the different types of variables in java ?
19. How do you declare and initialize variable in java ?
20. What do the expression 1.0 / 0.0 will return? will it throw Exception? any compile time error?
21. What is the return type of split() and groupingBy()?
22. Explain loops & conditionals in Java

### Constructors & Initialization (2)

1. Why avoid heavy logic in constructors?
2. Is it okay to throw exceptions from constructors?

## Exception Handling (61)

1. Checked vs unchecked exceptions? [13]
2. What is Exception handling in java? [6]
3. What is throw vs throws? [3]
4. What happens if an exception occurs inside a finally block? [2]
5. Best practices for global exception handling in backend applications [2]
6. What is a multi-catch block and when should you avoid it? [2]
7. What is a try-catch-finally block? [2]
8. Can we use try without catch? [2]
9. Is Throwable a class or an interface? [2]
10. Can we create a custom exception by extending Throwable? [2]
11. try-catch-finally execution order [2]
12. Will a finally block always execute? When will it not?
13. What happens if an exception is thrown in both try and finally?
14. What happens if a constructor throws an exception?
15. What is try-with-resources and how AutoCloseable works internally?
16. Types of Exceptions checked vs unchecked. Explain Exception hierarchy.
17. Return statements in try, catch, and finally: if try returns 10, catch returns 20, and finally returns 30 — what will be the final output and why?
18. What is an Exception? Types of exceptions?
19. What are the use cases of creating user-defined exceptions?
20. How do you handle a user-defined exception?
21. What is a NullPointerException and how do you prevent it?
22. What is a ClassCastException?
23. What is Error vs Exception?
24. What is an exception in java?
25. State some situations where exceptions may arise in java?
26. What is an error in Java?
27. In how many ways we can do exception handling in java?
28. List out five keywords related to Exception handling?
29. Explain try and catch keywords in java?
30. Can we have multiple catch block for a try block?
31. Explain importance of finally block in java?
32. Can we have any code between try and catch blocks?
33. Can we catch more than one exception in single catch block?
34. Explain throw keyword in java?
35. Can we write any code after throw statement?
36. Explain importance of throws keyword in java?
37. Explain the importance of finally over return statement?
38. Explain a situation where finally block will not be executed?
39. Can we use catch statement for checked exceptions?
40. What are user defined exceptions?
41. Can we rethrow the same exception from catch handler?
42. Can we nest try statements in java?
43. Explain the importance of throwable class and its methods?
44. Explain when ClassNotFoundException will be raised?
45. Explain when NoClassDefFoundError will be raised?
46. Explain try, catch and finally blocks in java ?
47. What is the purpose of throw and throws keyword in java ?
48. What is the purpose of the try-with-resources statement in java ?
49. How can we achieve error handling without using try-catch?
50. Explain try-with-resources & AutoCloseable
51. Explain the Exception Hierarchy
52. Try-Catch-Finally: What happens if both try and finally have return statements? Which one wins?
53. How does exception handling work in Java, and what is the difference between checked exceptions, unchecked exceptions, and errors?
54. How do you handle multiple exceptions in a single try-catch block in Java when there are exceptions like IOException, FileNotFoundException, and a generic Exception?
55. If class A throws a runtime exception and class B extends class A and also declares throwing an exception, will the code compile, and why?
56. Even if compilation is successful, why might a Java program throw a ClassNotFoundException at runtime?
57. Does finally always execute?
58. Can finally block be skipped?
59. When and why do you create custom exceptions?
60. Try-with-resources - why preferred
61. Designing custom exceptions

## Collections Framework (252)

### Concurrent & Thread-safe Collections (38)

1. Difference between HashMap and ConcurrentHashMap? [17]
2. Difference between Hashtable and ConcurrentHashMap. [5]
3. How does ConcurrentHashMap achieve thread safety? [4]
4. How does ConcurrentHashMap work internally? [4]
5. Why ConcurrentHashMap is faster [2]
6. ConcurrentHashMap internals. [2]
7. Null key & null value in HashMap vs ConcurrentHashMap [2]
8. Why is HashMap not thread-safe? [2]
9. Why doesn't ConcurrentHashMap throw ConcurrentModificationException?
10. Difference between synchronized and ConcurrentHashMap?
11. Is HashMap thread-safe? What happens in concurrent resize?
12. What is ConcurrentHashMap segmentation?
13. How does ConcurrentHashMap avoid locking whole map?
14. What is CopyOnWriteArrayList? When to use?
15. Is ConcurrentHashMap fully lock-free?
16. What is concurrent collection?
17. Why is Collections.synchronizedMap() not always better than ConcurrentHashMap?
18. What is ConcurrentHashMap and how is it different from HashMap?
19. How does thread safety in ConcurrentHashMap differ from synchronization?
20. How does segment locking in Java 7 differ from node-level locking in Java 8 in ConcurrentHashMap?
21. When should you use ConcurrentHashMap?
22. Show an example of Fail-Fast vs Fail-Safe using ArrayList vs CopyOnWriteArrayList.
23. What should you consider about time complexity, memory footprint and thread safety when choosing a collection?
24. Why does ConcurrentHashMap not allow null?
25. How does CopyOnWriteArrayList work internally?
26. When is CopyOnWriteArrayList bad?
27. How do you choose between HashMap and ConcurrentHashMap in microservices?
28. Why did CopyOnWriteArrayList fail under high write volume?
29. What is concurrent hashmap and its features?
30. Difference between Concurrent HashMap and Hashtable and collections.synchronizedHashMap?
31. Explain copyOnWriteArrayList and when do we use copyOnWriteArrayList?
32. You need a thread-safe cache - what will you use?
33. ConcurrentHashMap: How does it achieve thread safety using bucket-level locking & CAS (Compare-And-Swap)?
34. Difference between HashMap and ConcurrentHashMap - where will you use each in production?
35. How can you make a HashMap thread-safe?
36. How does the internal working of HashMap and ConcurrentHashMap differ?
37. ConcurrentHashMap internal working
38. Why ConcurrentHashMap exists and when to use it

### Iterators, Fail-Fast & Fail-Safe (17)

1. Difference between fail-fast and fail-safe iterators? [16]
2. Iterator vs ListIterator vs Enumeration [2]
3. Fail-Fast vs Fail-Safe Iterator? [2]
4. Is fail-safe always better?
5. Does fail-safe guarantee real-time data?
6. ConcurrentModificationException
7. Explain ConcurrentModificationException in detail.
8. Why is Enumeration considered legacy?
9. What is an Iterator?
10. What is Fail-Fast iteration and how do you handle it?
11. Define Iterator and methods in Iterator?
12. In which order the Iterator iterates over collection?
13. Explain ListIterator and methods in ListIterator?
14. Explain about fail fast iterators in java?
15. Explain about fail safe iterators in java?
16. What is the purpose of iterator interface in java ?
17. What is the purpose of the iterator() method in java collections ?

### Comparable, Comparator & Sorting (18)

1. Difference between Comparable vs Comparator [15]
2. You need a sorted + fast lookup map - which one? [2]
3. Difference between Comparable and Comparator (natural ordering vs external strategy). [2]
4. How do you sort a Map<K,V> by key and by value? (TreeMap vs Stream API + Comparator)
5. Which Java collection ensures sorting + uniqueness, and why?
6. How does TreeSet maintain sorting order?
7. How do you sort custom objects in Collections using Comparable vs Comparator?
8. What if a comparator is inconsistent with equals in TreeSet?
9. Can TreeMap work without Comparable?
10. What is SortedMap interface?
11. What is the java Comparator ?
12. How do you implement custom sorting using a comparator in java ?
13. How do you sort out items in ArrayList in reverse direction?
14. How do you sort an Employee object?
15. How do you compare custom objects in Java, and what is the difference between Comparable and Comparator?
16. How does sorting work in TreeMap?
17. Comparable vs Comparator (real use case)
18. How TreeSet maintains sorting

### Map: HashMap, TreeMap, LinkedHashMap & Hashtable (77)

1. HashMap internal working [9]
2. How does HashMap work internally? [8]
3. What is the difference between HashMap and Hashtable? [8]
4. Why HashMap allows one null key [4]
5. Difference between HashMap, LinkedHashMap, TreeMap [3]
6. What is load factor in HashMap? [3]
7. Internal working of HashMap and how get() works. [3]
8. What are the differences between List, Set and Map? [3]
9. What does the default load factor 0.75 mean? [2]
10. How does HashMap handle collisions internally? [2]
11. Difference between HashMap, LinkedHashMap, and TreeMap - when would you choose each? [2]
12. How rehashing and resizing works in HashMap [2]
13. How does HashMap work internally? Explain buckets, hashing, and resizing mechanisms. [2]
14. What is the difference between HashMap and HashSet? [2]
15. How HashMap handles hash collisions [2]
16. What changed in Java 8 HashMap?
17. How HashMap works internally?
18. Why does Hashtable not allow null keys or values?
19. Collections Framework: Deep dive into HashMap, List vs Set, and their internal workings.
20. Internal working / data structure of HashMap
21. TreeMap vs TreeSet
22. Immutable Map
23. WeakHashMap vs IdentityHashMap
24. Can a HashMap key be mutable? What breaks if it is?
25. HashMap size increases but lookups become slower. What went wrong?
26. What is an IdentityHashMap, and how is it different from a regular HashMap?
27. What are the key differences between List, Set and Map in terms of use-case, ordering, duplicates and null handling?
28. When should you prefer a List over a Set or a Map?
29. Explain hash table, buckets, hashing and collisions in HashMap.
30. How does HashMap handle collisions (LinkedList / TreeNode)?
31. When does a HashMap bucket convert to a TreeNode?
32. How does LinkedHashMap maintain insertion order?
33. How is LinkedHashMap implemented internally using a doubly linked list?
34. What is the difference between accessOrder = true and false in LinkedHashMap?
35. What are real-world use-cases of different Collections (where are List/Set/Map/Queue used)?
36. Explain the hash -> bucket -> collision -> equals flow in HashMap.
37. How does resizing/rehashing work in HashMap?
38. When does a HashMap bucket become a balanced tree?
39. What is the internal difference between Java 7 and Java 8 HashMap?
40. What is the infinite loop issue in Java 7 HashMap during multithreading?
41. Why is String an ideal HashMap key?
42. Can null be a key in HashMap? Why only one?
43. Can duplicate keys exist in HashMap?
44. How does iteration order behave in HashMap?
45. How do you estimate initial capacity for a HashMap correctly?
46. Can two equal objects be in different buckets?
47. What if compare() returns 0 for different objects in TreeMap?
48. How does TreeMap use a Red-Black Tree?
49. Can TreeMap have a null key? Why not?
50. What is the difference between segment locking and bucket locking?
51. What is a HashMap? What are its basic operations?
52. What happens on a HashMap collision?
53. How can you convert a HashMap into an ArrayList?
54. Explain about Map interface in java?
55. What is linked hashmap and its features?
56. What is Hashtable and explain features of Hashtable?
57. What is java HashMap ?
58. How do you create and manipulate Hashmaps in java ?
59. What is the purpose of entrySet() method in java Hashmap ?
60. What is the purpose of the put() and get() methods in java HashMap ?
61. What is the purpose of the remove() methods in java HashMap ?
62. Explain the Collection Hierarchy (List, ArrayList, Vector, LinkedList, HashMap).
63. Explain the Collections Framework (List, Set, Map, Queue)
64. How does HashMap handle collisions? (LinkedList vs Tree structure in Java 8+)
65. Why is the default load factor of HashMap set to 0.75?
66. Which data structure is used internally by HashMap?
67. Explain the internal structure of HashMap (array + linked list/tree)
68. How are collisions handled in HashMap (chaining/tree)?
69. Why is entrySet() faster than keySet()?
70. How to use a custom object as a Map key?
71. Explain the internal working of HashMap and how collisions are handled.
72. How hash collision is handled
73. Can we use custom objects as keys in HashMap?
74. Why is the treeification threshold 8?
75. What is the untreeify threshold and why is it 6?
76. Why is a Red-Black Tree used over AVL?
77. How are floorKey() and ceilingKey() useful in real systems?

### Set: HashSet, TreeSet & LinkedHashSet (26)

1. HashSet vs TreeSet [4]
2. If you add a null value to an empty Set, what will be the size? [3]
3. How does HashSet work internally? [2]
4. HashSet vs LinkedHashSet
5. HashSet internal working
6. What are the internal structures of HashSet, LinkedHashSet and TreeSet?
7. What are the ordering, performance and use-cases of HashSet vs LinkedHashSet vs TreeSet?
8. What is the dummy value (PRESENT) in HashSet?
9. Why are duplicates not allowed in HashSet?
10. How does LinkedHashSet maintain insertion order?
11. What are TreeSet internals?
12. Can TreeSet store null?
13. What is the difference between List and Set?
14. Implementations of Set interface?
15. Explain HashSet and its features?
16. Explain Tree Set and its features?
17. When do we use HashSet over TreeSet?
18. What is a java HashSet ?
19. How do you create and manipulate HashSets in java ?
20. What is the purpose of the add() method in java Hashset ?
21. What is the purpose of the remove() method in java HashSet ?
22. What is java TreeSet ?
23. Why does a Set not allow duplicates? How does it work internally?
24. What is the time complexity of HashSet operations?
25. Internal working of TreeSet
26. Why HashSet does not allow duplicates

### Queue, Deque & PriorityQueue (4)

1. How does PriorityQueue (Min-Heap) work?
2. What is the internal array representation of a PriorityQueue and what is the heap property?
3. What is the time complexity of add(), poll() and peek() in PriorityQueue?
4. How does LinkedList implement both List and Deque?

### List: ArrayList, LinkedList & Vector (46)

1. ArrayList vs LinkedList [10]
2. What is the difference between Array and ArrayList? [4]
3. ArrayList vs Vector [3]
4. ArrayList vs LinkedList beyond theoretical differences [2]
5. What is the default size of ArrayList? [2]
6. Why is ArrayList faster than LinkedList?
7. When is LinkedList actually better?
8. What happens to ArrayList when it grows?
9. Is insertion always faster in LinkedList?
10. If a class has ArrayList, how to make it immutable
11. How does ArrayList work internally?
12. What is the default capacity of ArrayList and how does it resize (grow)?
13. What is the time complexity of ArrayList operations?
14. How does ensureCapacity() work in ArrayList?
15. How does ArrayList grow internally?
16. What is the default capacity of ArrayList?
17. What happens when ArrayList capacity exceeds?
18. Why is the ArrayList growth factor ~1.5x?
19. What is the time complexity of ArrayList add() and why is it amortized O(1)?
20. What is the difference between ensureCapacity() and trimToSize() in ArrayList?
21. Can ArrayList store primitive types? Why not?
22. Why is LinkedList.get(index) O(n)?
23. Is Java LinkedList singly or doubly linked?
24. What is the memory overhead in LinkedList nodes?
25. Why is LinkedList often slower than ArrayList despite O(1) insertion?
26. Can LinkedList cause cache misses?
27. How do ArrayList and LinkedList compare in terms of CPU cache locality and performance?
28. What are the Java 9 factory methods (List.of etc.) vs older approaches?
29. What is the difference between Array and List?
30. List the interfaces which extend collection interface?
31. Explain List interface?
32. Explain methods specific to List interface?
33. Explain about ArrayList?
34. What is vector?
35. Define Linked List and its features with signature?
36. What is diff b/w Array and ArrayList in java ?
37. What is a java Arraylist ?
38. How do you create and manipulate ArrayLists in java ?
39. What is a java LinkedList ?
40. How do you create and manipulate LinkedList in java ?
41. What is the purpose of the add() and remove() methods in java LinkedList ?
42. What is the purpose of the toArray() method in java collections ?
43. How to remove duplicate elements from ArrayList in java?
44. Is a List mutable or immutable? Why?
45. What is the difference between an array and an ArrayList in terms of memory usage, performance, and use cases?
46. If a user can input any type of value such as a string, character, or object, which data structure would you use in Java (array or ArrayList), and why?

### equals()/hashCode() Contract & Collections (10)

1. What happens if hashCode() returns the same value for all objects? [2]
2. Will the application break if hashCode() returns the same value for all objects?
3. Is equals() still required if hashCode() is constant?
4. Why are both equals() and hashCode() needed?
5. What if equals() is overridden but hashCode() is not?
6. Can unequal objects have the same hashcode?
7. What is the contract between hashCode() and equals() methods?
8. How does equals() and hashCode() impact performance in collections?
9. What if hashCode() always returns the same value
10. Role of equals() and hashCode()

### Collection Interface & Basic Methods (10)

1. Explain the Collections framework overview [3]
2. What is a Collection in Java? [2]
3. Difference between collection, Collection and Collections in java?
4. Explain about Collection interface in java?
5. Explain about Sets?
6. What is the purpose of the contains() method in java Collections ?
7. What is the purpose of the isEmpty() method in java collections ?
8. What is the purpose of size() method in java collections ?
9. What is the purpose of the clear() method in java collections ?
10. What is the purpose of the compareTo() method in java ?

### Immutable & Custom Collections, Utilities (6)

1. How does autoboxing impact performance?
2. How do you find the Top K frequent elements using collections?
3. How do you implement a custom collection class?
4. How do you optimize collection-heavy code for GC pressure?
5. How do you make a collection immutable?
6. What is the difference between unmodifiable and immutable collections?

## Multithreading & Concurrency (316)

### Deadlock, Race Conditions, Livelock & Starvation (27)

1. What is deadlock? [5]
2. Race condition. [4]
3. How do you prevent deadlock in java ? [4]
4. Deadlock and prevention. [3]
5. What is Thread starvation deadlock? [2]
6. How do you avoid deadlocks in distributed systems? [2]
7. Deadlock (with example) [2]
8. How to prevent thread starvation in high-load apps?
9. What is lock contention?
10. Can synchronized cause deadlock?
11. Why CompletableFuture can cause thread starvation?
12. Can deadlock happen without synchronized?
13. How to avoid deadlock?
14. How would you prevent thread starvation?
15. How will you handle race conditions?
16. Threads are waiting but no deadlock is detected. What’s happening?
17. What are race conditions and visibility issues in Java?
18. What are deadlocks, starvation and livelock?
19. What is a deadlock in Java? How can it be avoided?
20. How do you avoid thread starvation?
21. What is a live-lock and how is it different from deadlock?
22. Explain deadlock condition in-between two threads with example?
23. How would you create a deadlock using two threads?
24. How do you safely unlock a lock to avoid deadlocks or thread starvation?
25. How you solved a deadlock issue
26. Race condition - real example
27. How to avoid race conditions?

### Callable, Future & CompletableFuture (19)

1. Runnable vs Callable. [12]
2. CompletableFuture vs Future [5]
3. What is CompletableFuture? [2]
4. What is Future? [2]
5. CompletableFuture vs ExecutorService [2]
6. @Async vs CompletableFuture?
7. How do you make parallel service calls using CompletableFuture?
8. Explain Java Concurrency (ExecutorService, Future, ForkJoinPool)
9. Callable vs Runnable - when should you use each?
10. How does Future help in asynchronous processing?
11. How would you redesign code where CompletableFuture async calls are blocking performance?
12. What are the advantages of using CompletableFuture?
13. How does CompletableFuture work internally?
14. How do you chain multiple asynchronous operations with CompletableFuture?
15. Explain CompletableFuture features.
16. Explain Completable Future methods.
17. When would you choose CompletableFuture over ExecutorService?
18. What are CompletableFutures in Java, and how do they help in writing asynchronous and non-blocking code?
19. ExecutorService, Callable, and Future

### Executors & Thread Pools (48)

1. Executor Framework concepts [5]
2. ExecutorService. [3]
3. Thread pool size [3]
4. Difference between FixedThreadPool, CachedThreadPool, and SingleThreadExecutor [3]
5. Types of Thread Pools. [2]
6. ForkJoinPool. [2]
7. How do you calculate optimal thread pool size? [2]
8. ThreadPoolExecutor (internal working) [2]
9. Multithreading: Lifecycle, synchronized, volatile, and ExecutorService.
10. Writing code using Executors
11. Thread pool tuning - how and why?
12. What happens if ThreadPool queue is full?
13. What is the default size of ForkJoinPool commonPool?
14. Can ThreadPool cause memory leak?
15. Why not use Executors.newCachedThreadPool() in production?
16. How does ThreadPool handle uncaught exceptions?
17. How does ScheduledThreadPoolExecutor work?
18. What happens when ForkJoinPool task blocks?
19. 100% thread pool usage - what to check?
20. Is ThreadLocal safe in thread pools?
21. Why should we use Executor Framework instead of creating threads manually?
22. What happens when all threads in a pool are busy?
23. What is the role of BlockingQueue in ThreadPoolExecutor?
24. What is RejectedExecutionHandler?
25. What is ForkJoinPool and how is it different from ThreadPoolExecutor?
26. When should you use Fork/Join instead of a traditional thread pool?
27. Design a system to process millions of records concurrently. Which pool would you choose?
28. How do you handle long-running tasks in a thread pool?
29. What metrics would you monitor for thread pool health?
30. Thread Pool Misconfiguration: What happens if the pool is too small or too large?
31. Thread pool vs manual threads?
32. A thread pool is configured correctly, yet tasks are getting delayed. Why?
33. A task submitted to ExecutorService fails silently. What happened?
34. What is the difference between Executor, ExecutorService, and Executors in Java?
35. What is a ThreadPool and why should you use it?
36. What is ForkJoinPool and how does it differ from regular thread pools?
37. What happens when thread pools are misconfigured in microservices?
38. Explain thread pool sizing for high-traffic APIs.
39. Java: Increasing thread pool size didn't improve performance. What could be the reason?
40. What is a ThreadPool, and why should we prefer it over manually creating threads?
41. ExecutorService example
42. How does thread pool work internally?
43. ExecutorService vs ForkJoinPool
44. Difference between execute() and submit()? [2]
45. What is work-stealing? [2]
46. What happens if you forget shutdown()?
47. What is RecursiveTask vs RecursiveAction?
48. If we want to divide a large task into smaller chunks and then combine the results, which approach or framework can be used?

### Concurrency Utilities (Latch, Semaphore, ThreadLocal, Concurrent Collections) (23)

1. Semaphore. [3]
2. CyclicBarrier. [3]
3. ThreadLocal. [3]
4. BlockingQueue. [3]
5. How to implement producer-consumer using BlockingQueue? [3]
6. CountDownLatch. [2]
7. What is ThreadLocal and where is it used?
8. Where do you use BlockingQueue in real-time applications?
9. Difference between CountDownLatch and Semaphore?
10. Can CyclicBarrier break? What is BrokenBarrierException?
11. What is Phaser?
12. What is Exchanger?
13. ThreadLocal fixed one bug but created another. What’s the risk?
14. What is CAS (Compare-And-Swap) in concurrent collections?
15. What are BlockingQueue use cases?
16. What is the difference between ArrayBlockingQueue and LinkedBlockingQueue?
17. When would you use CountDownLatch vs CyclicBarrier?
18. How does a Semaphore work? What are real-life examples?
19. What is a BlockingQueue? What are its types and use cases?
20. If two maps are accessed concurrently, should we use separate synchronized blocks, and why?
21. How ConcurrentHashMap is thread-safe
22. How ConcurrentHashMap works internally
23. What is DelayQueue used for?

### Synchronization, Locks, volatile & Atomics (97)

1. What is volatile keyword? [9]
2. What is the difference between volatile and synchronized? [7]
3. Synchronization. [6]
4. synchronized vs Lock. [5]
5. What is thread safety? [5]
6. Happens-Before relationship. [4]
7. Explain the Java Memory Model [4]
8. ReentrantLock. [3]
9. Atomic variables. [3]
10. Compare-And-Swap (CAS). [3]
11. What is the difference between synchronized method and synchronized block? [3]
12. What is intrinsic lock / monitor? [2]
13. What is Atomic classes in Java? [2]
14. synchronized vs ReentrantLock - when would you use which? [2]
15. What problem does the volatile keyword solve? [2]
16. How do you make shared resources thread-safe? [2]
17. You need a thread-safe cache - what will you use? [2]
18. How do you make a class thread-safe? Provide a real-world example. [2]
19. Class level lock vs Object level lock [2]
20. What is synchronization and why is it needed? [2]
21. Explain synchronization in Java (synchronized keyword and locks). [2]
22. What is the difference between synchronized methods and synchronized blocks? [2]
23. When would you use ReentrantLock instead of synchronized?
24. How does immutability help with concurrency?
25. What does volatile do?
26. How do you avoid performance issues caused by synchronization?
27. What are different ways to ensure thread safety in Java?
28. Why is count++ not thread-safe?
29. Can a constructor be synchronized?
30. Is String thread-safe?
31. Why is Double-Checked Locking broken before Java 5?
32. Can static methods be synchronized? What do they lock?
33. Difference between intrinsic lock and explicit lock?
34. What is biased locking?
35. What is lock striping?
36. What is read-write lock?
37. When does ReentrantLock perform better than synchronized?
38. What is fairness in locks?
39. What happens if a thread dies while holding a lock?
40. What is BlockingDeque?
41. How does volatile prevent reordering?
42. What is visibility problem?
43. Why are immutable objects thread-safe?
44. How does JVM implement volatile internally?
45. What is spin lock?
46. Why synchronized is faster in modern JVM?
47. What is lock inflation?
48. How to detect blocked threads?
49. Is AtomicInteger always better than synchronized?
50. Can volatile variable be cached in CPU?
51. What happens if you remove volatile from double-checked locking?
52. What is lock-free programming?
53. Can two threads execute synchronized block simultaneously?
54. What is memory visibility guarantee after thread join()?
55. Why does synchronized guarantee visibility?
56. What is blocking queue?
57. How to monitor threads in production?
58. Is volatile enough to make an operation thread-safe? Why or why not?
59. What are the thread states in Java (NEW, RUNNABLE, BLOCKED, WAITING, TIMED_WAITING, TERMINATED)?
60. Blocking vs non-blocking - difference?
61. One API call blocks others even though threads are available. Why?
62. Why is HashMap not thread-safe?
63. What are the real differences between ReentrantLock and synchronized?
64. How does volatile differ from synchronized?
65. What is the difference between busy-waiting vs blocking vs non-blocking calls?
66. Can one thread block the other thread?
67. What is a lock or purpose of locks in java?
68. In how many ways we can do synchronization in java?
69. When do we use synchronized methods in java?
70. When a thread is executing synchronized methods, then is it possible to execute other synchronized methods simultaneously by other threads?
71. When a thread is executing a synchronized method, then is it possible for the same thread to access other synchronized methods of an object?
72. When do we use synchronized blocks and advantages of using synchronized blocks?
73. Can we synchronize static methods in java?
74. Can we use synchronized block for primitives?
75. Explain IllegalMonitorStateException and when it will be thrown?
76. When wait(), notify(), notifyAll() methods are called does it release the lock or hold the acquired lock?
77. Explain which of the following methods releases the lock when yield(), join(), sleep(), wait(), notify(), notifyAll() methods are executed?
78. How do you achieve synchronization in java ?
79. What is the purpose of the synchronized keyword in java ?
80. Explain volatile keyword and happens-before relationship
81. Explain thread safety and concurrency concepts in Java.
82. When should you avoid using synchronized and prefer Lock?
83. What is a Lock in Java, and how is it different from the synchronized keyword?
84. What is the volatile keyword, and what guarantees does it provide?
85. Can volatile alone ensure thread safety, and why or why not?
86. What is synchronization and how does it ensure thread safety?
87. How do you make a class thread-safe (synchronization / immutability)?
88. synchronized vs ReentrantLock
89. volatile keyword - real use case
90. Explain multithreading and synchronization issues?
91. What is synchronization and why is it important?
92. What is the mechanism behind thread taking locks?
93. Guarantees of volatile
94. Visibility vs atomicity
95. Why volatile is not a replacement for synchronization
96. What is AtomicInteger?
97. Immutable objects and thread safety

### wait/notify & Inter-thread Communication (14)

1. Difference between sleep(), wait(), and notify()? [6]
2. Difference between wait(), notify(), and notifyAll()? [3]
3. Why wait/notify/notifyAll present in Object class? [2]
4. Why should wait() be called inside a loop?
5. What happens if notify() is called before wait()?
6. What is inter-thread communication?
7. Explain about interthread communication and how it takes place in java?
8. Explain why wait(), notify() and notifyAll() methods are in Object class rather than in thread class?
9. What is the purpose of the wait(), notify(), notifyAll() methods in java ?
10. Implement Producer Consumer design Pattern in Java using wait, notify and notifyAll method in Java?
11. When multiple threads share resources, how does wait() differ from run() in terms of behavior and purpose?
12. Producer-Consumer problem. [3]
13. How would you implement a bounded buffer?
14. How do you solve producer-consumer problems in Java?

### Thread Basics & Lifecycle (73)

1. Thread lifecycle. [9]
2. What is the difference between process and thread? [7]
3. What is a thread? [6]
4. What is multithreading? [5]
5. Thread life cycle [3]
6. Difference between extending Thread and implementing Runnable? [3]
7. What is the start() vs run() method? [3]
8. What are the advantages of multithreading? [2]
9. What is sleep() method? [2]
10. yield, join [2]
11. Create thread using Runnable vs Thread [2]
12. What happens if start() is called twice [2]
13. What are the disadvantages of creating threads by extending the Thread class? [2]
14. Multiple threads update shared data and results are inconsistent — how do you fix it? [2]
15. What is a Daemon Thread? [2]
16. Designing high-performance multithreading.
17. What happens if two threads call start() on the same Thread?
18. What is Thread.yield() actually doing?
19. What is priority inversion?
20. What is Thread.yield()?
21. How do you handle a shared counter with multiple threads?
22. What are the ways to create a thread in Java?
23. What is thread scheduling?
24. What is thread priority?
25. Explain the basics of multithreading
26. Explain thread communication concepts
27. What happens if you call run() instead of start()?
28. What if you don’t override run()?
29. Explain important Thread methods: start(), run(), sleep(), join(), getName(), setPriority().
30. What is the difference between Thread and Runnable?
31. What is multitasking?
32. What are different types of multitasking?
33. What are the benefits of multithreaded programming?
34. List Java API that supports threads?
35. Explain about main thread in java?
36. In how many ways we can create threads in java?
37. Explain creating threads by implementing Runnable class?
38. Which is the best approach for creating thread?
39. Explain the importance of thread scheduler in java?
40. Can we restart a dead thread in java?
41. Can we restart a thread already started in java?
42. Can we overload run() method in java?
43. What are thread priorities and importance of thread priorities in java?
44. Explain different types of thread priorities?
45. How to change the priority of thread or how to set priority of thread?
46. If two threads have same priority which thread will be executed first?
47. What all methods are used to prevent thread execution?
48. Explain yield() method in thread class?
49. Is it possible for yielded thread to get chance for its execution again?
50. Explain the importance of join() method in thread class?
51. Can sleep() method cause another thread to sleep?
52. Explain about interrupt() method of thread class?
53. What are thread groups?
54. What are thread local variables?
55. What are daemon threads in java?
56. How to make a non daemon thread as daemon?
57. Can we make main() thread as daemon?
58. How do you create and start a thread in java ?
59. What are the states of a thread in java ?
60. Thread Lifecycle: Difference between NEW and RUNNABLE states (and why RUNNABLE is not Running)
61. Explain multithreading & concurrency in Java
62. How does Java manage threads and memory, and which data is shared versus thread-local?
63. How have you implemented multithreading in your projects, and how did it improve performance, scalability, or responsiveness?
64. Why is Runnable preferred over extending Thread?
65. Thread lifecycle - especially NEW vs RUNNABLE states
66. Thread vs Runnable - which is better and why?
67. When NOT to use multithreading?
68. If two threads use the same map, what issues can occur and how can they be solved?
69. Asynchronous processing.
70. Parallel processing use case?
71. What is process?
72. What happens if we don't override run method?
73. Context switching

### Java Memory Model & Low-level Concurrency (10)

1. What is false sharing? [2]
2. What is reentrancy?
3. What is instruction reordering?
4. What is ABA problem?
5. What guarantees does final keyword provide?
6. What is CPU cache coherence?
7. What is memory barrier?
8. What is MESI protocol?
9. What is park/unpark?
10. What is memory consistency error?

### Async, Parallelism & Concurrency Concepts (5)

1. What is the difference between concurrency and parallelism? [2]
2. How would you handle async tasks in Java backend?
3. How does parallelism improve performance?
4. Async vs Sync Tradeoff: When to use each?
5. How will you handle shared resources?

## Java 8+ Features (Lambdas, Streams, Optional) (183)

### Optional (19)

1. What is the Optional class and why is it used? [4]
2. Java 8 Features: Streams, Lambdas, Optional, Functional interfaces. [3]
3. Why Optional was introduced? [2]
4. Can Optional be null? [2]
5. Is Optional Serializable? [2]
6. Best practices for using Optional in APIs [2]
7. Optional: isPresent() vs ifPresent()? [2]
8. Use Optional.of() vs Optional.ofNullable().
9. Map Optional values.
10. FlatMap with Optional.
11. Chain multiple Optional operations.
12. Why use Optional?
13. Can Optional be used as a field?
14. What is Optional in Java 8?
15. Detailed questions on Optional
16. What is Optional in Java 8 and when should you avoid using it?
17. Explain Optional.orElse() versus Optional.orElseGet().
18. Use orElse() vs orElseGet(). [3]
19. Use orElseThrow() to throw exception.

### Date & Time API (7)

1. Date vs LocalDate [2]
2. LocalDate vs LocalDateTime [2]
3. ZonedDateTime - real use case [2]
4. How to convert String to LocalDate? [2]
5. Thread safety of Java 8 Date-Time API [2]
6. Why parallel stream is slower sometimes?
7. After enabling parallel streams, response time increased. Why?

### Default & Static Interface Methods (23)

1. Functional Interface. [12]
2. Why default methods were introduced? [3]
3. What are Default Methods in interfaces? [3]
4. Types of Functional Interfaces [3]
5. Functional interfaces used in real projects [2]
6. Is @FunctionalInterface mandatory? [2]
7. Can a functional interface have default methods? [2]
8. Multiple interface default method conflict - how resolved? [2]
9. Can a default method be overridden? [2]
10. Static methods in interface - use case? [2]
11. Can one functional interface extend another? [2]
12. What are default and static methods in interfaces and why are they needed? [2]
13. Purpose of default methods in functional interfaces.
14. What is the Predicate Interface?
15. If Interface A and Interface B have methods with the same signature, and Class C implements both, how do you handle method overriding?
16. What is a Functional Interface? (Advanced OOP)
17. Can we define static methods inside interface?
18. What are default and static methods in Interfaces (Java 8+)?
19. What is Collectors? Class or Interface?
20. Why Default & Static methods in Interface?
21. Explain Java 8+ features (Streams, Lambda, Functional Interfaces)
22. Why were default methods introduced in interfaces in Java 8, and what problem were they intended to solve?
23. What are functional interfaces & lambda expressions?

### Lambdas, Functional Interfaces & Method References (8)

1. What is a Method Reference? [3]
2. Why were lambdas introduced? [2]
3. Lambda vs anonymous class [2]
4. Use method references where possible.
5. Explain combiner function in reduce.
6. What is the difference between Lambda expressions and Anonymous classes?
7. What is a lambda expression?
8. What are Lambda Expressions?

### Streams: Concepts, Operations & Collectors (120)

1. What is Stream API? [6]
2. map() vs flatMap(). [5]
3. Limit and skip operations. [3]
4. Understand terminal vs intermediate operations. [3]
5. Difference between Collection.stream() and Arrays.stream(). [3]
6. Explain Intermediate Operations in Streams. [3]
7. Explain the stream pipeline execution. [2]
8. Difference between map() and flatMap() with real examples [2]
9. When parallel streams can actually reduce performance [2]
10. Stream API vs traditional loops - trade-offs [2]
11. peek() - real use case [2]
12. reduce() explained with example [2]
13. collect() - internal working [2]
14. groupingBy() vs partitioningBy() [2]
15. How to remove duplicates using Stream? [2]
16. Parallel stream - when NOT to use? [2]
17. Stream performance vs for-loop [2]
18. Can we reuse a stream? [2]
19. Lazy evaluation in streams [2]
20. Handling large data with streams - approach? [2]
21. What is the difference between intermediate and terminal operators in the Stream API? [2]
22. What is a Stream in Java 8? [2]
23. Difference between sequential stream and parallel stream [2]
24. What are short-circuit operations in streams? [2]
25. Iterate over a stream and perform operations on each element.
26. Map integers to their corresponding strings.
27. Map objects to a different type (e.g., Employee to EmployeeDTO).
28. Concatenate all strings in a list using reduce.
29. Multiply all numbers in a list using reduce.
30. Reduce with initial value vs without initial value.
31. Collect stream elements to a List.
32. Collect stream elements to a Set.
33. Collect stream elements to a specific collection (e.g., TreeSet, LinkedList).
34. Collect to an unmodifiable list.
35. Collect to an unmodifiable set.
36. Collect to an unmodifiable map.
37. Use mapping collector to transform data after grouping.
38. Use flatMapping with groupingBy.
39. Use filtering collector with groupingBy to exclude elements.
40. Compare performance: sequential vs parallel stream.
41. Use parallelStream() for CPU-intensive operations.
42. When to use parallel streams and when not to.
43. Handle thread safety in parallel streams.
44. Understand parallel stream performance implications.
45. Use IntStream to generate numbers.
46. Use summaryStatistics with IntStream.
47. Chain multiple stream operations.
48. Use peek() for debugging streams.
49. When to use sequential vs parallel streams.
50. Avoid using streams for small collections.
51. Understand laziness in streams.
52. Avoid stateful operations in parallel streams.
53. Profile stream performance.
54. Optimize groupingBy operations.
55. Handle exceptions gracefully in stream pipelines.
56. Use try-catch inside stream operations.
57. Avoid modifying source during stream operations.
58. Know when streams can be reused (they can't).
59. Prefer collection over reduce when appropriate.
60. Use specialized streams (IntStream) for primitives.
61. Understand short-circuiting operations.
62. Handle null elements in streams.
63. Work with empty streams.
64. Understanding of lazy evaluation.
65. Side effects in stream operations.
66. When distinct() should be used.
67. Performance implications of sorted().
68. Understanding collectors composition.
69. Explain how peek() works vs forEach().
70. How does parallel stream split the work?
71. What are characteristics of a collector?
72. How does groupingBy work internally?
73. What is the difference between reduce and collect?
74. Handle empty collections.
75. Handle single-element collections.
76. Handle very large collections.
77. Deal with null elements in streams.
78. Handle streams with all identical elements.
79. Work with streams containing only nulls.
80. Handle streams with irregular data patterns.
81. When would you use Streams?
82. What are Java streams?
83. Difference between collect() and reduce() in Stream API.
84. How do you group and sum data using Streams?
85. Can you explain Stream API code line by line?
86. Java Streams Performance: A stream-based solution is slower than a loop. Why might this happen?
87. When should streams be avoided?
88. How would you implement a salary hike (10%) for employees who joined after 2024 using Java Streams?
89. What are Parallel Streams in Java, and when should we use them?
90. How do parallel streams use Spliterator?
91. Can modifying the source during stream processing break things?
92. What is the difference between collection.stream() and parallelStream()?
93. When does a parallel stream hurt performance?
94. What is the Stream API and what are its advantages?
95. How do Java Stream operations work internally (parallel vs sequential)?
96. Explain Stream API (pros & cons), peek() method, and stateless vs stateful operations
97. Why can't we call stream() directly on Map and why do we use entrySet()?
98. Grouping: Using Collectors.groupingBy()
99. When should you NOT use Streams in production?
100. Stream vs flat Map.
101. What does a Java Stream actually do internally, and how does it differ conceptually and technically from traditional loops?
102. When are Streams faster than loops, and when should loops be preferred?
103. What is the difference between intermediate and terminal stream operations?
104. Explain the internal working of the Stream API pipeline. How does Lazy Evaluation work?
105. What is the fundamental difference between Intermediate and Terminal operations?
106. Difference between findFirst() and findAny(). [3]
107. forEach vs forEachOrdered [2]
108. Use mapToInt for primitive operations.
109. Use mapToDouble for decimal operations.
110. Use DoubleSummaryStatistics.
111. Use IntSummaryStatistics.
112. Use LongSummaryStatistics.
113. Understand cost of boxing/unboxing.
114. Wrap checked exceptions in unchecked exceptions.
115. Avoid forEach for non-side-effect operations.
116. Stateless vs stateful operations.
117. Order of operations matters.
118. What is spliterator and how does it work?
119. Handle concurrent modifications.
120. What is the purpose of Spliterator?

### Java 8 Overview & Feature List (6)

1. Explain Java 8 features [3]
2. What are the new features introduced in Java 8? [2]
3. Which Java 8 features do you use most?
4. What is backward compatibility in Java?
5. Java 8 features: list the main ones and explain the benefits with a code example.
6. What are the new features added in Java 8?

## JVM, Memory & Garbage Collection (128)

### Tuning, OutOfMemoryError & Memory Leaks (49)

1. Debug memory leaks [3]
2. Which garbage collector is preferred for low latency systems and why? [2]
3. How do you analyze heap dumps and thread dumps? [2]
4. Can Java have memory leaks?
5. Have you ever tuned JVM performance?
6. What is a memory leak in Java?
7. Heap Dump analysis.
8. OutOfMemoryError troubleshooting.
9. GC tuning.
10. JVM Profiling tools.
11. CPU profiling.
12. What JVM tuning parameters have you used in production?
13. How does Garbage Collection impact latency?
14. How to identify memory leaks?
15. How do you profile a JVM using JFR (Java Flight Recorder) and VisualVM?
16. How do you do GC optimization and heap analysis for performance tuning?
17. OutOfMemoryError but heap not full - why?
18. How to analyze thread dump?
19. How to analyze heap dump?
20. How to handle OOM issue caused by threads?
21. Explain JVM Tuning: memory management and performance tuning
22. GC Tuning Issue: Your app has frequent long GC pauses. Which GC is being used and why does it matter?
23. What is a ClassLoader leak? (memory keeps increasing after redeployments)
24. How do you detect a ClassLoader leak?
25. JVM tuning - what parameters matter?
26. Memory leak issue - how to detect?
27. A cache improves performance initially, then degrades it. Why?
28. JVM tuning helped latency but hurt throughput. Explain the trade-off.
29. What are common causes of memory leaks in Java applications?
30. How does Java handle memory leaks despite having a garbage collector?
31. How do you tune JVM performance?
32. How do you profile Java applications?
33. What causes memory leaks in Java microservices?
34. Explain how garbage collection works and how you troubleshoot memory leaks
35. What is garbage collection, how do heap generations work, what are the commonly used GC algorithms, and why are Xms and Xmx important?
36. How do JVM arguments impact application performance, and what are some commonly used JVM tuning parameters?
37. Causes of OutOfMemoryError
38. How does G1 GC differ from ZGC in terms of latency and throughput?
39. What metrics do you monitor for JVM and APIs?
40. What is in a heap dump, and how do you read one?
41. Shallow size vs retained size: why does the difference matter?
42. The heap looks fine, but the container gets OOM-killed. Where is the memory going?
43. What is off-heap memory, and which libraries use it?
44. What does -XX:MaxRAMPercentage do in a container?
45. What do you look for first in a thread dump?
46. What is Java Flight Recorder, and can you leave it on in production?
47. What is safepoint bias, and why can it make a profiler wrong?
48. p99 latency spikes every few minutes. How do you prove it is GC, or rule it out?
49. How do you tell if a service is CPU-bound, memory-bound or waiting on IO?

### Garbage Collection (41)

1. How does Garbage Collection work? [7]
2. How Garbage Collection works in Java? [4]
3. What are Soft, Weak, and Phantom references? [3]
4. Minor GC vs Major GC [3]
5. What is Garbage Collector and how does it work? [3]
6. Types of Garbage Collectors. [2]
7. Heap vs Stack - how objects and references are stored [2]
8. Explain Garbage Collection Internals [2]
9. How do you ensure Garbage Collection is working correctly?
10. Memory Management: Stack vs Heap, Garbage Collection.
11. What happens when GC runs during heavy concurrency?
12. Why does application freeze during Full GC?
13. Can we stop garbage collection manually in Java?
14. How would you tune the garbage collector when the app has frequent long GC pauses?
15. How will you optimize garbage collection?
16. GC pauses are high after a new release. What changes might have caused this?
17. Memory usage keeps growing but no references are obvious. What do you suspect?
18. A small code change caused massive GC pressure. How?
19. Explain GC basics.
20. Compare G1 vs ZGC vs Shenandoah
21. What is garbage collection in Java? What are the types of GC?
22. What is the finalize() method?
23. How does the JVM work internally? (Class loader, memory areas, GC)
24. What are the different GC algorithms? When to use which?
25. Objects or references which of them gets garbage collected?
26. How many times finalize method will be invoked? Who invokes finalize() method in java?
27. What is Garbage Collection and how does it relate to OOP?
28. How does JVM GC behavior affect microservice response time?
29. Explain Garbage Collection in Java, its types, and how to tune/customize it
30. Which Garbage Collection is default in java?
31. How does the JVM decide when to perform garbage collection?
32. Why finalize() is deprecated?
33. JVM Memory Model: Heap, Stack, Garbage Collection
34. Stop-The-World events.
35. Escape Analysis.
36. What is safepoint?
37. What is a stop-the-world pause, and what causes one?
38. What is a humongous object in G1, and why can it hurt?
39. Why does allocation rate matter more than heap size?
40. What problem does generational ZGC solve?
41. Throughput, latency or footprint: which GC goal do you give up, and when?

### Class Loading, Bytecode & JIT (13)

1. What is ClassLoader? [2]
2. JIT Compiler. [2]
3. What are the different types of class loaders in Java?
4. What is JIT compilation?
5. What is bytecode in java?
6. Why is Java considered platform-independent, and what role do the JVM and bytecode play in achieving this?
7. What is a ClassLoader in Java, what are its types (Bootstrap, Extension, and Application), and how does the class-loading process work internally?
8. High-level class loading process
9. What is JIT warm-up, and how does it hit a service right after a deploy?
10. What is deoptimization, and what triggers it?
11. Why do microbenchmarks lie, and how does JMH help?
12. What does inlining do, and what stops a method from being inlined?
13. What does the JDK 24 AOT cache change about startup?

### Memory Areas: Heap, Stack, Metaspace & String Pool (20)

1. Heap vs Stack memory. [6]
2. Explain JVM memory structure (Heap, Stack, Metaspace). [3]
3. Explain JVM memory areas using a real request lifecycle [2]
4. When does StackOverflowError usually occur in production? [2]
5. How does JVM handle memory management? [2]
6. How does Java memory work?
7. Metaspace vs PermGen.
8. Memory Thrashing.
9. What is Java Memory Model (JMM)?
10. Explain Java memory management.
11. What are the JVM memory areas (Heap, Stack, Method Area, PC Register)?
12. What is metaspace in Java 8+?
13. Explain where variables are created in memory?
14. What is Metaspace? Is it part of Heap and what is its purpose?
15. How is memory managed in Java, and what are the responsibilities of stack memory, heap memory, metaspace, and the program counter?
16. What goes into Metaspace?
17. How does JVM memory model work (Heap, Stack, Metaspace)?
18. Memory usage increases over time. What to investigate?
19. Application memory usage keeps increasing over time. What do you suspect?
20. Object Pooling.

### JVM Architecture & Platform Independence (5)

1. Difference between JDK, JRE, and JVM. [4]
2. Explain JVM architecture.
3. How does Java achieve platform independence internally?
4. Why java is platform independent?
5. What happens internally when an object is created

## Generics, Reflection, Annotations, IO & Serialization (28)

1. What is serialization? [5]
2. What is the purpose of transient keyword in java ? [3]
3. Why is serialVersionUID important?
4. Difference between Java serialization and JSON?
5. Explain Reflection API.
6. Serialization vs Deserialization.
7. Java IO vs NIO.
8. What is socket programming in Java?
9. Explain Socket Programming (TCP/IP and UDP)
10. How do you access private fields and methods in test cases?
11. Explain about transient variables in java?
12. Can we serialize static variables in java?
13. What is the main purpose of serialization in java?
14. What are alternatives to java serialization?
15. Explain about serializable interface in java?
16. How to make object serializable in java?
17. What is serial version UID and its importance in java?
18. What happens if we don't define serial version UID?
19. When we serialize an object does the serialization mechanism save its references too?
20. If we don't want some of the fields to serialize how to do that?
21. What are annotations in Java and how do you create custom annotations?
22. Explain annotations & reflection in Java
23. Explain file handling & serialization in Java
24. What is serialization in Java, and what are the best practices and common pitfalls associated with it?
25. Have you ever created a custom annotation in Java? How do you create a custom annotation?
26. Problems with Java Serialization
27. Serializable vs Externalizable
28. When serialization should be avoided

## Newer Java Versions (9-21) (27)

1. Explain virtual threads vs platform threads fundamentals [2]
2. Key features introduced in Java 7, 8, 11 and 17 (NIO.2, Streams, Lambda, Optional, var, HTTP Client, Records, Sealed Classes). [2]
3. What are Sealed Classes (Java 17)? [2]
4. What is the Structured Concurrency API and how does it help error handling?
5. How do you avoid thread pinning issues with synchronized blocks in virtual threads?
6. What are scoped values and how do they replace ThreadLocal?
7. When should you use reactive programming vs virtual threads?
8. Application behaves differently between Java 8 and Java 17. Why?
9. How do Virtual Threads improve performance in I/O-heavy applications?
10. When should you NOT use Virtual Threads?
11. How do you create Virtual Threads using Executors.newVirtualThreadPerTaskExecutor()?
12. How do Record Patterns simplify switch expressions?
13. What are the benefits of pattern matching for instanceof?
14. What are the getFirst() and getLast() methods in collections?
15. How do String Templates improve string building over concatenation?
16. What is pattern matching for instanceof (Java 16+)?
17. What are private methods in interfaces (Java 9+)?
18. What are Records in Java 17?
19. Can we inherit a Record? Why?
20. Which Java versions have you worked on, and what key features did you use from those versions?
21. Are you familiar with Java 21 features, and which ones have you used?
22. What are some Java 17 features?
23. What are virtual threads in Java 21 and when should they be preferred?
24. Explain sealed classes and how they differ from enums.
25. What are records in Java, and what limitations do they have?
26. How does pattern matching improve instanceof and switch statements?
27. What is the latest Java version and which version have you worked on?

## Java Coding Problems (575)

### Stream API Programs: Employee – Grouping, Counting & Partitioning (35)

1. Group employees by department. [2]
2. Group employees by salary range.
3. Group employees by city.
4. Group employees by joining year.
5. Count male and female employees.
6. Find department with maximum number of employees.
7. Count total number of employees.
8. Count employees in each department.
9. List employee names grouped by department.
10. Group employees by gender.
11. Get statistics per group (e.g., per department).
12. Group by department and then by gender.
13. Group by city, then by department.
14. Group employees by department, city, and gender.
15. Get a map of salary ranges and employee counts.
16. Create a report of department-wise gender distribution.
17. Given a list of employees (id, name, age, gender, salary), how many male and female employees are there in the organization?
18. Write a java 8 program to print employees count working in each department
19. Group objects by a specific field (e.g., department) using Streams
20. Grouping employees by department (Streams)
21. How would you write a Stream to count employees and sort them by salary (descending) and then name (alphabetically)?
22. Group employees by age.
23. Group employees by department and collect their names.
24. Group employees by department and find average salary.
25. Group employees by department and count them.
26. Group employees by department and find the highest paid employee.
27. Group employees by department and sort by salary.
28. Group employees by department and collect to Set.
29. Partition employees into high earners (>50000) and others.
30. Partition employees by age (above 30 and below 30).
31. Group employees by department and map to their salaries.
32. Group employees by department and flatten their skills.
33. Group employees by department and get unmodifiable lists.
34. Group employees by department and filter those earning >50000.
35. Partition employees into juniors and seniors based on age.

### Stream API Programs: Employee – Salary, Highest/Lowest & Ranking (47)

1. Find employees with salary greater than 7000 (using streams) [2]
2. Calculate the total salary of all employees.
3. Filter employees by salary greater than 50000.
4. Find the highest paid employee.
5. Find the lowest paid employee.
6. Find the second highest salary.
7. Find the nth highest salary.
8. Find employees with salary above average.
9. Find the salary range (min to max).
10. Find department with minimum employees.
11. Find average salary per department.
12. Find second highest paid employee in each department.
13. Sort employees by salary within each department.
14. Find average age of male and female employees.
15. Find the youngest male employee.
16. Find the youngest female employee.
17. Find the oldest employee in the organization.
18. Find the youngest employee in the organization.
19. Find the most senior employee (earliest joining date).
20. Get top N highest paid employees.
21. Get employee with maximum age in each department.
22. Find departments where average salary > 60000.
23. Find employees whose salary is in top 10%.
24. Create a salary increment report (increase by 10%).
25. Find employee with maximum experience.
26. Find employees with second highest salary per department.
27. Find employees earning more than their department average.
28. Calculate salary percentile for each employee.
29. Find employees with same salary in different departments.
30. Find employees who are in top 25% salary bracket.
31. Find correlation between age and salary.
32. Identify salary outliers.
33. Find employees with longest tenure.
34. Given a list of employees, find average salary based on employee gender.
35. Java 8 Program to get Highest paid Employee in Each department using stream api?
36. Write a java 8 program to print max salary of employee in each department / max/min employee salary in given collection
37. Using the Stream API, find the 2nd highest salary from an employee objects list.
38. Java Streams: Filtering employees and calculating average salary
39. Find highest salary employee per department
40. Filtering employees above a certain salary using Java Streams
41. Finding average salary using Streams
42. Sort a list of Employee objects by salary in ascending order.
43. Sort a list of Employee objects by multiple fields (e.g., department then salary).
44. Find the first employee with salary > 50000.
45. Check if any employee salary is above 100000.
46. Check if no employee has zero salary.
47. Get statistics for employee salaries.

### Stream API Programs: Employee – Filtering, Sorting & Reports (26)

1. Get distinct employee names.
2. Get list of all employee names.
3. Filter employees by department.
4. Filter employees by age greater than 30.
5. Filter employees by gender.
6. Filter employees who joined after a specific year.
7. Filter employees with age between 25 and 35.
8. Get distinct department names.
9. Find employees whose name starts with a specific letter.
10. Find employees with age less than 30 in HR department.
11. Find employees who joined in a specific year.
12. Find employees in multiple departments.
13. List all unique cities where employees are located.
14. Find employees located in a specific city and sort by name.
15. Find employees with duplicate names.
16. Find employees who report to the same manager.
17. Write a java 8 program to print active and inactive employees in the given collection
18. Write a java 8 program to print employee details working in each department
19. Create a stream of custom objects (e.g., Employee, Student).
20. Extract specific fields from a list of objects (e.g., get all employee names).
21. Sort a list of Employee objects by name.
22. Sort a list of Employee objects by joining date.
23. Convert a list of objects to a Map (e.g., Employee ID as key, Employee as value).
24. Flatten a list of Employee lists (from multiple departments).
25. Check if all employees are adults (age >= 18).
26. Write a Comparator in Java to compare two employees based upon their name, departments and age?

### Stream API Programs: Business-Domain Programs (Orders, Products, Students, Transactions) (19)

1. Filter products by category and price range.
2. Find top-selling products.
3. Calculate order totals.
4. Group orders by customer.
5. Find customers with most orders.
6. Calculate customer lifetime value.
7. Find students with highest marks.
8. Group students by grade and subject.
9. Find students passing all subjects.
10. Group events by month.
11. Group transactions by day/month/year.
12. From a list of transactions, find total amount per category.
13. Find the 3 most expensive products.
14. Process and aggregate sensor data.
15. Calculate customer churn rate.
16. Group students by grade and find average marks.
17. Partition products by availability (in stock or out of stock).
18. Group orders by customer and flatten line items.
19. Partition products into expensive and cheap.

### Stream API Programs: Date & Time Programs (6)

1. Convert between different date formats using streams.
2. Filter dates in a range.
3. Find the earliest and latest date.
4. Calculate duration between dates.
5. Filter weekend dates.
6. How to you calculate the difference between two dates in Java?

### Stream API Programs: Algorithmic & Utility Programs (Fibonacci, GCD, Rotate, Chunk, Pairs…) (14)

1. Find pairs of numbers from a list that sum to a specific value.
2. Find all permutations using streams.
3. Handle exceptions in stream operations.
4. Validate data using streams.
5. Implement running sum using streams.
6. Rotate a list using streams.
7. Chunk a list into sublists of size N.
8. Implement zip operation (combine two lists).
9. Generate Fibonacci sequence using streams.
10. Find GCD of numbers in a list.
11. Find LCM of numbers in a list.
12. Convert decimal to binary using streams.
13. Rotate elements in a list by K positions.
14. Filter out elements that cause exceptions.

### Stream API Programs: Stream Creation, Parallel Streams, IntStream & Custom Collectors (21)

1. Convert a Stream back to a List or Set
2. Given a list of integers, convert it to a stream and print all elements.
3. Create a stream from an array of strings.
4. Create an infinite stream of random numbers and limit it to 10 elements.
5. Create a stream of integers from 1 to 100.
6. Create a stream from a Map's keys.
7. Print all elements in a list using forEach.
8. Convert stream to array.
9. Find any element in a parallel stream.
10. Calculate sum using parallel streams.
11. Find max element using parallel stream.
12. Filter and collect using parallel stream.
13. Sort a large list using parallel stream.
14. Create IntStream from range.
15. Convert IntStream to List.
16. Calculate sum using IntStream.
17. Find max using IntStream.
18. Implement custom collector.
19. Create infinite streams and control them.
20. Process infinite streams safely.
21. Process interleaved data streams.

### Stream API Programs: Grouping, Partitioning & collectingAndThen (23)

1. Separate even and odd numbers using Collectors.partitioningBy() [2]
2. Partition integers into even and odd using streams and print the result [2]
3. Group strings by their first character.
4. Group numbers by their remainder when divided by a number.
5. Multi-level grouping with counting.
6. Multi-level grouping with averaging.
7. Create nested maps using groupingBy.
8. Group anagrams together.
9. Partition a list into even and odd numbers using Streams
10. Group strings by their length.
11. Group numbers by even/odd.
12. Group by multiple levels (nested grouping).
13. Partition strings into palindromes and non-palindromes.
14. Group strings by length and convert to uppercase.
15. Flatten nested lists after grouping.
16. Find max element and wrap in custom object using collectingAndThen.
17. Calculate average and format result using collectingAndThen.
18. Sort after collecting using collectingAndThen.
19. Filter and group in a single operation.
20. Partition list into two groups based on condition.
21. Partition numbers into positive and negative.
22. Get counts of both partitions.
23. Process both partitions separately.

### Stream API Programs: Flatten & flatMap Programs (13)

1. Flatten stream of streams.
2. Process nested collections.
3. Combine multiple streams.
4. Merge and deduplicate streams.
5. Flatten a list of lists using flatMap
6. Flatten a list of lists into a single list.
7. Flatten Optional values.
8. Flatten nested collections.
9. Flatten a list of lists and filter results.
10. Flatten and map in combination.
11. Flatten map values into a single list.
12. Split strings and flatten the results.
13. Split sentences into words and flatten.

### Stream API Programs: Map Programs (Sort, Filter, Merge, Convert) (25)

1. Iterate HashMap in different ways [2]
2. Sort HashMap by keys [2]
3. Sort HashMap by values [2]
4. Convert list to map with custom key-value.
5. Create a frequency map from a list.
6. Merge two maps using streams.
7. Filter map entries based on key.
8. Convert map keys to uppercase.
9. Convert map values to uppercase.
10. Swap keys and values in a map.
11. Sort map by keys.
12. Sort map by values.
13. Find the entry with maximum value in a map.
14. Sum all values in a map.
15. Get top N entries from a map based on values.
16. Convert map entries to list of custom objects.
17. Extract all keys from map as a list.
18. Filter map and collect to list.
19. Find duplicate strings in a list (HashSet / frequency map).
20. Convert a List into a Map using Streams
21. Sort a Map<K,V> by key & value (TreeMap vs Stream API + Comparator)
22. Convert List to Map
23. Convert a list to a Map with index as key.
24. Convert a list to a Map handling duplicate keys.
25. Write a program to sort a map by value?

### Stream API Programs: String & Character Programs (26)

1. Check if a string is a palindrome using streams. [4]
2. Find the frequency of each character in a string. [2]
3. Find the first non-repeating character using Streams [2]
4. Reverse a string using streams.
5. Count frequency of each character
6. Character with max frequency
7. String-based problem using Streams
8. Write a java 8 program to find the words starting with vowels
9. Check if two strings are anagrams (sorting vs frequency array).
10. First Non-Repeated Character: Given a string, find the first character that does not repeat anywhere in the string (e.g. "swiss" -> w). (using Java Streams)
11. First Repeated Character: Given a string, find the first character that appears more than once (e.g. "programming" -> r). (using Java Streams)
12. Character Frequency: Given a string, return the frequency of each character (e.g. "banana" -> {b=1, a=3, n=2}). (using Java Streams)
13. Anagram Check: Given two strings, check whether they are anagrams of each other, ignoring case and spaces (e.g. "listen", "silent"). (using Java Streams)
14. Reverse Each Word in a Sentence: reverse each word individually while preserving word order (e.g. "Java streams are powerful"). (using Java Streams)
15. Longest Word in a String: find the longest word in a sentence; return the first if there are ties. (using Java Streams)
16. Remove Duplicate Characters: remove duplicate characters from a string while preserving the original order (e.g. "programming" -> "progamin"). (using Java Streams)
17. Count Vowels and Consonants: count vowels and consonants in a string, ignoring spaces and non-alphabetic characters (e.g. "Hello World"). (using Java Streams)
18. Count character occurrences in a string using Streams
19. Reverse a string using Stream operations
20. You are given an array containing strings and special characters. How do you filter out only the string values in Java?
21. Given a string "banana", how would you count the number of occurrences of each character using Java Streams?
22. Find frequency of words in a list using Java 8 feature
23. Count occurrence of words using Java 8 Streams
24. Convert a list of strings to a stream of characters.
25. Extract all unique characters from a list of strings.
26. Get all unique words from a list of sentences.

### Stream API Programs: List Comparison & Set Operations (Intersection, Union, Differences) (6)

1. Find the intersection of two lists.
2. Find the union of two lists.
3. Find common elements between two lists.
4. Combine two lists and remove duplicates.
5. Compare two lists and find differences.
6. Compare if two arrays are same, but the order does not matter (arr1 = [3, 2, 5, 7], arr2 = [2, 3, 5, 7])

### Stream API Programs: Array Programs (6)

1. Convert array to list using streams.
2. Filter array elements using streams.
3. Sort an array using streams.
4. Find max element in an array using streams.
5. Convert primitive array to list.
6. Given a String[] input, how would you filter the array using only Java Streams such that only strings starting with "A" are selected and converted to uppercase?

### Stream API Programs: Frequency, Counting & Duplicates (15)

1. Java 8 frequency count. Input: {alpha, beta, beta, alpha, gamma} [2]
2. Count occurrences of each element in a list.
3. Find the most frequent element in a list.
4. Remove duplicate elements from a list.
5. Get distinct numbers from a list.
6. Get distinct strings (case-insensitive).
7. Find duplicate elements in a list.
8. How to find duplicate elements in a given integers list in java using Streams function.
9. Identify duplicate elements in a list using Streams
10. Find the frequency of each element in a list using Streams
11. Remove duplicates from a list using Streams
12. What are different ways to find the frequency of elements in Java?
13. How would you find duplicate numbers while maintaining insertion order?
14. Find frequency of elements using Streams
15. Count the total number of elements in a list using streams.

### Stream API Programs: Sorting Programs (8)

1. Sort a list of objects based on a specific field using Streams
2. Sort a list in reverse order using Streams
3. Sort a list of integers in ascending order.
4. Sort a list of strings in alphabetical order.
5. Sort a list of strings by their length (ascending).
6. Sort a list ignoring case sensitivity.
7. Sort a list with custom comparator.
8. Sort and then reverse the order.

### Stream API Programs: Aggregation: Sum, Min/Max, Average & Statistics (15)

1. Find the second highest number in a list using Streams [2]
2. Find the sum of all integers in a list.
3. Find the sum of all even numbers in a list.
4. Find the product of all numbers in a list.
5. Find the minimum number in a list.
6. Find the maximum number in a list.
7. Write a java program to find sum of even numbers and sum of odd numbers in a given list using java 8 streams.
8. Write a Java 8 method to find the sum of all elements in a List of integers.
9. Using Java Streams: filter odd numbers, transform values, then compute aggregate sum.
10. Find the maximum and minimum values using Streams
11. Calculate the sum and average of a list of numbers using Streams
12. Find the longest string in a list using Streams
13. How would you use Streams to find the second maximum number?
14. Find max and min using Streams
15. Get summary statistics for a list of integers.

### Stream API Programs: Filtering & Matching (filter, anyMatch, findFirst) (23)

1. filter() vs map() [2]
2. We have a list of integers. Find out all the numbers starting with 1 using stream function (11, 18, 20, 24, 85, 66, 13)
3. Check if all elements in a list match a condition using Streams
4. Find any / first element from a Stream
5. Streams - filter, transform, aggregate
6. Filter all even numbers from a list of integers.
7. Filter strings that start with a specific letter.
8. Filter strings that contain a specific substring.
9. Filter numbers greater than a specific value.
10. Filter numbers within a specific range (e.g., between 10 and 50).
11. Filter null values from a list.
12. Filter empty strings from a list.
13. Filter blank/whitespace strings from a list.
14. Filter elements based on multiple conditions.
15. Filter numbers divisible by both 3 and 5.
16. Filter strings with length greater than 5.
17. Filter strings with length equal to a specific value.
18. Convert all strings to uppercase using map.
19. Join all strings in a list with comma separator.
20. Find the first even number in a list.
21. Find the last element in a stream.
22. Find the nth element in a stream.
23. Filter Optional values.

### Stream API Programs: Mapping, Conversion & Joining (9)

1. Join a list of strings using a delimiter using Streams
2. Extract the length of each string in a list.
3. Convert a list of strings to a list of their lengths.
4. Convert a list of integers to a list of their squares.
5. Convert a list of strings to integers.
6. Square all numbers in a list.
7. Multiply all numbers by a specific value.
8. Add a prefix to all strings in a list.
9. Concatenate all strings without separator.

### Multithreading Programs (20)

1. Print even and odd numbers using two threads [4]
2. Implement producer-consumer problem [4]
3. Reverse a string using multiple threads
4. Implement custom thread pool
5. Find sum of array using multithreading
6. Implement deadlock example
7. Solve race condition problem
8. Use ExecutorService for parallel tasks
9. Print numbers sequentially using 3 threads
10. Print numbers (0–N) using 3 threads (mod 3)
11. Print ABCABC using 3 threads
12. Deadlock example and prevention
13. volatile keyword example
14. ExecutorService example
15. Solve a basic multithreading problem
16. Producer-Consumer problem implementation
17. Write a multi-threading program to print odd number using one thread and even number using other?
18. Write a program to create deadlock between two threads?
19. Write wait-notify code for producer-consumer problem?
20. Write code to avoid deadlock in Java where N threads are accessing N shared resources?

### File, CSV & Text I/O (21)

1. Read all lines from a file using streams.
2. Count number of lines in a file.
3. Count unique words in a file.
4. Find the longest line in a file.
5. Convert file content to uppercase.
6. Filter empty lines from a file.
7. Count occurrences of a word in a file.
8. Read and parse CSV file using streams.
9. Filter rows in CSV based on condition.
10. Group CSV data by a column.
11. Calculate aggregate statistics from CSV.
12. Convert CSV to list of objects.
13. Extract specific columns from CSV.
14. Process JSON data using streams.
15. Analyze log files for error patterns.
16. Read employee data from a CSV file and perform operations using Parallel Streams
17. Write a java program to find number of characters, number of words and number of lines in a text file?
18. How to find the word with the highest frequency from a file in Java?
19. How to sort a text file in java?
20. Write a java program to append text to a file?
21. Find a file in a subdirectory

### Design & Implementation Problems (12)

1. Implement caching with streams.
2. Implement pagination using streams.
3. Implement custom sorting logic.
4. Implement custom partitioning logic.
5. Implement a simple recommendation system using streams.
6. Create a Shipment class (id, city, packageCost) with getters, setters and toString(), and sort shipments by packageCost ascending, then by city alphabetically for equal costs (Comparator chaining).
7. How would you design an LRU Cache, and what data structures would you use?
8. How would you design and implement a custom LinkedList in Java such that elements are always inserted in sorted (ascending) order?
9. Write code for LRU Cache
10. Implement HashMap
11. Write a program to implement ArrayList.
12. Write a program to implement hashcode and equals.

### Strings: Palindrome, Anagram & Rotation (13)

1. Check if two strings are anagrams. [4]
2. Check if strings are rotations of each other. [2]
3. Find all palindromic words in a sentence.
4. Check palindrome
5. Check string rotation
6. Check if two strings differ by one char
7. Write a program to check if given strings are rotations of each other or not
8. Check whether a string is a palindrome (two-pointer approach).
9. Reverse and add until you get a palindrome
10. Write a function to find out longest palindrome in a given string?
11. Anagram program in java
12. Palindrome (Two-pointer)
13. Check if two strings are anagram, e.g. "listen", "silent"

### Strings: Substrings & Permutations (5)

1. Print all permutations of a string [2]
2. Find all substrings of a string.
3. How do you find longest substring without repeating characters in a string?
4. Generate all contiguous substrings of a string, e.g. "abc"
5. Longest substring without repeating characters, e.g. "zxyzxyz"

### Strings: Duplicates, Frequency & Non-repeating Characters (13)

1. Find the first non-repeated character in a string. [3]
2. Find all duplicate characters in a string. [2]
3. Remove duplicate characters from a string. [2]
4. First non-repeating character [2]
5. Print true if duplicate characters exist in a word [2]
6. Write a program to find the first non-repeating character in a string [2]
7. Find the most frequent character in a string.
8. Find strings with unique characters only.
9. Write a function to find out duplicate words in a given string?
10. How to handle multi-line strings and find the most frequent word in a paragraph (including optimized approaches)?
11. Find duplicate strings
12. How would you find the first non-repeating character in a string like "Mississipi"?
13. Remove consecutive duplicate characters, e.g. "Suhhaaannii" -> "Suhani"

### Strings: Reverse, Swap & Transform (15)

1. Reverse a string without using predefined methods. [3]
2. Capitalize the first letter of each word. [2]
3. Reverse each word in a sentence.
4. Convert string to title case.
5. Implement string compression.
6. Given a sentence, find all words with length > 5 and convert to uppercase.
7. Reverse a string
8. Reverse a string without built-ins
9. Reverse words in sentence
10. Write a program to convert first half of the String in lower case and second half in upper case
11. Write a java program to swap two string variables without using temp variable?
12. Reverse the string with preserving the position of spaces
13. How would you reverse a string without using a temporary variable or inbuilt methods?
14. Reverse vowels of a string, e.g. "hello" -> "holle"
15. Program to convert lower to upper case without using toUppercase()?

### Strings: Words, Sentences & Paragraphs (9)

1. Find the longest word in a sentence.
2. Find the shortest word in a sentence.
3. Count the number of words in a sentence.
4. Find words with a specific length.
5. Find words starting with a vowel.
6. Find lines containing a specific word.
7. Given a sentence, how do you extract all words into an array?
8. Sort words in a string, e.g. "Hello World Java" -> "Java World Hello"
9. Find the longest common prefix.

### Strings: Character Counting, Cleaning & Validation (12)

1. Count vowels in a string.
2. Count consonants in a string.
3. Remove all whitespace from a string.
4. Remove all special characters from strings.
5. Sort strings by number of vowels.
6. Check if string is numeric
7. Given a string, remove all the occurrences of a given character from that string
8. Finding special character in the String (characters which are not alphabets or numbers)
9. Can you write a regular expression to check if String is a number?
10. Check if String contains only digits
11. Check if string contains all 26 alphabets (Pangram)
12. Remove characters of one string from another, e.g. A = AABBCC, B = AB

### Numbers: Prime, Perfect, Armstrong, Factors & Properties (14)

1. Find factors of a number. [2]
2. Find prime numbers in a range.
3. Find Armstrong numbers.
4. Check if a number is perfect number.
5. Check if numbers form an arithmetic sequence.
6. FizzBuzz problem: write a program which returns "fizz" if the number is a multiple of 3, "buzz" if a multiple of 5, "fizzbuzz" if both, else the number itself?
7. How to find trigonometric values of an angle in java?
8. How to check whether given number is binary or not?
9. Armstrong number program in java
10. Write a program to find perfect number or not.
11. Write a program to check the given number is a prime number or not?
12. Leap year
13. Write a program to find the sum of the first 1000 prime numbers?
14. Check if any number is prime.

### Numbers: Fibonacci, Factorial, GCD/LCM, Digits & Base Conversion (12)

1. Find the sum of squares of all numbers.
2. Write a program to generate random numbers between the given range?
3. Write a program to convert Decimal To Binary, Decimal To Octal and Decimal to HexaDecimal in Java?
4. How to find sum of all digits of a number in java?
5. How to find largest number less than a given number and without a given digit?
6. Roman equivalent of a decimal number
7. Write a program to convert decimal number to binary format.
8. Write a program to find sum of each digit in the given number using recursion.
9. Write a program to print fibonacci series.
10. Java Program to find gcd and lcm of two numbers
11. Fibonacci series
12. Write a program to print sum of digits and sum of numbers

### Arrays: Duplicates, Unique Elements & Set Differences (13)

1. How to find duplicate number on Integer array in Java?
2. First repeating element in array [2]
3. Find duplicate elements in an array [2]
4. Find all unique elements (appearing only once).
5. Remove duplicate objects based on a property.
6. Find elements appearing more than once.
7. Find elements in list1 but not in list2.
8. Find duplicates in array
9. Remove duplicates from sorted array
10. Check duplicates
11. How to find first non-repeating element in array of integers?
12. Remove duplicates from sorted array, e.g. [1,1,2]
13. Find symmetric difference between two sets.

### Arrays: Pairs, Subarrays & Intersections (10)

1. Find all pairs of elements whose sum is equal to given number?
2. Find maximum sum of subarray of size K, e.g. [2,3,5,2,9,71], k = 3
3. Find combinations of elements.
4. How to find all the leaders in an integer array in java?
5. Find middle index of array where both ends sum is equal?
6. Write a program to find intersection of two sorted arrays in Java?
7. Return the sum two largest integers in an array
8. Find all pairs with given sum
9. Find intersection of two arrays
10. Given int a[] = {2,3,4,7,11,15}, target = 10, find the pair whose sum equals target

### Arrays: Missing, Largest/Smallest & Kth Element (17)

1. Find the missing number in an array? [2]
2. Find missing numbers in a sequence.
3. Second largest number
4. Missing number from 1 to n
5. Find all missing numbers
6. Write a program to Find the missing number from the array
7. Write a program to find top two maximum numbers in an array?
8. How to find largest and smallest number in unsorted array?
9. How to find top two numbers from an integer array?
10. Find second largest number in an array
11. For array {95,120,85,105,98,102,150}, print numbers closest to 100
12. Find the nth element without using skip.
13. Find the kth largest element.
14. Find the kth smallest element.
15. Second largest element in array
16. Find largest and smallest element in single iteration
17. Find Kth largest and Kth smallest element, e.g. [3,2,1,5,6,4], k = 2

### Arrays: Sort, Merge, Move & Rearrange (15)

1. How to rearrange array in alternating positive and negative number?
2. Move zeros to the end [2]
3. Sort custom objects using Comparator [2]
4. Batch process elements (e.g., process 100 at a time).
5. Find elements at even indices.
6. Merge two sorted arrays
7. Write a java program to Move all zeroes to end of array?
8. How to find if there is a sub array with sum equal to zero?
9. How to remove a given element from array in Java?
10. How to merge sorted array?
11. How to search an array to check if an element exists there?
12. How to copy array in Java?
13. Sort array without using sort()
14. Shift all zeros to the end of an array
15. Sort array of 0s, 1s, 2s, e.g. [0,1,2,0,1,2]

### Arrays & Numbers: Sums, Counting & Matchers (12)

1. Find sum of array elements.
2. How to check whether user input is number or not in java?
3. Count the number of elements greater than a certain value.
4. Count even and odd numbers.
5. Check if all numbers are positive.
6. Find average of array elements.
7. Print elements of an array (approach discussion)
8. Find the first element greater than 100.
9. Check if any element matches a condition (anyMatch).
10. Check if all elements match a condition (allMatch).
11. Check if no element matches a condition (noneMatch).
12. Implement custom reduction logic.

### Reduce, Join & Collection-of-Strings Operations (14)

1. Count how many strings start with a specific character.
2. Extract first character from each string.
3. Find the longest string using reduce.
4. Join all strings with a delimiter using reduce.
5. Join all strings with a custom delimiter.
6. Join strings with prefix and suffix.
7. Join strings with space separator.
8. Count strings of each length.
9. Find the first string starting with 'A'.
10. Check if any string contains a specific substring.
11. Check if all strings are non-empty.
12. Sum of salaries using reduce()
13. Find the maximum number using reduce.
14. Calculate factorial using reduce.

### Matrix & Pattern Printing (3)

1. Matrix manipulation (reverse matrix) of a 3x3 matrix
2. Printing patterns
3. Write a java program to print Floyd's Triangle?

### Stream Utilities, Optional & Statistics (8)

1. Calculate class averages.
2. Calculate moving average of stock prices.
3. Find peak hours from timestamp data.
4. Process large dataset in parallel.
5. Get value from Optional or provide default.
6. Check if Optional is present.
7. Convert null to Optional and handle gracefully.
8. Calculate count, sum, min, max, and average in one operation.

## Design Patterns & SOLID (74)

1. SOLID principles. [9]
2. Builder pattern. [4]
3. What is the Singleton design pattern? [4]
4. Factory vs Abstract Factory. [3]
5. Singleton class [3]
6. Design Patterns: Singleton, Strategy, Factory, Observer [2]
7. How to make a singleton thread-safe? [2]
8. Thread-safe Singleton implementation [2]
9. Singleton class - all versions [2]
10. Factory design pattern [2]
11. Strategy design pattern example [2]
12. Implement a thread-safe Singleton (Bill Pugh/Double-Checked Locking with volatile). [2]
13. Common Design Patterns in Java. [2]
14. SOLID principles with real-time example? [2]
15. Singleton pattern (thread-safe).
16. Strategy pattern.
17. Observer pattern.
18. Proxy pattern.
19. SOLID Principles & Clean Architecture
20. Class-Based Design: Design a Parking Lot / BookMyShow
21. Types of Singleton implementations.
22. Where do we use Eager, Lazy, Thread-safe, Double-checked locking and Enum Singleton?
23. Implement singleton in multithreaded environment
24. Double locking
25. Can you explain the Liskov Substitution Principle with an example?
26. What is the Orchestrator Pattern, and how have you used it in your application?
27. How would you write a thread-safe singleton?
28. Design a Vending Machine
29. Why should you prefer composition over inheritance?
30. Explain SOLID principles (SRP, OCP, LSP, ISP, DIP).
31. What design patterns have you used?
32. Explain Singleton Pattern in Java (Enum Singleton: thread-safe, serialization-safe, reflection-safe).
33. Explain Factory Method Pattern.
34. Explain Prototype Pattern.
35. What are Creational Design Patterns?
36. Explain the SOLID Design pattern.
37. Explain and implement the factory design pattern (with some modification)
38. What are the commonly used design patterns in Java, and where are they applied?
39. What is the Singleton design pattern, what are its different implementations, and which one is preferred in production?
40. Why is the constructor private in a Singleton, and how is the instance created?
41. What is the Decorator pattern, and when should it be used?
42. In the Factory pattern, how do you decide which subclass should create the object?
43. In what ways can the Singleton design pattern be broken in Java (for example, using reflection or serialization), and how can these issues be fixed?
44. What are the SOLID principles, and how would you explain them using real-world banking examples?
45. What is Dependency Injection (loose coupling)?
46. SOLID principles - Single Responsibility Principle in detail
47. What is SOLID Principle?
48. Explain the Factory Method design pattern and where it is used in Java.
49. Explain the Builder design pattern and where it is used in Java.
50. Explain the Prototype design pattern and where it is used in Java.
51. Explain the Adapter design pattern and where it is used in Java.
52. Explain the Bridge design pattern and where it is used in Java.
53. Explain the Composite design pattern and where it is used in Java.
54. Explain the Decorator design pattern and where it is used in Java.
55. Explain the Facade design pattern and where it is used in Java.
56. Explain the Flyweight design pattern and where it is used in Java.
57. Explain the Proxy design pattern and where it is used in Java.
58. Explain the Observer design pattern and where it is used in Java.
59. Explain the Strategy design pattern and where it is used in Java.
60. Explain the Command design pattern and where it is used in Java.
61. Explain the Chain of Responsibility design pattern and where it is used in Java.
62. Explain the Iterator design pattern and where it is used in Java.
63. Explain the Memento design pattern and where it is used in Java.
64. Explain the Mediator design pattern and where it is used in Java.
65. Explain the State design pattern and where it is used in Java.
66. Explain the Visitor design pattern and where it is used in Java.
67. What are the categories of design patterns (Creational, Structural, Behavioral)?
68. How do you avoid telescoping constructors using the Builder pattern?
69. How do prototype-scoped objects differ from singletons, and what is the leak risk?
70. Singleton pattern and its problems
71. Thread-safe Singleton approaches
72. Why Enum Singleton is preferred
73. Real-world usage of Abstract Factory
74. Which design patterns (Singleton, Factory, Builder, DI) have you actually implemented in a Microservices context?

## Build Tools, Packaging & Coding Standards (11)

1. What is the difference between JAR and WAR files?
2. What is the difference between Maven and Gradle?
3. Explain Java Coding Standards for classes or Java coding conventions for classes?
4. Explain Java Coding standards for interfaces?
5. Explain Java Coding standards for Methods?
6. Explain Java Coding Standards for variables?
7. Explain Java Coding Standards for Constants?
8. What is classpath?
9. What is jar?
10. What does mvn clean install do?
11. What is SonarQube and how is it used?
