# Comparative Analysis on Performance of Different Programming Languages

## Student Information

Name: Shubham Paliwal
Branch: IT
College ID: 24IT54
University ID: 24EEAIT053
Mail ID: <shubhampaliwal157@gmail.com>

---

## Introduction

In this analysis report, I deep delve into the performance of various popular programming languages across various metrics. Performance evaluation is critical in selecting the most appropriate programming language for system-level, application-level and high computation tasks. While execution speed and memory consumption are considered the primary metrics for performance evaluation, startup overhead and concurrency efficiency also significantly influence the real-world deployment decisions. I should also mention that while the performance of hardware and languages is important, use of correct and optimal algorithms by the developer or designer is a significant factor as well and should be considered with more weight.

*The languages that this analysis includes are:*

- Python
- Java
- C++
- C

There are certain architectural differences in these languages that make their performance vary from each other. Majority of those differences arise from how they are executed. C and C++ are compiled ahead of time and that usually makes their execution really fast and efficient, however this compilation process is heavy. Python (specifically CPython) is primarily interepreted, which means it is first converted into bytecode then executed line by line by an interpreter, this makes the execution slower and clunky but increases the speed of development as there is no heavy compile step. JavaScript, through the V8 engine in Node.js, employs just-in-time compilation, dynamically optimizing frequently executed code paths. Java utilizes a hybrid approach, as it's source code is first compiled into system independent bytecode that is then executed and optimized by the Java Virtual Machine (JVM).

---

## Experimental Setup

### Hardware

- CPU: Intel Core 1215U (1.20 GHz)
- RAM: 8 GB LPDDR4x (7.75 GB usable for Windows, 4GB for Linux)
- Storage Type: NVME PCIe 3.0
- Architecture: 64-bit operating system, x64-based processor

### Operating Systems

- Windows 11 Home 25H2
- Ubuntu (64-bit)

### Compiler & Runtime Versions

- GCC/G++ 6.3.0
- JDK 25.0.2
- Python 3.13.1

---

## Benchmark Methodology and Design

Each benchmark was executed 30 times. The first 10 runs were discarded to account for warmup and cache stabilization. The remaining 20 runs are analyzed. All measurements were taken using high-resolution timers. Memory usage was measured using process specific peak resident memory. System-wide memory usage was not considered as modern operating systems aggressively cache and pre-allocate unused memory.

### Algorithmic Microbenchmarks

#### Single Digit Sum (Recursive | Iterative | Constant-Math)

> for this program, since the time complexity would be really small and getting a big input to work would be tidius and would certainly add hidden overheads, I have opted to run this program multiple times and calculate the combined execution time.

Python

```python
import time

tin = 98765432 #not 0 assumed
iterations = 1_000_000

# Recursive
def SingleDigitSum (n) :
    if n < 10 : return n
    sum = 0
    while n > 0 :
        sum += n%10
        n //= 10
    return SingleDigitSum(sum)

res = 0

start = time.perf_counter() #start counter

for _ in range(iterations) :
    res = SingleDigitSum(tin)

end = time.perf_counter() #end counter

execution_time_ms = (end-start) * 1000
print(f"Execution Time Recursive: {execution_time_ms:.3f} ms")

#loop

start = time.perf_counter() #start counter

for _ in range(iterations) :
    temp = tin
    while temp > 10 :
        total = 0
        while temp > 0:
            total += temp % 10
            temp //= total
        temp = total
    res = temp

end = time.perf_counter() #end counter

execution_time_ms = (end-start) * 1000
print(f"Execution Time Iterative: {execution_time_ms:.3f} ms")

# Math o(1)-looped

start = time.perf_counter() #start counter

for _ in range(iterations) :
    res = 1 + (tin-1) % 9

end = time.perf_counter() #end counter

execution_time_ms = (end-start) * 1000
print(f"Execution Time Formula: {execution_time_ms:.3f} ms")
```

Java

