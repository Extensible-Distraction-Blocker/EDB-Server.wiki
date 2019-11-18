## URL
[POST]~/api/locks/:lockIdx

 메소드 | 파라미터명 | 설명
------| ----------|-----
header | Content-Type| application/json
header | token |  token
params | lockIdx | lock plugin Idx


### response example
<pre><code>{
    "status": 200,
    "success": true,
    "message": "잠금 정책 등록 성공"
}
</code></pre>

### 이미 등록한 경우
<pre><code>{
    "success": false,
    "message": "이미 등록한 잠금 정책입니다."
}
</code></pre>

### 필요한 값이 보내지지 않은 경우
<pre><code>{
    "status": 400,
    "success": false,
    "message": "필요한 값이 없습니다."
}
</code></pre>

### 서버 내부 오류
<pre><code>{
    "status": 500,
    "success": false,
    "message": "서버 내부 오류"
}
</code></pre>