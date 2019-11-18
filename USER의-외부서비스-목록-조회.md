## URL
[GET]~/api/external/

 메소드 | 파라미터명 | 설명
------| ----------|-----
header | Content-Type| application/json
header | token |  token

### response example
<pre><code>{
    "status": 200,
    "success": true,
    "message": "외부 서비스 조회 성공",
    "data": [
        {
            "user_idx": 1,
            "external_service_idx": 3,
            "name": "외부서비스3",
            "url": "https://www.naver.com"
        },
        {
            "user_idx": 1,
            "external_service_idx": 8,
            "name": "외부서비스8",
            "url": "https://www.naver.com"
        }
    ]
}
</code></pre>

### 필요한 값이 보내지지 않는 경우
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
