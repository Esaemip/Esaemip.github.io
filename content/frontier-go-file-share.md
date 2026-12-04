---
title: Go로 파일 업로드·공유 서비스를 만들며 배운 것
slug: frontier-go-file-share
category: development
date: 2026-12-04
description: PowerShell에 Go 코드를 잘못 입력한 날부터 업로드 화면, Go 서버, 공개 공유 링크를 연결하기까지의 기록.
label: Frontier Mission
cover: ../assets/posts/frontier-go-file-share/web-ui-redacted.png
---

## 미션을 시작하며 {#start}

처음에 나는 `func main()`을 PowerShell 창에 그대로 붙여 넣었다. 오류가 한꺼번에 뜨길래 코드가 틀린 줄 알았다. 알고 보니 PowerShell은 Go 코드를 작성하는 곳이 아니라 **Go 프로그램을 실행하는 명령을 입력하는 곳**이었다. 코드는 `main.go`에 저장하고 터미널에서는 `go run .`을 쳐야 했다. 이 글은 정말 그 지점에서 시작한 파일 공유 사이트 제작 기록이다.

미션에서 요구한 것은 파일을 서버에 저장하고, 다른 사람이 링크로 내려받을 수 있게 만드는 일이었다. 웹 화면과 `curl` 양쪽에서 업로드가 되어야 했고, 확장자·MIME·저장 경로 검사도 필요했다. 결과만 보면 업로드 버튼 하나지만, 내가 실제로 해야 했던 일은 **화면 만들기 → HTTP 요청 받기 → 파일 검증하기 → 디스크에 저장하기 → 공유 URL 만들기 → 다시 내려주기**였다.

작업 폴더는 둘이다. `go-web-practice`는 `127.0.0.1:8081`에서 경로와 메서드, 파일 업로드를 한 단계씩 익힌 연습용 서버다. `frontier-go-share`는 그 뒤에 만든 최종 파일 공유 사이트다. 아래 로컬 터미널 사진 중 일부는 연습 과정이고, 공개 주소의 415·404 응답은 최종 서비스에서 직접 확인한 결과다. 코드 초안과 설명에는 AI의 도움을 받았고, 내가 직접 명령을 실행하며 결과를 확인했다. 공개 사진에서는 개인 컴퓨터의 사용자 경로와 파일명 팝업을 가렸다.

## 첫 단계: HTTP 요청을 눈으로 보기 {#http}

Go 표준 라이브러리 `net/http`에서 `HandleFunc`로 함수를 등록하면, 브라우저 요청이 들어올 때 그 함수가 실행된다. 처음에는 복잡한 화면을 만들지 않고 요청의 경로와 메서드만 출력했다. 서버를 실행한 창은 요청을 기다리게 두고, 새 PowerShell 탭이나 브라우저에서 접속했다.

첫 프로그램에서 브라우저로 `http://127.0.0.1:8081/hello`를 열자 경로 `/hello`와 메서드 `GET`이 보였다. 그제야 URL의 경로가 `r.URL.Path`로, 브라우저의 요청 방식이 `r.Method`로 들어온다는 것이 눈에 들어왔다.

![로컬 Go 서버에서 /hello 경로와 GET 메서드를 확인한 화면](../assets/posts/frontier-go-file-share/http-route.png)

`127.0.0.1`은 내 컴퓨터를 가리킨다. 이 단계의 서버는 다른 사람에게 공개된 서비스가 아니었다. 나중에 외부 접속을 시험하면서 로컬 주소와 공개 주소의 차이도 분명해졌다.

## 최종 파일 공유 사이트의 구조 {#structure}

연습 서버 다음에는 `frontier-go-share` 폴더에 실제 사이트를 구성했다. 외부 프런트엔드 프레임워크 없이 Go 표준 라이브러리와 작은 HTML·CSS·JavaScript 화면을 사용했다. 파일마다 맡은 역할을 나누니 그제야 “사이트를 만들었다”는 말이 구체적으로 이해됐다.

