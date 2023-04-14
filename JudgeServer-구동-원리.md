이 페이지에서 JudgeServer의 구동 원리를 설명한다.

# 구동 시 주의 사항
* 프로젝트 폴더에 docker 폴더가 존재해야 하고, docker 폴더 내부에 c, cpp, python, java 폴더가 존재해야 한다.
* 채점을 수행하기 전에 docker desktop을 실행해야 한다.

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
* C# (SDK:7.0)
```Dockerfile
FROM mcr.microsoft.com/dotnet/sdk:7.0
RUN apt-get update && apt-get install -y time
WORKDIR /app
COPY . .
ENV DIR_NAME=your_dir_name
CMD dotnet build ${DIR_NAME}/Main.csproj -c Release -o ${DIR_NAME} > ${DIR_NAME}/build.log 2>&1 || { cat ${DIR_NAME}/build.log > ${DIR_NAME}/compileError.txt; false; } && /usr/bin/time -f "%e\n%M" -o ${DIR_NAME}/stat.txt -- dotnet ${DIR_NAME}/Main.dll < ${DIR_NAME}/input.txt > ${DIR_NAME}/result.txt 2> ${DIR_NAME}/runtimeError.txt
```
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
* FROM gcc:latest  
  * 기본 Base 이미지를 지정한다.  
  * 여기서는 gcc 컴파일러의 가장 최신 버전이 깔린 이미지를 사용한다.

* RUN apt-get update && apt-get install -y time && apt-get install -y gdb  
  * 실행 시간, 메모리 사용량을 측정하는 time 라이브러리와 gdb 디버거를 설치한다.

* WORKDIR /app  
  * 도커 컨테이너에서 사용할 작업 디렉토리의 이름을 설정한다.

* COPY . .  
  * 현재 도커 파일이 존재하는 디렉토리를 도커 컨테이너의 현재 디렉토리에 복사한다.

* ENV DIR_NAME=your_dir_name  
  * 환경변수를 설정하여 DIR_NAME을 컨테이너 실행 시에 지정한 값으로 사용할 수 있다.  
  * C# 코드에서 동적으로 컨테이너를 생성, 실행할 때 이 값을 채점 제출 폴더 명으로 설정하여 CMD 명령어를 수행할 때 채점 제출 폴더 명을 알 수 있도록 한다.  
  * 추가로 로컬 디렉토리와 컨테이너에서 공통으로 사용할 수 있는 디렉토리를 정하는 볼륨 매핑을 통해 채점 제출 폴더를 로컬 디렉토리와 컨테이너의 작업 디렉토리에서 공통으로 사용하는 디렉토리로 설정한다.  
  * 이를 통해 컨테이너 실행 중에 산출된 여러 파일들이 컨테이너의 작업 디렉토리의 채점 제출 폴더에 저장되면, 로컬 디렉토리의 채점 제출 폴더에서도 저장되어 동일한 파일로 접근할 수 있도록 한다.

* CMD ~  
  * 컴파일 과정에서 컴파일 에러가 발생하면 해당 채점 제출 폴더의 compileError.txt에 컴파일 에러 메시지를 저장한다.  
  * /usr/bin/time 라이브러리로 측정한 실행 시간과 메모리 사용량이 해당 채점 제출 폴더의 stat.txt에 저장된다.  
  * input.txt 파일을 실행 중의 표준 입력으로 사용한다.  
  * 실행 결과가 해당 채점 제출 폴더의 result.txt에 저장된다.  
  * 실행 과정에서 런타임 에러가 발생하면 해당 채점 제출 폴더의 runtimeError.txt에 런타임 에러 메시지를 저장한다.  

## JudgeServer에서 도커 컨테이너 실행하기
* JudgeServer는 Asp.net Core Web API를 이용해 구축된 서버로, 기본적으로 C# 코드를 사용한다.

