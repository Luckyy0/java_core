# Java Core Curriculum

Document ID: JCBGS-JAVA-001

Version: 1.0.0

Status: Draft

Depends On

- Curriculum-Design.md
- Quality-and-Generation-Rules.md


---

# 1. Purpose

Java Core Curriculum định nghĩa cấu trúc tổng thể của bộ giáo trình Java Core được sinh ra bởi hệ thống.

Document này xác định:

- phạm vi kiến thức Java Core
- thứ tự học
- module structure
- chapter structure
- dependency giữa các phần
- quy tắc sinh nội dung


Mục tiêu:

Xây dựng một giáo trình Java Core từ nền tảng đến chuyên sâu, giúp người học hiểu:

```
Language

↓

Runtime

↓

Memory

↓

Library

↓

Concurrency

↓

Performance

↓

Production Usage
```

---

# 2. Curriculum Scope

Java Core Curriculum bao gồm:

```
Java Language

Object Oriented Programming

Java Runtime Environment

JVM Internals

Memory Management

Core API

Collections Framework

Exception Handling

Generics

Functional Programming

Input Output

Concurrency

Performance Optimization

Modern Java Features
```

---

# 3. Curriculum Structure

Root structure:

```
Java-Core-Curriculum

│
├── README.md
│
├── 01-Java-Foundation
│
├── 02-OOP
│
├── 03-JVM-and-Runtime
│
├── 04-Memory-Management
│
├── 05-Core-Language-Features
│
├── 06-Collections-Framework
│
├── 07-Exception-Handling
│
├── 08-Generics
│
├── 09-Functional-Programming
│
├── 10-IO-and-NIO
│
├── 11-Concurrency
│
├── 12-Performance-and-Optimization
│
└── 13-Modern-Java
```

---

# 4. Learning Order

AI SHALL generate content theo thứ tự:

```
Foundation

↓

OOP

↓

JVM

↓

Memory

↓

Core API

↓

Collections

↓

Exception

↓

Generics

↓

Functional Programming

↓

IO/NIO

↓

Concurrency

↓

Performance

↓

Modern Java
```

---

# 5. Module Definition

Mỗi Module bao gồm:

```
Module README

↓

Chapter List

↓

Dependency

↓

Learning Objective

↓

Content Files
```

---

Ví dụ:

```
06-Collections-Framework

│
├── README.md
│
├── 01-Collection-Overview.md
│
├── 02-List.md
│
├── 03-ArrayList.md
│
├── 04-LinkedList.md
│
├── 05-HashSet.md
│
├── 06-HashMap.md
│
└── 07-Collection-Performance.md
```

---

# 6. Chapter Naming Convention

Filename SHALL sử dụng:

```
<number>-<topic-name>.md
```

---

Ví dụ:

```
01-JVM-Overview.md

02-ClassLoader.md

03-Runtime-Data-Area.md
```

---

Không sử dụng:

```
jvm.md

chapter1.md

lesson-final.md
```

---

# 7. Chapter Generation Rules

Mỗi Chapter được sinh theo:

```
Chapter Definition

↓

Prerequisite Check

↓

Content Generation

↓

Code Example

↓

Exercise

↓

Validation
```

---

# 8. Java Core Learning Levels

Mỗi nội dung được đánh giá:

## Level 1 - Basic

Mục tiêu:

Hiểu khái niệm.

Bao gồm:

- definition
- purpose
- basic usage


---

## Level 2 - Developer

Mục tiêu:

Có thể sử dụng trong code.

Bao gồm:

- API
- example
- common usage


---

## Level 3 - Internal

Mục tiêu:

Hiểu cơ chế bên trong.

Bao gồm:

- JVM behavior
- implementation
- memory


---

## Level 4 - Advanced

Mục tiêu:

Phân tích vấn đề phức tạp.

Bao gồm:

- optimization
- concurrency
- trade-off


---

## Level 5 - Production

Mục tiêu:

Áp dụng trong hệ thống thực tế.

Bao gồm:

- architecture decision
- debugging
- performance tuning

---

# 9. Module Overview

## Phần 1 - Java Foundation

