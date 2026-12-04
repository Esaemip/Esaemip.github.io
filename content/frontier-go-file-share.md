---
title: Go 파일 공유 사이트 만들기: 터미널 오류부터 공개 링크까지
slug: frontier-go-file-share
category: development
date: 2026-12-04
description: 로컬 HTTP 서버에서 시작해 업로드 보안을 붙이고, GitHub와 Render를 거쳐 실제 외부 서버에 배포한 기록.
label: Frontier Mission
cover: ../assets/posts/frontier-go-file-share/web-ui-redacted.png
---

## 미션을 시작하며 {#start}

이번 미션에서는 파일 하나를 올리면 바로 공유 링크가 생기는 사이트를 Go로 만들었다. 업로드 응답만 확인하고 끝내는 것이 아니라, 파일을 서버에 저장하고 링크로 다시 내려받는 과정까지 직접 연결해 보고 싶었다.

먼저 로컬 서버에서 요청 경로와 방식을 확인한 뒤 업로드 화면과 API를 붙였다. 파일을 받을 때는 크기, 확장자, MIME 타입과 실제 내용을 검사하고, 원본 파일명 대신 랜덤 ID로 저장했다. 처음에는 Cloudflare Tunnel로 임시 공개 주소를 열었다. 여기까지면 외부 접속도 해결됐다고 생각했는데, 검수 의견은 달랐다. 터널은 내 PC의 서버를 밖으로 연결할 뿐 서버 자체를 배포한 것은 아니었다. 그래서 코드를 GitHub에 올리고 Render 무료 Web Service에 Go 서버를 다시 배포했다.

작업 폴더는 두 개였다. `go-web-practice`는 `127.0.0.1:8081`에서 요청을 받아 보는 연습 서버다. `frontier-go-share`는 업로드 화면과 공유 링크까지 붙인 파일 공유 앱이다. 스크린샷 속 8081 포트는 연습 서버이고, 공개 주소에서 나온 415·404는 파일 공유 앱의 결과다. 코드 초안을 짤 때 AI 도움도 받았다. 이해되지 않는 부분은 다시 묻고, 직접 명령을 실행해 응답과 저장 파일을 확인했다. 사진에 보이던 개인 경로 등은 가렸다.

## 첫 단계: HTTP 요청을 눈으로 보기 {#http}

Go 표준 라이브러리 `net/http`에서 `HandleFunc`로 함수를 등록하면, 브라우저 요청이 들어올 때 그 함수가 실행된다. 처음에는 복잡한 화면을 만들지 않고 요청의 경로와 메서드만 출력했다. 서버를 실행한 PowerShell 창은 그대로 두고, 새 탭이나 브라우저에서 접속했다.

![연습용 Go 서버에서 HandleFunc로 요청 경로와 메서드를 출력하는 코드](../assets/posts/frontier-go-file-share/practice-http-handler.png "처음 만든 서버 코드. 요청의 경로와 방식을 그대로 출력했다.")

브라우저에서 `http://127.0.0.1:8081/hello`를 열었다. 화면에는 `경로: /hello`, `방식: GET`이 나왔다. 주소창의 `/hello`가 `r.URL.Path`로 들어오고, 브라우저가 보낸 요청 방식은 `r.Method`로 확인할 수 있었다.

![로컬 Go 서버에서 /hello 경로와 GET 메서드를 확인한 화면](../assets/posts/frontier-go-file-share/http-route.png)

`127.0.0.1`은 내 컴퓨터를 가리킨다. 이 주소는 내 PC에서만 열린다. 다른 사람이 접속하려면 나중에 터널에서 받은 공개 주소를 써야 했다.

## 최종 파일 공유 사이트의 구조 {#structure}

연습 서버에서 요청을 읽어 본 뒤 `frontier-go-share` 폴더에 사이트를 만들었다. 별도 프런트엔드 프레임워크는 쓰지 않았다. Go가 HTML 화면을 보내고, 화면의 JavaScript가 같은 Go 서버로 파일을 보낸다. 각 파일은 이렇게 나눴다.