| 파일 | 역할 |
| --- | --- |
| `go.mod` | Go 모듈 이름과 버전 |
| `main.go` | 설정 읽기, URL 라우팅, 업로드와 다운로드 처리 |
| `ui.go` | 브라우저에 보여 줄 HTML·CSS와 업로드용 JavaScript |
| `main_test.go` | `httptest`로 정상 요청과 거부 요청 검사 |
| `Dockerfile`, `Caddyfile.example` | 나중에 상시 서버로 옮길 때 참고할 배포 예시 |

요청이 오가는 순서를 그리면 이렇다.

```text
브라우저 또는 curl
  → Go 서버의 주소별 핸들러
  → POST /api/upload : 파일 검사 후 data/<ID>와 data/<ID>.json 저장
  → 201 응답의 공유 URL
  → GET /files/<ID> : 저장한 파일을 첨부 파일로 내려줌
```

공개 주소로 시험할 때는 브라우저와 내 PC의 Go 서버 사이에 Cloudflare Quick Tunnel이 하나 더 들어간다. 지금 읽는 블로그를 보여 주는 GitHub Pages와 파일을 저장하는 Go 서비스도 서로 다른 사이트다. **블로그 글이 계속 열리는 것과 임시 파일 공유 서버가 계속 켜져 있는 것은 별개의 문제**다.

## Go 서버를 실제로 켠 순서 {#server}

프로젝트를 처음부터 다시 만든다면 새 폴더에서 `go mod init example.com/frontier-go-share`로 모듈을 시작할 수 있다. 현재 `go.mod`에도 이 모듈 이름과 `go 1.22`가 적혀 있다. `example.com`은 여기서는 Go 모듈의 식별자일 뿐, 그 주소에 사이트가 배포됐다는 뜻은 아니다. 그다음 `main.go`와 `ui.go`를 넣었다.

`main.go`의 `main()`은 실행할 때 설정 네 가지를 읽는다.

| 환경 변수 | 쓰는 곳 | 설정하지 않았을 때 |
| --- | --- | --- |
| `UPLOAD_TOKEN` | 업로드 요청의 Bearer 토큰. 32자 미만이면 시작을 거부 | 필수 |
| `PUBLIC_BASE_URL` | 업로드 응답에 넣을 공유 링크의 앞부분 | `http://localhost:8080` |
| `DATA_DIR` | 파일과 메타데이터를 보관할 폴더 | `./data` |
| `ADDR` | Go 서버가 요청을 받을 주소 | `:8080` |

처음엔 `PUBLIC_BASE_URL`과 `ADDR`이 헷갈렸다. `ADDR`은 서버가 실제로 듣는 주소이고, `PUBLIC_BASE_URL`은 **링크를 만들어 돌려줄 때 쓰는 주소**다. 그래서 공개 터널을 붙였는데도 `PUBLIC_BASE_URL`을 그대로 두면 응답에 `localhost` 링크가 나온다. 코드에서는 공개 주소가 올바른 HTTP(S) 원점 주소인지도 확인한다.

설정과 저장 폴더를 준비한 뒤 실제 코드는 서버 객체를 만들고 `http.Server`를 실행한다. 아래는 `main.go`에서 그 부분만 옮긴 것이다.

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

`s.routes()`가 URL별 처리 함수를 묶는다. 읽기·쓰기 시간 제한도 뒀다. `DATA_DIR`이 없으면 `os.MkdirAll(dataDir, 0700)`으로 생성한다. 이 숫자와 뒤에 나올 파일 권한 `0600`은 Unix 계열 권한 기준이므로, Windows에서 권한을 확인하려면 실제 ACL도 살펴봐야 한다.

로컬에서 실행할 때는 `frontier-go-share` 폴더로 이동하고 토큰을 환경 변수에 넣은 뒤 `go run .`을 실행한다. 아래 PowerShell 예시는 **새 난수 토큰을 만드는 재현용 명령**이다. 실제 토큰 값은 글에 넣지 않았다.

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

`main.go`에서는 `http.NewServeMux()`로 요청을 나눴다. `GET /`는 업로드 화면, `GET /app.js`는 화면의 JavaScript, `POST /api/upload`는 파일 저장, `GET /files/{id}`는 다운로드다. `HEAD /files/{id}`는 파일 내용 없이 헤더만 확인하고, `GET /healthz`는 서버가 살아 있으면 204를 돌려준다. `http.Server`의 `Handler: s.routes()`가 이 묶음을 서버에 연결한다.