04-Introduction.md
05-History-of-Java.md
06-JDK-JRE-JVM.md
07-Compilation-Execution.md
08-Bytecode.md
09-ClassLoader.md
10-JVM-Architecture.md
11-Memory-Model.md
12-Garbage-Collection.md
13-Development-Environment.md

## Phần 2 - Java Language

14-Basic-Syntax.md
15-Variables.md
16-Data-Types.md
17-Operators.md
18-Control-Flow.md
19-Methods.md
20-Arrays.md
21-Strings.md
22-Wrapper-Classes.md
23-Type-Casting.md
24-Enums.md
25-Annotations.md
26-Packages.md
27-Modules.md
28-Records.md
29-Sealed-Classes.md
30-Text-Blocks.md
31-var.md
32-Switch-Expression.md
33-Pattern-Matching.md

## Phần 3 - Object-Oriented Programming

34-OOP-Concepts.md
35-Classes.md
36-Objects.md
37-Constructors.md
38-Inheritance.md
39-Polymorphism.md
40-Abstraction.md
41-Encapsulation.md
42-Interfaces.md
43-Abstract-Classes.md
44-Nested-Classes.md
45-Inner-Classes.md
46-Anonymous-Classes.md
47-Object-Class.md
48-Equals-HashCode.md
49-Clone.md
50-Immutable-Objects.md

## Phần 4 - Exceptions

51-Exceptions.md
52-Custom-Exceptions.md
53-Try-With-Resources.md

## Phần 5 - Collections Framework

54-Collections-Overview.md
55-Iterable.md
56-Collection.md
57-List.md
58-ArrayList.md
59-LinkedList.md
60-Vector.md
61-Stack.md
62-Queue.md
63-Deque.md
64-ArrayDeque.md
65-PriorityQueue.md
66-Set.md
67-HashSet.md
68-LinkedHashSet.md
69-TreeSet.md
70-Map.md
71-HashMap.md
72-LinkedHashMap.md
73-TreeMap.md
74-Hashtable.md
75-ConcurrentHashMap.md
76-ConcurrentSkipListMap.md
77-ConcurrentSkipListSet.md
78-CopyOnWriteArrayList.md
79-CopyOnWriteArraySet.md
80-ConcurrentLinkedQueue.md
81-BlockingQueue.md
82-ArrayBlockingQueue.md
83-LinkedBlockingQueue.md
84-WeakHashMap.md
85-IdentityHashMap.md
86-EnumMap.md
87-Collections-Utility.md
88-Comparator.md
89-Comparable.md
90-Iterator.md
91-Spliterator.md

## Phần 6 - Generics

92-Generics.md
93-Generic-Classes.md
94-Generic-Methods.md
95-Generic-Interfaces.md
96-Type-Erasure.md
97-Wildcards.md
98-PECS.md
99-Bounded-Type-Parameters.md
100-Recursive-Type-Bounds.md
101-Bridge-Methods.md
102-Heap-Pollution.md
103-Generic-Reflection.md
104-Generic-Best-Practices.md

---

## Phần 7 - Functional Programming

105-Functional-Programming-Introduction.md
106-Functional-Interfaces.md
107-Lambda-Expressions.md
108-Method-References.md
109-Constructor-References.md
110-Variable-Capture.md
111-Built-in-Functional-Interfaces.md
112-Optional.md
113-Stream-API.md
114-Intermediate-Operations.md
115-Terminal-Operations.md
116-Collectors.md
117-Custom-Collectors.md
118-Spliterator.md
119-Parallel-Streams.md
120-ForkJoinPool.md
121-Functional-Programming-Best-Practices.md

---

## Phần 8 - Input / Output

122-IO-Overview.md
123-File.md
124-InputStream.md
125-OutputStream.md
126-Reader.md
127-Writer.md
128-Buffered-Streams.md
129-Data-Streams.md
130-Object-Serialization.md
131-Serialization-Internals.md
132-Serializable.md
133-Externalizable.md
134-NIO-Overview.md
135-Path.md
136-Files.md
137-Channel.md
138-Buffer.md
139-Selector.md
140-Asynchronous-IO.md
141-Memory-Mapped-File.md
142-Zero-Copy.md
143-Character-Encoding.md
144-Charset.md
145-IO-Best-Practices.md

---

## Phần 9 - Reflection, Annotation & Dynamic Features