| 파일 | 역할 |
| --- | --- |
| `go.mod` | Go 모듈 이름과 버전 |
| `main.go` | 설정 읽기, URL 라우팅, 업로드와 다운로드 처리 |
| `ui.go` | 브라우저에 보여 줄 HTML·CSS와 업로드용 JavaScript |
| `main_test.go` | `httptest`로 정상 요청과 거부 요청 검사 |
| `Dockerfile`, `Caddyfile.example` | 컨테이너 빌드와 외부 서버 배포 설정 |

파일이 오가는 순서는 이랬다.

```text
브라우저 또는 curl
  → Go 서버의 주소별 핸들러
  → POST /api/upload : 파일 검사 후 data/<ID>와 data/<ID>.json 저장
  → 201 응답의 공유 URL
  → GET /files/<ID> : 저장한 파일을 첨부 파일로 내려줌
```

처음 공개 주소로 시험할 때는 Cloudflare Quick Tunnel이 외부 요청을 내 PC의 Go 서버에 전달했다. 이후에는 같은 코드를 Render에 배포해 Go 프로세스가 외부 서버에서 직접 실행되게 했다. 블로그는 GitHub Pages에 따로 올라가고, 파일 공유 사이트는 Render에서 실행된다.

## Go 서버를 실제로 켠 순서 {#server}

`frontier-go-share`에는 `go.mod`, `main.go`, `ui.go`를 두었다. 다시 만들 때는 새 폴더에서 `go mod init example.com/frontier-go-share`로 시작하면 된다. `go.mod`에는 Go 1.22가 적혀 있다. 여기서 `example.com`은 모듈 이름의 일부이고, 실제 사이트 주소는 아니다.

`main.go`의 `main()`은 실행할 때 설정 네 가지를 읽는다.

| 환경 변수 | 쓰는 곳 | 설정하지 않았을 때 |
| --- | --- | --- |
| `UPLOAD_TOKEN` | 업로드 요청의 Bearer 토큰. 32자 미만이면 시작을 거부 | 필수 |
| `PUBLIC_BASE_URL` | 업로드 응답에 넣을 공유 링크의 앞부분 | `http://localhost:8080` |
| `DATA_DIR` | 파일과 메타데이터를 보관할 폴더 | `./data` |
| `ADDR` | Go 서버가 요청을 받을 주소 | `:8080` |

`ADDR`은 Go 서버가 요청을 기다리는 주소다. `PUBLIC_BASE_URL`은 업로드가 끝났을 때 돌려줄 공유 링크의 앞부분이다. 서버를 `:8080`에 띄운 채 터널로 공개했다면, `PUBLIC_BASE_URL`에는 터널 주소를 넣어야 한다. 기본값을 그대로 쓰면 공유 링크가 `localhost`로 만들어져 다른 사람은 열 수 없다. 코드는 이 값이 올바른 HTTP(S) 주소인지도 검사한다.

`main.go`는 설정을 읽고 `DATA_DIR`을 만든 다음 HTTP 서버를 켠다. 아래는 서버를 실행하는 부분이다.

```go
s := &server{dataDir: dataDir, token: []byte(token), baseURL: base}
log.Fatal((&http.Server{
    Addr:              addr,
    Handler:           s.routes(),
    ReadHeaderTimeout: 5 * time.Second,
    ReadTimeout:       30 * time.Second,
    WriteTimeout:      30 * time.Second,
    IdleTimeout:       60 * time.Second,
}).ListenAndServe())
```

`s.routes()`는 URL과 처리 함수를 연결한다. 읽기와 쓰기에 시간 제한을 뒀고, 저장 폴더가 없으면 `os.MkdirAll(dataDir, 0700)`으로 만든다. `0700`과 뒤에 나올 `0600`은 Unix 계열 권한 표현이다. Windows에서 같은 보호가 되는지는 실제 ACL을 따로 확인해야 한다.

