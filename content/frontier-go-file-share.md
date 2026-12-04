---
title: Go로 파일 업로드·공유 서비스를 만들며 배운 것
slug: frontier-go-file-share
category: development
date: 2026-12-04
description: 작은 Go 웹 서버에서 출발해 파일 형식과 저장 경로를 검증하고, 웹과 curl로 공유 링크를 시험한 과정.
label: Frontier Mission
cover: ../assets/posts/frontier-go-file-share/web-ui-redacted.png
---

## 미션을 시작하며 {#start}

이번 미션의 목표는 Go로 파일을 안전하게 업로드하고, 다른 사람이 링크로 내려받을 수 있는 서비스를 만드는 것이었다. 웹 화면과 `curl`을 모두 지원하고, 확장자·MIME 타입·저장 경로를 검증해야 했다. 처음에는 Go 코드가 어디에서 실행되는지부터 헷갈렸지만, 작은 실습 서버를 만들고 기능을 한 단계씩 붙이며 전체 흐름을 이해해 갔다.

작업 폴더는 두 개다. `go-web-practice`에서는 HTTP 요청, 업로드, 저장, 다운로드를 하나씩 연습했다. `frontier-go-share`는 그 경험을 바탕으로 웹 화면, 업로드 토큰, 더 넓은 파일 형식, 자동 테스트를 넣은 서비스다. 아래 사진 중 로컬 터미널 화면은 주로 **학습용 서버의 중간 단계**이고, 공개 주소의 보안 검사 화면은 **최종 서비스**에서 나온 결과다. 공개 글에 맞게 일부 사진의 사용자 경로와 브라우저 팝업은 제거했다. 코드 초안에는 AI의 도움을 받았고, 각 단계의 실행 결과를 직접 확인하며 왜 필요한지 공부했다.

## 첫 단계: HTTP 요청을 눈으로 보기 {#http}

처음에는 `func main() { ... }`를 PowerShell에 그대로 입력했다. PowerShell이 Go 문법을 해석하려 해서 오류가 났다. Go 코드는 `main.go` 파일에 저장하고, 터미널에서는 `go run .`으로 실행해야 한다는 가장 기본적인 차이부터 배웠다. 서버를 실행한 창은 요청을 기다리는 상태로 두고, 새 PowerShell 탭이나 브라우저에서 접속했다.

첫 프로그램은 `net/http`의 `HandleFunc`로 들어온 요청의 경로와 메서드를 출력했다. 브라우저에서 `http://127.0.0.1:8081/hello`를 열자 경로 `/hello`와 메서드 `GET`이 나타났다. 주소의 경로가 Go의 `r.URL.Path`로, 브라우저가 보낸 요청 방식이 `r.Method`로 전달된다는 것을 확인한 순간이었다.

![로컬 Go 서버에서 /hello 경로와 GET 메서드를 확인한 화면](../assets/posts/frontier-go-file-share/http-route.png)

`127.0.0.1`은 내 컴퓨터를 가리킨다. 이 단계의 서버는 다른 사람에게 공개된 서비스가 아니었다. 나중에 외부 접속을 시험하면서 로컬 주소와 공개 주소의 차이도 분명해졌다.

## curl로 파일을 보내고 저장하기 {#upload}

다음에는 `POST /upload`를 만들고 `r.FormFile("file")`로 업로드한 파일을 읽었다. 처음 코드는 파일을 저장하지 않고 `io.Copy(io.Discard, file)`로 끝까지 읽어 파일명과 바이트 수만 보여 주었다. 이때는 **요청을 받는 것**과 **서버에 저장하는 것**이 서로 다른 단계라는 사실을 배웠다.

PowerShell에서는 `curl`이 다른 명령의 별칭일 수 있어 `curl.exe`를 썼다. `-F`는 파일을 `multipart/form-data` 형식으로 보낸다. `hello.txt`에 넣은 `hello` 뒤에 줄바꿈이 붙어 응답에는 7바이트로 표시됐다.

```powershell
Set-Content .\hello.txt 'hello'
curl.exe -F 'file=@hello.txt;type=text/plain' http://127.0.0.1:8081/upload
```

![사용자 경로를 가린 PowerShell 화면: curl.exe로 TXT 파일을 보내고 7바이트 응답 확인](../assets/posts/frontier-go-file-share/curl-upload-redacted.png)

그다음에는 `uploads` 디렉터리를 만들고 `os.OpenFile`과 `io.Copy`로 실제 파일을 저장했다. 이때 업로드한 원래 이름을 저장 파일명으로 사용하지 않는 방식도 함께 적용했다.

## 확장자·MIME·실제 내용을 함께 검사하기 {#validation}

파일명만 `photo.png`라고 적혀 있어도 내용이 PNG라는 보장은 없다. 요청에 들어 있는 `Content-Type` 역시 보내는 쪽이 지정할 수 있다. 그래서 다음 세 값을 서로 비교했다.