```go
mux := http.NewServeMux()
mux.HandleFunc("GET /", s.home)
mux.HandleFunc("POST /api/upload", s.upload)
mux.HandleFunc("GET /files/{id}", s.download)
mux.HandleFunc("HEAD /files/{id}", s.download)
```

화면은 `ui.go`의 `homeHTML` 문자열에 직접 쓴 HTML과 CSS다. 중앙의 흰 카드 안에 제목, 업로드 토큰 입력칸, 파일 선택칸, 버튼, 결과 영역을 놓았다. CSS는 같은 HTML의 `<style>` 안에 있다. `body`에 `display: grid; place-items: center`를 줘 카드를 가운데 놓고, `main`에 최대 폭·여백·테두리·그림자를 줬다. 별도 프런트엔드 빌드 명령은 없다. Go의 `s.home` 함수가 이 HTML을 응답한다.

```go
w.Header().Set("Content-Type", "text/html; charset=utf-8")
w.Header().Set("Content-Security-Policy",
    "default-src 'none'; script-src 'self'; style-src 'unsafe-inline'; connect-src 'self'; base-uri 'none'; form-action 'none'")
io.WriteString(w, homeHTML)
```

```html
<form id="upload-form">
  <label for="token">업로드 토큰</label>
  <input id="token" type="password" autocomplete="off" required>
  <label for="file">파일</label>
  <input id="file" type="file" accept=".txt,.pdf,.png,.jpg,.jpeg" required>
  <button type="submit">업로드하고 링크 만들기</button>
</form>
<div id="result" role="status" aria-live="polite"></div>
<script src="/app.js"></script>
```

버튼을 누르면 `ui.go`의 `appJS`가 일반 폼 제출을 막고 `FormData`에 파일을 담는다. 그리고 같은 사이트의 `/api/upload`로 요청을 보낸다. 서버가 `{ "url": "..." }`을 돌려주면 화면에 클릭할 수 있는 링크를 만든다. 실제 JavaScript의 핵심 부분은 이렇다.

```javascript
const body = new FormData();
body.append('file', document.getElementById('file').files[0]);
const response = await fetch('/api/upload', {
  method: 'POST',
  headers: { Authorization: 'Bearer ' + document.getElementById('token').value },
  body
});
if (!response.ok) throw new Error((await response.text()).trim());
const { url } = await response.json();
const link = document.createElement('a');
link.href = url;
link.textContent = url;
result.replaceChildren(link);
```

업로드 중에는 버튼을 잠시 비활성화하고, 실패하면 오류 문구를 결과 영역에 보여 준다. 링크는 `textContent`로 넣어 응답 문자열을 HTML 코드로 해석하지 않게 했다. 파일 선택칸의 `accept`는 **사용자가 고르기 쉽게 하는 화면 설정**이다. `curl`로 직접 요청할 수 있으므로 진짜 파일 검사는 서버가 다시 한다. 토큰 칸의 `type="password"`도 화면에서 글자를 가리는 역할이고, 인증은 서버의 헤더 검사에서 이뤄진다. 브라우저는 토큰을 로컬 저장소에 남기지 않는다.

여기까지 하고서야 화면과 서버가 어떻게 연결되는지 이해했다. 웹에서 버튼을 눌러도, PowerShell에서 `curl.exe`를 쳐도 **같은 Go API**를 호출한다. 업로드 로직을 화면용과 명령줄용으로 따로 만든 것이 아니다.

## curl로 파일을 보내고 저장하기 {#upload}

다음에는 `POST /upload`를 만들고 `r.FormFile("file")`로 업로드한 파일을 읽었다. 처음 코드는 파일을 저장하지 않고 `io.Copy(io.Discard, file)`로 끝까지 읽어 파일명과 바이트 수만 보여 주었다. 응답에 파일명이 보이니 일단 “오, 보였어” 싶었는데, 아직 디스크에는 아무것도 없었다. **요청을 받는 것**과 **서버에 저장하는 것**은 다른 단계였다.

