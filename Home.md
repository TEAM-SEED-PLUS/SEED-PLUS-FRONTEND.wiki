# SEED+ Frontend Wiki

> 코드를 읽어도 알 수 없는 것들을 모아둔 곳입니다 — 운영 절차, 외부 계약, 사고 사례, 함정.
> 브랜치·커밋 컨벤션은 [README](https://github.com/TEAM-SEED-PLUS/SEED-PLUS-FRONTEND#readme)에 있습니다.

## 환경 주소

| 환경 | 주소 |
|---|---|
| **Prod** | https://www.seedplusai.com |
| **Dev 프론트** | `http://<dev-host>:19080` |
| **Dev API** | `http://<dev-host>:18080` |
| **Swagger** | `http://<dev-host>:18080/swagger-ui/index.html` |

> `<dev-host>`는 보안상 위키에 적지 않는다 — 팀 내부 채널에서 확인.

## 기술 스택

React 19 · Vite 7 · TypeScript · Tailwind CSS v4 · react-router-dom v7 · axios · zustand · framer-motion(LazyMotion 경량 구성) · Vitest 4 · react-to-print

## 자주 쓰는 명령

```bash
npm run dev        # 개발 서버
npm run lint       # ESLint (prettier 포함)
npx tsc -b         # 타입 체크
npm run test:run   # Vitest 일회 실행
npm run build      # 프로덕션 빌드
```

## 페이지

- **[배포와 승격](배포와-승격)** — CI/CD 구조, 승격 절차, 배포 검증 체크리스트, 사고 사례
- **[기능 플래그](기능-플래그)** — 프로덕션 비노출 스위치와 해제 조건
- **[피그마 연동](피그마-연동)** — 파일 구조, MCP 한도, 아이콘 세트의 진실
- **[랜딩페이지 구조](랜딩페이지-구조)** — 풀스크린·스크롤 스냅 동작 원리와 함정
- **[백엔드 연동 현황](백엔드-연동-현황)** — 막혀 있는 것, FE가 기다리는 것
- **[기능명세서 구현 현황](기능명세서-구현-현황)** — BUILDER v1.1 · 회원가입 v2.0 대조표