1. 파일명의 확장자: 허용 목록에 있는가?
2. 업로드 요청이 선언한 MIME 타입: 그 확장자에 맞는가?
3. 파일의 앞부분에서 감지한 MIME 타입: 실제 내용도 맞는가?

학습용 서버에서는 TXT와 PNG만 허용했다. 최종 서비스에서는 TXT, PDF, PNG, JPG/JPEG를 허용하고 파일 크기를 10 MiB 이하로 제한했다. 요청 전체에도 상한을 둬 너무 큰 업로드가 파싱 단계부터 들어오지 않게 했다. `mime.ParseMediaType`을 사용한 이유는 `text/plain; charset=utf-8`처럼 부가 정보가 붙어도 기본 MIME 타입을 비교하기 위해서다.

```go
ext := strings.ToLower(filepath.Ext(name))
expected, ok := allowedTypes[ext]
declared, _, err := mime.ParseMediaType(fh.Header.Get("Content-Type"))
// 허용 확장자가 아니거나 선언한 MIME이 다르면 거부한다.

detected, _, err := mime.ParseMediaType(http.DetectContentType(head[:n]))
// 파일 앞부분에서 감지한 MIME도 expected와 비교한다.
```

`http.DetectContentType`은 파일의 처음 최대 512바이트를 참고한다. 이 부분을 읽은 뒤 `Seek(0, io.SeekStart)`로 위치를 되돌려야 저장할 때 파일 앞부분이 빠지지 않는다.

검사가 정말 작동하는지도 확인했다. 내용이 일반 텍스트인 `fake.png`를 만들고 PNG라고 선언해 공개 주소의 `/api/upload`에 보냈다. 서버는 `415 Unsupported Media Type`과 `file content does not match extension`을 반환했다. 즉 확장자와 선언만 맞춰도 실제 내용이 다르면 저장되지 않는다.

![사용자 경로를 가린 공개 주소 응답: 가짜 PNG 업로드가 415로 거부됨](../assets/posts/frontier-go-file-share/public-fake-png-rejected-redacted.png)

허용하지 않은 `.html` 확장자를 지정해 같은 공개 주소로 보냈을 때도 `415`와 `file extension not allowed`가 나왔다. 다만 이 방식은 **파일 형식을 대략 판별하는 검사**다. PDF나 이미지 안의 모든 악성 내용을 찾아내는 검사는 아니다. 링크를 열었을 때 다운로드를 유도하고 브라우저의 유형 추측을 막기 위해 `Content-Disposition: attachment`와 `X-Content-Type-Options: nosniff`도 설정했다.

## 원본 파일명을 저장 경로로 쓰지 않기 {#path}

업로드한 이름을 그대로 저장 경로에 붙이면 `../` 같은 경로 문자가 문제가 될 수 있다. 최종 서비스는 원본 이름의 길이와 경로 문자를 검사하고, 저장 파일명에는 원본 이름 대신 난수 16바이트를 32자리 16진수 ID로 바꿔 사용한다. 저장 디렉터리는 웹 정적 파일 경로로 공개하지 않았다.

```go
idBytes := make([]byte, 16)
if _, err := rand.Read(idBytes); err != nil {
    // 오류 응답
}
id := hex.EncodeToString(idBytes)
path := filepath.Join(s.dataDir, id)
```

다운로드할 때도 `/files/{id}`의 ID가 `^[a-f0-9]{32}$` 형식인지 확인한 뒤에만 저장 경로를 만든다. 아래 실습 화면에서 `hello.txt`가 원래 이름 대신 임의 ID로 저장되고 크기는 7바이트인 것을 볼 수 있다.

![사용자 경로를 가린 저장 결과: 파일이 원본 이름 대신 무작위 ID로 보관됨](../assets/posts/frontier-go-file-share/random-id-storage-redacted.png)

공개 주소에 `/files/not-an-id`를 요청했을 때는 `404 Not Found`가 돌아왔다. 자동 테스트에서는 저장 디렉터리 바깥에 시험 파일을 두고 `../outside`처럼 경로를 벗어나려는 ID를 직접 전달해도 404가 되는지 확인했다. 공개 주소에서 임의 문자열이 거부되는 것과 코드의 경로 검사가 작동하는 것을 각각 확인한 셈이다.

## 공유 링크로 내려받고 오류를 고치기 {#download}

업로드가 끝나면 `/files/{id}` 링크를 만든다. 학습용 서버에서 처음에는 링크 자리표시자인 `복사한_공유_링크`를 그대로 `curl.exe`에 입력했다. 당연히 존재하지 않는 호스트를 찾으려 했고, `downloaded.txt`도 생성되지 않았다. 화면의 빨간 오류는 다운로드 기능의 실패라기보다 **실제 URL 대신 안내 문구를 넣은 실수**였다.

