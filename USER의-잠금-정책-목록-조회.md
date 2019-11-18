## URL
[GET]~/api/locks

 메소드 | 파라미터명 | 설명
------| ----------|-----
header | Content-Type| application/json
header | token | token

### response example
<pre><code>
{
    "status": 200,
    "success": true,
    "message": "USER의 잠금 정책 조회 성공",
    "data": [
        {
            "user_idx": 1,
            "lock_idx": 3,
            "name": "잠금정책3",
            "configuration": "https://www.naver.com",
            "start_time" : "13:00:00",
            "end_time" : "21:00:00",
        },
        {
            "user_idx": 1,
            "lock_idx": 8,
            "name": "잠금정책8",
            "configuration": "https://www.naver.com",
            "start_time" : "13:00:00",
            "end_time" : "19:30:00",
        }
    ]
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