# AI Interview — 모바일 면접 연습 화면

**공고 선택·프로필·자기소개서·면접·결과 화면을 연결하는 React Native 프로토타입입니다.**

## 문제 정의와 접근

지원할 공고와 준비 자료를 면접 연습 화면까지 전달하는 사용자 흐름을 구성했습니다.

| 문제 | 구현 방식 |
| --- | --- |
| 화면 전환 때 입력과 선택 상태를 전달해야 함 | App.jsx에서 selectedJob·profileData·coverLetterData·interviewData 관리 |
| 여러 준비 단계를 연결하기 | 공고 목록/상세 → 입력 → 면접 → 결과로 상태 기반 이동 |
| 화면별 코드를 독립적으로 관리하기 | components 하위의 Screen 컴포넌트로 분리 |

## 기술 스택

JavaScript/JSX · React Native · Expo 진입점 · lucide-react-native · React Native SVG

## 주요 코드

- `App.jsx`: 라우트 상수·화면 전환·상위 상태
- `components/MainScreen`, `JobListScreen`, `JobDetailScreen`: 시작 및 공고 흐름
- `components/ProfileInfo`, `CoverLetter`: 준비 자료 입력
- `components/InterviewScreen`, `ResultScreen`: 면접 및 결과 화면

## 실행 준비

```bash
npm install
```

현재 package.json은 `expo/AppEntry.js`를 진입점으로 지정하지만 직접 의존성에 expo·react·react-native가 빠져 있고 시작 스크립트도 없습니다. 호환되는 Expo 프로젝트 환경에서 이 의존성과 설정을 복원한 뒤 실행해야 합니다. `bable.config.js` 파일명의 의도와 Babel 설정도 확인이 필요합니다.

## 구현 범위

확인한 루트 코드는 모바일 화면과 상태 전달을 중심으로 구성되어 있습니다. AI 추론 서버·실제 채용 API·평가 품질은 별도의 검증이 필요합니다. 현재 저장소를 설치 즉시 실행되는 완성 앱으로 표시하지 않습니다.

관련 웹 흐름은 [Interview-Web](https://github.com/davidmh0203/Interview-Web), 서버 통합 실험은 [Hackerton-final](https://github.com/davidmh0203/Hackerton-final)에서 확인할 수 있습니다.