서버가 돌려준 실제 링크로 다시 요청하자 7바이트 파일을 내려받을 수 있었다. 원본 `hello.txt`와 다운로드한 파일의 SHA-256 해시도 같았다.

최종 서비스에서는 저장된 메타데이터의 원래 파일명을 다운로드 이름으로 제시한다. 하지만 실제 디스크 파일명은 계속 난수 ID다. **저장 경로, 사용자에게 보이는 다운로드 이름, 공유 URL**을 따로 다뤄야 한다는 점이 이 과정에서 가장 중요하게 느껴졌다.

## 웹 화면과 임시 공개 주소에서 확인한 것 {#public}

최종 서비스에는 브라우저 업로드 화면과 `POST /api/upload` API를 함께 넣었다. 둘 다 같은 서버 검사를 거친다. 업로드에는 서버가 설정한 토큰이 필요하고, 링크를 받은 사람은 토큰 없이 파일을 내려받을 수 있다. 그래서 민감한 파일은 올리지 않아야 한다.

```powershell
$base = 'https://preference-virtual-marketplace-retain.trycloudflare.com'
$upload = curl.exe -sS -H "Authorization: Bearer $env:UPLOAD_TOKEN" -F 'file=@hello.txt;type=text/plain' "$base/api/upload" | ConvertFrom-Json
curl.exe --fail-with-body -L -o .\downloaded.txt "$($upload.url)"
```

위 예시를 재현하려면 서버에 설정한 것과 같은 업로드 토큰을 PowerShell의 `$env:UPLOAD_TOKEN`에 넣어야 한다. 실제 토큰 값은 글이나 스크린샷에 적지 않았다.

외부 접속을 시험하려고 로컬 Go 서버 앞에 Cloudflare Quick Tunnel을 연결했다. [2026년 12월 4일 테스트에 사용한 임시 주소](https://preference-virtual-marketplace-retain.trycloudflare.com/)에서 웹 화면이 열리고 공유 링크가 생성되는 것을 확인했다. 같은 공개 주소에 `curl.exe`로 가짜 PNG를 보내면 415, 허용하지 않은 `.html` 확장자를 보내면 415, 잘못된 다운로드 ID를 요청하면 404가 나왔다. 정상 TXT 업로드에서도 공유 링크를 받았다.

![개인 파일명이 보이던 브라우저 팝업을 제거한 웹 업로드 화면과 임시 공유 링크](../assets/posts/frontier-go-file-share/web-ui-redacted.png)

`go test ./...`와 `go vet ./...`도 통과했다. 자동 테스트는 정상 업로드·다운로드, 잘못된 토큰, 확장자·MIME·내용 불일치, 빈 파일, 크기 초과, 잘못된 ID, 경로 이탈 시도를 다룬다.

> [!NOTE] 현재 배포 상태
> 위 `trycloudflare.com` 주소는 PC와 터널 프로세스가 켜져 있을 때만 동작하는 임시 주소다. 공개 HTTPS 주소를 통해 요청이 도착하는 것은 확인했지만, 휴대전화 데이터망 같은 독립된 외부 네트워크에서의 확인과 영속 저장 공간이 있는 서버 배포는 남았다. 미션 제출용 글에는 지속적으로 접속 가능한 서버를 마련한 뒤 최종 주소와 외부 네트워크에서 확인한 결과를 업데이트해야 한다.

## 이번에 배운 점 {#lessons}

Go의 `net/http`에서 요청 경로와 메서드가 핸들러로 들어오는 과정, `multipart/form-data`에서 파일을 꺼내는 과정, 파일을 디스크에 안전하게 남기고 링크로 다시 제공하는 과정을 하나로 연결할 수 있게 됐다. 터미널에서 보이는 성공 메시지만으로 끝내지 않고, 실제 저장 파일과 내려받은 파일을 확인해야 한다는 것도 배웠다.

보안 처리는 업로드 버튼 앞의 단일 검사로 끝나지 않는다. 요청 크기 제한, 파일 형식 확인, 원본 이름과 저장 경로의 분리, 다운로드 ID 검증, 응답 헤더까지 이어진다. 이번에는 정상 파일이 되는지와 잘못된 파일이 거부되는지를 둘 다 시험했다. 다음 단계는 임시 터널을 지속 가능한 배포 환경으로 옮기고, 외부 네트워크에서 다시 확인한 주소를 이 글에 남기는 것이다.

## 참고 자료 {#references}

- [Go net/http 문서](https://pkg.go.dev/net/http)
- [Go mime/multipart 문서](https://pkg.go.dev/mime/multipart)
- [OWASP File Upload Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/File_Upload_Cheat_Sheet.html)
