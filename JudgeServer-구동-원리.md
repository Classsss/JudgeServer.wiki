이 페이지에서 JudgeServer의 구동 원리를 설명한다.

# 기본적인 작동 플로우
1. ClassHub 중앙 서버에서 JudgeServer로 Post로 채점 요청을 보낸다.
2. JudgeServer의 JudgeController에서 Post 요청을 받고, Judge 클래스로 채점을 수행한다.
* JudgeController.cs
```csharp
namespace JudgeServer.Controllers {
    [Route("[controller]")]
    [ApiController]
    public class JudgeController : ControllerBase {
        // POST <JudgeController>
        [HttpPost]
        public async Task<IActionResult> Post([FromBody] JudgeRequest request) {
            Console.WriteLine("채점 시작");
            Console.WriteLine("#문제 Id : " + request.Id);
            Console.WriteLine("#코드 : " + request.Code);

            // 코드를 채점한 결과를 받는다.
            JudgeResult result = await Judge.JudgeCodeAsync(request);

            return Ok(result);
        }
    }
}
```
3. 채점이 종료되면 채점 결과 정보가 담긴 JudgeResult 객체를 Response로 ClassHub 중앙 서버에 보낸다.

# 채점 원리
## 기본 원리
* 코드를 컴파일하고 실행하는 명령을 수행하는 도커 이미지를 각 언어별로 준비한다.
* 채점 요청이 들어오면 채점 요청의 프로그래밍 언어에 맞는 도커 이미지를 컨테이너로 실행하여 독립적인 환경에서 코드를 컴파일 및 실행하고, 그 과정에서 산출된 결과를 가지고 채점을 수행한다.

## 도커 컨테이너에서 실행할 이미지 준비
### 도커 파일
각 언어별로 컴파일 및 실행 명령을 수행하는 도커 파일을 작성한다.

아래는 각 언어별 도커파일이다.
* C11
```Dockerfile
FROM gcc:latest
RUN apt-get update && apt-get install -y time && apt-get install -y gdb
WORKDIR /app
COPY . .
ENV DIR_NAME=your_dir_name
CMD gcc -g ${DIR_NAME}/Main.c -o ${DIR_NAME}/Main 2> ${DIR_NAME}/compileError.txt -O2 -w -lm -static -std=gnu11 && (/usr/bin/time -f "%e\n%M" -o ${DIR_NAME}/stat.txt -- ${DIR_NAME}/Main < ${DIR_NAME}/input.txt > ${DIR_NAME}/result.txt 2> ${DIR_NAME}/runtimeError.txt || gdb --batch --ex "run < ${DIR_NAME}/input.txt" ${DIR_NAME}/Main > ${DIR_NAME}/runtimeError.txt 2>&1)
```
* C++11
```Dockerfile
FROM gcc:latest
RUN apt-get update && apt-get install -y time && apt-get install -y gdb
WORKDIR /app
COPY . .
ENV DIR_NAME=your_dir_name
CMD g++ -g ${DIR_NAME}/Main.cpp -o ${DIR_NAME}/Main 2> ${DIR_NAME}/compileError.txt -O2 -w -lm -static -std=gnu++11 && (/usr/bin/time -f "%e\n%M" -o ${DIR_NAME}/stat.txt -- ${DIR_NAME}/Main < ${DIR_NAME}/input.txt > ${DIR_NAME}/result.txt 2> ${DIR_NAME}/runtimeError.txt || gdb --batch --ex "run < ${DIR_NAME}/input.txt" ${DIR_NAME}/Main > ${DIR_NAME}/runtimeError.txt 2>&1)
```
* C#

구현중
* Java
```Dockerfile
FROM eclipse-temurin:17-jdk-jammy
RUN apt-get update && apt-get install -y time
WORKDIR /app
COPY . .
ENV DIR_NAME=your_dir_name
CMD /usr/bin/time -f "%e\n%M" -o ${DIR_NAME}/stat.txt -- sh -c "javac ${DIR_NAME}/Main.java 2> $DIR_NAME/compileError.txt && java -cp $DIR_NAME Main < $DIR_NAME/input.txt > $DIR_NAME/result.txt 2> ${DIR_NAME}/runtimeError.txt"
```
* Python3
```Dockerfile
FROM python:3.9
RUN apt-get update && apt-get install -y time
WORKDIR /app
COPY . .
ENV DIR_NAME=your_dir_name
CMD /usr/bin/time -f "%e\n%M" -o ${DIR_NAME}/stat.txt -- python ${DIR_NAME}/Main.py < ${DIR_NAME}/input.txt > ${DIR_NAME}/result.txt 2> ${DIR_NAME}/runtimeError.txt
```
### 도커 이미지
* 작성한 도커 파일들을 도커 이미지로 빌드하여 도커 허브의 특정 레포지토리에 모두 Push한다.
![image](https://user-images.githubusercontent.com/73100820/231396228-f69a0a5f-f86b-4737-a470-32594e7a3096.png)

## 도커 파일 분석
모든 언어의 도커 파일은 거의 유사하기 때문에 예를 들어 C언어에 대한 도커 파일을 사용해 분석한다.
```Dockerfile
FROM gcc:latest
RUN apt-get update && apt-get install -y time && apt-get install -y gdb
WORKDIR /app
COPY . .
ENV DIR_NAME=your_dir_name
CMD gcc -g ${DIR_NAME}/Main.c -o ${DIR_NAME}/Main 2> ${DIR_NAME}/compileError.txt -O2 -w -lm -static -std=gnu11 && (/usr/bin/time -f "%e\n%M" -o ${DIR_NAME}/stat.txt -- ${DIR_NAME}/Main < ${DIR_NAME}/input.txt > ${DIR_NAME}/result.txt 2> ${DIR_NAME}/runtimeError.txt || gdb --batch --ex "run < ${DIR_NAME}/input.txt" ${DIR_NAME}/Main > ${DIR_NAME}/runtimeError.txt 2>&1)
```
* FROM gcc:latest : 기본 Base 이미지를 지정한다. 여기서는 gcc 컴파일러의 가장 최신 버전이 깔린 이미지를 사용한다.
* RUN apt-get update && apt-get install -y time && apt-get install -y gdb : 실행 시간, 메모리 사용량을 측정하는 time 라이브러리와 gdb 디버거를 설치한다.
* WORKDIR /app : 도커 컨테이너에서 사용할 작업 디렉토리의 이름을 설정한다.
* COPY . . : 현재 도커 파일이 존재하는 디렉토리를 도커 컨테이너의 현재 디렉토리에 복사한다.
* ENV DIR_NAME=your_dir_name : 환경변수를 설정한다. 추후 C# 코드에서 도커 컨테이너를 생성할 때 지정한다.
* CMD ~ : TODO : 작성예정

## JudgeServer에서 도커 컨테이너 실행하기
JudgeServer는 Asp.net Core Web API를 이용해 구축된 서버로, 기본적으로 C# 코드를 사용한다.

채점 요청에 따라 동적으로 도커 컨테이너를 실행하기 위해서 Docker.DotNet 3.125.13 버전의 라이브러리(NuGet 패키지)를 사용한다.
![image](https://user-images.githubusercontent.com/73100820/231397136-19ff5d9b-36d0-4235-8502-be6d33bb04d3.png)

다음은 채점 요청을 기반으로 동적으로 도커 컨테이너를 생성, 실행하여 채점을 수행하는 코드이다.
```C#

```