로컬에서는 `frontier-go-share` 폴더에서 업로드 토큰을 설정하고 `go run .`을 실행한다. 아래는 새 토큰을 만들어 실행하는 PowerShell 예시다. 평가용 서버는 평가 담당자에게 별도로 전달한 임시 토큰을 `UPLOAD_TOKEN`으로 설정해 실행했다.

```powershell
$bytes = New-Object byte[] 32
$rng = [System.Security.Cryptography.RandomNumberGenerator]::Create()
$rng.GetBytes($bytes)
$rng.Dispose()
$env:UPLOAD_TOKEN = [BitConverter]::ToString($bytes).Replace('-', '')
$env:PUBLIC_BASE_URL = 'http://localhost:8080'
go run .
```

서버가 켜진 터미널은 그대로 두고 새 PowerShell 탭이나 브라우저를 열어 `http://127.0.0.1:8080/`에 접속한다. `go` 명령을 찾지 못하면 Go를 설치하거나 프로젝트에 준비한 `.tools\go\bin\go.exe`의 경로로 실행해야 한다.

## URL을 나누고 업로드 화면 만들기 {#ui}

서버를 켠 다음에는 URL마다 할 일을 나눴다. `main.go`에서 `http.NewServeMux()`를 만들고, `GET /`에는 업로드 화면을, `GET /app.js`에는 화면에서 쓸 JavaScript를 연결했다. 파일은 `POST /api/upload`로 보내고, 공유 링크는 `GET /files/{id}`로 받는다. `HEAD /files/{id}`는 본문 없이 헤더만 돌려주며, `GET /healthz`는 204를 돌려준다.

```go
mux := http.NewServeMux()
mux.HandleFunc("GET /", s.home)
mux.HandleFunc("POST /api/upload", s.upload)
mux.HandleFunc("GET /files/{id}", s.download)
mux.HandleFunc("HEAD /files/{id}", s.download)
```

사이트 화면은 `ui.go`에 넣었다. `homeHTML` 문자열에 토큰 입력칸, 파일 선택칸, 업로드 버튼과 결과 영역을 만들고, CSS로 카드 폭과 여백을 잡았다. 브라우저가 `/`을 요청하면 Go의 `s.home`이 이 HTML을 보낸다. HTML 응답에는 `Content-Type: text/html`과 같은 서버의 스크립트만 허용하는 CSP 헤더를 넣었다. 프런트엔드를 따로 빌드할 필요는 없었다.

버튼을 누르면 `appJS`가 선택한 파일을 `FormData`의 `file` 필드에 담아 `POST /api/upload`로 보낸다. 토큰은 `Authorization` 헤더에 넣었다. 업로드 중에는 버튼을 비활성화하고, 실패하면 서버가 돌려준 오류 문구를 보여 준다. 성공하면 JSON 응답의 `url`을 링크로 표시한다. 이때 주소를 `textContent`에 넣어 HTML로 실행되지 않게 했다.

파일 선택칸의 `accept`는 선택 가능한 확장자를 화면에 보여 주는 설정일 뿐이다. `curl`에서는 이 화면을 거치지 않으므로 확장자와 파일 내용은 서버에서도 검사해야 한다. 토큰 칸의 `type="password"`는 입력한 글자를 가리고, 실제 인증은 서버가 헤더를 확인할 때 한다. 이 화면은 토큰을 브라우저의 로컬 저장소에 기록하지 않는다.

화면의 버튼과 PowerShell의 `curl.exe`는 모두 같은 `POST /api/upload`로 파일을 보낸다. 서버의 업로드 코드를 두 벌 만들 필요는 없었다.

## curl로 파일을 보내고 저장하기 {#upload}

연습 서버에서는 먼저 `POST /upload`를 만들고 `r.FormFile("file")`로 업로드한 파일을 읽었다. 응답에는 `hello.txt`, `7바이트`가 나왔다. 그런데 `uploads` 폴더에는 파일이 없었다. 코드를 보니 `io.Copy(io.Discard, file)`로 내용을 읽고 버리고 있었다. 요청을 받는 코드까지 만든 상태였고, 저장하는 코드는 아직 없었던 것이다.

