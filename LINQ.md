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
결과
`60 81 92 97`

[LINQ 메소드 참조](https://learn.microsoft.com/ko-kr/dotnet/csharp/linq/query-a-collection-of-objects#classification-table)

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

## 3. LINQ 병렬처리를 위한 AsParallel() 메소드
[[LINQ 병렬처리 참조]](https://learn.microsoft.com/ko-kr/dotnet/api/system.linq.parallelenumerable?view=net-7.0)

...