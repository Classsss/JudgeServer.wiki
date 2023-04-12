이 페이지에서 JudgeServer의 구동 원리를 설명한다.

# 기본적인 작동 플로우
1. ClassHub 중앙 서버에서 JudgeServer로 Post로 채점 요청을 보낸다.
2. JudgeServer의 JudgeController에서 Post 요청을 받고, Judge 클래스로 채점을 수행한다.
```csharp
in JudgeController.cs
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
* Java
```Dockerfile
```
* Python
```Dockerfile
```
### 도커 이미지
* 작성한 도커 파일들을 도커 이미지로 빌드하여 도커 허브의 특정 레포지토리에 모두 Push한다.