* 채점 요청에 따라 동적으로 도커 컨테이너를 실행하기 위해서 Docker.DotNet 3.125.13 버전의 라이브러리(NuGet 패키지)를 사용한다.
![image](https://user-images.githubusercontent.com/73100820/231397136-19ff5d9b-36d0-4235-8502-be6d33bb04d3.png)  

* 채점 요청이 들어오면 동적으로 도커 컨테이너를 생성, 실행하여 컴파일 및 실행하는 코드를 Judge.JudgeCodeAsync() 메소드에서 사용하는 코드를 이용해 설명한다.

### 도커 컨테이너 실행 준비
아래는 InitDockerClientAsync() 메소드의 내부 코드이다.  
채점 요청을 받을 때 최초로 한번만 수행한다.
```C#
// Docker client 생성
DockerClient? dockerClient = new DockerClientConfiguration(new Uri("npipe://./pipe/docker_engine")).CreateClient();
```
* 로컬에서 실행 중인 Docker Daemon과 통신하기 위한 DockerClient 객체를 생성한다.
```C#
// 이미지 다운로드
await dockerClient.Images.CreateImageAsync(new ImagesCreateParameters {
    FromImage = IMAGE_NAME, Tag = imageTag
}, new AuthConfig(), new Progress<JSONMessage>());
```
* 도커 허브에 올라가있는 leehayoon/judge:{프로그래밍 언어} 이미지를 불러와 생성한다.
```C#
// 볼륨 맵핑 - 로컬 유저 폴더 : 컨테이너 내부 유저 폴더
Dictionary<string, string>? volumeMapping = new Dictionary<string, string> { { folderPath, $"/app/{folderName}" } };
```
* 현재 로컬의 채점 제출 폴더와 컨테이너의 /app/{채점 제출 폴더 명} 폴더를 매핑한다.
* 이를 통해 두 디렉토리는 공유된다.

### 도커 컨테이너 실행하기
아래는 RunDockerContainerAsync() 메소드의 내부 코드이다.  
매 테스트 케이스마다 실행되어 도커 컨테이너가 테스트 케이스마다 생성, 실행, 삭제된다.
```C#
// 컨테이너 생성
CreateContainerResponse? createContainerResponse = await dockerClient.Containers.CreateContainerAsync(new CreateContainerParameters {
    Image = $"{IMAGE_NAME}:{imageTag}",
    // 환경 변수 설정
    Env = new List<string> { "DIR_NAME=" + folderName },
    // 볼륨 설정
    HostConfig = new HostConfig {
        Binds = volumeMapping.Select(kv => $"{kv.Key}:{kv.Value}").ToList(),
    }
});
```
* leehayoon/judge:{프로그래밍 언어} 이미지를 사용하고, 환경변수 DIR_NAME을 채점 제출 폴더 명으로 설정하고, 로컬과 컨테이너 사이의 볼륨매핑을 설정하여 컨테이너를 생성한다.
```C#
// 컨테이너 실행
await dockerClient.Containers.StartContainerAsync(createContainerResponse.ID, new ContainerStartParameters());
```
* 위에서 생성한 컨테이너를 실행한다.
* 프로그래밍 언어에 맞는 이미지를 실행하기 때문에 특정 언어의 코드를 컴파일하고 실행할 수 있다.
```C#
// 컨테이너 실행이 끝날때까지 대기
await dockerClient.Containers.WaitContainerAsync(createContainerResponse.ID);
```
* 컨테이너 실행이 끝날 때까지 대기한다.
```C#
// 컨테이너 종료 및 삭제
await dockerClient.Containers.StopContainerAsync(createContainerResponse.ID, new ContainerStopParameters());
await dockerClient.Containers.RemoveContainerAsync(createContainerResponse.ID, new ContainerRemoveParameters());
```
* 컨테이너의 작업이 모두 수행되면 컨테이너를 종료하고 삭제한다.

## 도커 컨테이너의 실행 결과로 채점하기
마찬가지로 Judge.JudgeCodeAsync() 메소드에서 사용하는 코드를 이용해 설명한다.

### 컴파일 에러, 런타임 에러 체크
아래는 차례대로 IsOccuredCompileError(), IsOccuredRuntimeError() 메소드의 내부 코드이다.  
테스트 케이스마다 수행한다.
```C#
// 컴파일 에러 발생
if (File.Exists(compileErrorFilePath)) {
    string errorMsg = File.ReadAllText(compileErrorFilePath);

    if (errorMsg.Length != 0) {
        result.Result = JudgeResult.JResult.CompileError;
        result.Message = errorMsg;
        return true;
    }
}
return false;
```
* 컴파일 중 에러가 발생해 로컬과 컨테이너에서 공유하는 채점 제출 폴더의 compileError.txt에 유효한 데이터가 저장되었는지 체크한다.
* 컴파일 에러가 발생했으면 JudgeResult 객체의 데이터를 채운다.
```C#
// 런타임 에러가 발생했는지 체크
if (File.Exists(runtimeErrorFilePath)) {
    string errorMsg = File.ReadAllText(runtimeErrorFilePath);

    if (errorMsg.Length != 0) {
        result.Result = JudgeResult.JResult.RuntimeError;
        result.Message = errorMsg;
        return true;
    }
}
return false;
```
* 런타임 중 에러가 발생해 로컬과 컨테이너에서 공유하는 채점 제출 폴더의 runtimeError.txt에 유효한 데이터가 저장되었는지 체크한다.
* 런타임 에러가 발생했으면 JudgeResult 객체의 데이터를 채운다.

### 실행 시간, 메모리 사용량 측정하기
아래는 GetStats() 메소드의 내부 코드이다.  
테스트 케이스마다 수행한다.
```C#
// 실행 시간, 메모리 사용량이 측정됐는지 체크
if (File.Exists(statFilePath)) {
    string[] statLines = File.ReadAllLines(statFilePath);

    // 올바르게 측정됐으면 실행 시간, 메모리 사용량만 2줄로 저장됨
    if (statLines.Length == 2) {
        // 문자열을 숫자로 변환하여 사용
        executionTime = double.Parse(statLines[0].Trim());
        // TODO : 메모리 사용량 측정 구현
        //memoryUsage = long.Parse(statLines[1].Trim());
        memoryUsage = 0;

        return;
    }
}
// 유효한 측정 값이 없을 때
executionTime = 0;
memoryUsage = 0;
```
* 리눅스의 /usr/bin/time 라이브러리를 이용해 코드 실행 중의 경과 시간과 총 메모리 사용량을 측정한다.
* 성공적으로 실행이 종료되고 측정이 성공하면 로컬과 컨테이너에서 공유하는 채점 제출 폴더의 stat.txt에 유효한 값이 있을 때 저장한다.
* 현재는 메모리 사용량을 측정할 때 유효한 값이 측정되지 않기 때문에 실행 시간만 구현한 상태이다.

### 시간 초과, 메모리 초과 체크
아래는 차례대로 IsExceededTimeLimit(), IsExceededMemoryLimit() 메소드의 내부 코드이다.
테스트 케이스마다 수행된다.
```C#
// 시간 초과
if (executionTime > executionTimeLimit) {
    result.Result = JudgeResult.JResult.TimeLimitExceeded;
    return true;
}
return false;
```
* 위에서 측정한 실행 시간으로 제한을 초과했는지 체크한다.
```C#
// 메모리 초과
if (memoryUsage > memoryUsageLimit) {
    result.Result = JudgeResult.JResult.MemoryLimitExceeded;
    return true;
}
return false;
```
* 위에서 측정한 메모리 사용으로 제한을 초과했는지 체크한다.

### 정답인지 체크
아래는 JudgeTestCase() 메소드의 내부 코드이다.  
테스트 케이스마다 수행한다.
```C#
// 출력 케이스와 결과 비교
string expectedOutput = outputCase;
string actualOutput = (File.Exists(resultFilePath) ? File.ReadAllText(resultFilePath) : "").Trim();

// 틀림
if (expectedOutput != actualOutput) {
    result.Result = JudgeResult.JResult.WrongAnswer;
    return false;
}

// 맞음
result.Result = JudgeResult.JResult.Accepted;
return true;
```
* 코드 실행 후 로컬과 컨테이너가 공유하는 채점 제출 폴더의 result.txt에 유효한 데이터가 있을 때 정답인지 체크한다.
* 실행 결과를 Trim()하여 앞, 뒤의 불필요한 공백을 제거하고, 정답과 비교한다.
* 테스트 케이스 통과 유무에 따라 JudgeResult 객체의 데이터를 채운다.

### 테스트 케이스에서 사용하는 파일 초기화
아래는 InitFile() 메소드의 내부 코드이다.  
테스트 케이스마다 수행한다.
```C#
// 입력 파일 초기화
if (File.Exists(inputFilePath)) {
    File.WriteAllText(inputFilePath, string.Empty);
}

// 결과 파일 초기화
if (File.Exists(resultFilePath)) {
    File.WriteAllText(resultFilePath, string.Empty);
}
```
* 테스트 케이스에서 사용하는 입력 케이스를 저장하는 input.txt 파일과 실행 결과가 저장되는 result.txt 파일의 데이터를 초기화한다.
* 두 파일 모두 로컬과 컨테이너가 공유하는 채점 제출 폴더에 존재한다.

### 채점 종료 시 채점 제출 폴더 삭제
아래는 DeleteSubmitFolder() 메소드의 내부 코드이다.
```C#
// 채점 제출 폴더를 내부 파일까지 전부 삭제한다.
if (Directory.Exists(folderPath)) {
    Directory.Delete(folderPath, true);
}
```
* 채점을 수행할 때마다 채점 제출 폴더가 계속해서 쌓이기 때문에 채점을 종료하면 채점 제출 폴더를 내부 파일까지 전부 삭제한다.

### 채점 결과 반환
아래는 GetJudgeResult() 메소드의 내부 코드이다.
```C#
// 테스트 케이스를 통과하지 못함
if (result.Result != JudgeResult.JResult.Accepted) {
    return result;
}

// 모든 테스트 케이스를 통과

// 평균 실행 시간, 메모리 사용량 계산
avgExecutionTime /= caseCount;
avgMemoryUsage /= caseCount;

// 실행 시간, 메모리 사용량 데이터 저장
result.ExecutionTime = avgExecutionTime;
result.MemoryUsage = avgMemoryUsage;
return result;
```
* 채점 결과를 JudgeResult 객체의 데이터로 저장해 반환한다.





> 이하윤(hayoonleeMe)에 의해 작성되었습니다.