PowerShell에서는 `curl`이 다른 명령의 별칭일 수 있어 `curl.exe`를 썼다. `-F`는 파일을 `multipart/form-data` 형식으로 보낸다. `hello.txt`에 넣은 `hello` 뒤에 줄바꿈이 붙어 응답에는 7바이트로 표시됐다.

```powershell
Set-Content .\hello.txt 'hello'
curl.exe -F 'file=@hello.txt;type=text/plain' http://127.0.0.1:8081/upload
```

![사용자 경로를 가린 PowerShell 화면: curl.exe로 TXT 파일을 보내고 7바이트 응답 확인](../assets/posts/frontier-go-file-share/curl-upload-redacted.png)

그다음에는 연습용 서버에 `uploads` 디렉터리를 만들고 `os.OpenFile`과 `io.Copy`로 실제 파일을 저장했다. 파일명과 크기가 응답에 찍히는 것과 디스크에 파일이 남는 것을 각각 확인했다.

최종 서버의 `POST /api/upload`는 먼저 `Authorization: Bearer ...`를 읽는다. 서버가 가진 토큰과 길이를 확인하고 `subtle.ConstantTimeCompare`로 비교한 뒤에야 파일 내용을 처리한다. 요청 전체를 11 MiB로 제한하고 multipart를 파싱한다.

```go
r.Body = http.MaxBytesReader(w, r.Body, maxRequestSize)
if err := r.ParseMultipartForm(1 << 20); err != nil {
    http.Error(w, "invalid or oversized upload", http.StatusRequestEntityTooLarge)
    return
}
if r.MultipartForm != nil {
    defer r.MultipartForm.RemoveAll()
}
```

여기서 `1 << 20`은 `ParseMultipartForm`이 메모리에 보관할 양의 기준이고 파일 크기 상한 자체는 아니다. 요청 전체 상한은 `MaxBytesReader`, 파일 하나의 상한은 별도 10 MiB 검사로 둔다. `file` 필드 하나만 허용하고, 추가 폼 값이나 빈 파일도 거부한다. multipart 파싱에 성공해 생긴 임시 파일은 요청이 끝날 때 정리한다. **웹 화면의 `FormData`와 `curl.exe -F`가 모두 이 핸들러로 들어온다.**

## 확장자·MIME·실제 내용을 함께 검사하기 {#validation}

처음에는 “파일 이름이 `.png`면 PNG겠지?”라고 생각하기 쉬웠다. 하지만 보내는 사람이 파일명과 요청의 `Content-Type`을 둘 다 바꿀 수 있다. 그래서 최종 서버에서는 다음 세 값을 비교했다.

1. 파일명의 확장자: 허용 목록에 있는가?
2. 업로드 요청이 선언한 MIME 타입: 그 확장자에 맞는가?
3. 파일의 앞부분에서 감지한 MIME 타입: 실제 내용도 맞는가?

학습용 서버에서는 TXT와 PNG만 허용했다. 최종 서비스에서는 TXT, PDF, PNG, JPG/JPEG를 허용하고 파일 크기를 10 MiB 이하로 제한했다. 요청 전체에도 상한을 둬 너무 큰 업로드가 파싱 단계부터 들어오지 않게 했다. `mime.ParseMediaType`을 쓴 이유는 `text/plain; charset=utf-8`처럼 부가 정보가 붙어도 기본 MIME 타입을 비교하기 위해서다.

```go
ext := strings.ToLower(filepath.Ext(name))
expected, ok := allowedTypes[ext]
declared, _, err := mime.ParseMediaType(fh.Header.Get("Content-Type"))
// 허용 확장자가 아니거나 선언한 MIME이 다르면 거부한다.

detected, _, err := mime.ParseMediaType(http.DetectContentType(head[:n]))
// 파일 앞부분에서 감지한 MIME도 expected와 비교한다.
```

`http.DetectContentType`은 파일의 처음 최대 512바이트를 참고한다. 이 부분을 읽은 뒤 `Seek(0, io.SeekStart)`로 위치를 되돌려야 저장할 때 파일 앞부분이 빠지지 않는다.

