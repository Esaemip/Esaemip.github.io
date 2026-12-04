---
title: Go 파일 공유 사이트 만들기: 터미널 오류부터 공개 링크까지
slug: frontier-go-file-share
category: development
date: 2026-12-04
description: PowerShell에 Go 코드를 잘못 입력한 날부터 업로드 화면, Go 서버, 공개 공유 링크를 연결하기까지의 기록.
label: Frontier Mission
cover: ../assets/posts/frontier-go-file-share/web-ui-redacted.png
---

## 미션을 시작하며 {#start}

처음에는 `func main()`을 PowerShell 창에 그대로 입력했다. 화면에는 `'(' 뒤에 식이 와야 합니다` 같은 오류가 줄줄이 떴다. Go 코드를 입력할 곳이 아니었다. 코드는 `main.go` 파일에 저장하고, PowerShell에서는 그 파일을 실행하는 `go run .`을 입력해야 했다. 파일 공유 사이트를 만들기 전에 터미널과 소스 파일의 차이부터 익혔다.

미션은 Go로 파일 업로드와 공유 기능을 만들고, 웹 화면과 `curl`에서 모두 사용해 보는 것이었다. 파일을 안전한 경로에 저장하고, 확장자와 MIME 타입을 검사하고, 외부에서 열 수 있는 공유 링크도 만들어야 했다. 이 글에는 연습용 서버에서 시작해 화면과 업로드 API를 연결하고, 임시 공개 주소로 시험한 과정을 적었다.

폴더가 둘이라 먼저 구분해 둔다. `go-web-practice`는 `127.0.0.1:8081`에서 요청을 받아 보는 연습용 서버다. `frontier-go-share`는 업로드 화면과 공유 링크까지 붙인 파일 공유 앱이다. 아래 터미널 사진 중에는 연습 서버 화면이 있고, 공개 주소에서 받은 415·404 응답은 파일 공유 앱의 결과다. 코드 초안을 만드는 데 AI 도움을 받았다. 나는 이해되지 않는 부분을 다시 물어보고, 명령을 실행해 응답과 저장 파일을 확인했다. 사진에 보이던 개인 경로 등은 가렸다.

## 첫 단계: HTTP 요청을 눈으로 보기 {#http}

Go 표준 라이브러리 `net/http`에서 `HandleFunc`로 함수를 등록하면, 브라우저 요청이 들어올 때 그 함수가 실행된다. 처음에는 복잡한 화면을 만들지 않고 요청의 경로와 메서드만 출력했다. 서버를 실행한 창은 요청을 기다리게 두고, 새 PowerShell 탭이나 브라우저에서 접속했다.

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
| `Dockerfile`, `Caddyfile.example` | 나중에 상시 서버로 옮길 때 참고할 배포 예시 |

파일을 올린 뒤 다시 받기까지의 경로는 다음과 같다.

```text
브라우저 또는 curl
  → Go 서버의 주소별 핸들러
  → POST /api/upload : 파일 검사 후 data/<ID>와 data/<ID>.json 저장
  → 201 응답의 공유 URL
  → GET /files/<ID> : 저장한 파일을 첨부 파일로 내려줌
```

공개 주소로 시험할 때는 Cloudflare Quick Tunnel이 외부 요청을 내 PC의 Go 서버에 전달한다. 이 글이 올라간 GitHub Pages는 별도다. 블로그는 Go 서버가 꺼져도 열리지만, 임시 파일 공유 주소는 서버와 터널이 켜져 있어야 동작한다.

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

로컬에서는 `frontier-go-share` 폴더에서 업로드 토큰을 설정하고 `go run .`을 실행한다. 아래는 다시 실행할 때 쓸 수 있는 PowerShell 예시다. 매번 새 난수 토큰을 만들며, 실제 사용한 값은 공개하지 않았다.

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

사이트 화면은 `ui.go`에 썼다. `homeHTML` 문자열 안의 HTML에 제목, 업로드 토큰 칸, 파일 선택칸, 버튼, 결과 영역을 놓았다. 같은 문자열 안의 CSS로 카드를 가운데 배치하고 폭과 여백을 정했다. 따로 화면을 빌드하거나 배포하는 과정은 없다. 브라우저가 `/`을 요청하면 Go의 `s.home`이 이 HTML을 보낸다.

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

