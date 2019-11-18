## URL
[POST]~/api/external/:externalIdx

 메소드 | 파라미터명 | 설명
------| ----------|-----
header | Content-Type| application/json
header | token |  token
params | externalIdx | external service Idx


### response example
<pre><code>{
    "status": 200,
    "success": true,
    "message": "외부 서비스 등록 성공"
}
</code></pre>

### 이미 등록한 외부서비스인 경우
<pre><code>{
    "success": false,
    "message": "이미 등록한 외부서비스입니다."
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