146-Reflection.md
147-Class-API.md
148-Field-API.md
149-Method-API.md
150-Constructor-API.md
151-Annotation.md
152-Built-in-Annotations.md
153-Custom-Annotations.md
154-Meta-Annotations.md
155-Annotation-Processing.md
156-Dynamic-Proxy.md
157-InvocationHandler.md
158-Bytecode-Manipulation-Introduction.md
159-ServiceLoader.md
160-ClassLoader-Advanced.md
161-Modules-and-Reflection.md
162-Reflection-Best-Practices.md

---

## Phần 10 - Concurrency & Multithreading

163-Concurrency-Introduction.md
164-Process-vs-Thread.md
165-Thread-Lifecycle.md
166-Creating-Threads.md
167-Runnable.md
168-Callable.md
169-Future.md
170-FutureTask.md
171-CompletableFuture.md
172-Executor.md
173-ExecutorService.md
174-ScheduledExecutorService.md
175-ThreadPoolExecutor.md
176-ForkJoinPool.md
177-Work-Stealing.md
178-Synchronization.md
179-Intrinsic-Locks.md
180-volatile.md
181-ReentrantLock.md
182-ReadWriteLock.md
183-StampedLock.md
184-Condition.md
185-Semaphore.md
186-CountDownLatch.md
187-CyclicBarrier.md
188-Phaser.md
189-Exchanger.md
190-Atomic-Classes.md
191-LongAdder.md
192-CAS.md
193-Unsafe.md
194-VarHandle.md
195-Java-Memory-Model.md
196-Happens-Before.md
197-Memory-Barriers.md
198-False-Sharing.md
199-ThreadLocal.md
200-InheritableThreadLocal.md
201-Concurrent-Collections.md
202-Producer-Consumer.md
203-Deadlock.md
204-Livelock.md
205-Starvation.md
206-Race-Condition.md
207-ABA-Problem.md
208-Concurrency-Best-Practices.md

---

## Phần 11 - JVM Internals & Performance

209-JVM-Overview.md
210-ClassLoading.md
211-Linking.md
212-Initialization.md
213-Execution-Engine.md
214-Interpreter.md
215-JIT-Compiler.md
216-C1-C2-Compiler.md
217-GraalVM-Overview.md
218-Java-Memory-Areas.md
219-Object-Memory-Layout.md
220-Object-Header.md
221-Mark-Word.md
222-CompressedOops.md
223-References.md
224-Garbage-Collection-Overview.md
225-GC-Algorithms.md
226-Serial-GC.md
227-Parallel-GC.md
228-CMS.md
229-G1GC.md
230-ZGC.md
231-Shenandoah.md
232-GC-Tuning.md
233-Memory-Leaks.md
234-OutOfMemoryError.md
235-StackOverflowError.md
236-Escape-Analysis.md
237-Scalar-Replacement.md
238-Lock-Elimination.md
239-Lock-Coarsening.md
240-Inlining.md
241-Deoptimization.md
242-Safepoint.md
243-JVM-Diagnostics.md
244-jcmd.md
245-jstack.md
246-jmap.md
247-jstat.md
248-jinfo.md
249-JFR.md
250-JMC.md
251-JMH.md
252-Profiling.md
253-JVM-Tuning-Best-Practices.md

---

## Phần 12 - Advanced Java, Design & Best Practices

254-Java-Design-Principles.md
255-SOLID.md
256-Composition-vs-Inheritance.md
257-Immutability.md
258-Defensive-Copying.md
259-Value-Objects.md
260-Dependency-Injection-Concept.md
261-Factory-Pattern.md
262-Builder-Pattern.md
263-Singleton-Pattern.md
264-Strategy-Pattern.md
265-Observer-Pattern.md
266-Decorator-Pattern.md
267-Adapter-Pattern.md
268-Facade-Pattern.md
269-Proxy-Pattern.md
270-Template-Method.md
271-Command-Pattern.md
272-State-Pattern.md
273-Chain-of-Responsibility.md
274-Visitor-Pattern.md
275-Code-Smells.md
276-Refactoring.md
277-Clean-Code.md
278-Defensive-Programming.md
279-Effective-Java-Summary.md
280-Java-Security-Basics.md
281-Cryptography-Basics.md
282-Random-vs-SecureRandom.md
283-Performance-Best-Practices.md
284-Common-Java-Pitfalls.md
285-Enterprise-Coding-Guidelines.md
286-Java-Interview-Handbook.md
287-Java-Cheat-Sheet.md
288-Java-Glossary.md
289-Java-References.md

