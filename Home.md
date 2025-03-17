
<br>
<br>
❤️ 펀글 프로젝트에 오신 것을 환영합니다 🤗
<br>
<br>

# 👪 펀글 프로젝트의 구성원

| [정현수(T)](https://github.com/hyun9758)                                                                 | [김민경](https://github.com/m01310g)                                                                | [손혜인](https://github.com/hyein07100)                                                               | [빈운기](https://github.com/goorm12)                                                                   |
| -------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------- |
| <img src="https://avatars.githubusercontent.com/u/82191626?v=4" width="200">                                          | <img src="https://avatars.githubusercontent.com/u/162336698?v=4" width="200">                                    | <img src="https://avatars.githubusercontent.com/u/130124509?v=4" width="200">                                       | <img src="https://avatars.githubusercontent.com/u/170397987?v=4" width="200">                                      |



<br>

# 👊 프로젝트 목표
"Fungle은 누구나 웹 소설을 연재하고, 독자의 펀딩을 통해 창작을 지속할 수 있도록 지원하는 서비스입니다.  기존 웹 소설 플랫폼과 달리, 단순한 연재 공간을 넘어 창작자가 직접 펀딩을 통해 수익을 창출하고 성장할 수 있는 환경을 제공합니다."

### 🎯 주요 목표 <br>

1️⃣ 웹 소설 창작 진입 장벽 낮추기

- 누구나 쉽게 소설을 등록하고 연재할 수 있는 시스템 구축
- 직관적인 UI/UX 제공으로 작가들의 사용성을 극대화

2️⃣ 창작자 중심의 펀딩 시스템 도입

- 독자들이 좋아하는 작품을 직접 후원할 수 있는 기능 개발
- 연재와 펀딩을 한곳에서 관리할 수 있는 대시보드 제공

3️⃣ 창작자 커뮤니티 활성화

- 기획자, 작가, 디자이너, 편집자 간 협업을 지원하는 플랫폼 제공

4️⃣ 안정적인 서비스 운영 및 확장성 고려

- 클린 아키텍처 적용하여 유지보수성과 확장성을 확보
- Next.js, Zustand, Prisma ORM 등 최신 기술을 활용하여 성능 최적화


<br>

# 💬 컨벤션


### 💻 코드 컨벤션
**변수** : 카멜케이스+숫자 (예 : **`productData`**, **`selectedOption`**)

  ㄴ 변수 할당값이 boolrean일 경우: is를 접두사로 (**`const isLoading = false;`**)

**상수** : 대문자, 단어 합성시 언더스코어 

```tsx
const BASE_URL = "http://localhost:3000/"
```

**함수 : 화살표 함수 작성**
```tsx
const page = () => {}
```

### 📁 폴더

- 폴더명 : 소문자로 작성하기 이어지는 단어 `-`  예시) : user-id
- 파일명 : 함수명이랑 동일하게 작성하기
    
    **컴포넌트 파일** : 파스칼 케이스 (예: **`ProductDetail.tsx`**, **`Header.tsx`**)
    
    **스타일 시트 파일 :** 스타일 적용할 파일명+.styled (예 : **`ProductDetail.styled.tsx`**, **`Header.styled.tsx`**)

### 📌 커밋 컨벤션

> ### [타입] 날짜 ID 제목 #이슈번호
> 
> "[타입] <날짜> 제목 #이슈번호" 의 형식으로 제목 작성
> 
> 제목은 20자 이내 / 변경사항이 "무엇"인지 명확히 작성 / 끝에 마침표 금지
> 
> **예)**  
> `git commit -m "커밋 태그: 커밋 내용 (#이슈번호)"`  
> `[Feat] 01/21 초기 프로젝트 생성`
- **init**: 처음 빌드  
- **feat**: 새로운 기능 추가  
- **fix**: 버그, 오류 해결  
- **docs**: README나 WIKI 등의 문서 수정  
- **remove**: 폴더 또는 파일 삭제, 쓸모없는 코드 삭제  
- **rename**: 파일 이름 변경 또는 파일 이동  
- **refactor**: 기능 추가나 버그 수정이 없는 코드 변경 (코드 구조 변경 등의 리팩토링)  
- **style**: 코드 formatting, 세미콜론 누락 등 코드 자체의 변경이 없는 경우  
- **design**: CSS 등 사용자 UI 디자인 변경  
- **test**: 테스트 코드, 리팩토링 테스트 코드 추가  
- **chore**: src 또는 test 파일을 수정하지 않는 기타 변경 사항 (빌드/패키지 매니저 설정 변경 등)  
- **merge**: merge 하는 경우  
- **!BREAKING CHANGE**: 커다란 API 변경의 경우  
- **!HOTFIX**: 급하게 치명적인 버그를 고쳐야 하는 경우 

### ᛘ 브랜치 컨벤션
`main` : 배포용 

`develop` : 개발용

feat/이슈번호-기능 `feat/22-login`

`git push origin feat/22-login` 푸쉬 후 github 페이지에서 devleop으로 PR, merge 하기


### 코드리뷰 담당자

운기 : 혜인, 현수

혜인 : 운기, 민경

민경 : 혜인, 현수

현수 : 민경, 운기

빨리 보는 사람이 코드 리뷰 및 머지 진행