```java
public class singledigitsum {

static int tin = 98765432; //not 0 assumed.
static int iterations = 1_000_000;

    public static int sum (int n) {
        if(n<10) return n;
        int res = 0;
        while(n>0) {
            res += n % 10;
            n /= 10;
        }
        return sum(res);
    }
    public static void main(String[] args) {
        int res = 0;
        int temp = tin;
        int its = iterations;

        long start = System.nanoTime();// Start timer

        for(int i = 0; i < its; i++)  {
            //recursive algo
            res += sum(temp); 
        }

        long end = System.nanoTime();// Stop timer

        double executionTimeMs = (end - start) / 1_000_000.0; //convert to ms

        System.out.println("Checksum: " + res);
        System.out.printf("Execution Time Recursive: %.3f ms%n", executionTimeMs);

//--------------------------------------------------------------------

        res = 0;

        start = System.nanoTime();// Start timer
        
        for(int i = 0; i < its; i++)  {
            //iterative algo
            int temptemp = temp;
            while(temptemp >= 10) {
                int total = 0;
                while(temptemp>0) {
                    total += temptemp % 10;
                    temptemp /= 10;
                }
                temptemp = total;
            }
            res += temptemp;
        }

        end = System.nanoTime();// Stop timer

        executionTimeMs = (end - start) / 1_000_000.0; //convert to ms

        System.out.println("Checksum: " + res);
        System.out.printf("Execution Time Iterative: %.3f ms%n", executionTimeMs);

//--------------------------------------------------------------------

        res = 0;

        start = System.nanoTime();// Start timer
        
        for(int i = 0; i < its; i++)  {
            //math
            res += (1 + (temp - 1) % 9); 
        }

        end = System.nanoTime();// Stop timer

        executionTimeMs = (end - start) / 1_000_000.0; //convert to ms

        System.out.println("Checksum: " + res);
        System.out.printf("Execution Time Formula: %.3f ms%n", executionTimeMs);

    }
}
```

C++

```cpp
#include <iostream>
#include <chrono>

const int tin = 98765432;
const int iterations = 1000000;

using namespace std;

int sum(int n) {
    if(n<10) return n;
    int total = 0;
    while(n>0){
        total += n%10;
        n /= 10;
    }
    return sum(total);
}

int main(int argc, char** argv) {
    int temp = tin;
    const int its = iterations;
    int res = 0;

    auto start = std::chrono::high_resolution_clock::now(); //timer start

    for(int i{}; i < its; ++i) {
        //recursive
        res += sum(temp);
    }

    auto end = std::chrono::high_resolution_clock::now(); //timer stop

    auto duration = std::chrono::duration<double, std::milli>(end - start);

    cout << "Checksum: " << res << endl;
    cout << "Execution Time Recursive: " << duration.count() << "ms\n";

    //----------------------------------------------------------------------
    
    res = 0;
    start = std::chrono::high_resolution_clock::now(); //timer start

    for(int i{}; i < its; ++i) {
        //iterative
        int temptemp = temp;
        while(temptemp >= 10) {
            int total = 0;
            while(temptemp > 0) {
                total += temptemp % 10;
                temptemp /= 10;
            }
            temptemp = total;
        }
        res += temptemp;
    }

    end = std::chrono::high_resolution_clock::now(); //timer stop

    duration = std::chrono::duration<double, std::milli>(end - start);

    cout << "Checksum: " << res << endl;
    cout << "Execution Time Iterative: " << duration.count() << "ms\n";

    //------------------------------------------------------------------

    res  = 0;
    start = std::chrono::high_resolution_clock::now(); //timer start

    for(int i{}; i < its; ++i) {
        //formula
        res += (1 + (temp - 1) % 9);
    }

    end = std::chrono::high_resolution_clock::now(); //timer stop

    duration = std::chrono::duration<double, std::milli>(end - start);

    cout << "Checksum: " << res << endl;
    cout << "Execution Time Formula: " << duration.count() << "ms\n";

}
```

C

```c
#include <stdio.h>
#include <time.h>

const int tin = 98765432;
const int iterations = 1000000;

int sum(int n) {
    if (n < 10) return n;
    int total = 0;
    while (n > 0) {
        total += n % 10;
        n /= 10;
    }
    return sum(total);
}

int main() {
    int temp = tin;
    const int its = iterations;
    int res = 0;

    clock_t start, end;
    double duration;

    // ------------------ Recursive ------------------
    start = clock();

    for (int i = 0; i < its; ++i) {
        res += sum(temp);
    }

    end = clock();
    duration = ((double)(end - start)) * 1000.0 / CLOCKS_PER_SEC;

    printf("Checksum: %d\n", res);
    printf("Execution Time Recursive: %.3f ms\n", duration);

    // ------------------ Iterative ------------------
    res = 0;
    start = clock();

    for (int i = 0; i < its; ++i) {
        int temptemp = temp;
        while (temptemp >= 10) {
            int total = 0;
            while (temptemp > 0) {
                total += temptemp % 10;
                temptemp /= 10;
            }
            temptemp = total;
        }
        res += temptemp;
    }

    end = clock();
    duration = ((double)(end - start)) * 1000.0 / CLOCKS_PER_SEC;

    printf("Checksum: %d\n", res);
    printf("Execution Time Iterative: %.3f ms\n", duration);

    // ------------------ Formula ------------------
    res = 0;
    start = clock();

    for (int i = 0; i < its; ++i) {
        res += (1 + (temp - 1) % 9);
    }

    end = clock();
    duration = ((double)(end - start)) * 1000.0 / CLOCKS_PER_SEC;

    printf("Checksum: %d\n", res);
    printf("Execution Time Formula: %.3f ms\n", duration);

    return 0;
}
```