---

## Phần 13 - Java Networking

290-Networking-Overview.md
291-TCP-IP.md
292-UDP.md
293-Socket.md
294-ServerSocket.md
295-DatagramSocket.md
296-MulticastSocket.md
297-URL.md
298-URI.md
299-URLConnection.md
300-HttpURLConnection.md
301-Java-11-HttpClient.md
302-HTTPS.md
303-SSL-TLS.md
304-Certificates.md
305-KeyStore.md
306-TrustStore.md
307-Network-Best-Practices.md

---

## Phần 14 - Security & Cryptography

308-Java-Security-Architecture.md
309-MessageDigest.md
310-SHA.md
311-HMAC.md
312-Symmetric-Encryption.md
313-AES.md
314-DES.md
315-Asymmetric-Encryption.md
316-RSA.md
317-ECC.md
318-KeyPair.md
319-Digital-Signature.md
320-KeyAgreement.md
321-KeyGenerator.md
322-KeyFactory.md
323-Cipher.md
324-SecureRandom.md
325-JCE.md
326-JCA.md
327-PBKDF2.md
328-BCrypt.md
329-SCrypt.md
330-Argon2.md
331-Security-Best-Practices.md

---

## Phần 15 - Java Date & Time

332-Date-Time-History.md
333-Date.md
334-Calendar.md
335-TimeZone.md
327-java.time-Overview.md
336-LocalDate.md
337-LocalTime.md
338-LocalDateTime.md
339-ZonedDateTime.md
340-Instant.md
341-Duration.md
342-Period.md
343-DateTimeFormatter.md
344-DateTime-Best-Practices.md

---

## Phần 16 - Java Modules (JPMS)

345-Module-System.md
346-module-info.md
347-Requires.md
348-Exports.md
349-Opens.md
350-Uses.md
351-Provides.md
352-ServiceLoader.md
353-JPMS-Best-Practices.md

---

## Phần 17 - JVM Native Integration

354-JNI.md
355-JNI-Memory.md
356-JNI-Performance.md
357-JNA.md
358-Panama-Overview.md
359-Foreign-Function-API.md
360-Foreign-Memory-API.md
361-Native-Interoperability.md

---

## Phần 18 - Virtual Threads & Project Loom

362-Project-Loom.md
363-Virtual-Threads.md
364-Carrier-Threads.md
365-Structured-Concurrency.md
366-ScopedValue.md
367-Loom-Best-Practices.md

---

## Phần 19 - Vector API & Performance

368-Vector-API.md
369-SIMD.md
370-CPU-Cache.md
371-Cache-Line.md
372-Branch-Prediction.md
373-Instruction-Pipeline.md
374-Performance-Optimization.md
375-Performance-Case-Studies.md

---

## Phần 20 - GraalVM

376-GraalVM-Overview.md
377-Graal-JIT.md
378-Native-Image.md
379-AOT.md
380-GraalVM-Performance.md
381-GraalVM-Best-Practices.md

---

## Phần 21 - Compiler & Language Internals

382-javac.md
383-Compiler-Pipeline.md
384-Parser.md
385-AST.md
386-Semantic-Analysis.md
387-Annotation-Processor.md
388-Compiler-Plugins.md
389-Class-File-Format.md
390-Constant-Pool.md
391-Bytecode-Instructions.md
392-Verification.md
393-ClassFile-Version.md

---

## Phần 22 - Bytecode Engineering

394-ASM.md
395-Javassist.md
396-ByteBuddy.md
397-Agent.md
390-java.lang.instrument.md
398-JVMTI.md
399-Dynamic-Class-Loading.md
400-Runtime-Code-Generation.md

---

## Phần 23 - Logging

401-Logging-Concepts.md
395-java.util.logging.md
402-SLF4J.md
403-Logback.md
404-Log4j.md
405-MDC.md
406-Structured-Logging.md
407-Logging-Best-Practices.md

---

## Phần 24 - Serialization & Data Formats