코드 리뷰 시 함수 작성 잘 하였는지, 컨벤션 잘 지켰는지, 클린 아키텍처 구조에 올바른지, SRP(단일 책임 원칙)을 위반하진 않았는지 리뷰합니다.

# 📆 데일리 스크럼
FunGle 프로젝트는 2025년 2월 20일 ~ 2025년 3월 13일까지의 기간 동안 진행되었습니다.

#### 📅 프로젝트 (02월 20일 ~ 03월 13일)




| 일 | 월 | 화 | 수 | 목 | 금 | 토 |
| --- | --- | --- | --- | --- | --- | --- |
|     |     |     |     |     |     | 1   |
| 2   | 3   | 4   | 5   | 6   | 7   | 8   |
| 9   | 10  | 11  | 12  | 13  | 14  | 15  |
| 16  | 17  | 18  | 19  | [20](https://github.com/FRONT-END-BOOTCAMP-PLUS-3/fungle/wiki/20250220(%EB%AA%A9)-%EB%8D%B0%EC%9D%BC%EB%A6%AC-%EC%8A%A4%ED%81%AC%EB%9F%BC)  | [21](https://github.com/FRONT-END-BOOTCAMP-PLUS-3/fungle/wiki/20250221(%EA%B8%88)-%EB%8D%B0%EC%9D%BC%EB%A6%AC-%EC%8A%A4%ED%81%AC%EB%9F%BC)  | 22  |
| 23  | [24](https://github.com/FRONT-END-BOOTCAMP-PLUS-3/fungle/wiki/20250224(%EC%9B%94)-%EB%8D%B0%EC%9D%BC%EB%A6%AC-%EC%8A%A4%ED%81%AC%EB%9F%BC)  | [25](https://github.com/FRONT-END-BOOTCAMP-PLUS-3/fungle/wiki/20250225(%ED%99%94)-%EB%8D%B0%EC%9D%BC%EB%A6%AC%EC%8A%A4%ED%81%AC%EB%9F%BC)  | [26](https://github.com/FRONT-END-BOOTCAMP-PLUS-3/fungle/wiki/20250226(%EC%88%98)-%EB%8D%B0%EC%9D%BC%EB%A6%AC-%EC%8A%A4%ED%81%AC%EB%9F%BC)  | [27](https://github.com/FRONT-END-BOOTCAMP-PLUS-3/fungle/wiki/20250227(%EB%AA%A9)-%EB%8D%B0%EC%9D%BC%EB%A6%AC-%EC%8A%A4%ED%81%AC%EB%9F%BC)  | [28](https://github.com/FRONT-END-BOOTCAMP-PLUS-3/fungle/wiki/20250228(%EA%B8%88)-%EB%8D%B0%EC%9D%BC%EB%A6%AC-%EC%8A%A4%ED%81%AC%EB%9F%BC)  |     |


| 일 | 월 | 화 | 수 | 목 | 금 | 토 |
|----|----|----|----|----|----|----|
|    |    |    |    |    |    | **1**  |
| **2**  | 3  | [4](https://github.com/FRONT-END-BOOTCAMP-PLUS-3/fungle/wiki/20250304(%ED%99%94)-%EB%8D%B0%EC%9D%BC%EB%A6%AC-%EC%8A%A4%ED%81%AC%EB%9F%BC)  | [5](https://github.com/FRONT-END-BOOTCAMP-PLUS-3/fungle/wiki/20250305(%EC%88%98)-%EB%8D%B0%EC%9D%BC%EB%A6%AC-%EC%8A%A4%ED%81%AC%EB%9F%BC)  | [6](https://github.com/FRONT-END-BOOTCAMP-PLUS-3/fungle/wiki/20250306(%EB%AA%A9)-%EB%8D%B0%EC%9D%BC%EB%A6%AC-%EC%8A%A4%ED%81%AC%EB%9F%BC)  | [7](https://github.com/FRONT-END-BOOTCAMP-PLUS-3/fungle/wiki/20250307(%EA%B8%88)-%EB%8D%B0%EC%9D%BC%EB%A6%AC-%EC%8A%A4%ED%81%AC%EB%9F%BC)  | **8**  |
| **9**  | [10](https://github.com/FRONT-END-BOOTCAMP-PLUS-3/fungle/wiki/20250310(%EC%9B%94)-%EB%8D%B0%EC%9D%BC%EB%A6%AC-%EC%8A%A4%ED%81%AC%EB%9F%BC) | [11](https://github.com/FRONT-END-BOOTCAMP-PLUS-3/fungle/wiki/20250311(%ED%99%94)-%EB%8D%B0%EC%9D%BC%EB%A6%AC-%EC%8A%A4%ED%81%AC%EB%9F%BC) | [12](https://github.com/FRONT-END-BOOTCAMP-PLUS-3/fungle/wiki/20250312(%EC%88%98)-%EB%8D%B0%EC%9D%BC%EB%A6%AC-%EC%8A%A4%ED%81%AC%EB%9F%BC) | [13](https://github.com/FRONT-END-BOOTCAMP-PLUS-3/fungle/wiki/20250313(%EB%AA%A9)-%EB%8D%B0%EC%9D%BC%EB%A6%AC-%EC%8A%A4%ED%81%AC%EB%9F%BC) | 14 | **15** |
| **16** | 17 | 18 | 19 | 20 | 21 | **22** |
| **23** | 24 | 25 | 26 | 27 | 28 | **29** |
| **30** | 31 |    |    |    |    |    |


