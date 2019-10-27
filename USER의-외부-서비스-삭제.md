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

### 삭제 에러
<pre><code>{
    "status": 200,
    "success": false,
    "message": "외부 서비스 삭제 에러"
}
</code></pre>