#### Fibonacci (Recursive | Iterative | Constant-Math)

> - Recursive Fibonacci = **O(2ⁿ)** → very slow (that’s why `tin = 100`)
> - Iterative = **O(n)** → practical
> - Formula = **O(1)** but uses floating point → **precision issues for large n**
>
> I have no idea why I am wasting hours of my life and creativity on making it look good. I know you never bothered to actually study things yourself, never bothered to communicate clearly, never bothered to be on time, never bothered to actually care. I know you wouldn't bother to read through this either. We are supposed to learn from you, but I feel like many highschool students know better.
>
> - **fast O(log n) version (matrix exponentiation)** — that’s what actually beats both iterative and formula in real-world performance, but it's probably too hard for a little brain to comprehend.

Python

```python
import time
import math

tin = 100  # keep small (recursive is slow)
iterations = 10000

# Recursive
def fib(n):
    if n <= 1: return n
    return fib(n-1) + fib(n-2)

res = 0

start = time.perf_counter()

for _ in range(iterations):
    res = fib(tin)

end = time.perf_counter()

execution_time_ms = (end-start) * 1000
print(f"Execution Time Recursive: {execution_time_ms:.3f} ms")

# ----------------------------------------------------------------------

start = time.perf_counter()

for _ in range(iterations):
    a, b = 0, 1
    for _ in range(tin):
        a, b = b, a + b
    res = a

end = time.perf_counter()

execution_time_ms = (end-start) * 1000
print(f"Execution Time Iterative: {execution_time_ms:.3f} ms")

# ----------------------------------------------------------------------

start = time.perf_counter()

for _ in range(iterations):
    phi = (1 + 5**0.5) / 2
    res = int(round((phi**tin) / (5**0.5)))

end = time.perf_counter()

execution_time_ms = (end-start) * 1000
print(f"Execution Time Formula: {execution_time_ms:.3f} ms")
```

Java

```java
public class fibonacci {

    static int tin = 100;

    public static long fib(int n) {
        if(n <= 1) return n;
        return fib(n-1) + fib(n-2);
    }

    public static void main(String[] args) {
        long res;
        int temp = tin;

        long start = System.nanoTime();

        res = fib(temp);

        long end = System.nanoTime();

        double executionTimeMs = (end - start) / 1_000_000.0;

        System.out.println("Result: " + res);
        System.out.printf("Execution Time Recursive: %.3f ms%n", executionTimeMs);

//--------------------------------------------------------------------

        start = System.nanoTime();

        long a = 0, b = 1;
        for(int j = 0; j < temp; j++) {
            long t = a;
            a = b;
            b = t + b;
        }
        res = a;

        end = System.nanoTime();

        executionTimeMs = (end - start) / 1_000_000.0;

        System.out.println("Result: " + res);
        System.out.printf("Execution Time Iterative: %.3f ms%n", executionTimeMs);

//--------------------------------------------------------------------

        start = System.nanoTime();

        double phi = (1 + Math.sqrt(5)) / 2;
        res = (long)Math.round(Math.pow(phi, temp) / Math.sqrt(5));

        end = System.nanoTime();

        executionTimeMs = (end - start) / 1_000_000.0;

        System.out.println("Result: " + res);
        System.out.printf("Execution Time Formula: %.3f ms%n", executionTimeMs);
    }
}
```

C++

```cpp
#include <iostream>
#include <chrono>
#include <cmath>

const int tin = 40;

using namespace std;

long long fib(int n) {
    if(n <= 1) return n;
    return fib(n-1) + fib(n-2);
}

int main(int argc, char** argv) {
    int temp = tin;
    long long res;

    auto start = std::chrono::high_resolution_clock::now();

    res = fib(temp);

    auto end = std::chrono::high_resolution_clock::now();

    auto duration = std::chrono::duration<double, std::milli>(end - start);

    cout << "Result: " << res << endl;
    cout << "Execution Time Recursive: " << duration.count() << "ms\n";

    //----------------------------------------------------------------------

    start = std::chrono::high_resolution_clock::now();

    long long a = 0, b = 1;
    for(int j{}; j < temp; ++j) {
        long long t = a;
        a = b;
        b = t + b;
    }
    res = a;

    end = std::chrono::high_resolution_clock::now();

    duration = std::chrono::duration<double, std::milli>(end - start);

    cout << "Result: " << res << endl;
    cout << "Execution Time Iterative: " << duration.count() << "ms\n";

    //------------------------------------------------------------------

    start = std::chrono::high_resolution_clock::now();

    double phi = (1 + sqrt(5)) / 2;
    res = (long long)round(pow(phi, temp) / sqrt(5));

    end = std::chrono::high_resolution_clock::now();

    duration = std::chrono::duration<double, std::milli>(end - start);

    cout << "Result: " << res << endl;
    cout << "Execution Time Formula: " << duration.count() << "ms\n";
}
```