![연습용 Go 서버에서 POST 업로드 요청을 받고 파일 내용을 버리던 코드](../assets/posts/frontier-go-file-share/practice-first-upload.png "처음 만든 업로드 처리. 파일명과 크기는 읽었지만 저장은 하지 않았다.")

PowerShell에서는 `curl`이 다른 명령의 별칭일 수 있어 `curl.exe`를 썼다. `-F`는 파일을 `multipart/form-data` 형식으로 보낸다. `Set-Content`로 만든 `hello.txt`에는 `hello` 뒤에 줄바꿈이 붙어 7바이트로 표시됐다.

```powershell
Set-Content .\hello.txt 'hello'
curl.exe -F 'file=@hello.txt;type=text/plain' http://127.0.0.1:8081/upload
```

![PowerShell에서 hello.txt를 보내고 파일명과 7바이트 응답을 확인한 화면](../assets/posts/frontier-go-file-share/curl-upload-redacted.png)

그다음 `uploads` 디렉터리를 만들고 `os.OpenFile`과 `io.Copy`로 파일을 저장했다. 응답에 파일명과 크기가 나온 것과 실제 디렉터리에 파일이 생긴 것은 따로 확인했다.

파일 공유 앱의 `POST /api/upload`에는 업로드 토큰을 추가했다. 서버는 `Authorization: Bearer ...` 헤더의 토큰을 길이와 함께 확인하고 `subtle.ConstantTimeCompare`로 비교한다. 요청 전체는 `http.MaxBytesReader`로 11 MiB까지 받고, `ParseMultipartForm(1 << 20)`으로 폼을 읽는다. `1 << 20`은 multipart 데이터를 메모리에 보관할 양의 기준이다. 파일 자체는 10 MiB를 넘지 않는지 따로 확인한다. `file` 필드 하나만 받고 추가 폼 값이나 빈 파일은 거부한다. 파싱 과정에서 생긴 임시 파일은 요청이 끝나면 `RemoveAll`로 정리한다.

## 확장자·MIME·실제 내용을 함께 검사하기 {#validation}

파일 이름이 `.png`이고 요청에 `image/png`라고 적혀 있어도 내용이 PNG라는 보장은 없다. 둘 다 업로드하는 쪽에서 지정할 수 있기 때문이다. 서버에서는 세 가지를 맞춰 봤다.

1. 파일명의 확장자: 허용 목록에 있는가?
2. 업로드 요청이 선언한 MIME 타입: 그 확장자에 맞는가?
3. 파일의 앞부분에서 감지한 MIME 타입: 실제 내용도 맞는가?

연습 서버는 TXT와 PNG만 받았다. 파일 공유 앱에서는 TXT, PDF, PNG, JPG/JPEG를 허용하고 파일당 10 MiB까지만 받는다. `mime.ParseMediaType`으로 `text/plain; charset=utf-8`처럼 뒤에 정보가 붙은 값에서도 기본 MIME 타입을 꺼내 비교했다.

![연습용 업로드 서버에서 허용 확장자와 요청의 MIME 타입을 비교하는 코드](../assets/posts/frontier-go-file-share/practice-mime-declared.png "TXT·PNG 확장자와 요청에 적힌 MIME 타입을 먼저 비교했다.")

`http.DetectContentType`은 파일의 처음 최대 512바이트로 형식을 추정한다. 이 바이트를 읽고 난 뒤에는 `Seek(0, io.SeekStart)`로 파일 위치를 처음으로 돌린다. 그러지 않으면 저장할 때 이미 읽은 앞부분이 빠질 수 있다.

![연습용 업로드 서버에서 파일 앞부분의 MIME 타입을 검사하고 Seek로 읽기 위치를 되돌리는 코드](../assets/posts/frontier-go-file-share/practice-mime-check.png "연습 서버의 중간 코드. TXT·PNG를 검사하고, 읽은 위치를 다시 처음으로 돌렸다.")

