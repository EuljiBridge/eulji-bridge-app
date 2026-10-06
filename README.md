# Eulji Bridge — App

을지브릿지 모바일 앱 — **확장 단계 (보류)**

1단계는 반응형 웹([`eulji-bridge-web`](https://github.com/EuljiBridge/eulji-bridge-web))으로 개발한다. 이 레포는 웹이 완성되고 여건이 되면 모바일 앱으로 확장할 때 사용한다.

## 예정 기술 스택 (확장 단계 기준)
- React Native (Expo)
- TanStack Query · Zustand · NativeWind · React Hook Form + Zod

## 문서
기획·운영 문서는 [`EuljiBridge/PM`](https://github.com/EuljiBridge/PM) 레포에 있다.
- [05. 프론트엔드 기능 명세](https://github.com/EuljiBridge/PM/blob/main/docs/pm/05_기능명세_프론트엔드.md) — 확장 단계 참고
- [08. API 계약](https://github.com/EuljiBridge/PM/blob/main/docs/pm/08_API_계약.md) — 웹과 동일 API 재사용

## 브랜치 전략
`main`(배포) ← `develop`(통합) ← `feature/{기능ID}-{요약}`
