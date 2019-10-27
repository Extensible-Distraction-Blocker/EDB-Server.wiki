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

### 등록에 실패한 경우
<pre><code>{
    "success": false,
    "message": "이미 등록한 외부서비스입니다."
}
</code></pre>
