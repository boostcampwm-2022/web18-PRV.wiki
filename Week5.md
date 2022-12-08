# ☀️주간 계획
# 📝FE
- 그래프 차트 노드 hover 시 노드 강조 및 좌측 논문 정보 강조
- 그래프 자식 노드 클릭 시 N Depth 렌더링
- 그래프 차트 노드 순차적 랜더링
- API 호출 후, Tick으로 업데이트 정보 요청
- 차트 랜더링 좌표 계산 성능 개선 (challenge)

# 📝BE
- issue 내용 해결
- test 코드 추가 작성
- 인기 검색어 인코딩 문제 해결
- 기타 버그 해결
- 검색엔진 성능 개선
- 외부 API Too Many Request 해결
# 📕월
- 인기 검색어 인코딩 문제 해결
- 외부 API Too Many Request 해결
- 검색엔진 성능 개선
- 그래프 차트 노드 hover 시 노드 강조 및 좌측 논문 정보 강조
- 그래프 자식 노드 클릭 시 N Depth 렌더링

# 📗화
- test 코드 추가 작성
- issue 내용 해결
- 검색엔진 성능 개선
- 그래프 차트 노드 hover 시 노드 강조 및 좌측 논문 정보 강조
- 그래프 자식 노드 클릭 시 N Depth 렌더링

# 📘수
- 검색엔진 성능 개선
- test 코드 추가 작성
- 그래프 차트 노드 순차적 랜더링
- API 호출 후, Tick으로 업데이트 정보 요청

# 📙목
- 검색엔진 성능 개선
- 그래프 차트 노드 순차적 랜더링
- 기타 버그 해결
- API 호출 후, Tick으로 업데이트 정보 요청
# 금
- 회고

> 버그 및 디버깅 작업은 6주차에 더 심층적으로 다룰 예정


# Day22(Online)
- 그래프 자식 노드 클릭 시 N Depth 렌더링
- 그래프 차트 노드 hover 시 노드 강조 및 좌측 논문 정보 강조 => 조금 더 학습이 필요
- elasticsearch data 선택 => 우리가 DB를 확보하는 것도 의미가 있으니까~
- 1depth도 욕심이었다.
- elasticsearch 자동완성로직 수정
- 이슈 쳐내기

# Day23 (Online)
## 완료된 일
- 차트 노드 hover시 노드 강조 및 좌측 논문 정보 강조 (완료)
- elasticsearch 자동완성로직 수정 => 하기 위해서는 저장 방식을 다시 짜야 함 (현상 유지)
- search 테스트 코드
- 그래프 자식 노드 클릭시 1depth 렌더링 (완료)
- production 서버 오픈 (완료)

## 해야하는 일
- 그래프 차트 노드 순차적 랜더링
- 그래프 자식 노드 추가 렌더링 시 노드끼리의 관계를 추가적으로 계산해야함

# Day24(Online)
- unknown 최대한 제거하기
- github action 마무리 설정

## 해야하는 일
- unknown 최대한 제거하기
- title html 태그 포함 삭제 처리
- author, title 길이 제한
- FE overflow 처리
- Author(s), published 대문자 처리
- 이미 클릭한 노드를 클릭 시 좌측에 논문 정보 변경
- hover한 노드의 주변 링크 bold 처리
- about page는 노션 링크로 대체
- footer email 추가 (카카오톡 오픈채널)
- FE 환경변수 추가