버튼을 누르면 `ui.go`의 `appJS`가 파일을 `FormData`에 담고 `/api/upload`로 보낸다. 업로드 토큰은 `Authorization` 헤더에 넣는다. 응답으로 `{ "url": "..." }`이 오면 결과 영역에 링크를 만든다.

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

업로드 중에는 버튼을 비활성화하고, 실패하면 서버가 돌려준 오류 문구를 보여 준다. 링크 주소는 `textContent`로 넣어 HTML로 실행되지 않게 했다. 파일 선택칸의 `accept`는 선택 가능한 확장자를 화면에 보여 주는 설정일 뿐이다. `curl`에서는 이 화면을 거치지 않으므로 확장자와 파일 내용은 서버에서도 검사해야 한다. 토큰 칸의 `type="password"`는 입력한 글자를 가리고, 실제 인증은 서버가 헤더를 확인할 때 한다. 이 화면은 토큰을 브라우저의 로컬 저장소에 기록하지 않는다.

화면의 버튼과 PowerShell의 `curl.exe`는 모두 같은 `POST /api/upload`로 파일을 보낸다. 서버의 업로드 코드를 두 벌 만들 필요는 없었다.

## curl로 파일을 보내고 저장하기 {#upload}

연습 서버에서는 먼저 `POST /upload`를 만들고 `r.FormFile("file")`로 업로드한 파일을 읽었다. 응답에는 `hello.txt`, `7바이트`가 나왔다. 그런데 `uploads` 폴더에는 파일이 없었다. 코드를 보니 `io.Copy(io.Discard, file)`로 내용을 읽고 버리고 있었다. 요청을 받는 코드까지 만든 상태였고, 저장하는 코드는 아직 없었던 것이다.

PowerShell에서는 `curl`이 다른 명령의 별칭일 수 있어 `curl.exe`를 썼다. `-F`는 파일을 `multipart/form-data` 형식으로 보낸다. `Set-Content`로 만든 `hello.txt`에는 `hello` 뒤에 줄바꿈이 붙어 7바이트로 표시됐다.

```powershell
Set-Content .\hello.txt 'hello'
curl.exe -F 'file=@hello.txt;type=text/plain' http://127.0.0.1:8081/upload
```

![PowerShell에서 hello.txt를 보내고 파일명과 7바이트 응답을 확인한 화면](../assets/posts/frontier-go-file-share/curl-upload-redacted.png)

그다음 `uploads` 디렉터리를 만들고 `os.OpenFile`과 `io.Copy`로 파일을 저장했다. 응답에 파일명과 크기가 나온 것과 실제 디렉터리에 파일이 생긴 것은 따로 확인했다.

파일 공유 앱의 `POST /api/upload`에는 업로드 토큰을 추가했다. 서버는 `Authorization: Bearer ...` 헤더의 토큰을 길이와 함께 확인하고 `subtle.ConstantTimeCompare`로 비교한다. 그 뒤 요청 전체를 11 MiB로 제한하고 multipart 데이터를 읽는다.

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

`1 << 20`은 multipart 데이터를 메모리에 보관할 양의 기준이다. 업로드 크기 제한은 `MaxBytesReader`의 요청 전체 11 MiB와 별도의 파일 10 MiB 검사에서 한다. `file` 필드 하나만 받고 추가 폼 값이나 빈 파일은 거부한다. 파싱 과정에서 생긴 임시 파일은 요청이 끝나면 정리한다.

## 확장자·MIME·실제 내용을 함께 검사하기 {#validation}

파일 이름이 `.png`이고 요청에 `image/png`라고 적혀 있어도 내용이 PNG라는 보장은 없다. 둘 다 업로드하는 쪽에서 지정할 수 있기 때문이다. 서버에서는 세 가지를 맞춰 봤다.

1. 파일명의 확장자: 허용 목록에 있는가?
2. 업로드 요청이 선언한 MIME 타입: 그 확장자에 맞는가?
3. 파일의 앞부분에서 감지한 MIME 타입: 실제 내용도 맞는가?

연습 서버는 TXT와 PNG만 받았다. 파일 공유 앱에서는 TXT, PDF, PNG, JPG/JPEG를 허용하고 파일당 10 MiB까지만 받는다. `mime.ParseMediaType`으로 `text/plain; charset=utf-8`처럼 뒤에 정보가 붙은 값에서도 기본 MIME 타입을 꺼내 비교했다.

