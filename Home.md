<html>
<body>
<!--StartFragment--><html><head></head><body><h3>✅ <strong>API 정리 표 (User, Ranking, GuestHouse, Coupon Controller)</strong></h3>
<p>🚀 <strong>각 <code inline="">Controller</code>에서 제공하는 API를 표로 정리했어!</strong><br>
📌 <strong>HTTP 메서드, 엔드포인트, 설명을 포함</strong></p>
<hr>
<h2><strong>🔥 API 전체 목록 (표 정리)</strong></h2>

Controller | HTTP Method | Endpoint | 설명
-- | -- | -- | --
UserController | POST | /users | 회원 가입
  | POST | /users/login | 로그인
  | GET | /users/{name} | 사용자 이름으로 사용자 정보 조회
RankingController | POST | /ranking/addRanking | 새로운 랭킹 추가
  | GET | /ranking/top3/{guestHouseId} | 특정 게스트하우스의 TOP 3 랭킹 조회
  | GET | /ranking/userRank/{userId} | 특정 유저의 게임 기록 조회
GuestHouseController | GET | /start | 랜덤한 게스트하우스를 선택하고 단어 변형 리스트 반환
  | GET | /end/{id} | 특정 ID의 게스트하우스 정보 조회
CouponController | GET | /coupons/getCouponsByUserId/{userId} | 사용자가 보유한 모든 쿠폰 조회
  | GET | /coupons/getCouponCountByUserId/{userId} | 사용자가 보유한 쿠폰 개수 조회
  | POST | /coupons | 새로운 쿠폰 추가


<hr>
<h2><strong>🔥 발표할 때 유용한 API 설명</strong></h2>
<p>💡 <strong>각 API가 하는 역할을 간단하게 설명하면 발표에서 도움이 돼!</strong></p>
<h3><strong>📌 1. User API</strong></h3>
<ul>
<li><strong>사용자 등록 (<code inline="">POST /users</code>)</strong> → 사용자가 회원 가입할 때 사용</li>
<li><strong>로그인 (<code inline="">POST /users/login</code>)</strong> → 입력한 ID, 비밀번호로 로그인</li>
<li><strong>유저 조회 (<code inline="">GET /users/{name}</code>)</strong> → 특정 사용자 정보를 불러옴</li>
</ul>
<hr>
<h3><strong>📌 2. Ranking API</strong></h3>
<ul>
<li><strong>랭킹 추가 (<code inline="">POST /ranking/addRanking</code>)</strong> → 게임 플레이 기록을 저장</li>
<li><strong>게스트하우스별 랭킹 (<code inline="">GET /ranking/top3/{guestHouseId}</code>)</strong> → 특정 게스트하우스에서 상위 3명의 기록을 조회</li>
<li><strong>유저의 기록 조회 (<code inline="">GET /ranking/userRank/{userId}</code>)</strong> → 특정 사용자의 게임 플레이 기록을 조회</li>
</ul>
<hr>
<h3><strong>📌 3. GuestHouse API</strong></h3>
<ul>
<li><strong>게임 시작 (<code inline="">GET /start</code>)</strong> → 랜덤한 게스트하우스를 선택하고 게임을 위한 단어 변형 리스트를 반환</li>
<li><strong>게임 종료 (<code inline="">GET /end/{id}</code>)</strong> → 특정 <code inline="">guestHouseId</code>의 정보를 조회</li>
</ul>
<hr>
<h3><strong>📌 4. Coupon API</strong></h3>
<ul>
<li><strong>사용자가 보유한 쿠폰 조회 (<code inline="">GET /coupons/getCouponsByUserId/{userId}</code>)</strong></li>
<li><strong>사용자가 보유한 쿠폰 개수 조회 (<code inline="">GET /coupons/getCouponCountByUserId/{userId}</code>)</strong></li>
<li><strong>새로운 쿠폰 추가 (<code inline="">POST /coupons</code>)</strong></li>
</ul>
<hr>
<h3><strong>🚀 발표할 때 활용할 내용</strong></h3>
<ol>
<li><strong>API의 주요 역할을 설명</strong> → "이 API는 사용자가 게임을 진행하고, 랭킹을 기록하며 쿠폰을 얻을 수 있도록 합니다."</li>
<li><strong>요청 예시와 응답 예시를 추가</strong> → (예: <code inline="">"GET /ranking/top3/1"</code> → <code inline="">TOP 3 플레이어 정보 반환</code>)</li>
<li><strong>API 간 관계 설명</strong> → "유저가 게임을 하면 랭킹이 추가되고, 특정 랭킹을 기반으로 쿠폰을 받을 수도 있습니다."</li>
</ol>
<p>😊 <strong>이제 발표 자료에 API 정리한 표를 추가하고, 설명을 준비해보면 돼!</strong> 🚀<br>
추가 질문이 있으면 알려줘! 🎤✨</p></body></html><!--EndFragment-->
</body>
</html>