이 검사가 말로만 있는지 직접 확인하고 싶었다. 내용은 일반 텍스트인 `fake.png`를 만들고 PNG라고 선언해 **공개 주소의** `/api/upload`에 보냈다. 서버는 `415 Unsupported Media Type`과 `file content does not match extension`을 반환했다. 즉 확장자와 선언만 맞춰도 실제 내용이 다르면 저장되지 않는다.

![사용자 경로를 가린 공개 주소 응답: 가짜 PNG 업로드가 415로 거부됨](../assets/posts/frontier-go-file-share/public-fake-png-rejected-redacted.png)

허용하지 않은 `.html` 확장자를 지정해 같은 공개 주소로 보냈을 때도 `415`와 `file extension not allowed`가 나왔다. 다만 이 방식은 **파일 형식을 대략 판별하는 검사**다. PDF나 이미지 안의 모든 악성 내용을 찾아내는 검사는 아니다. 링크를 열었을 때 다운로드를 유도하고 브라우저의 유형 추측을 막기 위해 `Content-Disposition: attachment`와 `X-Content-Type-Options: nosniff`도 설정했다.

## 원본 파일명을 저장 경로로 쓰지 않기 {#path}

업로드한 이름을 그대로 저장 경로에 붙이면 `../` 같은 경로 문자 때문에 예상 밖 위치에 파일이 생길 수 있다. 최종 서버는 원본 이름의 길이와 경로 문자를 먼저 검사한다. 하지만 가장 중요한 것은 **실제 저장 파일명을 원본 이름으로 만들지 않는 것**이다. `crypto/rand`에서 16바이트를 뽑아 32자리 16진수 ID로 바꾸고, 그 ID만 저장 경로에 쓴다.

```go
idBytes := make([]byte, 16)
if _, err := rand.Read(idBytes); err != nil {
    http.Error(w, "server error", http.StatusInternalServerError)
    return
}
id := hex.EncodeToString(idBytes)
path := filepath.Join(s.dataDir, id)
out, err := os.OpenFile(path, os.O_WRONLY|os.O_CREATE|os.O_EXCL, 0600)
```

`O_EXCL`은 같은 이름의 파일이 이미 있으면 덮어쓰지 않게 한다. 파일 내용은 `io.Copy(out, io.LimitReader(in, maxFileSize+1))`로 복사하고 실제로 복사한 바이트 수가 기대한 크기와 같은지 확인한다. 실패하면 부분 파일을 제거한다. 저장에 성공하면 `<ID>.json`에 원래 이름, MIME, 크기를 기록한다.

```text
data/
  <ID>         ← 실제 파일 바이트
  <ID>.json    ← {"name":"hello.txt","type":"text/plain","size":7}
```

`<ID>`는 설명용 자리표시자다. 저장 디렉터리를 웹 정적 파일 경로로 공개하지 않았다. 아래 연습용 서버 화면에서도 `hello.txt`가 원래 이름 대신 임의 ID로 저장되고 크기가 7바이트인 것을 볼 수 있다.

![사용자 경로를 가린 저장 결과: 파일이 원본 이름 대신 무작위 ID로 보관됨](../assets/posts/frontier-go-file-share/random-id-storage-redacted.png)

공개 주소에 `/files/not-an-id`를 요청했을 때는 `404 Not Found`가 돌아왔다. 자동 테스트에서는 저장 디렉터리 바깥에 시험 파일을 두고 `../outside`처럼 경로를 벗어나려는 ID를 직접 전달해도 404가 되는지 확인했다. 공개 주소에서 임의 문자열이 거부되는 것과 코드의 경로 검사가 작동하는 것을 각각 확인한 셈이다.

## 공유 링크로 내려받고 오류를 고치기 {#download}

저장에 성공하면 서버가 `201 Created`와 `{"url":"..."}` JSON을 돌려준다. 링크는 `PUBLIC_BASE_URL + "/files/" + id`로 만든다. 다운로드 핸들러는 ID가 `^[a-f0-9]{32}$` 형식인지 먼저 확인한다. 맞지 않거나 파일이 없으면 404다. 맞으면 `<ID>.json`에서 원래 이름·MIME·크기를 읽고 `<ID>` 파일을 연다.

