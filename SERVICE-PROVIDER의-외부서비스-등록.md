## URL
[POST]~/api/external

 메소드 | 파라미터명 | 설명
------| ----------|-----
header | Content-Type| application/json
header | token |  token
body | name |  external service name
body | url |  external service URL
body | externalServiceDetailNames |  external service details


### request example
<pre><code>{
	"name":"외부서비스20",
	"url":"https://www.naver.com",
	"externalServiceDetailNames" : ["네임1","네임2","네임3"]
}
</code></pre>

### response example
<pre><code>{
    "status": 200,
    "success": true,
    "message": "외부 서비스 등록 성공"
}
</code></pre>

### 등록에 실패한 경우
<pre><code>{
    "status": 204,
    "success": false,
    "message": "외부 서비스 등록 실패"
}
</code></pre>

### 권한이 없는 경우
<pre><code>{
    "status": 204,
    "success": false,
    "message": "SERVICE PROVIDER 권한이 없습니다."
}
</code></pre>

### 이미 등록한 경우
<pre><code>{
    "success": false,
    "message": "이미 등록한 외부서비스입니다."
}
</code></pre>

### 필요한 값이 모두 보내지지 않는 경우
<pre><code>{
    "status": 400,
    "success": false,
    "message": "필요한 값이 없습니다."
}
</code></pre>

### 필요한 값이 잘못된 경우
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


