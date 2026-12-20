# 오늘, 공유함 개발 기획안

**나의 계획부터 우리의 약속까지 오늘 하루를 함께하는 플래너**

오늘 화면에서 내 일정과 할 일을 확인하고 모임에서 맡은 준비도 함께 관리한다. 팀원은 회차를 열어 다음 모임 시간과 발표 자료를 찾을 수 있다.

[서비스 열기](https://oneul-shareroom.onrender.com/) | [Galaxy S25 시연 영상 · 48초](https://raw.githubusercontent.com/wiki/ljh8450/oneul-shareroom/26-12-15-assets/galaxy-tour.mp4) | [서비스 아키텍처](https://github.com/ljh8450/oneul-shareroom/wiki/서비스-아키텍처) | [12월 20일 변경 기록](https://github.com/ljh8450/oneul-shareroom/wiki/26%E2%80%9012%E2%80%9020) | [초기 개발 기획안](https://github.com/ljh8450/oneul-shareroom/wiki/초기-개발-기획안)

## 한 번의 모임이 다음 모임으로 이어지는 과정

독서 모임에서 다음 발표를 맡은 멤버를 예로 든다. 발표 날짜가 바뀌고 채팅이 길어져도 최신 일정과 발표 자료를 다시 찾을 수 있어야 한다.

| 시점 | 멤버가 하는 일 | 팀장이 하는 일 |
| --- | --- | --- |
| 모임 전 | 오늘에서 시간을 확인하고 지난 자료를 열어 발표를 준비한다. | 회차를 만들고 준비할 일과 자료를 정리한다. |
| 모임 중 | 통화 채팅에서 발표 자료를 보내고 질문을 남긴다. | 결정 사항이 담긴 말풍선에서 공지를 작성하고 회의록에 정리한다. |
| 모임 후 | 확정한 다음 일정과 내 준비를 확인한다. | 회의록을 공유하고 다음 회차의 시각과 담당자를 확정한다. |
| 다음 방문 | 내 담당 업무를 마치고 동료에게 응원을 보낸다. | 팀의 주간 달성 현황을 보고 남은 일을 조율한다. |

### 모바일과 데스크톱에서 오늘과 팀 업무 보기

휴대폰에서는 상단 메뉴에서 한 화면씩 골라 본다. 데스크톱에서는 같은 메뉴를 누르면 해당 위치로 이동한다. 팀의 **업무·응원**에서 **내 담당만**과 **진행 중**을 함께 선택하면 내가 진행 중인 일만 남는다.

![오늘의 일정과 월간 달력, 요일별 할 일과 루틴 완료 기록](https://raw.githubusercontent.com/wiki/ljh8450/oneul-shareroom/26-12-15-assets/planner-views.png?v=4b93c0b)

[오늘](https://github.com/ljh8450/oneul-shareroom/blob/main/docs/readme/today.png) · [월간 달력](https://github.com/ljh8450/oneul-shareroom/blob/main/docs/readme/calendar.png) · [주간 통계](https://github.com/ljh8450/oneul-shareroom/blob/main/docs/readme/week.png) · [AI 초안](https://github.com/ljh8450/oneul-shareroom/blob/main/docs/readme/ai.png) · [루틴](https://github.com/ljh8450/oneul-shareroom/blob/main/docs/readme/routine.png) · [팀 업무](https://github.com/ljh8450/oneul-shareroom/blob/main/docs/readme/team.png) · [데스크톱](https://github.com/ljh8450/oneul-shareroom/blob/main/docs/readme/desktop.png)

[48초 영상](https://raw.githubusercontent.com/wiki/ljh8450/oneul-shareroom/26-12-15-assets/galaxy-tour.mp4)은 2026년 12월 15일 Galaxy S25에서 예시 데이터로 촬영한 화면에 설명을 붙였다.

**오늘 → 회고**에서 돌아볼 일정을 고른다. 다른 날로 옮길 미완료 할 일은 따로 고르며 마감은 유지된다. **오늘 → 통계**에서 한 주 동안 실제로 마친 할 일과 루틴을 요일별로 볼 수 있다.

친구 추가에는 24시간 동안 한 명이 쓸 수 있는 QR과 링크를 사용한다. 친구 메모는 본인에게만 보인다. 팀장이 입력한 직책은 팀원에게 보이며 권한에는 영향을 주지 않는다.

## 제품 범위

| 상태 | 제공하는 경험 |
| --- | --- |
| 오픈 베타에서 개인이 쓰는 기능 | 개인 일정과 할 일, 루틴, 회고와 주간 통계, AI 초안, 집중 시간, 내 준비, 친구와 1대1 채팅, 팀 없이 보내는 일반 문의 |
| 오픈 베타에서 팀과 쓰는 기능 | 초대와 회차 준비, 업무와 주간 요약, 응원, 팀 채팅, 통화와 발표, 회차별 대화와 파일, 공지와 회의록 |
| 처음 시작할 때 | Google로 로그인한 뒤 오늘에서 일정을 등록하거나 팀에서 모임을 만든다. 첫 이용 안내는 프로필 설정 → 도움말에서 다시 열 수 있다. |

## 공유와 권한

- 개인 메모와 일정은 본인이 관리한다. 팀에 공유할 내용을 직접 고른다. 팀 업무는 개인 할 일과 별도로 관리한다.
- **친구 채팅**은 친구 추가 요청을 수락한 두 사람만 볼 수 있다. 친구 관계를 해제하면 두 사람 모두 이전 대화와 첨부를 다시 열 수 없다.
- **팀 채팅**은 팀 홈에서 연다. 평소 대화와 파일은 모임 회차가 바뀌어도 이어진다.
- **통화 채팅**은 회차 상세나 통화 화면에서 연다. 통화에 들어오지 않은 팀원도 해당 회차에서 대화와 첨부를 볼 수 있다. 팀장은 말풍선을 길게 누르거나 우클릭해 **공지로 등록**을 고른 뒤 내용과 수신자를 확인한다.
- **파일과 서식**은 세 채팅 모두 입력창 오른쪽 **+**에서 고른다. 파일 하나를 선택하고 이름과 크기를 확인한 뒤 전송한다. 파일은 보낸 대화에만 연결된다. 서식을 확인하려면 **마크다운 미리보기**를 누른다. 기존 회차 자료는 **통화 채팅 → + → 회차 파일 주고받기**에서 연다.
- 팀 내 응원은 받는 팀의 구성원이 함께 본다. 다른 팀에는 양쪽 팀장이 연결한 뒤 팀 이름과 정해진 문구만 전달한다. 연결 해제 후에는 새 응원을 보낼 수 없다.
- 일반 문의는 작성자와 서비스 관리자만 확인한다. 팀 관련 문의는 담당 범위를 가진 운영자가 처리한다.

## 다음 검증 기준

1. 새 멤버가 설명 없이 지난 자료를 찾고 다음 발표 준비를 오늘에 담을 수 있는지 관찰한다.
2. 모임 시각이 바뀌면 두 기기에서 같은 최신 일정을 확인하고 재접속 후에도 채팅과 파일이 유지되는지 확인한다.
3. 팀을 만들지 않은 사용자도 고객센터를 찾아 문의를 보내고 답변을 확인할 수 있어야 한다.

## 데일리 개발 기록

[프로젝트 README](https://github.com/ljh8450/oneul-shareroom) | [개발 설계 자료](https://github.com/ljh8450/oneul-shareroom/wiki/개발-설계-자료) | [기록 양식](https://github.com/ljh8450/oneul-shareroom/wiki/Daily-Log-Template)

- [26-12-20](https://github.com/ljh8450/oneul-shareroom/wiki/26%E2%80%9012%E2%80%9020) 다음 모임과 남은 준비, 응원 시각과 하트, 개인·모임 알림과 iPhone 설치 및 운영 푸시 점검
- [26-12-14](https://github.com/ljh8450/oneul-shareroom/wiki/26%E2%80%9012%E2%80%9014) 오픈 베타, 세 가지 채팅과 파일 공유, 공지 메뉴, 집중 시간과 팀 업무, 응원, 고객센터
- [26-12-13](https://github.com/ljh8450/oneul-shareroom/wiki/26%E2%80%9012%E2%80%9013) 오늘 첫 화면과 알림 개선 및 14일 새벽 후속 병합
- [26-12-12](https://github.com/ljh8450/oneul-shareroom/wiki/26%E2%80%9012%E2%80%9012) 모바일 빠른 입력과 회차 마무리
- [26-12-11](https://github.com/ljh8450/oneul-shareroom/wiki/26%E2%80%9012%E2%80%9011) 휴대폰 입력 부담과 운영자 장애 대응
- [26-12-10](https://github.com/ljh8450/oneul-shareroom/wiki/26%E2%80%9012%E2%80%9010) 운영 상태 확인과 양방향 화면 공유
- [26-12-07](https://github.com/ljh8450/oneul-shareroom/wiki/26%E2%80%9012%E2%80%9007) 갤럭시와 PC 회의 전사 및 발표 시연
- [26-12-05](https://github.com/ljh8450/oneul-shareroom/wiki/26%E2%80%9012%E2%80%9005) 지난 회차 자료와 개인 준비 공유
- [26-12-04](https://github.com/ljh8450/oneul-shareroom/wiki/26%E2%80%9012%E2%80%9004) 변경 시각 알림과 다음 회차 준비
- [26-12-03](https://github.com/ljh8450/oneul-shareroom/wiki/26%E2%80%9012%E2%80%9003) 개인 오늘 목록과 두 기기 스터디
- [26-12-02](https://github.com/ljh8450/oneul-shareroom/wiki/26%E2%80%9012%E2%80%9002) 회차 마무리와 다음 일정
- [26-12-01](https://github.com/ljh8450/oneul-shareroom/wiki/26%E2%80%9012%E2%80%9001) 팀 초대와 접근 권한
- [26-11-30](https://github.com/ljh8450/oneul-shareroom/wiki/26%E2%80%9011%E2%80%9030) 로그인과 팀 참여
- [26-11-29](https://github.com/ljh8450/oneul-shareroom/wiki/26%E2%80%9011%E2%80%9029) 두 사람의 스터디 준비 흐름
- [26-11-28](https://github.com/ljh8450/oneul-shareroom/wiki/26%E2%80%9011%E2%80%9028) 개인 계획과 팀 회차를 연결하는 방향으로 전환
- [26-11-23](https://github.com/ljh8450/oneul-shareroom/wiki/26%E2%80%9011%E2%80%9023) 서비스 이름과 초기 프로토타입
