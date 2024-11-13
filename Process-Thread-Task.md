## 0. 운영체제(OS) / 물리 메모리 / 가상 메모리 / 프로세스 가상 메모리 주소 공간
- **가상 메모리 주소 공간** : 하나의 프로세스가 독립적으로 가지는 사용 가능한 최대 메모리 주소 공간.(32bit 프로세스:4GB, 64bit 프로세스: 16EB)
- **물리 메모리** : OS에서 사용하는 실제 물리 메모리로 RAM  + 디스크의 가상 메모리.
- **가상 메모리** : OS가 할당한 디스크 장치의 메모리로 주 메모리 RAM의 부족을 해결하기 위해 OS에 의해 RAM처럼 사용 가능한 메모리. OS의 Pasing System으로 실제 사용하는 메모리는 Unpasing되어 RAM으로 당장 사용하지 않는 메모리는 Pasing되어 가상 메모리로 Page 단위로 이동. 
- **Commit 영역** : 프로세스의 가상 메모리 주소 공간과 물리 메모리가 모두 할당된 메모리 영역.
- **Reserve 영역** : 프로세스의 가상 메모리 주소 공간은 할당되었으나 물리 메모리 공간은 할당되지 않은 메모리 영역.
- **Free 영역** : 프로세스의 가상 메모리 주소 공간이 할당되지 않은 영역.
- **Pasing System** : RAM과 가상 메모리 사이에 Pasing/Unpasing을 담당하는 OS의 체계.
- **Pasing 메모리** : 가상 메모리에 Paging되어 있는 메모리.