`fake.png`를 만들되 내용에는 `not a png`라는 텍스트를 넣었다. `curl.exe`에서 파일 이름을 PNG로, MIME도 `image/png`로 지정해 공개 주소의 `/api/upload`에 보냈다. 응답은 `415 Unsupported Media Type`, 내용은 `file content does not match extension`이었다. 확장자와 선언 MIME은 맞았지만 내용 검사에서 걸렸다.

![공개 주소에 가짜 PNG를 보냈을 때 415 응답이 나온 화면](../assets/posts/frontier-go-file-share/public-fake-png-rejected-redacted.png)

같은 주소에 `.html`이라는 파일명을 지정해 보내자 이번에는 `415`, `file extension not allowed`가 나왔다. 이 테스트로 확장자와 파일 앞부분을 거르는 것까지 확인했다. PDF나 이미지 안의 악성 내용까지 걸러내는 검사는 아직 없다.

![공개 주소에 허용하지 않은 HTML 확장자를 보내자 415 응답이 나온 화면](../assets/posts/frontier-go-file-share/public-extension-rejected-redacted.png "허용 목록에 없는 HTML 확장자를 서버가 415로 거부했다.")

## 원본 파일명을 저장 경로로 쓰지 않기 {#path}

업로드한 파일명을 그대로 저장 경로에 붙이지 않았다. 파일명에 `../` 같은 경로 문자가 들어오면 저장 위치가 달라질 수 있어서다. 서버는 원본 이름의 길이와 경로 문자를 검사한다. 실제 저장에는 `crypto/rand`로 만든 16바이트 난수를 32자리 16진수 ID로 바꿔 사용한다.

`filepath.Join`으로 저장 폴더와 ID를 합치고, `os.OpenFile`의 `O_EXCL`로 같은 이름의 파일이 이미 있으면 덮어쓰지 않게 했다. 파일 내용은 `io.Copy(out, io.LimitReader(in, maxFileSize+1))`로 복사하고 실제로 복사한 바이트 수가 기대한 크기와 같은지 확인한다. 실패하면 부분 파일을 제거한다. 저장에 성공하면 `<ID>.json`에 원래 이름, MIME, 크기를 기록한다.

```text
data/
  <ID>         ← 실제 파일 바이트
  <ID>.json    ← {"name":"hello.txt","type":"text/plain","size":7}
```

`<ID>`는 설명을 위한 표시다. `data` 디렉터리를 웹에서 바로 열 수 있는 정적 파일 폴더로 두지 않았다. 연습용 서버에서도 `hello.txt`가 원래 이름 대신 임의 ID로 저장됐고, 크기는 7바이트였다.

![업로드한 TXT 파일이 원래 이름 대신 임의 ID로 저장된 화면](../assets/posts/frontier-go-file-share/random-id-storage-redacted.png)

공개 주소에서 `/files/not-an-id`를 요청하자 `404 Not Found`가 나왔다. 자동 테스트에는 저장 디렉터리 밖에 시험 파일을 두고 `../outside` 같은 ID를 전달하는 경우도 넣었다. 이 요청 역시 404가 나오는지 검사했다.

![공개 주소에서 형식에 맞지 않는 파일 ID를 요청하자 404 응답이 나온 화면](../assets/posts/frontier-go-file-share/public-not-found-redacted.png "형식에 맞지 않는 파일 ID를 요청하자 404가 반환됐다.")

## 공유 링크로 내려받고 오류를 고치기 {#download}

저장에 성공하면 서버가 `201 Created`와 `{"url":"..."}` JSON을 돌려준다. 링크는 `PUBLIC_BASE_URL + "/files/" + id`로 만든다. 다운로드 핸들러는 ID가 `^[a-f0-9]{32}$` 형식인지 먼저 확인한다. 맞지 않거나 파일이 없으면 404다. 맞으면 `<ID>.json`에서 원래 이름·MIME·크기를 읽고 `<ID>` 파일을 연다.

