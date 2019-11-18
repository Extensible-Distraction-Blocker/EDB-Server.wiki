## URL
[DELETE]~/api/external/:externalIdx

 메소드 | 파라미터명 | 설명
------| ----------|-----
header | Content-Type| application/json
header | token | token
params | externalIdx |  external service Idx


### response example
<pre><code>{
    "status": 200,
    "success": true,
    "message": "외부 서비스 삭제 성공"
}
</code></pre>

### 삭제할 외부서비스가 존재하지 않는 경우
<pre><code>{
    "status": 200,
    "success": false,
    "message": "갖고 있는 외부 서비스가 존재하지 않습니다."
}
</code></pre>

### 필요한 값이 잘못된 경우
<pre><code>{
    "status": 400,
    "success": false,
    "message": "필요한 값이 없습니다."
}
</code></pre>

### 필요한 값이 모두 보내지지 않는 경우
<pre><code>{
    "status": 400,
    "success": false,
    "message": "필요한 값이 잘못되었습니다."
}
</code></pre>

### 서버 내부 오류
<pre><code>{
    "status": 500,
    "success": false,
    "message": "서버 내부 오류"
}
</code></pre>
