# LINQ를 위한 준비
1. 확장 메소드
1. IEnumerable<T> 인터페이스
1. 익명 객체 생성
1. 람다식
1. 익명 형식(var)
## 참조 사이트
1. <a href="https://learn.microsoft.com/ko-kr/dotnet/csharp/linq/" target="_blank"> [LINQ 개요] </a>
1. <a href="https://learn.microsoft.com/ko-kr/dotnet/csharp/programming-guide/concepts/linq/standard-query-operators-overview#query-expression-syntax-table" target="_blank">[LINQ 쿼리 식과 LINQ 메소드 비교]</a>
1. <a href="https://learn.microsoft.com/ko-kr/dotnet/csharp/linq/query-a-collection-of-objects" target="_blank">[LINQ to Objects]</a>
1. <a href="https://learn.microsoft.com/ko-kr/dotnet/csharp/linq/query-a-collection-of-objects#classification-table" target="_blank">[LINQ to Objects 메소드 정리]</a>

***
## 0. LINQ 문법의 종류
1. XML 문서: [LINQ to XML](https://learn.microsoft.com/ko-kr/dotnet/standard/linq/linq-xml-overview)
2. ADO.NET Entity Framework: [LINQ to Entities](https://learn.microsoft.com/ko-kr/dotnet/framework/data/adonet/ef/language-reference/linq-to-entities)
3. .NET 컬렉션, 파일, 문자열 등: [LINQ to Objects](https://learn.microsoft.com/ko-kr/dotnet/csharp/programming-guide/concepts/linq/linq-to-objects)
* 이중 LINQ to XML과 LINQ to Entities는 IQueryable<T> 형식을 기반으로 동작
* LINQ to Objects는 **IEnumerable<T> 형식**을 기반으로 동작하므로 ***우리는 이 형식이 중요!***
## 1. LINQ 문법 사용 방법
1. LINQ 쿼리 식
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
2. LINQ 메소드
```C#
    // 2. LINQ 메소드
    IEnumerable<int> query = array
        .Where(n => n > 50)
        .OrderBy(n => n)
        .Select(n => n);
```
결과
`60 81 92 97`