![1](https://github.com/user-attachments/assets/423a3430-b421-44be-b498-ff2a036af8a0)


## 1. 프로세스와 쓰레드
- **Process** : **실행중인 프로그램**, 독립적인 메모리 주소 공간, 쓰레드, 시스템 리소스를 가짐
- **Thread** : **독립적인 실행 경로**, 프로세스 내의 실제 명령을 실행하는 객체, 자체 스택과 레지스터 셋을 가짐
- **Main Thread** : 메인 쓰레드는 Primary Thread라고도 하고 프로그램 시작 시 최초로 생성되어 Main()함수를 실행하는 쓰레드로 메인 쓰레드는 프로그램 시작과 함께 자동으로 생성되지만 나머지 쓰레드는 프로그램 실행 시에 생성 함수를 호출하여 직접 생성합니다. 

![2](https://github.com/user-attachments/assets/1d079185-6996-450a-9fb7-64185e42b2ab)

<br><br>
- 프로세스는 Main Thread(Primary Thread)와 또 다른 쓰레드를 포함하며 각 쓰레드는 자신이 가리키는 함수를 실행하고 그 함수가 종료하면 쓰레드도 종료됩니다.
- 쓰레드는 **독립적이 Stack 메모리**를 가지며 **Heap 메모리를 공유**합니다.
![3](https://github.com/user-attachments/assets/a10aec78-15b8-4689-9cd9-27023888afca)

## 2. 쓰레드의 상태 변화
- 쓰레드는 크게 **Running state(실행 상태)**, **Ready state(대기 상태)**, **Blocking state(블록 상태-슬립 상태)** 인 3가지 상태를 가집니다.
- 쓰레드가 실행되면 '대기 상태'에 있다가 OS의 스케줄러가 실행할 쓰레드를 선택하면 '실행 상태'가 되며 '실행 상태'에 있던 쓰레드는 실행 시간이 만료되면 다시 '대기 상태'에 놓입니다. 또 '실행 상태'에 있는 쓰레드에 대기 함수류~가 호출되면 블록 상태에 놓이며 대기 함수류의 기능이 완료되면 '대기 상태'로 변환됩니다.
- 만약, 컴퓨터의 프로세서가 쿼드 코어(ALU가 4개)라면 실제 동작하는 '실행 상태'의 쓰레드는 최대 4개입니다. 

![4](https://github.com/user-attachments/assets/6042065d-c9e5-44f9-92d6-a7b90ca1b58d)

<br>

## 3. Stack 메모리와 Heap 메모리
- 쓰레드 사용에서 중요한 메모리가 Stack과 Heap 메모리인데 Stack 메모리는 **쓰레드가 소유** 하여 쓰레드간에 독립적이며 Heap 메모리는 **프로세스가 소유** 하여 쓰레드 간에 공유됩니다.

```c#
using System;
class Program
{
    struct Points
    {
        public int X { get; set; }
        public int Y { get; set; }
        public Points(int x = 0, int y = 0)
        {
            X = x;
            Y = y;
        }
        public override string ToString()
        {
            return $"({X},{Y})";
        }
    }
    class Pointc
    {
        public int X { get; set; }
        public int Y { get; set; }
        public Pointc(int x=0, int y=0)
        {
            X = x;
            Y = y;
        }
        public override string ToString()
        {
            return $"({X},{Y})";
        }
    }
    static void Main()
    {
        int n1 = 10;
        int n2 = n1;

        Points ps1 = new Points(1, 2);
        Points ps2 = ps1;

        Pointc pc1 = new Pointc(1, 2);
        Pointc pc2 = pc1;

        n2 = 50;
        ps2.X = 5;
        pc2.X = 5;
        Console.WriteLine($"{n1} : {n2}");
        Console.WriteLine($"{ps1} : {ps2}");
        Console.WriteLine($"{pc1} : {pc2}");
    }
    //10 : 50
    //(1,2) : (5,2)
    //(5,2) : (5,2)
}
```
![5](https://github.com/user-attachments/assets/4111cf7a-6f12-4d3b-8936-693763fa6a8e)

- int 형식과 struct 형식은 값 형식(value type)이므로 값 객체이며 변수가 객체 자체로 **Stack 메모리** 에 자리 잡고 변수끼리의 대입은 **값 복사** 가 됩니다. 
- class 형식은 참조 형식(reference type)이므로 변수는 참조를 Stack 메모리에 저장하고 객체는 **Heap 메모리** 에 저장합니다. 변수끼리의 대입은 **참조 복사** 가 됩니다.
- 해서 객체의 복사를 구현(**ICloneable 인터페이스 구현**)할 때 주의해서 구현해야 합니다.
  (다음 [[System.Object 메소드]] 참고)
 
![6](https://github.com/user-attachments/assets/9adb8185-fbb4-47e5-85db-5358fcd1c7d8)

- .Net의 형식은 크게 **'값 형식'과 '참조 형식'** 으로 구분되며 주의해서 사용하지 않으면 '버그'로 연결됩니다. 

## 4. 블록킹와 넌블록킹 함수, 동기와 비동기 작업
- 블록킹 함수 (Blocking Function): 함수가 호출되고 완료될 때까지 리턴되지 않고 제어가 반환되지 않음. 오랜 작업을 실행하는 함수라면 함수 호출측은 함수가 완료할 때까지 다른 기능을 수행하지 못하고 함수 완료까지 블록킹.
- 넌블록킹 함수 (Non-blocking Function): 함수가 호출된 후 바로 리터되어 제어가 반환됨. 함수 호출측은 함수의 기능이 완료하지 않더라도 다른 기능(작업)을 비동기적으로 수행할 수 있음.

- 동기 (Synchronous): 작업이 순차적으로 실행되어 작업들 겹쳐서 동시간에 실행되지 않음.
- 비동기 (Asynchronous): 작업이 동시에 병렬로 실행되어 겹쳐서 실행될 수 있음.
 
![7](https://github.com/user-attachments/assets/ca7dacf0-f19b-4b4b-a459-c43020bee3ac)
![7-2](https://github.com/user-attachments/assets/7653ee04-cff9-4dc6-8366-c62b20ed8d82)



```c#
using System;
using System.Threading;
using System.Threading.Tasks;

namespace SyncAsyncApp
{
    internal class Program
    {
        static void JobSync()
        {
            for(int i = 1; i <= 5; i++)
            {
                Console.WriteLine($"Sync : {i}");
                Thread.Sleep(500);
            }
            Console.WriteLine();
        }
        static async void JobAsync()
        {
            for (int i = 1; i <= 5; i++)
            {
                Console.WriteLine($"Async : {i}");
                await Task.Delay(500);
            }
            Console.WriteLine();
        }
        static void Main(string[] args)
        {
            JobSync();
            JobSync();
            Console.WriteLine();
            JobAsync();
            JobAsync();

            Console.ReadLine();
        }
    }
    //Sync : 1
    //Sync : 2
    //Sync : 3
    //Sync : 4
    //Sync : 5

    //Sync : 1
    //Sync : 2
    //Sync : 3
    //Sync : 4
    //Sync : 5

    //Async : 1
    //Async : 1
    //Async : 2
    //Async : 2
    //Async : 3
    //Async : 3
    //Async : 4
    //Async : 4
    //Async : 5
    //Async : 5
}
```


## 5. 쓰레드 생성과 이해
- **1. 메인 쓰레드 ID와 이름 설정 및 출력하기**
```c#
using System;
using System.Threading;

namespace SimpeThreadApp
{
    internal class Program
    {
        static void PrintThreadInfo()
        {
            Console.WriteLine($"ID:[{Thread.CurrentThread.ManagedThreadId}], Name:{Thread.CurrentThread.Name}");
            Console.WriteLine("======================+");
        }
        static void Main(string[] args)
        {
            Thread mainThread = Thread.CurrentThread;
            mainThread.Name = "MainThread";

            PrintThreadInfo();
        }
    }
    //ID:[1], Name:MainThread
    //======================+
}
```

- **2. 메인 쓰레드에서 메소드 호출**
```c#
using System;
using System.Threading;
namespace SimpeThreadApp
{
    class SimpleThread
    {
        public void PrintInteger()
        {
            for (int i = 1; i <= 10; i++)
            {
                Console.WriteLine($"ID[{Thread.CurrentThread.ManagedThreadId}] : {i}");
                Thread.Sleep(500);
            }
        }
    }
    internal class Program
    {
        static void PrintThreadInfo()
        {
            Console.WriteLine($"ID:[{Thread.CurrentThread.ManagedThreadId}], Name:{Thread.CurrentThread.Name}");
            Console.WriteLine("======================+");
        }
        static void Main(string[] args)
        {
            Thread mainThread = Thread.CurrentThread;
            mainThread.Name = "MainThread";

            var simThread = new SimpleThread();
            simThread.PrintInteger();
        }
    }
    //ID[1] : 1
    //ID[1] : 2
    //ID[1] : 3
    //ID[1] : 4
    //ID[1] : 5
    //ID[1] : 6
    //ID[1] : 7
    //ID[1] : 8
    //ID[1] : 9
    //ID[1] : 10
}
```

- **3. 서브 쓰레드에서 메소드 호출**
- 일반적으로 메인 쓰레드의 ID는 1이고 그 외 쓰레드는 다른 ID번호를 갖는다.
 
```c#
using System;
using System.Threading;
namespace SimpeThreadApp
{
    class SimpleWorker
    {
        public void PrintInteger()
        {
            for (int i = 1; i <= 10; i++)
            {
                Console.WriteLine($"ID[{Thread.CurrentThread.ManagedThreadId}] : {i}");
                Thread.Sleep(500);
            }
        }
    }
    internal class Program
    {
        static void PrintThreadInfo()
        {
            Console.WriteLine($"ID:[{Thread.CurrentThread.ManagedThreadId}], Name:{Thread.CurrentThread.Name}");
            Console.WriteLine("======================+");
        }
        static void Main(string[] args)
        {
            Thread mainThread = Thread.CurrentThread;
            mainThread.Name = "MainThread";

            var simWorker = new SimpleWorker();
            var t1 = new Thread(simWorker.PrintInteger);
            var t2 = new Thread(simWorker.PrintInteger);
            t1.Start();
            t2.Start();
            Console.WriteLine("Main() 함수 끝!");
        }
    }
    //ID[4] : 1
    //ID[3] : 1
    //Main() 함수 끝!
    //ID[4] : 2
    //ID[3] : 2
    //ID[3] : 3
    //ID[4] : 3
    //ID[3] : 4
    //ID[4] : 4
    //ID[3] : 5
    //ID[4] : 5
    //ID[3] : 6
    //ID[4] : 6
    //ID[3] : 7
    //ID[4] : 7
    //ID[3] : 8
    //ID[4] : 8
    //ID[3] : 9
    //ID[4] : 9
    //ID[3] : 10
    //ID[4] : 10
}
```

- 쓰레드는 독립적인 실행경로를 가지므로 자신의 실행하는 메소드를 독립적으로 실행하며 여러 쓰레드가 동작한다면 **쓰레드가 실행하는 메소드는 동시에 실행되어 비동기 작업이 됩니다.**

![8](https://github.com/user-attachments/assets/bc752d58-8110-4b66-880e-5a9de4852c90)

- **4. Foreground 쓰레드와 Background 쓰레드**
- 쓰레드를 실행하면 기본이 포어그라운드 쓰레드이며 IsBackground 속성을 통해 백그라운드 쓰레드로 전환할 수 있음.
- 프로세스는 포어그라운드 쓰레드가 단 하나라도 남아 있으면 종료되지 않지만 포어그라운드 쓰레드가 모두 종료하면 프로세스도 자동 종료함.

```c#
using System;
using System.Threading;
namespace SimpeThreadApp
{
    class SimpleWorker
    {
        public void PrintInteger()
        {
            for (int i = 1; i <= 10; i++)
            {
                Console.WriteLine($"ID[{Thread.CurrentThread.ManagedThreadId}] : {i}");
                Thread.Sleep(500);
            }
        }
    }
    internal class Program
    {
        static void PrintThreadInfo()
        {
            Console.WriteLine($"ID:[{Thread.CurrentThread.ManagedThreadId}], Name:{Thread.CurrentThread.Name}");
            Console.WriteLine("======================+");
        }
        static void Main(string[] args)
        {
            Thread mainThread = Thread.CurrentThread;
            mainThread.Name = "MainThread";

            var simWorker = new SimpleWorker();
            var t1 = new Thread(simWorker.PrintInteger);
            var t2 = new Thread(simWorker.PrintInteger);
            t1.IsBackground = true; // 포어그라운드 쓰레드에서 백그라운드 쓰레드로 전환
            t2.IsBackground = true; // 포어그라운드 쓰레드에서 백그라운드 쓰레드로 전환
            t1.Start();
            t2.Start();
            Console.WriteLine("프로그램 종료하려면 엔터~:");
            Console.ReadLine();
            Console.WriteLine("Main() 함수 끝!");
        }
    }
}
```
![9](https://github.com/user-attachments/assets/94293433-9854-4d7f-81c0-64e366380bf6)

## 5. Stack 변수와 Heap 변수

- **1. 2개의 쓰레드로 Stack 변수 2,000,000번 카운트**
- Stack 변수는 각각의 쓰레드가 독립적으로 소유하는 메모리에서 관리됩니다. 
```c#
using System;
using System.Threading;
namespace SimpeThreadApp
{
    class SimpleWorker
    {
        public void PrintInteger()
        {
            int count = 0;
            for (int i = 1; i <= 1_000_000; ++i)
            {
                ++count;
            }
            Console.WriteLine($"result: {count}");
        }
    }
    internal class Program
    {
        static void PrintThreadInfo()
        {
            Console.WriteLine($"ID:[{Thread.CurrentThread.ManagedThreadId}], Name:{Thread.CurrentThread.Name}");
            Console.WriteLine("======================+");
        }
        static void Main(string[] args)
        {
            Thread mainThread = Thread.CurrentThread;
            mainThread.Name = "MainThread";

            var simWorker = new SimpleWorker();
            var t1 = new Thread(simWorker.PrintInteger);
            var t2 = new Thread(simWorker.PrintInteger);
            t1.Start();
            t2.Start();
            Console.WriteLine("Main() 함수 끝!");
        }
    }
    //Main() 함수 끝!
    //result: 1000000
    //result: 1000000
}
```

- **2. 2개의 쓰레드로 Heap 변수 2,000,000번 카운트** (쓰레드 공유 변수)
- Heap 변수는 쓰레드가 공유하는 프로세스 메모리에서 관리됩니다.
- 이때, 중요한 개념이 **원자적(atomic) 연산** 입니다. 
  - **원자적(atomic) 연산** 이란 소프트웨어 공학에서 다른 쓰레드나 프로세스에 개입 없이 실행되는 연산의 단위를 의미합니다.
  - **원자적(atomic) 연산** 이란 컴퓨터구조에서 프로세스의 ALU가 실행하는 최소 단위의 명령으로 마이크로 연산을 의미합니다.

![10](https://github.com/user-attachments/assets/52274f31-1393-4425-b880-2717ca924f0d)

```c#
using System;
using System.Threading;
namespace SimpeThreadApp
{
    class SimpleWorker
    {
        int count = 0;

        public void PrintInteger()
        {
            for (int i = 1; i <= 1_000_000; ++i)
            {
                ++count;
            }
            Console.WriteLine($"result: {count}");
        }
    }
    internal class Program
    {
        static void PrintThreadInfo()
        {
            Console.WriteLine($"ID:[{Thread.CurrentThread.ManagedThreadId}], Name:{Thread.CurrentThread.Name}");
            Console.WriteLine("======================+");
        }
        static void Main(string[] args)
        {
            Thread mainThread = Thread.CurrentThread;
            mainThread.Name = "MainThread";

            var simWorker = new SimpleWorker();
            var t1 = new Thread(simWorker.PrintInteger);
            var t2 = new Thread(simWorker.PrintInteger);
            t1.Start();
            t2.Start();
            Console.WriteLine("Main() 함수 끝!");
        }
    }
    //Main() 함수 끝!
    //result: 305997
    //result: 1057852
}
```

- **3. 2개의 쓰레드로 Stack 변수 2,000,000번 카운트** (쓰레드 공유 변수: 원자적 연산-동기화 사용)
- Heap 변수는 쓰레드가 공유하는 프로세스 메모리에서 관리됩니다.(원자적 연산을 위한 동기화를 위해 동기화 메터니즘을 사용해야 합니다.)
```c#
using System;
using System.Threading;
namespace SimpeThreadApp
{
    class SimpleWorker
    {
        int count = 0;

        public void PrintInteger()
        {
            for (int i = 1; i <= 1_000_000; ++i)
            {
                lock (this)
                {
                    ++count;
                }
            }
            Console.WriteLine($"result: {count}");
        }
    }
    internal class Program
    {
        static void PrintThreadInfo()
        {
            Console.WriteLine($"ID:[{Thread.CurrentThread.ManagedThreadId}], Name:{Thread.CurrentThread.Name}");
            Console.WriteLine("======================+");
        }
        static void Main(string[] args)
        {
            Thread mainThread = Thread.CurrentThread;
            mainThread.Name = "MainThread";

            var simWorker = new SimpleWorker();
            var t1 = new Thread(simWorker.PrintInteger);
            var t2 = new Thread(simWorker.PrintInteger);
            t1.Start();
            t2.Start();
            Console.WriteLine("Main() 함수 끝!");
        }
    }
    //Main() 함수 끝!
    //result: 1700576
    //result: 2000000
}
```

![11](https://github.com/user-attachments/assets/03f259aa-2d43-4744-8bb9-7e4312525154)

<br>

## 6. Task를 생성하는 방법과 특징
- **1. Task 객체 생성 후 Start() 메소드 호출(권장하지 않음)**
- 특징 : ThreadPool을 사용함. (TaskCreationOptions.LongRunning을 사용하여 쓰레드 개수를 늘릴 수 있음)

- **2. Task.Factory.StartNew() 정적 메소드를 이용하는 방법**
- 특징 : ThreadPool을 사용함. 여러가지 옵션을 지정할 수 있음.

- **3. Task.Run() 정적 메소드를 이용하는 방법**
- 특징 : ThreadPool을 사용함. Task.Factory.StartNew()의 단순화 형태.

- **4. async/await 키워드를 사용한 비동기 메소드**
- 특징 : Task.Run()의 단순화 형태. 비동기 메소드 호출이나 생성에 사용.

- **5. Parallel을 사용한 병렬 처리**
- 특징 : 병렬 처리를 위해 여러 개의 Task를 실행시키기 위한 방법으로 Task.Run()을 이용한 다중 작업에 사용.(ThreadPool사용)

- **1. Task 객체 생성 후 Start() 메소드 호출(권장하지 않음)**
```c#
Task myTask = new Task(() => DoWork());
myTask.Start();
```

- **2. Task.Factory.StartNew() 정적 메소드를 이용하는 방법**
- .Net Framework 4.0에서 제공
```c#
Task.Factory.StartNew(() => CpuBoundWork(), CancellationToken.None, TaskCreationOptions.LongRunning, TaskScheduler.Default);
```

- **3. Task.Run() 정적 메소드를 이용하는 방법**
- .Net Framework 4.5에서 제공(신버전)
```c#
Task.Run(() => DoWork());
```

- **4. async/await 키워드를 사용한 비동기 메소드**
```c#
async Task DoWork()
{
    await DoWorkAsync();
}
```

- **5. Parallel을 사용한 병렬 처리**
```c#
    static void Main()
    {
        int[] numbers = Enumerable.Range(1, 1000).ToArray();
        Parallel.ForEach(numbers, number => ProcessData(number));
    }
    static void ProcessData(int number)
    {
        Console.WriteLine($"Processing {number} on thread {Task.CurrentId}");
    }
```

## 7. async/await 비동기 함수
- **async 함수는 항상 await 키워드와 짝** 을 이루어야 합니다.
- async/await 함수의 반환 타입
  - 1. async void : 비동기 함수를 만들고 호출자에서 제어할 수 없음.(권장하지 않음)
  - 2. async Task : 반환 값 없는 비동기 함수를 만들고 호출자에게 제어권을 넘김.
  - 3. async Task&lt;T&gt; : 반환 값을 갖는 비동기 함수를 만들고 호출자에게 제워권을 넘김.

- 1. **async void 비동기 함수**
  - await Task.Delay(1000)로 비동기 작업을 시뮬레이션하고 있습니다..
  - aysnc 함수의 호출은 호출측 쓰레드가 하지만 await로 제어권이 호출측(ID:1)으로 넘어가고 비동기 작업(await 문장)은 다른 쓰레드가 실행합니다.
  - Task가 백그라운드 쓰레드로 동작하므로 Console.ReadLine()이 없으면 프로세스가 종료됩니다.
  ```c#
    class Program
    {
        static async void AsyncVoidExample()
        {
            Console.WriteLine($"비동기 작업 시작 : {Thread.CurrentThread.ManagedThreadId}");
            await Task.Delay(1000); //가상의 비동기 작업을 흉내
            Console.WriteLine($"비동기 작업 완료 : {Thread.CurrentThread.ManagedThreadId}");
        }

        static async Task Main()
        {
            AsyncVoidExample();
            Console.WriteLine($"메인 함수 계속 실행... : {Thread.CurrentThread.ManagedThreadId}");
            Console.ReadLine();
            // 비동기 void 함수는 호출자에게 제어권이 없으므로 권장하지 않음.
        }
    }
    //비동기 작업 시작 : 1
    //메인 함수 계속 실행... : 1
    //비동기 작업 완료 : 4
  ```

- 2. **async Task 비동기 함수**
  - async Task 함수는 비동기 작업 시작 후 Task 객체를 반환하므로 호출측에서 제어권을 받아 제어가 가능합니다.
  - 결과는 대기 후 재실행 쓰레드는 스케줄러의 쓰레드 할당이 **비결정적** 이므로 비동기 작업을 수행한 쓰레드가 Main() 함수 코드를 실행하는 쓰레드로 랜덤?! 할당되었습니다.

  ```c#
    class Program
    {
        static async Task AsyncTaskExample()
        {
            Console.WriteLine($"비동기 작업 시작 : {Thread.CurrentThread.ManagedThreadId}");
            await Task.Delay(1000); //가상의 비동기 작업을 흉내
            Console.WriteLine($"비동기 작업 완료 : {Thread.CurrentThread.ManagedThreadId}");
        }

        static async Task Main()
        {
            await AsyncTaskExample(); //비동기 함수는 Task 객체를 반환하므로 Task 객체를 이용하여 제어 가능.
            Console.WriteLine($"메인 함수 계속 실행... : {Thread.CurrentThread.ManagedThreadId}");
        }
    }
    //비동기 작업 시작 : 1
    //비동기 작업 완료 : 4
    //메인 함수 계속 실행... : 4
  ```
코드
  ```c#
            await AsyncTaskExample();
  ```
는 Task 객체를 반환하므로
  ```c#
            Task t = AsyncTaskExample(); 
            t.Wait();
  ```
와 같습니다.
아래는 동일한 실행 결과입니다.
  ```c#
    class Program
    {
        static async Task AsyncTaskExample()
        {
            Console.WriteLine($"비동기 작업 시작 : {Thread.CurrentThread.ManagedThreadId}");
            await Task.Delay(1000); //가상의 비동기 작업을 흉내
            Console.WriteLine($"비동기 작업 완료 : {Thread.CurrentThread.ManagedThreadId}");
        }

        static async Task Main()
        {
            //await AsyncTaskExample();
            Task t = AsyncTaskExample(); 
            t.Wait();
            Console.WriteLine($"메인 함수 계속 실행... : {Thread.CurrentThread.ManagedThreadId}");
        }
    }
    //비동기 작업 시작 : 1
    //비동기 작업 완료 : 4
    //메인 함수 계속 실행... : 4
  ```

- 3. **async Task&lt;T&gt; 비동기 함수**
  - 비동기 함수는 비동기 작업 완료 후 정수 값 100을 반환합니다.

  ```c#
    class Program
    {
        static async Task<int> AsyncTaskWidthResultExample()
        {
            Console.WriteLine($"비동기 작업 시작 : {Thread.CurrentThread.ManagedThreadId}");
            await Task.Delay(1000); //가상의 비동기 작업을 흉내
            Console.WriteLine($"비동기 작업 완료 : {Thread.CurrentThread.ManagedThreadId}");
            return 100;
        }

        static async Task Main()
        {
            int result = await AsyncTaskWidthResultExample();
            Console.WriteLine($"결과:{result}, 메인 함수 계속 실행... : {Thread.CurrentThread.ManagedThreadId}");
        }
    }
    //비동기 작업 시작 : 1
    //비동기 작업 완료 : 4
    //결과:100, 메인 함수 계속 실행... : 4
  ```

코드
  ```c#
            int result = await AsyncTaskWidthResultExample();
  ```
는 Task 객체를 반환하므로
  ```c#
            Task<int> t = AsyncTaskWidthResultExample();
            t.Wait();
            int result = t.Result;
  ```
와 같습니다.
아래는 동일한 실행 결과와 대기 후 재실행은 스케줄러에 의해 결정되므로 쓰레드 ID는 다른 ID가 출력되었습니다.
  ```c#
    class Program
    {
        static async Task<int> AsyncTaskWidthResultExample()
        {
            Console.WriteLine($"비동기 작업 시작 : {Thread.CurrentThread.ManagedThreadId}");
            await Task.Delay(1000); //가상의 비동기 작업을 흉내
            Console.WriteLine($"비동기 작업 완료 : {Thread.CurrentThread.ManagedThreadId}");
            return 100;
        }

        static async Task Main()
        {
            //int result = await AsyncTaskWidthResultExample();
            Task<int> t = AsyncTaskWidthResultExample();
            t.Wait();
            int result = t.Result;
            Console.WriteLine($"결과:{result}, 메인 함수 계속 실행... : {Thread.CurrentThread.ManagedThreadId}");
        }
    }
    //비동기 작업 시작 : 1
    //비동기 작업 완료 : 4
    //결과:100, 메인 함수 계속 실행... : 1
  ```

## 8. 비동기 함수와 동기화
- 동기화가 필요한 가장 큰 이유 2가지
  - 공유 데이터 보호(데이터 무결성) 혹은 원자적 연산 보장 : 경쟁 조건에 있는 2개 이상의 쓰레드가 하나의 자원을 R/W하고자 할 때 데이터의 불일치(무결성)을 방지할 수 있음.
  - 순서 제어 : 특정 작업이 다른 작업보다 우선하거나 순차적으로 실행되어야 하는 실행 순서를 보장하기 위해.

- **1. 데이터 보호**
  ```c#
    class Program
    {
        static int sharedData = 0;
        static object lockKey = new object();

        static async Task Main()
        {
            //5개의 Task를 각 100000번씩 실행하여 500000번 실행
            await RunTasks();
        }

        static async Task RunTasks()
        {
            var tasks = new Task[5];

            for (int i = 0; i < tasks.Length; i++)
            {
                tasks[i] = Task.Run(() => IncrementSharedData());
            }

            await Task.WhenAll(tasks);

            Console.WriteLine($"최종 공유 데이터 값: {sharedData}");
        }

        static void IncrementSharedData()
        {
            for (int i = 0; i < 100000; i++)
            {
                //lock (lockKey) // 데이터 보호(원자적 연산 보장)
                {
                    sharedData++;
                }
            }
        }
    }
    //최종 공유 데이터 값: 403560 <= lock 없이
    //최종 공유 데이터 값: 500000 <= lock 사용
  ```
- **2. 순서 제어**  
  - 1. 비동기 함수 입력, 연산, 출력의 독립적인 작업을 병렬로 비동기 실행
  ```c#
    class Program
    {
        static async Task Main()
        {
            await RunOperations();
        }

        static async Task RunOperations()
        {
            // 입력, 연산, 출력을 하는 3개의 독립적인 작업
            Task<string> inputTask = InputAsync();
            Task<int> computationTask = CalculateAsync("연산용 임시 데이터");
            Task outputTask = OutputAsync("출력용 임시 데이터");

            // 모든 작업이 완료될 때까지 대기
            await Task.WhenAll(inputTask, computationTask, outputTask);

            Console.WriteLine("\n모든 작업 완료");
        }

        static async Task<string> InputAsync()
        {
            Console.WriteLine("입력을 기다리는 중... : ...");
            // 예시로 1초 동안 대기하며 외부 입력 대신에 가정
            await Task.Delay(1000);
            Console.WriteLine("입력 완료");

            // 입력 데이터 반환
            return "사용자 입력 데이터";
        }

        static async Task<int> CalculateAsync(string data)
        {
            Console.WriteLine($"연산을 수행하는 중... : {data}");
            // 예시로 2초 동안 연산을 수행하며 사용자 입력 데이터를 기반으로 함
            await Task.Delay(2000);
            Console.WriteLine("연산 완료");

            // 연산 결과 반환
            return 100;
        }

        static async Task OutputAsync(string data)
        {
            Console.WriteLine($"출력을 표시하는 중... : {data}");
            // 예시로 1초 동안 대기 - 연산 결과 및 기타 출력을 표시하는 작업
            await Task.Delay(1000);
            Console.WriteLine("출력 완료");
        }
    }
    //입력을 기다리는 중... : ...
    //연산을 수행하는 중... : 연산용 임시 데이터
    //출력을 표시하는 중... : 출력용 임시 데이터
    //출력 완료
    //입력 완료
    //연산 완료

    //모든 작업 완료
  ```

  - 2. 비동기 함수 입력, 연산, 출력의 종속적인 작업을 순차적으로 동기 실행
  ```c#
    class Program
    {
        static async Task Main()
        {
            await RunOperationsSync();
        }

        static async Task RunOperationsSync()
        {
            // 입력, 연산, 출력을 하는 3개의 독립적인 작업을 순차적으로 처리
            string inData = await InputAsync();
            int calData = await CalculateAsync("연산용 임시 데이터");
            await OutputAsync("출력용 임시 데이터");

            Console.WriteLine("\n모든 작업 완료");
        }

        static async Task<string> InputAsync()
        {
            Console.WriteLine("입력을 기다리는 중... : ...");
            // 예시로 1초 동안 대기하며 외부 입력 대신에 가정
            await Task.Delay(1000);
            Console.WriteLine("입력 완료");

            // 입력 데이터 반환
            return "사용자 입력 데이터";
        }

        static async Task<int> CalculateAsync(string data)
        {
            Console.WriteLine($"연산을 수행하는 중... : {data}");
            // 예시로 2초 동안 연산을 수행하며 사용자 입력 데이터를 기반으로 함
            await Task.Delay(2000);
            Console.WriteLine("연산 완료");

            // 연산 결과 반환
            return 100;
        }

        static async Task OutputAsync(string data)
        {
            Console.WriteLine($"출력을 표시하는 중... : {data}");
            // 예시로 1초 동안 대기 - 연산 결과 및 기타 출력을 표시하는 작업
            await Task.Delay(1000);
            Console.WriteLine("출력 완료");
        }
    }
    //입력을 기다리는 중... : ...
    //입력 완료
    //연산을 수행하는 중... : 연산용 임시 데이터
    //연산 완료
    //출력을 표시하는 중... : 출력용 임시 데이터
    //출력 완료

    //모든 작업 완료
  ```
![12](https://github.com/user-attachments/assets/b2a374dc-6d33-4a0c-ab35-baf1442d7128)


## 9. Paralell을 사용한 병렬 처리
- 다량의 데이터를 간단하게 병렬 처리할 수 있는 클래스입니다. 크게 2가지 For()와 ForEach()가 있습니다.
  - **For() 메소드** : 인덱스를 이용하여 병렬 처리.
  - **ForEach() 메소드** : IEnumerable<T> 인터페이스를 이용한 모든 원소를 병렬 처리.

- **Parallel.For() 메소드**
```c#
    class Program
    {
        static void Main()
        {
            int[] numbers = { 1, 2, 3, 4, 5, 6, 7, 8, 9, 10 };

            Console.WriteLine("병렬 처리 전:");
            foreach (var number in numbers)
            {
                Console.Write($"{number} ");
            }
            Console.WriteLine();

            // 배열의 각 요소를 제곱하는 작업을 병렬로 실행
            Parallel.For(0, numbers.Length, i =>
            {
                numbers[i] = numbers[i] * numbers[i];
                Thread.Sleep(2000);
            });

            Console.WriteLine("병렬 처리 후:");
            foreach (var number in numbers)
            {
                Console.Write($"{number} ");
            }
            Console.WriteLine();
        }
    }
    //병렬 처리 전:
    //1 2 3 4 5 6 7 8 9 10
    //병렬 처리 후:
    //1 4 9 16 25 36 49 64 81 100
```

- **Parallel.ForEach() 메소드**
```c#
    class Program
    {
        static void Main()
        {
            int[] numbers = { 1, 2, 3, 4, 5, 6, 7, 8, 9, 10 };

            Console.WriteLine("병렬 처리 전:");
            foreach (var number in numbers)
            {
                Console.Write($"{number} ");
            }
            Console.WriteLine();

            // 배열의 각 요소를 제곱하는 작업을 병렬로 실행
            Parallel.ForEach(numbers, (number, state) =>
            {
                numbers[number - 1] = number * number;
            });

            Console.WriteLine("병렬 처리 후:");
            foreach (var number in numbers)
            {
                Console.Write($"{number} ");
            }
            Console.WriteLine();
        }
    }
    //병렬 처리 전:
    //1 2 3 4 5 6 7 8 9 10
    //병렬 처리 후:
    //1 4 9 16 25 36 49 64 81 100
```
## 10. UI 쓰레드와 워커 쓰레드의 UI 데이터 변경
- 대부분의 UI 프레임워크(Windows, iOS, Android 등)는 UI(Main) 쓰레드만 UI 컨트롤 상태를 변경할 수 있습니다. 
- Windows 플랫폼의 Winforms와 WPF도 UI의 컨트롤 상태 변경은 UI 쓰레드만 가능합니다.
- 이유는 **"UI의 컨트롤은 다중 쓰레드에 안전하지 않게 설계되었습니다."** UI 컨트롤이 쓰레드 안전성을 보장하기 위해 동기화 매커니즘을 사용한다면 너무나 비효율적으로 동작하겠죠?!!

- **1. Winforms에서 UI 컨트롤을 변경하려면 Form 객체의 Invoke() 메소드를 호출합니다.**
  ```c#
    partial class Form1 : Form
    {
        public Form1()
        {
            Button myButton = new Button();
            myButton.Text = "Click me!";
            myButton.Click += async (sender, e) => await HandleButtonClickAsync(this);

            this.Controls.Add(myButton);
        }

        static async Task HandleButtonClickAsync(Form window)
        {
            // 워커 스레드에서 시간이 걸리는 작업 수행
            for (int i = 1; i <= 10; ++i)
            {
                await Task.Delay(1000);
                // UI 스레드에서 안전하게 UI 업데이트
                window.Invoke((MethodInvoker)delegate
                {
                    //UI에 상태값 출력
                    window.Text = $"[{Thread.CurrentThread.ManagedThreadId}]Count : {i}";
                });
            }
        }
    }
  ```
![13](https://github.com/user-attachments/assets/8ae772db-b673-4d1a-8689-7a47aa6eb286)

- **2. WPF에서 UI 컨트롤을 변경하려면 Window 객체 Dispatcher 속성의 Invoke() 메소드를 호출합니다.**
  ```c#
    public partial class MainWindow : Window
    {
        public MainWindow()
        {
            InitializeComponent();
            Button button = new Button();
            button.Content = "Click Me";
            button.Click += async (sender, e) => await HandleButtonClickAsync(this);

            this.Content = button;
        }
        static async Task HandleButtonClickAsync(Window window)
        {
            // 워커 스레드에서 시간이 걸리는 작업 수행
            for (int i = 1; i <= 10; ++i)
            {
                await Task.Delay(1000);
                // UI 스레드로 돌아가서 UI 상태 변경
                window.Dispatcher.Invoke(() =>
                {
                    window.Title = $"[{Thread.CurrentThread.ManagedThreadId}]Count : " + i;
                });
            }
        }
    }
  ```
![14](https://github.com/user-attachments/assets/7737e07d-1f99-4842-9cb4-bc1305886769)


## 11. Task 작업 취소
- Task의 취소는 CancellationToken 객체의 2가지 방법을 사용할 수 있습니다.
  - A. cancellationToken.IsCancellationRequested 사용 : CancellationToken 객체의 Cancel 메소드가 호출되면  속성을 사용하여 특정 문장을 실행하고 작업을 중단합니다.
  - B. cancellationToken.ThrowIfCancellationRequested() 사용 : CancellationToken 객체의 Cancel 메소드가 호출되면 예외를 발생시켜 즉시 종료합니다.

- A. cancellationToken.IsCancellationRequested 사용
```c#
    class Program
    {
        static void Main()
        {
            // CancellationTokenSource를 사용하여 CancellationToken 생성
            CancellationTokenSource cancellationTokenSource = new CancellationTokenSource();
            CancellationToken cancellationToken = cancellationTokenSource.Token;

            // Task.Run을 사용하여 작업을 실행
            Task task = Task.Run(() => DoWork(cancellationToken));

            // 특정 이벤트를 받으면 CancellationToken을 취소하여 Task 종료
            // 이 예제에서는 간단히 Enter 키를 입력하면 Task가 종료되도록 설정
            Console.WriteLine("Task를 취소하려면 엔터~");
            Console.ReadLine();

            cancellationTokenSource.Cancel(); // CancellationToken 취소

            // Task가 완료될 때까지 대기
            task.Wait();

            Console.ReadLine(); // Main thread가 종료되지 않도록 대기
        }

        static void DoWork(CancellationToken cancellationToken)
        {
            while (!cancellationToken.IsCancellationRequested)
            {
                // 작업 수행
                Console.WriteLine("Working...");
                Thread.Sleep(1000); // 간단한 작업 대표로 1초 대기
            }

            Console.WriteLine("속성으로 Task가 종료되었습니다.");
        }
    }   
    //Task를 취소하려면 엔터 ~
    //Working...
    //Working...
    //Working...

    //속성으로 Task가 종료되었습니다.
```

- B. cancellationToken.ThrowIfCancellationRequested() 사용
```c#
    class Program
    {
        static void Main()
        {
            // CancellationTokenSource를 사용하여 CancellationToken 생성
            CancellationTokenSource cancellationTokenSource = new CancellationTokenSource();
            CancellationToken cancellationToken = cancellationTokenSource.Token;

            // Task.Run을 사용하여 작업을 실행
            Task task = Task.Run(() => DoWork(cancellationToken), cancellationToken);

            // 특정 이벤트를 받으면 CancellationToken을 취소하여 Task 종료
            // 이 예제에서는 간단히 Enter 키를 입력하면 Task가 종료되도록 설정
            Console.WriteLine("Task를 취소하려면 엔터~");
            Console.ReadLine();

            cancellationTokenSource.Cancel(); // CancellationToken 취소

            try
            {
                // Task가 완료될 때까지 대기
                task.Wait();
            }
            catch (AggregateException ex)
            {
                if (ex.InnerExceptions.Any(e => e is TaskCanceledException))
                {
                    Console.WriteLine("Throw Cancellation : 예외 발생으로 Task가 종료되었습니다.");
                }
                else
                {
                    throw; // 예외를 다시 던지거나 처리
                }
            }

            Console.ReadLine(); // Main thread가 종료되지 않도록 대기
        }

        static void DoWork(CancellationToken cancellationToken)
        {
            while (!cancellationToken.IsCancellationRequested)
            {
                // 작업 수행
                Console.WriteLine("Working...");
                Thread.Sleep(1000); // 간단한 작업 대표로 1초 대기

                // 특정 이벤트를 확인하거나 외부 조건을 체크하여 Task 종료
                // 여기서는 cancellationToken.ThrowIfCancellationRequested()를 사용
                cancellationToken.ThrowIfCancellationRequested();
            }

            Console.WriteLine("속성으로 Task가 종료되었습니다.");
        }
    }
    //Task를 취소하려면 엔터~
    //Working...
    //Working...
    //Working...

    //Throw Cancellation : 예외 발생으로 Task가 종료되었습니다.
```


...