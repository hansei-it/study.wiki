# .Net C# 개발 
자신에게 불편한 규칙도 있겠지만 코드의 가독성과 일관성을 유지하고 협업에 도움이 되도록 아래와 같은 규칙을 따르도록 합니다.<br>
***
**<아래 10개의 코딩 규칙을 공유합니다>**
1. [![](https://img.shields.io/badge/1.-%E2%98%85%E2%98%85%E2%98%85-orange) 클래스와 메서드, 속성](#id1)
2. [![](https://img.shields.io/badge/1.-%E2%98%85%E2%98%85%E2%98%85-orange) 변수와 파라미터](#id2)
3. [![](https://img.shields.io/badge/1.-%E2%98%85%E2%98%85%E2%98%85-orange) 상수](#id3)
4. [![](https://img.shields.io/badge/1.-%E2%98%85%E2%98%85%E2%98%85-orange) 인터페이스](#id4)
5. [![](https://img.shields.io/badge/2.-%E2%98%85%E2%98%85-blue) 문자열](#id5)
6. [![](https://img.shields.io/badge/2.-%E2%98%85%E2%98%85-blue)LINQ](#id6)
7. [![](https://img.shields.io/badge/2.-%E2%98%85%E2%98%85-blue)클래스멤버순서](#id7)
8. [![](https://img.shields.io/badge/3.-%E2%98%85-green) 주석](#id8)
9. [![](https://img.shields.io/badge/3.-%E2%98%85-green) 제어문(if, for, while 등)](#id9)
10. [![](https://img.shields.io/badge/3.-%E2%98%85-green) 메소드 파라미터](#id10)
***

### 1. ![](https://img.shields.io/badge/1.-%E2%98%85%E2%98%85%E2%98%85-orange) 클래스와 메서드, 속성<a id="id1"/>
* 파스칼 표기법(PascalCase)을 사용합니다.

```c#
🔲 *poor code*
public class button
{
    public event EventHandler click;
    public string Title_Name { get; set; }
    public void onClick()
    {
        click?.Invoke(this, EventArgs.Empty);
    }
}
```
```c#
✅ *good code* 
public class Button
{
    public event EventHandler Click;
    public string TitleName { get; set; }
    public void OnClick()
    {
        Click?.Invoke(this, EventArgs.Empty);
    }
}
```
### 2. ![](https://img.shields.io/badge/1.-%E2%98%85%E2%98%85%E2%98%85-orange) 변수와 파라미터<a id="id2"/>
* 카멜 표기법(camelCase)을 사용합니다.
```c#
🔲 *poor code*
public class Calculator
{
    private int _firstField;
    private int m_secondField;
    public int AddNumbers(int _fName, int secondNumber)
    {
        int result = firstNumber + secondNumber;
        return result;
    }
}
```
```c#
✅ *good code* 
public class Calculator
{
    private int firstField;
    private int secondField;
    public int AddNumbers(int firstNumber, int secondNumber)
    {
        int result = firstNumber + secondNumber;
        return result;
    }
}
```
### 3. ![](https://img.shields.io/badge/1.-%E2%98%85%E2%98%85%E2%98%85-orange) 상수<a id="id3"/>
* 대문자 스네이크 표기법(UPPER_CASE_SNAKE)을 사용합니다.
```c#
🔲 *poor code*
public class Constants
{
    public const int max_number_of_students = 30;
    public const string DefaultTeacherName = "John Smith";
    public const double pi = 3.14159;
}
```
```c#
✅ *good code* 
public class Constants
{
    public const int MAX_NUMBER_OF_STUDENTS = 30;
    public const string DEFAULT_TEACHER_NAME = "John Smith";
    public const double PI = 3.14159;
}
```
### 4. ![](https://img.shields.io/badge/1.-%E2%98%85%E2%98%85%E2%98%85-orange) 인터페이스<a id="id4"/>
* 인터페이스는 I문자로 시작합니다.
```c#
🔲 *poor code*
public interface ShapeInterface
{
    double CalculateArea();
    double CalculatePerimeter();
}

public class Circle : ShapeInterface
{
    public double Radius { get; set; }

    public double CalculateArea()
    {
        return Math.PI * Radius * Radius;
    }

    public double CalculatePerimeter()
    {
        return 2 * Math.PI * Radius;
    }
}
```
```c#
✅ *good code* 
public interface IShape
{
    double CalculateArea();
    double CalculatePerimeter();
}
public class Circle : IShape
{
    public double Radius { get; set; }
    public double CalculateArea()
    {
        return Math.PI * Radius * Radius;
    }
    public double CalculatePerimeter()
    {
        return 2 * Math.PI * Radius;
    }
}
```
### 5. ![](https://img.shields.io/badge/2.-%E2%98%85%E2%98%85-blue) 문자열<a id="id5"/>
* 문자열 연결에 + 대신 string.Format() 또는 문자열 보간법($"{variable}")을 사용합니다.
```c#
🔲 *poor code*
string str1 = "Hello";
string str2 = " World";
string result = str1 + str2; // "Hello World"
string result = string.Concat(str1, str2); // "Hello World"
```
```c#
✅ *good code* 
string str1 = "Hello";
string str2 = " World";
string result = string.Format("{0}{1}", str1, str2); // "Hello World"
string result = $"{str1}{str2}"; // "Hello World"
```
### 6. ![](https://img.shields.io/badge/2.-%E2%98%85%E2%98%85-blue)LINQ<a id="id6"/>
* 되도록 LINQ 메소드나 LINQ 쿼리를 사용하여 데이터를 처리합니다.
```c#
🔲 *poor code*
public class Program
{
    public static void Main()
    {
        string[] fruits = { "apple", "banana", "orange", "grape" };

        var filteredAndSorted = FilterAndSortStrings(fruits, 'g');

        Console.WriteLine("검색 결과:");
        foreach (string item in filteredAndSorted)
        {
            Console.WriteLine(item);
        }
    }

    public static string[] FilterAndSortStrings(string[] array, char searchChar)
    {
        string[] filteredStrings = new string[array.Length];
        int count = 0;

        foreach (string item in array)
        {
            if (item.Contains(searchChar))
            {
                filteredStrings[count] = item.ToUpper();
                count++;
            }
        }

        Array.Resize(ref filteredStrings, count);
        Array.Sort(filteredStrings);

        return filteredStrings;
    }
}
```
```c#
✅ *good code* 
public class Program
{
    public static void Main()
    {
        string[] fruits = { "apple", "banana", "orange", "grape" };

        var filteredAndSorted = fruits
            .Where(item => item.Contains('g'))
            .Select(item => item.ToUpper())
            .OrderBy(item => item);

        Console.WriteLine("검색 결과:");
        foreach (string item in filteredAndSorted)
        {
            Console.WriteLine(item);
        }
    }
}
```
### 7. ![](https://img.shields.io/badge/2.-%E2%98%85%E2%98%85-blue)클래스멤버순서<a id="id7"/>
* 클래스의 멤버들을 일정한 순서로 정렬하여 읽기 쉽게 유지합니다. 
  * 1.상수
  * 2.필드
  * 3.속성
  * 4.생성자
  * 5.public 메서드
  * 6.protected, private 메서드
  * 7.중첩된 클래스
```c#
public class Student
{
    // 1. 상수
    public const int MAX_SUBJECTS = 5;
    // 2. 필드
    private string name;
    private int studentId;
    private double[] subjectGrades;
    // 3. 속성
    public string Name
    {
        get { return name; }
        set { name = value; }
    }
    public int StudentId
    {
        get { return studentId; }
        set { studentId = value; }
    }
    // 4. 생성자
    public Student(string name, int studentId)
    {
        Name = name;
        StudentId = studentId;
        subjectGrades = new double[MAX_SUBJECTS];
    }
    // 5. public 메서드
    public void AddSubjectGrade(int subjectIndex, double grade)
    {
        if (subjectIndex >= 0 && subjectIndex < MaxSubjects)
        {
            subjectGrades[subjectIndex] = grade;
        }
        else
        {
            throw new ArgumentOutOfRangeException(nameof(subjectIndex), "Subject index must be between 0 and MaxSubjects-1.");
        }
    }
    public double CalculateAverageGrade()
    {
        double totalGrade = 0;
        int subjectCount = 0;

        foreach (double grade in subjectGrades)
        {
            if (grade > 0)
            {
                totalGrade += grade;
                subjectCount++;
            }
        }

        return subjectCount > 0 ? totalGrade / subjectCount : 0;
    }
    // 6. private 메서드
    private void DisplayStudentInfo()
    {
        Console.WriteLine($"Name: {Name}, Student ID: {StudentId}");
        Console.WriteLine("Subject Grades:");
        for (int i = 0; i < MAX_SUBJECTS ; i++)
        {
            Console.WriteLine($"Subject {i + 1}: {subjectGrades[i]}");
        }
    }
    // 7. 중첩된 클래스
    private class Subject
    {
        public string SubjectName { get; set; }
        public double Grade { get; set; }
    }
}
```
### 8. ![](https://img.shields.io/badge/3.-%E2%98%85-green) 주석<a id="id8"/>
* 꼭 필요한 곳에만 설명이 아닌 짧고 핵심적인 의도를 기록합니다.
  * 복잡한 도메인로직, 핵심 알고리즘, 주의할 코드, 중요한 의도와 목적이 나타나도록.
```C#
using System;
// ImagePrprocessing이 복잡한 핵심 알고리즘이라는 전제로...
public class ImagePreprocessing
{
    // 이미지를 흑백으로 변환하는 메서드
    public static void ConvertToGrayscale(byte[,] image)
    {
        // 1. 이미지 크기 계산
        int height = image.GetLength(0);
        int width = image.GetLength(1);

        // 2. 각 픽셀을 순회하면서 흑백으로 변환
        for (int y = 0; y < height; y++)
        {
            for (int x = 0; x < width; x++)
            {
                // 3. 각 픽셀의 RGB 값 얻기
                byte red = image[y, x];
                byte green = image[y, x];
                byte blue = image[y, x];

                // 4. RGB 값을 사용하여 흑백으로 변환
                byte grayscale = (byte)(0.3 * red + 0.59 * green + 0.11 * blue);

                // 5. 흑백 값으로 픽셀 대체
                image[y, x] = grayscale;
            }
        }
    }
}

public class Program
{
    public static void Main()
    {
        // 예제 이미지 데이터 (3x3 이미지)
        byte[,] image = new byte[,]
        {
            { 100, 200, 50 },
            { 75, 120, 220 },
            { 180, 40, 90 }
        };

        Console.WriteLine("원본 이미지:");
        PrintImage(image);

        ImagePreprocessing.ConvertToGrayscale(image);

        Console.WriteLine("흑백으로 변환된 이미지:");
        PrintImage(image);
    }

    // 이미지 출력을 위한 보조 메서드
    public static void PrintImage(byte[,] image)
    {
        int height = image.GetLength(0);
        int width = image.GetLength(1);

        for (int y = 0; y < height; y++)
        {
            for (int x = 0; x < width; x++)
            {
                Console.Write(image[y, x] + "\t");
            }
            Console.WriteLine();
        }
        Console.WriteLine();
    }
}
```
### 9. ![](https://img.shields.io/badge/3.-%E2%98%85-green) 제어문(if, for, while 등)<a id="id9"/>
* 중첩 제어문을 지양하고 한 줄짜리 제어문은 들여 쓰기를 명확하게 합니다.
```c#
🔲 *poor code*
public class ImageProcessingBad
{
    public static void Main()
    {
        int width = 8;
        int height = 6;
        int[,] image = new int[height, width]
        {
            { 10, 20, 30, 40, 50, 60, 70, 80 },
            { 90, 100, 110, 120, 130, 140, 150, 160 },
            { 170, 180, 190, 200, 210, 220, 230, 240 },
            { 250, 30, 40, 50, 60, 70, 80, 90 },
            { 100, 110, 120, 130, 140, 150, 160, 170 },
            { 180, 190, 200, 210, 220, 230, 240, 250 }
        };

        Console.WriteLine("Original Image:");
        PrintImage(image);

        int[,] blurredImage = new int[height, width];

        // 이미지를 흐리게 처리하는 알고리즘
        for (int y = 0; y < height; y++)
        {
            for (int x = 0; x < width; x++)
            {
                int total = 0;
                int count = 0;

                for (int yy = y - 1; yy <= y + 1; yy++)
                {
                    for (int xx = x - 1; xx <= x + 1; xx++)
                    {
                        if (yy >= 0 && yy < height && xx >= 0 && xx < width)
                        {
                            total += image[yy, xx];
                            count++;
                        }
                    }
                }

                blurredImage[y, x] = total / count;
            }
        }

        Console.WriteLine("Blurred Image:");
        PrintImage(blurredImage);
    }

    // 이미지 출력을 위한 보조 메서드
    public static void PrintImage(int[,] image)
    {
        int height = image.GetLength(0);
        int width = image.GetLength(1);

        for (int y = 0; y < height; y++)
        {
            for (int x = 0; x < width; x++)
            {
                Console.Write(image[y, x] + " ");
            }
            Console.WriteLine();
        }
        Console.WriteLine();
    }
}
```
```c#
✅ *good code* 
public class ImageProcessingGood
{
    public static void Main()
    {
        int width = 8;
        int height = 6;
        int[,] image = new int[height, width]
        {
            { 10, 20, 30, 40, 50, 60, 70, 80 },
            { 90, 100, 110, 120, 130, 140, 150, 160 },
            { 170, 180, 190, 200, 210, 220, 230, 240 },
            { 250, 30, 40, 50, 60, 70, 80, 90 },
            { 100, 110, 120, 130, 140, 150, 160, 170 },
            { 180, 190, 200, 210, 220, 230, 240, 250 }
        };

        Console.WriteLine("Original Image:");
        PrintImage(image);

        int[,] blurredImage = ApplyBlurEffect(image, 3);

        Console.WriteLine("Blurred Image:");
        PrintImage(blurredImage);
    }

    // 이미지를 흐리게 처리하는 알고리즘
    public static int[,] ApplyBlurEffect(int[,] image, int blurSize)
    {
        int height = image.GetLength(0);
        int width = image.GetLength(1);
        int[,] blurredImage = new int[height, width];

        for (int y = 0; y < height; y++)
        {
            for (int x = 0; x < width; x++)
            {
                blurredImage[y, x] = CalculateBlurPixel(image, x, y, blurSize, width, height);
            }
        }

        return blurredImage;
    }

    // 특정 픽셀의 흐림 효과 계산을 위한 함수
    public static int CalculateBlurPixel(int[,] image, int x, int y, int blurSize, int width, int height)
    {
        int total = 0;
        int count = 0;

        // 흐림 효과를 적용할 주변 픽셀들을 탐색
        for (int yy = Math.Max(y - blurSize / 2, 0); yy <= Math.Min(y + blurSize / 2, height - 1); yy++)
        {
            for (int xx = Math.Max(x - blurSize / 2, 0); xx <= Math.Min(x + blurSize / 2, width - 1); xx++)
            {
                total += image[yy, xx];
                count++;
            }
        }

        return total / count;
    }

    // 이미지 출력을 위한 보조 메서드
    public static void PrintImage(int[,] image)
    {
        int height = image.GetLength(0);
        int width = image.GetLength(1);

        for (int y = 0; y < height; y++)
        {
            for (int x = 0; x < width; x++)
            {
                Console.Write(image[y, x] + " ");
            }
            Console.WriteLine();
        }
        Console.WriteLine();
    }
}
```
### 10. ![](https://img.shields.io/badge/3.-%E2%98%85-green) 메소드 파라미터<a id="id10"/>
* 생성자와 메소드로 전달할 인수가 많다면 입력 모델 객체가 필요한지 확인하여 간소화합니다.
```c#
🔲 *poor code*
public class WebController
{
    private string apiUrl;
    private string apiKey;
    private string username;
    private string password;

    public WebController(string apiUrl, string apiKey, string username, string password)
    {
        this.apiUrl = apiUrl;
        this.apiKey = apiKey;
        this.username = username;
        this.password = password;
    }

    // 웹 컨트롤러의 기능들...
}

public class Program
{
    public static void Main()
    {
        // 복잡한 입력 매개변수로 웹 컨트롤러를 생성
        string apiUrl = "https://api.example.com";
        string apiKey = "your-api-key";
        string username = "user123";
        string password = "pass456";

        WebController webController = new WebController(apiUrl, apiKey, username, password);

        // 웹 컨트롤러의 기능을 사용
        // ...
    }
}
```
```c#
✅ *good code* 
public class Credentials
{
    public string Username { get; set; }
    public string Password { get; set; }
}

public class ApiConfiguration
{
    public string ApiUrl { get; set; }
    public string ApiKey { get; set; }
    public int Timeout { get; set; }
}

public class WebController
{
    private ApiConfiguration apiConfiguration;
    private Credentials credentials;

    public WebController(ApiConfiguration apiConfiguration, Credentials credentials)
    {
        this.apiConfiguration = apiConfiguration;
        this.credentials = credentials;
    }

    public void MakeRequest()
    {
        // 여기서 웹 API 호출을 수행하고 apiConfiguration.ApiUrl, apiConfiguration.ApiKey, credentials.Username, credentials.Password 등을 사용한다고 가정
        Console.WriteLine("API Request made to: " + apiConfiguration.ApiUrl);
        Console.WriteLine("API Key: " + apiConfiguration.ApiKey);
        Console.WriteLine("Username: " + credentials.Username);
        Console.WriteLine("Password: " + credentials.Password);
        // 웹 API 호출 수행하는 코드 ...
    }

    // 웹 컨트롤러의 다른 기능들...
}

public class Program
{
    public static void Main()
    {
        // 입력 모델을 사용하여 웹 컨트롤러를 생성
        ApiConfiguration apiConfig = new ApiConfiguration
        {
            ApiUrl = "https://api.example.com",
            ApiKey = "your-api-key",
            Timeout = 30
        };
        Credentials credentials = new Credentials
        {
            Username = "user123",
            Password = "pass456"
        };

        WebController webController = new WebController(apiConfig, credentials);
        // 웹 컨트롤러의 기능을 사용
        webController.MakeRequest();
        // 웹 컨트롤러의 다른 기능들 사용...
    }
}
```