```go
id := r.PathValue("id")
if !validID.MatchString(id) {
    http.NotFound(w, r)
    return
}
// 메타데이터와 파일을 읽은 뒤
w.Header().Set("Content-Type", meta.Type)
w.Header().Set("Content-Disposition",
    mime.FormatMediaType("attachment", map[string]string{"filename": meta.Name}))
w.Header().Set("X-Content-Type-Options", "nosniff")
w.Header().Set("Cache-Control", "private, no-store")
if r.Method != http.MethodHead {
    io.Copy(w, f)
}
```

실제 코드에는 `Content-Length` 설정과 파일 열기 오류 처리도 있다. `HEAD` 요청은 헤더만 보내고 파일 바이트는 보내지 않는다. 학습용 서버에서 처음 다운로드할 때 나는 링크 자리표시자인 `복사한_공유_링크`를 그대로 `curl.exe`에 입력했다. 당연히 존재하지 않는 호스트를 찾으려 했고 `downloaded.txt`도 생성되지 않았다. 서버가 안 되는 줄 알았지만, 먼저 **응답에 나온 진짜 링크를 넣었는지** 봐야 했다.

서버가 돌려준 실제 링크로 다시 요청하자 7바이트 파일을 내려받을 수 있었다. 원본 `hello.txt`와 다운로드한 파일의 SHA-256 해시도 같았다. 최종 서버를 로컬에서 처음부터 끝까지 시험하려면 응답의 URL을 그대로 다음 명령에 이어 쓰면 된다.

```powershell
$base = 'http://127.0.0.1:8080'
$upload = curl.exe -sS -H "Authorization: Bearer $env:UPLOAD_TOKEN" -F 'file=@hello.txt;type=text/plain' "$base/api/upload" | ConvertFrom-Json
$upload.url
curl.exe --fail-with-body -L -o .\downloaded.txt "$($upload.url)"
Get-FileHash .\hello.txt -Algorithm SHA256
Get-FileHash .\downloaded.txt -Algorithm SHA256
```

최종 서비스에서는 저장된 메타데이터의 원래 파일명을 다운로드 이름으로 제시한다. 하지만 실제 디스크 파일명은 계속 난수 ID다. **저장 경로, 사용자에게 보이는 다운로드 이름, 공유 URL**을 따로 다뤄야 한다는 점이 이 과정에서 가장 중요하게 느껴졌다.

## 웹 화면과 임시 공개 주소에서 확인한 것 {#public}

로컬에서 `127.0.0.1`로 되는 것과 외부에서 되는 것은 다른 문제였다. 내가 만든 최종 사이트에는 브라우저 업로드 화면과 `POST /api/upload` API가 함께 있고, 둘 다 같은 서버 검사를 거친다. 업로드에는 서버가 설정한 토큰이 필요하다. 반면 링크를 받은 사람은 토큰 없이 파일을 내려받을 수 있다. 그래서 민감한 파일은 올리지 않아야 한다.

```powershell
$base = 'https://preference-virtual-marketplace-retain.trycloudflare.com'
$upload = curl.exe -sS -H "Authorization: Bearer $env:UPLOAD_TOKEN" -F 'file=@hello.txt;type=text/plain' "$base/api/upload" | ConvertFrom-Json
curl.exe --fail-with-body -L -o .\downloaded.txt "$($upload.url)"
```

위 예시를 재현하려면 서버에 설정한 것과 같은 업로드 토큰을 PowerShell의 `$env:UPLOAD_TOKEN`에 넣어야 한다. 실제 토큰 값은 글이나 스크린샷에 적지 않았다.

외부 접속을 시험하려고 먼저 Go 서버를 켜 두고, 다른 터미널에서 Cloudflare Quick Tunnel을 연결했다.

```powershell
cloudflared tunnel --url http://127.0.0.1:8080
```

터널이 발급한 `https://...trycloudflare.com` 주소를 `PUBLIC_BASE_URL`로 넣고 **Go 서버를 다시 시작해야** 업로드 응답의 공유 링크도 공개 주소로 나온다. 접속 흐름은 **외부 브라우저 → 임시 HTTPS 주소 → 내 PC의 터널 프로세스 → Go 서버 8080 포트**다.