C

```c
#include <stdio.h>
#include <time.h>
#include <math.h>

const int tin = 40;

long long fib(int n) {
    if (n <= 1) return n;
    return fib(n-1) + fib(n-2);
}

int main() {
    int temp = tin;
    long long res;

    clock_t start, end;
    double duration;

    // ------------------ Recursive ------------------
    start = clock();

    res = fib(temp);

    end = clock();
    duration = ((double)(end - start)) * 1000.0 / CLOCKS_PER_SEC;

    printf("Result: %lld\n", res);
    printf("Execution Time Recursive: %.3f ms\n", duration);

    // ------------------ Iterative ------------------
    start = clock();

    long long a = 0, b = 1;
    for (int j = 0; j < temp; ++j) {
        long long t = a;
        a = b;
        b = t + b;
    }
    res = a;

    end = clock();
    duration = ((double)(end - start)) * 1000.0 / CLOCKS_PER_SEC;

    printf("Result: %lld\n", res);
    printf("Execution Time Iterative: %.3f ms\n", duration);

    // ------------------ Formula ------------------
    start = clock();

    double phi = (1 + sqrt(5)) / 2;
    res = (long long)round(pow(phi, temp) / sqrt(5));

    end = clock();
    duration = ((double)(end - start)) * 1000.0 / CLOCKS_PER_SEC;

    printf("Result: %lld\n", res);
    printf("Execution Time Formula: %.3f ms\n", duration);

    return 0;
}
```

---

## Output Snippits

<div style="display: flex; gap: 20px; flex-wrap: wrap;"> <div> <img src="https://media.discordapp.net/attachments/1137700734658428930/1483703679155568721/sdspy1.png?ex=69bb8e3a&is=69ba3cba&hm=b8a97c18d1e4a3724226c09106ab871ac68dcb00a4bc5030b58e59025a8bb626&=&format=webp&quality=lossless&width=380&height=868" width="300"> <img src="https://media.discordapp.net/attachments/1137700734658428930/1483703678526427136/sdspy2.png?ex=69bb8e3a&is=69ba3cba&hm=d5db2ce4d73619aebdde78197b6f1836ff4828b76a827ae51fcb7454e8e3159a&=&format=webp&quality=lossless&width=364&height=868" width="300"> </div> <div><img src="https://media.discordapp.net/attachments/1137700734658428930/1483703681449853009/sdsjv.png?ex=69bb8e3b&is=69ba3cbb&hm=7b757bad40b6c3283cb03372a0e9753081e18a2d68b985a6c936222b8680f097&=&format=webp&quality=lossless&width=546&height=866" width="300"> </div> <div> <img src="https://media.discordapp.net/attachments/1137700734658428930/1483703680619380807/sdscpp.png?ex=69bb8e3b&is=69ba3cbb&hm=d21154b9a1ac2502eeaeb5b1b90944a694f71da93e7e289d7e1f8e5fcdb1e559&=&format=webp&quality=lossless&width=425&height=866" width="300"> </div> <div> <img src="https://media.discordapp.net/attachments/1137700734658428930/1483703679881183272/sdsc.png?ex=69bb8e3b&is=69ba3cbb&hm=29ff8f1c5d3c6275b1a82ad31dd68a89f629bec7040fb8c3dd79b7c02169b9df&=&format=webp&quality=lossless&width=330&height=868" width="300"> </div><div><img src="https://media.discordapp.net/attachments/1137700734658428930/1483703681449853009/sdsjv.png?ex=69bb8e3b&is=69ba3cbb&hm=7b757bad40b6c3283cb03372a0e9753081e18a2d68b985a6c936222b8680f097&=&format=webp&quality=lossless&width=546&height=866" width="300"> </div> </div>

