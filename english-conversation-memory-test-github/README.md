# SpeakRecall - 영어회화 암기 테스트

브라우저에서 바로 실행되는 정적 영어회화 암기 테스트 앱입니다. 별도 설치, 서버, 계정, 빌드 과정이 필요하지 않습니다.

## 실행

`index.html`을 Chrome 또는 Edge에서 열면 바로 사용할 수 있습니다.

## GitHub에 올리기

### 웹에서 업로드

1. GitHub에서 새 저장소를 만듭니다.
2. 이 ZIP을 압축 해제합니다.
3. 압축을 푼 폴더 안의 파일 전체를 저장소 루트에 업로드합니다.
4. 커밋 메시지를 입력하고 커밋합니다.

저장소 루트에는 최소한 `index.html`이 있어야 합니다. ZIP 파일 자체를 저장소에 올리는 것이 아니라, **ZIP 안의 파일을 압축 해제한 뒤 업로드**해야 합니다.

### Git 명령어로 업로드

```bash
git init
git add .
git commit -m "Initial commit: SpeakRecall app"
git branch -M main
git remote add origin https://github.com/USERNAME/REPOSITORY.git
git push -u origin main
```

`USERNAME`과 `REPOSITORY`를 본인의 GitHub 사용자명과 저장소명으로 바꾸세요.

## GitHub Pages로 공개하기

1. 저장소의 **Settings**를 엽니다.
2. 왼쪽 메뉴에서 **Pages**를 선택합니다.
3. **Build and deployment**의 Source를 **Deploy from a branch**로 선택합니다.
4. Branch는 `main`, 폴더는 `/(root)`를 선택하고 저장합니다.
5. 배포가 완료되면 Pages 화면에 공개 주소가 표시됩니다.

일반적으로 공개 주소 형식은 다음과 같습니다.

```text
https://USERNAME.github.io/REPOSITORY/
```

이 프로젝트에는 `.nojekyll` 파일이 포함되어 있어 GitHub Pages에서 정적 파일을 그대로 제공합니다.

## 주요 기능

- 한국어를 보고 영어 문장 쓰기
- 핵심 표현 빈칸 채우기
- 영어 음성 듣고 받아쓰기
- 4지선다 뜻 고르기
- 혼합 테스트
- 대소문자, 문장부호, 주요 축약형을 고려한 유사도 채점
- 오답 및 약점 우선 출제
- 단계형 반복 복습
- 오답만 다시 풀기
- 브라우저 음성 재생과 지원 환경의 음성 입력
- 문장별 집중 표시
- 범위별 숙달도와 최근 7일 학습량
- 진도 JSON 내보내기 및 가져오기
- 다크/라이트 테마
- 모바일 반응형 화면

## 수록 범위

- Day 1-10
- Day 31-100
- 총 80문장

Day 11-30 자료는 현재 데이터에 포함되어 있지 않습니다.

## 파일 구성

| 파일 | 용도 |
|---|---|
| `index.html` | 앱 전체 기능과 문장 데이터가 포함된 실행 파일 |
| `sentences.json` | 문장 데이터 확인 및 편집용 파일 |
| `.nojekyll` | GitHub Pages의 Jekyll 처리를 비활성화 |
| `.gitignore` | 운영체제와 편집기 임시 파일 제외 |
| `README.md` | 사용 및 배포 안내 |

앱은 `index.html` 안의 내장 데이터로 실행되므로 `sentences.json`을 불러오지 못해도 정상 동작합니다. `sentences.json`은 데이터 관리와 수정 편의를 위해 함께 제공합니다.

## 문장 수정

`index.html` 안의 `BUILTIN_SENTENCES` 배열을 수정합니다. 문장 항목의 기본 구조는 다음과 같습니다.

```json
{
  "day": 101,
  "english": "This is the sentence to memorize.",
  "korean": "암기할 문장의 한국어 뜻입니다.",
  "focus": "sentence to memorize",
  "note": "핵심 문법 또는 사용 상황"
}
```

`focus`는 `english` 문장 안에 그대로 포함되어야 빈칸 문제가 정상 생성됩니다. Day 번호는 중복되지 않게 지정하세요.

## 저장 데이터와 주의사항

학습 기록은 서버가 아니라 브라우저의 `localStorage`에 저장됩니다. 브라우저 데이터 삭제, 시크릿 모드 종료, 다른 기기 사용 시 기록이 자동으로 동기화되지 않습니다. 중요한 진도는 앱의 **진도 내보내기** 기능으로 백업하세요.

음성 재생은 운영체제와 브라우저의 Web Speech API를 사용합니다. 음성 입력은 Chrome과 Edge에서 비교적 안정적이며, 브라우저 또는 배포 환경에 따라 마이크 권한이 필요합니다.