[2026년 12월 4일 테스트에 사용한 임시 주소](https://preference-virtual-marketplace-retain.trycloudflare.com/)에서 내가 만든 파일 선택 화면과 공유 링크가 보였다. 같은 공개 주소에 `curl.exe`로 가짜 PNG를 보내면 415, 허용하지 않은 `.html` 확장자를 보내면 415, 잘못된 다운로드 ID를 요청하면 404가 나왔다. 정상 TXT 업로드에서도 공유 링크를 받았다. 되는 사례와 막히는 사례를 둘 다 확인하니 화면만 보고 “잘 된다”고 말하는 것보다 확실했다.

![개인 파일명이 보이던 브라우저 팝업을 제거한 웹 업로드 화면과 임시 공유 링크](../assets/posts/frontier-go-file-share/web-ui-redacted.png)

`go test ./...`와 `go vet ./...`도 통과했다. 자동 테스트는 정상 업로드·다운로드, 잘못된 토큰, 확장자·MIME·내용 불일치, 빈 파일, 크기 초과, 잘못된 ID, 경로 이탈 시도를 다룬다.

> [!NOTE] 현재 배포 상태
> 위 `trycloudflare.com` 주소는 PC와 Go 서버, 터널 프로세스가 켜져 있을 때만 동작하는 임시 주소다. 공개 HTTPS 주소를 통해 요청이 도착하는 것은 확인했지만, 휴대전화 데이터망 같은 독립된 외부 네트워크에서의 확인과 영속 저장 공간이 있는 서버 배포는 남았다. `Dockerfile`과 `Caddyfile.example`은 상시 배포를 위한 예시로 준비했을 뿐, 지금 운영 중인 서버라는 뜻은 아니다. 미션 제출용 글에는 지속적으로 접속 가능한 서버를 마련한 뒤 최종 주소와 외부 네트워크에서 확인한 결과를 업데이트해야 한다.

## 이 블로그 글을 올린 곳 {#blog}

지금 읽고 있는 블로그는 파일 공유 앱과 별개의 GitHub Pages 정적 사이트다. 글은 `content/frontier-go-file-share.md`에 Markdown으로 쓰고, 블로그의 `tools/build-blog.mjs`로 `posts/frontier-go-file-share.html`을 생성해 게시했다. 그래서 블로그는 Go 서버나 터널이 꺼져도 읽을 수 있다. 반대로 이 글이 보인다고 파일 업로드 사이트가 항상 동작하는 것은 아니다. 이번에 가장 헷갈리기 쉬웠던 두 주소의 차이다.

## 이번에 배운 점 {#lessons}

처음엔 “파일 업로드 사이트”가 업로드 버튼 하나면 끝날 줄 알았다. 만들어 보니 버튼은 시작일 뿐이었다. HTML이 파일을 고르게 하고, JavaScript가 요청을 만들고, Go 핸들러가 토큰과 파일을 검사하고, 디스크에 안전한 이름으로 저장하고, 다른 핸들러가 다시 내보낸다. 이제 각 부분이 어느 파일에 있는지 설명할 수 있다. 터미널의 성공 문구만 볼 게 아니라 실제 저장 파일과 내려받은 파일도 확인해야 한다는 점도 배웠다.

특히 `accept=".png"` 같은 화면 설정과 서버의 검증은 역할이 다르다는 점이 남았다. 화면에서 안 보이게 해도 `curl`로 직접 요청할 수 있으니 서버가 끝까지 검사해야 한다. 반대로 서버만 만들어 두고 화면을 연결하지 않으면 웹에서 쓸 수 있는 사이트가 되지 않는다. 다음 단계는 임시 터널을 지속 가능한 배포 환경으로 옮기고, 독립된 외부 네트워크에서 다시 확인한 주소를 이 글에 남기는 것이다.

## 참고 자료 {#references}

- [Go net/http 문서](https://pkg.go.dev/net/http)
- [Go mime/multipart 문서](https://pkg.go.dev/mime/multipart)
- [OWASP File Upload Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/File_Upload_Cheat_Sheet.html)