408-Serialization.md
409-Externalizable.md
410-SerialVersionUID.md
411-Serialization-Security.md
412-JSON-Basics.md
413-Jackson-Overview.md
414-XML-Basics.md
415-CSV.md
416-Data-Format-Best-Practices.md

---

## Phần 25 - Testing Fundamentals

417-Unit-Testing-Concepts.md
418-Testability.md
419-Test-Driven-Development.md
420-Mocking-Concepts.md
421-Test-Smells.md
422-Testing-Best-Practices.md

---

## Phần 26 - JVM Diagnostics

423-Heap-Dump.md
424-Thread-Dump.md
425-GC-Logs.md
426-JVisualVM.md
427-JConsole.md
428-MAT.md
429-Async-Profiler.md
430-Flame-Graphs.md
431-Debugging-Production-Issues.md

---

## Phần 27 - Reading OpenJDK Source

432-OpenJDK-Structure.md
427-java.lang.md
428-java.util.md
429-java.util.concurrent.md
430-java.io.md
431-java.nio.md
432-java.time.md
433-java.net.md
433-HotSpot.md
434-GC-Source.md
435-JIT-Source.md
436-ClassLoader-Source.md
437-Collections-Source.md
438-Concurrency-Source.md

---

## Phần 28 - Enterprise Java Practices

439-Code-Conventions.md
440-Clean-Architecture-Principles.md
441-Defensive-Programming.md
442-API-Design.md
443-Versioning.md
444-Backward-Compatibility.md
445-Performance-Checklist.md
446-Security-Checklist.md
447-Production-Checklist.md
448-Interview-Handbook.md
449-Java-Core-Master-CheatSheet.md


# 10. Chapter Coverage Specification

Quy định mức độ bao phủ bắt buộc của mọi chapter.
Mỗi Chapter SHALL bao phủ đầy đủ nội dung theo loại Chapter.
AI không được chỉ giải thích khái niệm hoặc đưa ví dụ đơn giản.
Mỗi Chapter phải đạt độ bao phủ phù hợp với loại kiến thức.

Định nghĩa các loại chapter:
- Concept Chapter
- API Chapter
- Class Chapter
- Interface Chapter
- Mechanism Chapter
- Tool Chapter
- Performance Chapter
- Case Study Chapter
- Best Practice Chapter

# 11. Java Type Generation Rules

Đây là phần quan trọng nhất đối với các chapter như HashMap, String, ArrayList, ThreadPoolExecutor...

Nếu Chapter mô tả một Java Type (Class, Interface, Enum, Record, Annotation, Exception...), AI SHALL bao phủ:

- Purpose
- Design Motivation
- Inheritance Hierarchy
- Implemented Interfaces
- Constructors
- Factory Methods
- Static Members
- Fields
- Method Categories
- Internal Data Structure
- Internal Algorithms
- Execution Flow
- Memory Layout
- Thread Safety
- Serialization
- Version Evolution
- Performance
- Best Practices
- Common Mistakes
- Interview Questions
- Exercises
- References

Điều này sẽ buộc AI không chỉ dừng ở việc liệt kê API.

# 12. Exhaustive Method Coverage Rules

AI SHALL liệt kê TOÀN BỘ các Public Methods của Class/Interface (không được bỏ sót).
Các methods phải được gom nhóm theo chức năng (Method Categories) để dễ theo dõi.
Đối với MỌI Public Method (không có ngoại lệ "chỉ hàm quan trọng", TẤT CẢ đều phải Deep Dive), AI SHALL mô tả cực kỳ chi tiết:

Mẫu chuẩn bắt buộc phải có cho phần Deep Dive của mỗi method:
- **Signature:** Ví dụ: `public boolean add(E e)`
- **Purpose:** Ví dụ: Thêm phần tử vào cuối mảng.
- **Parameters:** Ví dụ: e (Phần tử cần thêm, có thể là null).
- **Return Value:** Ví dụ: Luôn trả về true.
- **Exceptions:** Ví dụ: Không.
- **Time Complexity:** Ví dụ: O(1) trung bình (Amortized). Thỉnh thoảng mất O(N) khi dãn nở.
- **Space Complexity:** Ví dụ: O(1) hoặc O(N) nếu phải dãn nở mảng.
- **Memory Impact:** Ví dụ: Tăng modCount++. Cấp phát mảng mới nếu đầy.
- **Thread Safety:** Ví dụ: KHÔNG. Cạnh tranh ghi đè phần tử ở đa luồng.
- **Execution Flow:** Ví dụ: ensureCapacityInternal(size + 1) ➔ grow(minCapacity) ➔ gán giá trị ➔ tăng size.
- **Source Code Analysis:** Ví dụ: Hàm grow() tính newCap = oldCap + (oldCap >> 1) (Gấp rưỡi). Lệnh thực thi copy là Arrays.copyOf().
- **Java Code Example:** BẮT BUỘC có đoạn code minh họa thực tế.

**🔴 CẢNH BÁO ĐỎ (CRITICAL RULE):**
TUYỆT ĐỐI KHÔNG ĐƯỢC RÚT GỌN (NO ABBREVIATION). Cấm việc gộp chung các hàm rồi chỉ giải thích qua loa. Phải phân tích từng hàm một, dài bao nhiêu cũng phải viết, giữ nguyên cấp độ chi tiết (Deep Dive) y hệt như file `ArrayList.md` mẫu. Nếu file quá dài, hãy dồn toàn lực viết cho xong.

Ví dụ với ArrayList, AI phải bao phủ toàn bộ: `add`, `addAll`, `remove`, `removeAll`, `retainAll`, `removeIf`, `clear`, `get`, `set`, `indexOf`, `lastIndexOf`, `toArray`, `subList`, `sort`, `replaceAll`, `trimToSize`, `ensureCapacity`, `size`, `isEmpty`... Không còn bị giải thích sơ sài.

# 13. Comprehensive Initialization Rules

Nếu mô tả Class/Interface, AI SHALL phân tích TẤT CẢ các cách khởi tạo đối tượng có thể có trên thực tế:

- All Standard Constructors (e.g., `ArrayList()`, `ArrayList(int capacity)`, `ArrayList(Collection)`)
- Static Factory Methods (e.g., `List.of()`, `Arrays.asList()`)
- Utility/Stream Initializations (e.g., `Stream.collect(Collectors.toList())`)
- Anonymous Class / Double-Brace Initialization (và giải thích rủi ro Memory Leak của nó)
- Các thư viện bên thứ 3 phổ biến (e.g., Guava `Lists.newArrayList()`)

Đối với mỗi cách khởi tạo, AI SHALL phân tích:
- Java Code Example (BẮT BUỘC có code minh họa trực quan)
- Default Values
- Initialization Process
- Internal Call Chain
- Parameter Validation
- Memory Allocation
- Typical Usage
- Comparison Between Initialization Methods

# 14. Internal Mechanism Rules

Đây là phần giúp tài liệu vượt lên mức "tutorial".

Mọi chapter liên quan đến JVM hoặc JDK SHALL giải thích:

- Internal Workflow
- Source Code Flow
- Runtime Behavior
- State Changes
- Object Lifecycle
- Memory Changes
- Synchronization (nếu có)
- Optimization
- JIT Impact (nếu có)

Ví dụ:
`HashMap.put()` -> `hash()` -> `spread()` -> `bucket index` -> `collision` -> `treeify` -> `resize`

# 15. Memory Analysis Rules

Đây là phần mà rất nhiều giáo trình Java bỏ qua.

Đối với các Class quan trọng, AI SHALL phân tích:

- Object Header
- Field Layout
- Object Size
- Heap Allocation
- Reference Relationship
- Escape Analysis
- Garbage Collection Impact
- Memory Footprint

Ví dụ:
`ArrayList` -> `Object Header` -> `size` -> `modCount` -> `elementData[]` -> `Stored Objects`

# 16. Performance Analysis Rules

Nếu Chapter liên quan đến thuật toán hoặc Collection, AI SHALL phân tích:

- Big-O Time Complexity
- Space Complexity
- CPU Cache Locality
- Memory Allocation
- Resize Cost
- Lock Contention
- Scalability
- Trade-offs

# 17. Knowledge Reuse Rules

Để tránh AI lặp lại kiến thức.

Một Concept chỉ được giải thích đầy đủ một lần.
Các Chapter khác SHALL:
`Reference` -> `Extend` -> `Compare`