```go
ext := strings.ToLower(filepath.Ext(name))
expected, ok := allowedTypes[ext]
declared, _, err := mime.ParseMediaType(fh.Header.Get("Content-Type"))
// 허용 확장자가 아니거나 선언한 MIME이 다르면 거부한다.

detected, _, err := mime.ParseMediaType(http.DetectContentType(head[:n]))
// 파일 앞부분에서 감지한 MIME도 expected와 비교한다.
```

`http.DetectContentType`은 파일의 처음 최대 512바이트로 형식을 추정한다. 이 바이트를 읽고 난 뒤에는 `Seek(0, io.SeekStart)`로 파일 위치를 처음으로 돌린다. 그러지 않으면 저장할 때 이미 읽은 앞부분이 빠질 수 있다.

`fake.png`를 만들되 내용에는 `not a png`라는 텍스트를 넣었다. `curl.exe`에서 파일 이름을 PNG로, MIME도 `image/png`로 지정해 공개 주소의 `/api/upload`에 보냈다. 응답은 `415 Unsupported Media Type`, 내용은 `file content does not match extension`이었다. 확장자와 선언 MIME은 맞았지만 내용 검사에서 걸렸다.

![공개 주소에 가짜 PNG를 보냈을 때 415 응답이 나온 화면](../assets/posts/frontier-go-file-share/public-fake-png-rejected-redacted.png)

같은 주소에 `.html`이라는 파일명을 지정해 보내자 이번에는 `415`, `file extension not allowed`가 나왔다. 여기서 확인한 것은 허용 확장자 검사와 파일 앞부분의 형식 검사다. PDF나 이미지 내부의 악성 내용까지 판별하는 기능은 아니다. 다운로드 응답에는 `Content-Disposition: attachment`와 `X-Content-Type-Options: nosniff`도 넣었다.

## 원본 파일명을 저장 경로로 쓰지 않기 {#path}

업로드한 파일명을 그대로 저장 경로에 붙이지 않았다. 파일명에 `../` 같은 경로 문자가 들어오면 저장 위치가 달라질 수 있어서다. 서버는 원본 이름의 길이와 경로 문자를 검사한다. 실제 저장에는 `crypto/rand`로 만든 16바이트 난수를 32자리 16진수 ID로 바꿔 사용한다.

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

`<ID>`는 설명을 위한 표시다. `data` 디렉터리를 웹에서 바로 열 수 있는 정적 파일 폴더로 두지 않았다. 연습용 서버에서도 `hello.txt`가 원래 이름 대신 임의 ID로 저장됐고, 크기는 7바이트였다.

![업로드한 TXT 파일이 원래 이름 대신 임의 ID로 저장된 화면](../assets/posts/frontier-go-file-share/random-id-storage-redacted.png)

공개 주소에서 `/files/not-an-id`를 요청하자 `404 Not Found`가 나왔다. 자동 테스트에는 저장 디렉터리 밖에 시험 파일을 두고 `../outside` 같은 ID를 전달하는 경우도 넣었다. 이 요청 역시 404가 나오는지 검사했다.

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

실제 코드에는 `Content-Length` 설정과 파일 열기 오류 처리도 있다. `HEAD` 요청은 헤더만 보낸다. 연습 중 다운로드 명령에는 `복사한_공유_링크`라는 자리표시자를 그대로 입력한 적이 있다. `curl.exe`는 존재하지 않는 호스트를 찾으려다 실패했고, 이어서 실행한 `Get-Content downloaded.txt`도 파일이 없다는 오류를 냈다. 명령의 자리표시자를 실제 공유 URL로 바꿔야 했다.

실제 링크로 다시 요청한 로컬 검증에서는 7바이트 파일을 내려받았고, 원본 `hello.txt`와 내려받은 파일의 SHA-256 해시가 같았다. 파일 공유 앱을 로컬에서 다시 시험할 때는 응답의 URL을 다음 명령에 그대로 넣으면 된다.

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

로컬 주소인 `127.0.0.1`로 업로드가 되는 것까지 확인했다. 이제 다른 사람이 접속할 수 있는 주소가 필요했다. 이 앱은 브라우저의 업로드 버튼과 `curl.exe`가 같은 `POST /api/upload`를 사용한다. 업로드할 때는 토큰이 필요하지만, 공유 링크를 아는 사람은 토큰 없이 내려받을 수 있다. 테스트에는 `hello.txt`와 가짜 PNG처럼 공개해도 되는 파일을 사용했다.