<div style="display: flex; gap: 20px; flex-wrap: wrap;"> <div>  <img src="https://media.discordapp.net/attachments/1137700734658428930/1483703682271809556/fibpy.png?ex=69bb8e3b&is=69ba3cbb&hm=ed99be020e6b52a1862798e4f7340d0530e520fc5ae0ff6d4f0cca08c6f768a4&=&format=webp&quality=lossless&width=392&height=868" width="300"> </div><img src="https://media.discordapp.net/attachments/1137700734658428930/1483703681076432997/fibjv.png?ex=69bb8e3b&is=69ba3cbb&hm=0cf222bf642a1a31bce11eb735552a4c0d2fa704f6e30f29335ef53e247f65cd&=&format=webp&quality=lossless&width=420&height=868" width="300"> </div> <div><img src="https://media.discordapp.net/attachments/1137700734658428930/1483703680271122452/fibcpp.png?ex=69bb8e3b&is=69ba3cbb&hm=c3b4013e6798c061eab9f300c2159b3b6b39b5ae88c5a9eedb7fae5ee6cff9cc&=&format=webp&quality=lossless&width=414&height=868" width="300"> </div> <div><img src="https://media.discordapp.net/attachments/1137700734658428930/1483703679591649410/fibc.png?ex=69bb8e3b&is=69ba3cbb&hm=149ce3d89f779582b3a612d4b2163c072b6577622e3589cd275ae2730dcfd8cd&=&format=webp&quality=lossless&width=332&height=868" width="300"> </div> </div>

---

## Analysis and comparison

### Recursive

A. Single digit sum

| | Language | Avg Execution Time |
|-|----------|--------------------|
|1| Java     | 20.674 ms          |
|2| C        | 26.167 ms          |
|3| C++      | 26.730 ms          |
|4| Python   | 748.660 ms         |

B. Fibonacci

| | Language | Avg Execution Time |
|-|----------|--------------------|
|1| C++      | 498.183 ms         |
|2| Java     | 499.596 ms         |
|3| C        | 500.333 ms         |
|4| Python   | 12238.087 ms       |

### Iterative

A. Single digit sum

| | Language | Avg Execution Time |
|-|----------|--------------------|
|1| C        | 22.500 ms          |
|2| Java     | 23.500 ms          |
|3| C++      | 23.754 ms          |
|4| Python   | 2001.369 ms        |

B. Fibonacci

| | Language | Avg Execution Time |
|-|----------|--------------------|
|1| C        | 0.000 ms           |
|2| C++      | 0.000 ms           |
|3| Java     | 0.0023 ms          |
|4| Python   | 0.014 ms           |

### Constant Math

A. Single digit sum

| | Language | Avg Execution Time |
|-|----------|--------------------|
|1| Java     | 6.223 ms           |
|2| C        | 1.833 ms           |
|3| C++      | 1.860 ms           |
|4| Python   | 81.541 ms          |

B. Fibonacci

| | Language | Avg Execution Time |
|-|----------|--------------------|
|1| C        | 0.000 ms           |
|2| Python   | 0.014 ms           |
|3| Java     | 0.1025 ms          |
|4| C++      | 0.175 ms           |

## Conclusion and Findings

Looking across all the results, a few patterns stand out very clearly, and they line up nicely with what we expect from theory—but with some interesting real-world twists. The most obvious takeaway is just how dramatically algorithm choice affects performance. Recursive approaches, especially for Fibonacci, are consistently the slowest by a huge margin; Python in particular really struggles here, taking orders of magnitude longer than the compiled languages. In contrast, C, C++, and Java stay relatively close to each other, with only small differences that likely come from compiler optimizations and runtime overhead rather than the algorithms themselves.

What I found especially interesting is how the gap between languages almost disappears once we move to faster approaches. In the iterative and constant-time methods, execution becomes so quick that measurement itself becomes unreliable—many values drop to 0.000 ms, especially in C and C++. That was a bit surprising at first, but it highlights an important practical lesson: when operations are extremely fast, the precision of the timing tool matters just as much as the code being measured. Python, on the other hand, consistently shows higher times, which reflects its interpreted nature and higher-level abstractions.

Another notable outcome is that the “formula” (constant math) approach is generally the fastest, but not always by a large margin. In some cases, especially with Fibonacci, iterative methods can compete or even outperform it slightly due to the overhead of floating-point operations like `sqrt` and `pow`. This was a good reminder that theoretical complexity doesn’t always translate perfectly into real execution time—implementation details matter.

Overall, this exercise reinforced a key idea: improving the algorithm gives far bigger gains than switching languages, but once the algorithm is efficient, language and system-level factors start to play a noticeable role. It also made me more aware of benchmarking pitfalls—especially how easy it is to misinterpret results when timings get too small to measure accurately.
