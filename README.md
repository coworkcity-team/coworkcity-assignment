# Cowork City — 프론트엔드 채용 과제

## 무엇이 들어있나

- **Vite 8 + React 19 + TypeScript 6 + pnpm** 기본 세팅
- **ESLint** + **Prettier** 설정
- API 호출용 `.env.example`

## 시작하기

```bash
# 1. 압축 해제 후 폴더로 이동
cd coworkcity-assignment

# 2. 환경변수 파일 생성
cp .env.example .env

# 3. 의존성 설치
pnpm install

# 4. 개발 서버 실행
pnpm dev
```

http://localhost:5173 접속해서 React 기본 화면이 뜨면 정상.

## 과제 진행 안내

이 레포는 **시작 템플릿**입니다.
**자세한 요구사항, 화면 명세, API 명세는 별도로 전달드린 노션 페이지를 참고**해주세요.

## 사용 가능한 도구

- 라우팅 / 상태관리 / 폼 / 데이터 패칭 / 스타일링 라이브러리는 모두 자유롭게 선택
- TypeScript 사용은 필수
- API 코드는 별도 레포로 분리되어 있어 수정해도 효과가 없습니다

## 제출 방법

1. GitHub에서 **본인 계정 또는 본인 organization으로 private 레포 생성**
2. 이 폴더를 그 레포에 push (git history는 본인의 첫 commit부터 시작)
3. 작업용 브랜치 `feature` 를 생성하고 **모든 작업은 `feature` 브랜치에서** 진행 (제출 브랜치)
4. 레포 **Settings → Collaborators**에서 **`coworkcity`** 초대
5. 작업 완료 시 `feature` 브랜치를 push, 메일로 알림: **coworkcity@coworkcity.co.kr**

> 자세한 셋업/제출 절차는 노션 페이지를 참고해주세요.

## 이슈 / 문의

과제 명세 오류, API 동작 이상 등 진행에 영향을 주는 이슈가 있다면
**coworkcity@coworkcity.co.kr** 으로 알려주세요.
