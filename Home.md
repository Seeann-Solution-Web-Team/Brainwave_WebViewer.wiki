Frontend: React.js

Backend: Node.js, MySQL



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
: 메인 화면 - cookie 있으면 바로 로그인
- POST /user/account/auth: 로그인 API
- POST /user/account/signup: 회원가입 API
- GET /user/account/check-duplicate/id/{id}: 이메일 중복 체크 API

태블릿 전용 
- Data upload page 
 - 로그인 시 데이터 페이지로 redirect
 - 업로드, 삭제, select, 제목수정
 - 업로드시 제목, 파일이름, 날짜(현재)

그래프 컨트롤
 - 채널 선택 (텍스트 박스) 컴마 분리
 - 플레이, 정지, 리셋 (포커스 중간)
 - 채널 번호 그래프 마다 
 - 그래프 레이아웃 
추후 추가
 - 그래프 타임 스탬프 
 - 필터 
 - 스케일 보정 (timerange)
 - 접었다 피는 사이드 바


