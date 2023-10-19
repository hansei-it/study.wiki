## LINQ를 위한 준비
#### 1) 확장 메소드
```C#
static class ExtensionMethod
{
    public static void Print(this int src, string msg)
    {
        Console.WriteLine($"{msg} : {src}");
    }
}
internal class Program
{
    static void Main(string[] args)
    {
        int n = 10;
        n.Print("integer");
    }
}
```
LINQ 관련 메소드는 모두 public static class Enumerable 클래스에 확장메소드로 작성되어 있음.

#### 2) IEnumerable&lt;T&gt; 인터페이스와 class Enumerable 클래스
```c#
public static Enumerable
{
        public staticIEnumerable<TResult> Select<TSource,TResult>(IEnumerable<TSource>, Func<TSource,TResult>)
        {
            ...
        }
        public static double Min(this IEnumerable<double> source)
        {
            ...
        }
}
```
#### 3. 익명 형식(var)과 익명 객체 생성
```C#
   var obj = new { Name = "홍길동", Age = 20 };
   Console.WriteLine(obj);
```
#### 4. Func<> 딜리게이트와 람다식
```c#
    static void Main(string[] args)
    {
        Func<int, int, int> add = (a, b) => a + b;

        Console.WriteLine(add(10,20));
    }
```
## 참조 사이트
1. <a href="https://learn.microsoft.com/ko-kr/dotnet/csharp/linq/">[LINQ 개요]</a>
1. <a href="https://learn.microsoft.com/ko-kr/dotnet/csharp/programming-guide/concepts/linq/standard-query-operators-overview#query-expression-syntax-table">[LINQ 쿼리 식과 LINQ 메소드 비교]</a>
1. <a href="https://learn.microsoft.com/ko-kr/dotnet/csharp/linq/query-a-collection-of-objects">[LINQ to Objects]</a>
1. <a href="https://learn.microsoft.com/ko-kr/dotnet/csharp/linq/query-a-collection-of-objects#classification-table">[LINQ to Objects 메소드 정리]</a>
***
## 0. LINQ 문법의 종류
1. XML 문서: [LINQ to XML](https://learn.microsoft.com/ko-kr/dotnet/standard/linq/linq-xml-overview)
2. ADO.NET Entity Framework: [LINQ to Entities](https://learn.microsoft.com/ko-kr/dotnet/framework/data/adonet/ef/language-reference/linq-to-entities)
3. .NET 컬렉션, 파일, 문자열 등: [LINQ to Objects](https://learn.microsoft.com/ko-kr/dotnet/csharp/programming-guide/concepts/linq/linq-to-objects)
* 이중 LINQ to XML과 LINQ to Entities는 IQueryable<T> 형식을 기반으로 동작
* LINQ to Objects는 **IEnumerable<T> 형식**을 기반으로 동작하므로 ***우리는 이 형식이 중요!***
## 1. LINQ 문법 사용 방법
#### 1. LINQ 쿼리 식
```C#
    // LINQ 대상 데이터 집합
    int[] array = { 97, 92, 81, 60, 25 };

    // 1. LINQ 쿼리 식
    IEnumerable<int> query =
        from n in array
        where n > 50
        orderby n
        select n;

    foreach (var n in query)
        Console.Write(n + " ");
    Console.WriteLine();
```
#### 2. LINQ 메소드
```C#
    // LINQ 대상 데이터 집합
    int[] array = { 97, 92, 81, 60, 25 };

    // 2. LINQ 메소드
    IEnumerable<int> query = array
        .Where(n => n > 50)
        .OrderBy(n => n)
        .Select(n => n);

    foreach (var n in query)
        Console.Write(n + " ");
    Console.WriteLine();
```
결과 `60 81 92 97`

## 2. LINQ 결과와 형식 관계
[[LINQ 결과와 형식 관계 참조]](https://learn.microsoft.com/ko-kr/dotnet/csharp/programming-guide/concepts/linq/type-relationships-in-linq-query-operations)
#### 1) 소스와 같은 결과 형식
```c#
    static void Main(string[] args)
    {
        int[] array = { 97, 92, 81, 60, 25 };

        var query = array
            .Where(n => n > 50)
            .OrderBy(n => n)
            .Select(n => n);

        // 정수 => 정수
        query.ToList().ForEach(n => Console.Write(n + " "));
    }
```
#### 2) 소스와 다른 결과 형식(기본 형식)
```c#
class Student
{
    public string Name { get; set; }
    public int Age { get; set; }
}
class Program
{
    static void Main()
    {
        // 학생 목록 생성
        List<Student> students = new List<Student>
        {
            new Student { Name = "Alice", Age = 20 },
            new Student { Name = "Bob", Age = 22 },
            new Student { Name = "Charlie", Age = 21 },
            new Student { Name = "David", Age = 23 }
        };

        IEnumerable<string> studentNames = students.Select(student => student.Name);

        // Student => string
        Console.WriteLine("학생 이름:");
        foreach (string name in studentNames)
            Console.WriteLine(name);
    }
}
```

결과 `학생 이름:
Alice
Bob
Charlie
David`

#### 3) 소스와 다른 결과 형식(익명 생성 형식)
```c#
class Student
{
    public string Name { get; set; }
    public int Age { get; set; }
}
class Program
{
    static void Main()
    {
        // 학생 목록 생성
        List<Student> students = new List<Student>
        {
            new Student { Name = "Alice", Age = 20 },
            new Student { Name = "Bob", Age = 22 },
            new Student { Name = "Charlie", Age = 21 },
            new Student { Name = "David", Age = 23 }
        };

        var subQuery = students
            .Select((std, index) => new { Key = index, std.Name, std.Age });
            
        // Stduent => {Key, Name, Age} 형태의 익명 객체
        Console.WriteLine("학생 이름:");
        foreach (var item in subQuery)
            Console.WriteLine($"{item}");
    }
}
```
결과:
```
학생 이름:
{ Key = 0, Name = Alice, Age = 20 }
{ Key = 1, Name = Bob, Age = 22 }
{ Key = 2, Name = Charlie, Age = 21 }
{ Key = 3, Name = David, Age = 23 }
```

## 3. LINQ 병렬처리를 위한 AsParallel() 메소드
[[LINQ 병렬처리 참조]](https://learn.microsoft.com/ko-kr/dotnet/api/system.linq.parallelenumerable?view=net-7.0)
```c#
class Program
{
    static void Main()
    {
        // 정수 배열 생성 (예: 1부터 1,000,000까지의 정수)
        int[] numbers = Enumerable.Range(1, 10_000_000).ToArray();              

        // AsParallel을 사용하지 않은 경우
        Console.WriteLine("AsParallel 사용하지 않음");
        Stopwatch sequentialWatch = new Stopwatch();
        sequentialWatch.Start();

        var resultSequential = numbers
            .Select(n => n.ToString())
            .ToArray();

        sequentialWatch.Stop();
        Console.WriteLine($"처리 시간: {sequentialWatch.ElapsedMilliseconds}ms");

        // AsParallel을 사용한 경우
        Console.WriteLine("AsParallel 사용");
        Stopwatch parallelWatch = new Stopwatch();
        parallelWatch.Start();

        var resultParallel = numbers.AsParallel()
            .Select(n => n.ToString())
            .ToArray();

        parallelWatch.Stop();
        Console.WriteLine($"처리 시간: {parallelWatch.ElapsedMilliseconds}ms\n");

        // 결과 비교
        Console.WriteLine($"순차 처리 결과 개수: {resultSequential.Length}");
        Console.WriteLine($"병렬 처리 결과 개수: {resultParallel.Length}");
    }
}
```

결과:
```
AsParallel 사용하지 않음
처리 시간: 2294ms
AsParallel 사용
처리 시간: 984ms

순차 처리 결과 개수: 10000000
병렬 처리 결과 개수: 10000000
```

## 4. 주요 LINQ 메소드 정리
[LINQ 메소드 참조](https://learn.microsoft.com/ko-kr/dotnet/csharp/linq/query-a-collection-of-objects#classification-table)
1. **Filtering(필터링)**: 특정 조건에 따라 요소를 필터링합니다.
   - `Where`: 조건에 맞는 요소만 선택합니다.
      ```csharp
      var result = Enumerable.Range(0, 10).Where(x => x % 2 == 0); // 짝수만 선택
      ```
2. **Sorting(정렬)**: 요소를 특정 기준에 따라 정렬합니다.
   - `OrderBy/OrderByDescending`: 오름차순/내림차순으로 정렬합니다.
      ```csharp
      var result = new[] { "Banana", "Apple", "Cherry" }.OrderBy(fruit => fruit.Length); // 길이로 오름차순 정렬
      ```
3. **Grouping(그룹화)**: 요소를 특정 기준에 따라 그룹화합니다.
   - `GroupBy`: 주어진 키 셀렉터에 의해 결정된 키 값에 따라 시퀀스의 요소를 그룹화합니다.
      ```csharp
      var people = new List<Person> { /* ... */ };
      var result = people.GroupBy(person => person.Age); // 나이로 그룹화 
      ```
4. **Joining(조인)**: 두 시퀀스의 요소를 결합하여 하나의 시퀀스로 만듭니다.
   - `Join`: 두 시퀀스의 일치하는 요소를 결합하여 결과 집합을 생성합니다.
      ```csharp
      var people = new List<Person> { /* ... */ };
      var pets = new List<Pet> { /* ... */ };

      var petOwners = people.Join(pets, person => person.Id, pet => pet.OwnerId,
      (person, pet) => new { OwnerName = person.Name, PetName = pet.Name });
      ```
5. **Set operations (집합 연산)**: 두 시퀀스 사이에서 집합 연산을 수행합니다.
   - `Distinct`: 중복 항목을 제거하여 유일한 값들만 포함하는 새로운 시퀀스를 반환합니다.
      ```csharp
      int[] numbersWithDuplicates= {1,2,3,2,3};
      IEnumerable<int> distinctNumbers=numbersWithDuplicates.Distinct(); //{1,2,3}
      ```
   - `Union`: 두 시퀀스의 합집합을 반환합니다.    
      ```csharp
      int[] numbers1= {1,2,3};
      int[] numbers2= {3,4,5};
      IEnumerable<int> unionOfNumbers=numbers1.Union(numbers2); //{1,2,3,4,5}
      ```
   - `Intersect`: 두 시퀀스의 교집합을 반환합니다.
      ```csharp
      int[] numbers1= {1,2,3};
      int[] numbers2= {3,4,5};
      IEnumerable<int> intersectionOfNumbers = numbers1.Intersect(numbers2); //{3}
      ```
   - `Except`: 첫 번째 시퀀스에서 두 번째 시퀀스의 요소를 제외한 결과를 반환합니다.
      ```csharp
      int[] numbers1 = { 1, 2 , 3 };
      int[] numbersToExclude = { 2 };
      IEnumerable<int> result = numbers.Except(numbersToExclude); // Returns: { 1 , 3 }
      ```
6. **Conversion (변환)**: 한 형식의 요소를 다른 형식으로 변환하거나 시퀀스를 다른 형식의 컬렉션으로 변환합니다.
   - `OfType`: 특정 타입에 해당하는 요소만 선택하여 새로운 시퀀스를 만듭니다.
      ```csharp
      object[] objects = new object[]{ "string", 10 , new DateTime(), 'a', null };
      var stringsOnly = objects.OfType<string>(); // Returns only the string elements in a new sequence
      ```
   - `Cast`: 모든 요소들을 특정 타입으로 변환하는 새로운 시킨스를 만듭니다.
      ```csharp
      ArrayList mixedList=new ArrayList(){"string",10,new DateTime(),'a',null};
      var stringsAndNulls=mixedList.Cast<string>(); 
      ```
7. **Element operations (요소 연산)**: 하나 또는 여러 개의 요소에 대한 연산을 수행합니다.
   - `First/FirstOrDefault/Last/LastOrDefault`: 첫 번째/마지막 요소 또는 기본값을 반환합니다. 조건이 지정되면 조건에 맞는 첫 번째/마지막 요소가 반환됩니다.
      ```csharp
      var firstNumberOverTen = Enumerable.Range(0 ,20).First(x => x >10); //11 
      ```
8. **Aggregation (집계)**: 모든 요소에 대해 집계 연산을 수행하고 단일 값으로 결과를 반환합니다.
   - `Count`: 시퀀스의 요소 개수를 반환합니다.
     ```csharp
     var numberOfElements = Enumerable.Range(0 ,20).Count(); // 20
     ```
   - `Sum`/`Average`/`Min`/`Max`: 시퀀스의 합계/평균/최솟값/최댓값을 계산합니다.
     ```csharp
     var sumOfNumbers = Enumerable.Range(0 ,20).Sum(); // 190
     ```
   - `Aggregate`: 누적 함수를 사용하여 시퀀스의 값을 하나로 줄입니다.
      ```csharp
      var productOfNumbers = Enumerable.Range(1, 5).Aggregate((a, b) => a * b); // 120 (=1*2*3*4*5)
      ```
9. **Generation (생성)**: 특정 패턴이나 조건에 따라 새로운 요소를 생성합니다.
   - `Range`: 지정된 범위 내에서 순차적인 정수 컬렉션을 반환합니다.
      ```csharp
      IEnumerable<int> oneToFive=Enumerable.Range(1,5); //{1,2,3,4,5}
      ```
   - `Repeat`: 지정된 값을 지정된 횟수만큼 반복하여 컬렉션을 생성합니다.
       ```csharp
       IEnumerable<string> helloWorlds=Enumerable.Repeat("Hello World!",3); //{Hello World!, Hello World!, Hello World!}
       ```
