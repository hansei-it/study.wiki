# LINQ를 위한 준비
1. 확장 메소드
1. IEnumerable<T> 인터페이스
1. 익명 객체 생성
1. 람다식
1. 익명 형식(var)
## 참조 사이트
1. [LINQ 개요](https://learn.microsoft.com/ko-kr/dotnet/csharp/linq/)
1. [LINQ 쿼리 식과 LINQ 메소드 비교](https://learn.microsoft.com/ko-kr/dotnet/csharp/programming-guide/concepts/linq/standard-query-operators-overview#query-expression-syntax-table)
1. [LINQ to Objects](https://learn.microsoft.com/ko-kr/dotnet/csharp/linq/query-a-collection-of-objects)
1. [LINQ to Objects 메소드 정리](https://learn.microsoft.com/ko-kr/dotnet/csharp/linq/query-a-collection-of-objects#classification-table)

***
## 0. LINQ 문법의 종류
1. XML 문서: [LINQ to XML](https://learn.microsoft.com/ko-kr/dotnet/standard/linq/linq-xml-overview)
2. ADO.NET Entity Framework: [LINQ to Entities](https://learn.microsoft.com/ko-kr/dotnet/framework/data/adonet/ef/language-reference/linq-to-entities)
3. .NET 컬렉션, 파일, 문자열 등: [LINQ to Objects](https://learn.microsoft.com/ko-kr/dotnet/csharp/programming-guide/concepts/linq/linq-to-objects)
* 이중 LINQ to XML과 LINQ to Entities는 IQueryable<T> 형식을 기반으로 동작
* LINQ to Objects는 **IEnumerable<T> 형식**을 기반으로 동작하므로 ***우리는 이 형식이 중요!***
## 1. LINQ 문법 사용 방법
1. LINQ 쿼리 식
1. LINQ 메소드

