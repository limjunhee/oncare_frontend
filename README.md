# 온케어(OnCare) – 프론트엔드

> 방문요양 센터를 위한 **요양보호사 자동 배정 · 일정 관리 웹 서비스**의 React 프론트엔드입니다.

![온케어 메인 화면](docs/images/screens/landing.webp)

![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)
![Vite](https://img.shields.io/badge/Vite-8-646CFF?logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-4-06B6D4?logo=tailwindcss&logoColor=white)
![React Router](https://img.shields.io/badge/React%20Router-7-CA4245?logo=reactrouter&logoColor=white)
![Axios](https://img.shields.io/badge/Axios-5A29E4?logo=axios&logoColor=white)

| 항목 | 내용 |
|---|---|
| 진행 기간 | 2026.09 ~ 2026.10 (4인 팀 프로젝트) |
| 백엔드 | [limjunhee/oncare_backend](https://github.com/limjunhee/oncare_backend) (Spring Boot · MySQL · Redis) |
| 사용자 역할 | 보호자 · 요양보호사 · 센터 관리자 · 시스템 관리자 |

<br>

## 목차
1. [프로젝트 소개](#1-프로젝트-소개)
2. [기술 스택](#2-기술-스택)
3. [담당 역할](#3-담당-역할)
4. [화면 구성](#4-화면-구성)
5. [서비스 흐름](#5-서비스-흐름)
6. [핵심 구현](#6-핵심-구현)
7. [트러블슈팅](#7-트러블슈팅)
8. [실행 방법](#8-실행-방법)
9. [프로젝트 구조](#9-프로젝트-구조)

<br>

## 1. 프로젝트 소개
한 번의 로그인으로 **역할에 맞는 화면**(보호자 · 요양보호사 · 관리자)으로 이동하고, 각 화면에서 방문 신청 → 배정 → 수락 → 방문 완료까지 처리합니다.

- **보호자 포털** : 수급자 등록, 서비스 신청, 방문 일정 · 기록, 요청 · 문의, 후기 작성
- **요양보호사 포털** : 가용시간 등록(시간표 드래그), 배정 수락 / 거절, 방문 완료, 업무 기록
- **관리자 화면** : 대시보드, 수급자 · 보호자 · 요양보호사 관리, 요청 관리(자동배정), 결원 관리, 문의 관리

<br>

## 2. 기술 스택
| 구분 | 기술 |
|---|---|
| Framework | React 19, React Router 7 |
| Build | Vite 8 (개발 서버 프록시로 백엔드 연결) |
| Styling | Tailwind CSS v4 |
| 통신 | axios (쿠키 기반 인증, `withCredentials`), @stomp/stompjs (채팅) |
| 차트 | recharts (관리자 대시보드) |

<br>

## 3. 담당 역할
**임준희** ([@limjunhee](https://github.com/limjunhee)) – 로그인 / 인증, 문의 응답 · 배정 변경 기능 개발(백엔드 · 프론트), 프로젝트 코드 통합

| 기능 | 파일 | 내용 |
|---|---|---|
| 로그인 | `App.jsx`, `auth/Login.jsx` | 로그인 요청, 쿠키 기반 로그인 상태 관리, 역할별 첫 화면 이동 |
| 보호자 이메일 인증 | `auth/Signup.jsx` | 인증 메일 발송 → 6자리 확인 → 인증 완료 후에만 가입 |
| 문의 응답 · 배정 변경 | `admin/inquiries/InquiryAnswerModal.jsx`, `Inquiries.jsx` | 현재 · 희망 일정, 기존 담당자 근무 가능 여부, 추천 후보를 한 팝업에서 보고 응답 |
| 보호자 일정 변경 문의 | `guardian/request/GuardianRequest.jsx` | 방문을 골라 희망 일정을 보내고, 답변 · 변경 결과 확인 |
| 문의 상태 분류 | `utils/inquiryStatus.js` | 응답 대기 / 응답 완료 / 응답 · 일정 변경, 담당자 상태 표시 |
| 관리자 목록 페이징 | `utils/usePagination.js`, `common/Pagination.jsx` | 수급자 · 보호자 · 요양보호사 · 요청 · 문의 관리 5개 화면 |
| 코드 통합 | – | 팀원 브랜치 병합, 병합 후 오류 해결 |

<!-- TODO: 팀원 역할을 넣으려면 아래 표를 채우세요
| 이름 | GitHub | 담당 |
|---|---|---|
| | @Hyeongjin3581 | |
| | @seokam36 | |
| | @hyeon9654 | |
-->

<br>

## 4. 화면 구성
| 역할 | 주소 | 메뉴 |
|---|---|---|
| 공통 | `/`, `/login`, `/signup` | 메인(랜딩), 로그인 · 회원가입 |
| 보호자 | `/guardian/*` | 홈 · 서비스 신청 · 방문 일정 · 방문 기록 · 요청 · 문의 |
| 요양보호사 | `/careworker/*` | 홈 · 가용시간 · 방문 일정 · 업무 기록 · 내 정보 |
| 관리자 | `/admin/*` | 대시보드 · 수급자 · 보호자 · 요양보호사 · 방문 일정 · 요청 · 결원 · 문의 · 서비스 후기 · 센터 |

### 주요 화면
| 보호자 – 서비스 신청 | 관리자 – 자동배정 |
|---|---|
| ![서비스 신청](docs/images/screens/guardian-apply.png) | ![자동배정](docs/images/screens/admin-auto-assign.png) |

| 요양보호사 – 방문 일정 | 보호자 – 일정 변경 문의 |
|---|---|
| ![방문 일정](docs/images/screens/caregiver-schedule.png) | ![일정 변경 문의](docs/images/screens/guardian-inquiry.png) |

| 관리자 – 문의 응답 팝업 | 보호자 – 답변 · 변경 결과 |
|---|---|
| ![문의 응답](docs/images/screens/admin-inquiry-answer.png) | ![답변 확인](docs/images/screens/guardian-answer.png) |

<br>

## 5. 서비스 흐름
### 보호자
![보호자 이용 흐름도](docs/images/flow-guardian.png)

### 요양보호사
![요양보호사 이용 흐름도](docs/images/flow-caregiver.png)

<br>

## 6. 핵심 구현
### 6-1. 문의 응답 팝업 – 응답과 배정 변경을 한 화면에서
- 문의에 연결된 방문의 **현재 일정 → 희망 일정**을 나란히 보여 줍니다.
- `GET /guardianinquiry/schedule-options`로 **기존 담당자가 희망 시간에 갈 수 있는지**와 **추천 후보**를 함께 받아 표시합니다.
- 버튼을 두 가지로 나눴습니다.
  - **응답 송신 및 배정 변경** : 답변 + 방문 시간 · 담당자 변경 (서버에서 한 트랜잭션으로 처리)
  - **응답 메시지 송신** : 답변만 저장
- 같은 어르신의 다른 대기 문의가 있으면 참고 박스로 알려 줘, 순서가 꼬이지 않게 했습니다.

문의 상태는 한 곳(`inquiryStatus.js`)에서 계산해 관리자 목록 · 팝업 · 보호자 화면이 같은 기준을 씁니다.

```js
export function inquiryStatus(inquiry) {
  if (!inquiry?.answerContent) return { label: "응답 대기", tone: "warning" };
  if (inquiry.scheduleAppliedDate) return { label: "응답 · 일정 변경", tone: "info" };
  return { label: "응답 완료", tone: "ok" };
}
```

### 6-2. 관리자 목록 페이징 – 공용 훅
관리자 목록 5개 화면이 같은 훅을 씁니다. 검색어 · 탭이 바뀌면 1페이지로, 삭제로 현재 페이지가 사라지면 마지막 페이지로 이동합니다.

```js
export function usePagination(items, pageSize, resetKeys = []) {
  const [page, setPage] = useState(1);
  // 검색 · 필터가 바뀌면 렌더 중에 바로 1페이지로 (useEffect를 쓰면 순서가 꼬임)
  const resetKey = resetKeys.join("|");
  const [prevResetKey, setPrevResetKey] = useState(resetKey);
  if (prevResetKey !== resetKey) { setPrevResetKey(resetKey); setPage(1); }

  const totalPages = Math.max(1, Math.ceil(items.length / pageSize));
  const current = Math.min(page, totalPages);   // 사라진 페이지 → 마지막 페이지
  const pageItems = useMemo(() => items.slice((current - 1) * pageSize, current * pageSize), [items, current, pageSize]);
  return { page: current, setPage, totalPages, pageItems, total: items.length };
}
```

### 6-3. 보호자 이메일 인증
인증 메일 발송(`POST /user/email/send`) → 6자리 입력 → 확인(`POST /user/email/verify`)까지 마쳐야 가입 버튼이 동작합니다. 인증번호 만료(5분)와 재발송 제한(60초)은 서버의 Redis TTL로 관리합니다.

<br>

## 7. 트러블슈팅
### 7-1. 검색하면 1페이지가 아니라 마지막 페이지로 이동
| | |
|---|---|
| **문제** | 보호자 관리 7페이지에서 검색하면 결과가 1페이지가 아니라 마지막 페이지(2/2)로 표시되었습니다. |
| **원인** | '검색 시 1페이지로'와 '현재 페이지가 없으면 마지막 페이지로'를 각각 `useEffect`로 처리해, 같은 렌더에서 뒤의 것이 앞의 결과를 덮어썼습니다. |
| **해결** | 1페이지 이동은 렌더 중 state 조정으로, 마지막 페이지 이동은 `Math.min` 계산으로 바꿔 순서 문제를 없앴습니다. |

### 7-2. 응답 · 삭제 후 목록이 맨 위로 튐
| | |
|---|---|
| **문제** | 문의에 응답하거나 삭제하면 스크롤이 맨 위로 올라가, 보던 위치를 다시 찾아야 했습니다. |
| **원인** | 목록을 다시 불러올 때 상태를 `loading`으로 바꿔 표가 잠깐 사라지면서 페이지 높이가 줄었습니다. |
| **해결** | 응답 · 삭제 뒤에는 `loadData({ silent: true })`로 로딩 화면 없이 데이터만 교체해 스크롤 위치를 유지했습니다. |

<br>

## 8. 실행 방법
### 요구 사항
- Node.js 22, npm
- 백엔드 서버 실행 (`http://localhost:8080`) – [oncare_backend](https://github.com/limjunhee/oncare_backend) 참고

### 실행
```bash
npm install
npm run dev
```
- 개발 서버 : http://localhost:5173 (`strictPort` – 5173이 사용 중이면 실행되지 않습니다)
- `vite.config.js`의 프록시가 `/api`, `/user`, `/center`, `/request`, `/careworkerreport` 요청을 백엔드(8080)로 전달합니다.
- 빌드 확인 : `npm run build`

<br>

## 9. 프로젝트 구조
```
src
├── App.jsx              # 로그인 상태 · 역할별 라우팅
├── features
│   ├── landing          # 메인 · 서비스 안내 · 이용 절차
│   ├── auth             # 로그인 · 회원가입 (이메일 인증, 요양보호사 가입 신청)
│   ├── admin            # 관리자 화면 (요청 · 결원 · 문의 관리 …)
│   ├── guardian         # 보호자 포털
│   ├── caregiver        # 요양보호사 포털
│   └── chat             # STOMP 채팅
├── components/common    # 공용 컴포넌트 (모달, 배지, 페이지네이션 …)
├── context              # CenterContext
└── utils                # 역할별 API 응답 변환, 날짜 · 시간, 페이징 훅
```