```powershell
$base = 'https://preference-virtual-marketplace-retain.trycloudflare.com'
$upload = curl.exe -sS -H "Authorization: Bearer $env:UPLOAD_TOKEN" -F 'file=@hello.txt;type=text/plain' "$base/api/upload" | ConvertFrom-Json
curl.exe --fail-with-body -L -o .\downloaded.txt "$($upload.url)"
```

이 명령을 실행할 때는 서버에 설정한 업로드 토큰과 같은 값을 PowerShell의 `$env:UPLOAD_TOKEN`에 넣어야 한다. 토큰 값은 글이나 사진에 넣지 않았다.

Go 서버를 켜 둔 상태에서 다른 터미널로 Cloudflare Quick Tunnel을 실행했다.

```powershell
cloudflared tunnel --url http://127.0.0.1:8080
```

터널에서 받은 `https://...trycloudflare.com` 주소를 `PUBLIC_BASE_URL`로 설정하고 Go 서버를 다시 시작했다. 이 값을 바꾸지 않으면 업로드는 되더라도 응답 링크가 `localhost`를 가리킨다. 외부 요청은 임시 HTTPS 주소에서 터널 프로세스를 거쳐 내 PC의 8080 포트로 전달된다.

[2026년 12월 4일 시험에 사용한 임시 주소](https://preference-virtual-marketplace-retain.trycloudflare.com/)에서 파일 선택 화면을 열고 공유 링크를 받았다. 같은 주소에 `curl.exe`로 가짜 PNG와 `.html` 파일명을 보내자 각각 415가 나왔고, 잘못된 다운로드 ID에는 404가 나왔다. 정상 TXT 업로드에서는 `/files/` 주소가 담긴 응답을 받았다.

![브라우저에서 파일을 선택하고 임시 공개 주소의 공유 링크를 받은 화면](../assets/posts/frontier-go-file-share/web-ui-redacted.png)

`go test ./...`와 `go vet ./...`도 통과했다. 자동 테스트는 정상 업로드·다운로드, 잘못된 토큰, 확장자·MIME·내용 불일치, 빈 파일, 크기 초과, 잘못된 ID, 경로 이탈 시도를 다룬다.

> [!NOTE] 현재 배포 상태
> 이 `trycloudflare.com` 주소는 내 PC에서 Go 서버와 터널이 켜져 있을 때만 동작한다. 공개 HTTPS 주소로 요청이 도착하는 것까지 확인했다. 휴대전화 데이터망 같은 독립된 외부 네트워크에서 접속하는 시험과, PC를 꺼도 동작하는 서버 배포는 아직 하지 못했다. `Dockerfile`과 `Caddyfile.example`은 배포를 준비하며 넣은 예시 파일이다. 상시 운영 서버가 생기면 실제 주소와 외부 접속 결과를 이 글에 추가할 예정이다.

## 이 블로그 글을 올린 곳 {#blog}

이 글은 GitHub Pages에 올렸다. `content/frontier-go-file-share.md`에 글을 쓰고 `tools/build-blog.mjs`로 `posts/frontier-go-file-share.html`을 만든 뒤 게시했다. 블로그는 정적 파일이라 Go 서버나 터널이 꺼져 있어도 읽을 수 있다. 파일 업로드 화면은 위의 임시 주소에서만 열린다.

## 지금까지 확인한 것 {#lessons}

처음 업로드 요청의 응답에는 `hello.txt`, `7바이트`가 찍혔다. 하지만 그때 파일은 저장되지 않았다. `io.Discard`를 쓰던 코드를 저장 코드로 바꾸고, 디렉터리에 파일이 생기는 것까지 확인해야 했다. 다운로드도 마찬가지였다. `curl.exe` 명령이 실패했을 때는 서버보다 먼저 입력한 URL부터 확인했다.

화면의 파일 선택칸에서 허용 형식만 보이게 해도 `curl.exe`로는 다른 파일을 보낼 수 있다. 그래서 서버가 확장자, 선언 MIME, 실제 내용, 크기, 저장 경로를 확인하게 했다. 가짜 PNG의 415와 잘못된 ID의 404는 공개 주소에서도 확인했다. 아직 남은 일은 PC가 꺼져도 열리는 서버를 마련하고 다른 네트워크에서 실제로 접속해 보는 것이다.

## 참고 자료 {#references}

- [Go net/http 문서](https://pkg.go.dev/net/http)
- [Go mime/multipart 문서](https://pkg.go.dev/mime/multipart)
- [OWASP File Upload Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/File_Upload_Cheat_Sheet.html)