Không được lặp lại toàn bộ nội dung.

Ví dụ:
`Objects.md` -> `Object Header.md` -> `Mark Word.md`
`Object Header.md` chỉ nên tóm tắt Object, rồi tập trung vào Object Header.

# 18. Cross Reference Rules

Mỗi Chapter SHALL có:

- See Also
- Related Chapters
- Prerequisites
- Next Chapters

Ví dụ: HashMap
See Also
- Map
- LinkedHashMap
- ConcurrentHashMap
- Equals & HashCode
- Collections Utility

# 19. Chapter Metadata

Đề xuất thêm metadata chuẩn ở đầu mỗi chapter:

```yaml
Difficulty: Advanced
Prerequisites:
  - Collections
  - Hash Function
Estimated Reading Time: 45 min
Estimated Practice Time: 2 hours
Interview Frequency: Very High
Production Importance: Critical
Java Version:
  - 8
  - 11
  - 17
  - 21
```

# 20. Version Evolution Rules

Nếu API thay đổi theo JDK, AI SHALL mô tả:

- JDK Introduction
- Major Changes
- Deprecated Features
- Replacement APIs
- Compatibility Notes

Ví dụ: HashMap
JDK7 -> JDK8 Tree Bin -> JDK21

# 21. Source Code Analysis Rules

Đối với JDK Classes, AI SHOULD phân tích:

- OpenJDK Source
- Core Methods
- Helper Methods
- Internal Optimizations
- Related Classes

Ví dụ: HashMap
`put()` -> `putVal()` -> `resize()` -> `treeifyBin()`

# 22. Collection Special Rules

Riêng với Collections Framework, mọi chapter phải có thêm:

- Hierarchy
- Generic Declaration
- Constructors
- Capacity Strategy
- Resize Strategy
- Load Factor
- Collision Strategy
- Iteration
- Fail-Fast
- Spliterator
- Serialization
- Thread Safety
- Performance Comparison
- Memory Analysis
- Source Code Walkthrough

# 23. Interview Questions Rules

Với những phần class quan trọng (như Collections Framework, Concurrency, v.v.), AI SHALL sinh TỐI THIỂU 5 câu hỏi phỏng vấn phân cấp từ Basic đến System Design.

Mỗi câu hỏi phỏng vấn BẮT BUỘC phải tuân thủ format sau:
- **Câu hỏi:** [Nội dung câu hỏi]
- **Mục đích của câu hỏi:** Kiểm tra kiến thức gì của ứng viên? (Ví dụ: Hiểu memory layout, cơ chế thread-safe, v.v.)
- **Giải thích / Trả lời:** Câu trả lời chuẩn xác, ngắn gọn và trực quan.
- **Sai lầm hay gặp (Điểm trừ):** Những câu trả lời ngô nghê hoặc sai bản chất mà ứng viên thiếu kinh nghiệm hay mắc phải.
- **Điểm cộng (Bonus / How to impress):** Những kiến thức chuyên sâu (JIT, CPU Cache, Big-O, Memory) mà ứng viên có thể nói thêm để gây ấn tượng mạnh với Interviewer.

# 24. Curriculum Completion Criteria

Một chapter chỉ được coi là hoàn thành khi có:

✓ Learning Objective
✓ Prerequisites
✓ Concept
✓ Internal Mechanism
✓ Constructors (nếu có)
✓ Methods (nếu có)
✓ Memory Analysis
✓ Performance Analysis
✓ Best Practices
✓ Common Mistakes
✓ Interview Questions
✓ Exercises
✓ References
✓ Cross References

---

# 24. Next Phase

Sau khi hoàn thành framework:

Bắt đầu sinh:

```
Java-Core-Curriculum

↓

01-Java-Foundation
```

File đầu tiên:

```
README.md
```

Sau đó:

```
450-Java-Ecosystem-Overview.md

451-JDK-JRE-JVM.md

452-Java-Compilation-Process.md

453-Bytecode-Introduction.md
```

---

# 25. Revision History

| Version | Date | Author | Changes |
|----------|------|--------|---------|
|1.0.0|TBD|Project|Initial Draft|
|1.1.0|TBD|Project|Added Generation and Coverage rules|