# 개발팀 규칙 및 기여 규칙

SuperTrinity Core 프로젝트에 기여해주셔서 감사합니다. 우리는 효율적이고 즐거운 개발 문화를 지향합니다.

## 1. 개발 프로세스 (Git Flow)
우리는 **Git Flow** 전략을 따릅니다.

- **master**: 프로덕션 배포 브랜치 (항상 안정적인 상태 유지)
- **develop**: 개발 통합 브랜치 (다음 릴리즈를 위한 기능 통합)
- **feature/이름**: 새로운 기능 개발 (develop에서 분기)
- **hotfix/이름**: 긴급 버그 수정 (master에서 분기)

## 2. 코딩 컨벤션

### 2.1. Python (Backend)
- PEP 8 스타일 가이드를 준수합니다.
- Type Hinting을 적극적으로 사용합니다.
- Docstring을 작성하여 코드의 의도를 명확히 합니다.

### 2.2. TypeScript/Next.js (Frontend)
- ESLint와 Prettier 설정을 준수합니다.
- 컴포넌트 이름은 PascalCase, 파일 이름은 kebab-case를 사용합니다 (Next.js App Router 제외).
- `any` 타입 사용을 지양합니다.

### 2.3. Rust (Vectorman)
- `rustfmt`를 사용하여 포맷팅을 통일합니다.
- `clippy`를 사용하여 린트 경고를 해결합니다.

## 3. 커밋 메시지 규칙
- **feat**: 새로운 기능 추가
- **fix**: 버그 수정
- **docs**: 문서 수정
- **style**: 코드 포맷팅, 세미콜론 누락 등 (코드 변경 없음)
- **refactor**: 코드 리팩토링
- **test**: 테스트 코드 추가
- **chore**: 빌드 업무 수정, 패키지 매니저 설정 등

예시: `feat: 사용자 로그인 API 구현`

## 4. PR (Pull Request) 가이드
- PR 생성 시 제공된 템플릿을 작성해주세요.
- 작업 내용을 명확하게 설명하고, 관련된 이슈 번호를 링크해주세요.
- 모든 테스트를 통과해야 병합(Merge)이 가능합니다.
- 코드 리뷰를 통해 피드백을 주고받습니다.

## 5. 이슈 관리
- 버그 제보나 기능 요청은 GitHub Issues를 이용해주세요.
- 명확한 재현 방법과 기대 결과를 작성해주세요.