응답에는 메타데이터의 MIME으로 `Content-Type`을 설정하고, 원래 이름을 `Content-Disposition: attachment`에 넣었다. `X-Content-Type-Options: nosniff`, `Cache-Control: private, no-store`, `Content-Length`도 설정한다. `HEAD` 요청은 헤더만 보낸다.

다운로드를 처음 시도할 때는 `복사한_공유_링크`라는 자리표시자를 실제 URL로 바꾸지 않고 실행했다. `curl.exe`는 존재하지 않는 호스트를 찾으려다 실패했고, 이어서 실행한 `Get-Content downloaded.txt`도 파일이 없어 실패했다. 먼저 명령에 넣은 주소부터 고쳐야 했다.

로컬에서 실제 공유 링크를 넣고 다시 내려받으니 7바이트 파일이 저장됐다. 원본 `hello.txt`와 내려받은 파일의 SHA-256 해시도 같았다. 파일 공유 앱을 다시 시험할 때는 응답의 URL을 다음 명령에 그대로 넣으면 된다.

```powershell
$base = 'http://127.0.0.1:8080'
$upload = curl.exe -sS -H "Authorization: Bearer $env:UPLOAD_TOKEN" -F 'file=@hello.txt;type=text/plain' "$base/api/upload" | ConvertFrom-Json
$upload.url
curl.exe --fail-with-body -L -o .\downloaded.txt "$($upload.url)"
Get-FileHash .\hello.txt -Algorithm SHA256
Get-FileHash .\downloaded.txt -Algorithm SHA256
```

다운로드할 때 브라우저에 제시하는 이름은 메타데이터에 기록한 원래 파일명이다. 서버 디스크에 저장된 이름은 계속 난수 ID이고, 공유 URL에도 그 ID만 들어간다. 이 세 값을 분리해 둬서 원본 파일명이 서버 경로가 되지 않는다.

## 웹 화면과 임시 공개 주소에서 확인한 것 {#public}

