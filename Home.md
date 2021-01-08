Welcome to the Brainwave_WebViewer wiki!
# 요구사항 정리 
| 분류 | 소분류 | 사전 조건 | 기능 | 비고 |
|--|--|--|--|--|
|회원관리| 일반 로그인 | 미로그인 | ID/PW 로그인 후 사용자 개별 토큰 발급 | |
|| 회원 가입| 비회원| 회원 정보를 기반으로 가입 진행 | Database에 회원 정보 등록 시 pw 암호화 | 
|| 일반 로그아웃 | 로그인 | 토큰 기간 만료 및 로그아웃 버튼 클릭시 로그아웃 | |
|| 이메일 인증 | 회원 또는 비회원 | 사용자 당 계정 1개 생성 가능 | SMTP 사용해서 이메일 인증 진행 | 
|Backend| 설정 및 환경 세팅 | | 	백엔드와 관련된 인프라 구축 | |
|| Database || MySQL 사용 예정 | Database 논리/물리 모델 문서화 | 
|| Node.js || Framework | swagger? |
|데이터 리스트 관리| 사용자 별 데이터 리스트 | 로그인 | 사용자 별 저장 된 데이터 리스트 제공| |
|그래프 컨트롤| play | 로그인 및 데이터 선택 완료 | 선택된 데이터 재생 |
||pause| play 상태 | 재생 중인 데이터 일시정지|
||stop| play or pause | 데이터 처음 상태로 복귀 |
|| Bit Rate | 데이터 로드 | 데이터 재생 속도 설정 | 


# API 

처음 화면: 로그인 화면 
"/": 메인 화면 - cookie 있으면 바로 로그인
"/login": ID, Password, 회원가입, 로그인 버튼 
"/login_process": 로그인 버튼 누를시 -> "/" redirect
"/signIn": 회원가입 페이지 - email - verify(?), password
"/signIn_process": 회원가입 완료 -> "/login" redirect