> [!TIP] 평가용 접속 정보
> 파일 공유 사이트: [https://frontier-go-share.onrender.com/](https://frontier-go-share.onrender.com/)
>
> 업로드 토큰: 평가 담당자에게 별도 제출

로컬 주소인 `127.0.0.1`에서 업로드가 되는 것까지 확인했다. 다른 사람이 접속할 수 있게 Go 서버를 켜 둔 채 새 터미널에서 Cloudflare Quick Tunnel을 실행했다.

```powershell
cloudflared tunnel --url http://127.0.0.1:8080
```

터널에서 받은 `https://...trycloudflare.com` 주소를 `PUBLIC_BASE_URL`로 설정하고 Go 서버를 다시 시작했다. 이 값을 바꾸지 않으면 업로드는 되더라도 응답 링크가 `localhost`를 가리킨다. 외부 요청은 임시 HTTPS 주소에서 터널 프로세스를 거쳐 내 PC의 8080 포트로 전달된다.

당시 터널 주소를 브라우저에서 열고 `hello.txt`를 올렸다. 업로드 버튼 아래에 공유 링크가 떴다. 브라우저의 버튼과 `curl.exe`는 같은 `POST /api/upload`를 쓴다. 테스트에는 `hello.txt`와 가짜 PNG처럼 공개해도 되는 파일만 사용했다.

PowerShell에서도 같은 주소로 시험했다. Quick Tunnel을 새로 만들면 `$base`도 새 주소로 바꿔야 한다.

```powershell
$base = 'https://premium-sake-blacks-bryan.trycloudflare.com'
$upload = curl.exe -sS -H "Authorization: Bearer $env:UPLOAD_TOKEN" -F 'file=@hello.txt;type=text/plain' "$base/api/upload" | ConvertFrom-Json
curl.exe --fail-with-body -L -o .\downloaded.txt "$($upload.url)"
```

이 명령을 실행할 때는 별도로 전달한 평가용 토큰을 PowerShell의 `$env:UPLOAD_TOKEN`에 넣는다. 같은 공개 주소로 가짜 PNG와 `.html` 파일명을 보내자 각각 415가 나왔고, 없는 파일 ID를 요청하자 404가 나왔다.

![브라우저에서 파일을 선택하고 임시 공개 주소의 공유 링크를 받은 화면](../assets/posts/frontier-go-file-share/web-ui-redacted.png)

`go test ./...`와 `go vet ./...`도 통과했다. 자동 테스트는 정상 업로드·다운로드, 잘못된 토큰, 확장자·MIME·내용 불일치, 빈 파일, 크기 초과, 잘못된 ID, 경로 이탈 시도를 다룬다.

## 터널에서 끝내지 않고 Render에 배포하기 {#render}

여기서 끝난 줄 알았는데 검수 과정에서 “실제 외부에서 접근 가능한 서버에 배포했다고 보기 어렵다”는 의견을 받았다. 맞는 말이었다. Quick Tunnel은 외부 주소를 만들어 주지만 실제 Go 서버는 계속 내 PC에서 돌고 있었다. 내 PC나 터널 프로세스를 끄면 사이트도 바로 닫힌다.

이번에는 Go 서버 자체를 외부에서 실행하기로 했다. 먼저 `frontier-go-share` 폴더를 Git 저장소로 만들고 GitHub의 `Esaemip/frontier-go-share` 저장소에 올렸다. 처음에는 커밋이 없어서 `src refspec main does not match any`가 나왔고, GitHub 저장소를 만들기 전에는 `Repository not found`도 봤다. 첫 커밋을 만든 뒤 빈 GitHub 저장소를 생성하고 다시 푸시하니 `main -> main`이 정상적으로 올라갔다.

```powershell
git init
git branch -M main
git add .
git commit -m "feat: deploy Go file sharing server"
git remote add origin https://github.com/Esaemip/frontier-go-share.git
git push -u origin main
```

`.local-token`, 로컬 데이터 폴더와 실행 파일은 `.gitignore`에 넣었다. 업로드 토큰은 코드나 GitHub에 적지 않고 Render의 환경변수로만 전달했다.

Render가 GitHub 저장소를 읽도록 연결할 때는 전체 저장소 권한 대신 이 프로젝트 하나만 선택했다. 아래 화면에서는 권한 범위를 고르는 단계가 보인다. 실제 설치에서는 `Only select repositories`를 선택하고 `frontier-go-share`만 허용했다.

![Render GitHub App을 설치하면서 접근할 저장소 범위를 고르는 화면](../assets/posts/frontier-go-file-share/render-github-permission.png "전체 저장소 대신 파일 공유 프로젝트 하나만 연결했다.")

Render의 `New Web Service`에서 Git Provider를 선택하자 방금 올린 저장소가 목록에 나타났다. 이 저장소를 배포 원본으로 골랐다.

![Render의 새 Web Service 화면에서 frontier-go-share GitHub 저장소를 선택하는 모습](../assets/posts/frontier-go-file-share/render-repository-select.png "GitHub에 올린 frontier-go-share 저장소를 배포 원본으로 선택했다.")

배포 방식은 저장소에 이미 있던 `Dockerfile`을 사용하는 Docker로 정했다. 비용이 생기지 않도록 Compute는 `$0 / month`의 Free를 골랐다. 환경변수는 다음과 같이 넣었다.

| 환경 변수 | Render에 넣은 값 | 이유 |
| --- | --- | --- |
| `UPLOAD_TOKEN` | 평가용 임시 토큰 | 업로드 요청 인증. 값은 공개하지 않음 |
| `ADDR` | `:10000` | Render가 전달하는 HTTP 요청을 받을 포트 |
| `DATA_DIR` | `/data` | 컨테이너 안에서 파일을 저장할 위치 |
| `PUBLIC_BASE_URL` | `https://frontier-go-share.onrender.com` | 응답의 공유 링크가 Render 주소를 가리키게 함 |

Health Check Path에는 `/healthz`를 넣었다. 첫 배포가 끝난 뒤 `PUBLIC_BASE_URL`을 실제 발급 주소로 추가했고, 환경변수 변경에 따른 재배포도 정상적으로 끝났다. 대시보드에서 `Deploy succeeded | Live`를 확인했다.

![Render에서 Go 파일 공유 서버 배포가 성공하고 Live 상태가 된 화면](../assets/posts/frontier-go-file-share/render-deploy-live.png "환경변수를 반영한 재배포가 성공해 외부 서버가 Live 상태가 됐다.")

## 외부 Render 서버에서 다시 검증하기 {#render-verification}

배포 화면만 보고 끝내지 않고 `https://frontier-go-share.onrender.com`을 외부에서 다시 호출했다. 확인 결과는 다음과 같았다.

| 확인한 요청 | 결과 |
| --- | --- |
| `GET /healthz` | `204 No Content` |
| `GET /` | `200 OK` |
| 토큰 없이 `POST /api/upload` | `401 Unauthorized` |
| 정상 토큰과 TXT 업로드 | `201 Created`, Render 공유 URL 반환 |
| 반환된 `/files/<ID>` 다운로드 | 올린 파일과 내용 일치 |
| 내용이 텍스트인 가짜 PNG 업로드 | `415 Unsupported Media Type` |

공유 URL의 앞부분도 `https://frontier-go-share.onrender.com/files/`로 나왔다. 이 확인으로 `PUBLIC_BASE_URL`이 제대로 반영된 것까지 알 수 있었다. 이제 Cloudflare Tunnel을 켜지 않아도 외부 주소에서 사이트가 열린다.

> [!NOTE] 무료 배포에서 남은 제한
> Render 무료 인스턴스는 한동안 요청이 없으면 잠들기 때문에 첫 접속이 늦을 수 있다. 또한 무료 서비스의 로컬 파일시스템은 영구 저장소가 아니어서 재배포나 재시작 뒤 업로드 파일이 사라질 수 있다. 이번 미션의 외부 서버 배포와 동작 확인은 마쳤지만, 실제 서비스로 운영하려면 Persistent Disk나 S3·R2 같은 객체 저장소를 붙여야 한다.

## 지금까지 확인한 것 {#lessons}

처음 업로드 요청의 응답에는 `hello.txt`, `7바이트`가 찍혔다. 하지만 그때 파일은 저장되지 않았다. `io.Discard`를 쓰던 코드를 저장 코드로 바꾸고, 디렉터리에 파일이 생기는 것까지 확인해야 했다. 다운로드도 마찬가지였다. `curl.exe` 명령이 실패했을 때는 서버보다 먼저 입력한 URL부터 확인했다.

화면의 파일 선택칸에서 허용 형식만 보이게 해도 `curl.exe`로는 다른 파일을 보낼 수 있다. 그래서 서버가 확장자, 선언 MIME, 실제 내용, 크기, 저장 경로를 확인하게 했다. 가짜 PNG의 415와 잘못된 ID의 404는 임시 공개 주소에서 확인했고, Render 배포 뒤에도 인증 실패·정상 업로드·다운로드·가짜 PNG 거부를 다시 확인했다.

이번에 가장 크게 배운 부분은 “외부에서 접속된다”와 “외부 서버에 배포됐다”가 같은 말이 아니라는 점이다. Quick Tunnel은 로컬 서버를 밖으로 이어 주는 도구였고, Render 배포는 Go 프로세스 자체가 외부 서버에서 실행되는 방식이었다. 지금 남은 일은 무료 인스턴스의 임시 파일시스템을 영구 저장소로 바꾸는 것이다.

## 참고 자료 {#references}

- [Go net/http 문서](https://pkg.go.dev/net/http)
- [Go mime/multipart 문서](https://pkg.go.dev/mime/multipart)
- [OWASP File Upload Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/File_Upload_Cheat_Sheet.html)
- [Render Web Services 문서](https://render.com/docs/web-services)
- [Render Persistent Disks 문서](https://render.com/docs/disks)
