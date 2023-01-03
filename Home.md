
요구사항 분석 : [모듈 분석 figma](https://www.figma.com/file/wbVeJZjNogDYUt6cYT1jsp/mmd_hokim_component?node-id=0%3A1&t=Snlgy7D5zRerc3pe-1)

## 1. 환경 설정
[1. 프로젝트 환경 설정](https://github.com/hokim2407/mmd_sub/wiki/1.-%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8-%ED%99%98%EA%B2%BD-%EC%84%A4%EC%A0%95)

- 리액트 네이티브 타입스크립트 템플릿 설치
- 네비게이터 설정 및 테스트 페이지 추가
- 테일윈드 설정 및 커스텀 색상/폰트 사이즈 설정
- 커스텀 폰트 추가

## 2. 공통 컴포넌트 구성
### 1. 공통 컴포넌트 구성 📦
[공통 컴포넌트 구성](https://github.com/hokim2407/mmd_sub/wiki/2_1.-%EA%B3%B5%ED%86%B5-%EC%BB%B4%ED%8F%AC%EB%84%8C%ED%8A%B8-%EA%B5%AC%EC%84%B1-%F0%9F%93%A6)

- CompNotoText : NotoSanskr 폰트 적용된 텍스트 컴포넌트
- CompIconImage : 아이콘 이미지 컴포넌트
- CompIconText : 아이콘 이미지 + 텍스트 컴포넌트
- CompStarRate : 별점 컴포넌트
- CompFoldableText : 접을 수 있는 텍스트 컴포넌트

### 2. 리뷰 소 컴포넌트 구성 📦
[리뷰 소 컴포넌트 구성](https://github.com/hokim2407/mmd_sub/wiki/2_2.-%EB%A6%AC%EB%B7%B0-%EC%86%8C-%EC%BB%B4%ED%8F%AC%EB%84%8C%ED%8A%B8-%EA%B5%AC%EC%84%B1-%F0%9F%93%A6)

- CompHashtag : 해시태그 
- CompTreatment  : 치료정보 컴포넌트
- CompLikeButton: 도움 버튼 컴포넌트
- CompSimpleButton : 심플 버튼 컴포넌트

### 3. 리뷰 대 컴포넌트 구성 ♻️
[리뷰 대 컴포넌트 구성](https://github.com/hokim2407/mmd_sub/wiki/2_3.-%EB%A6%AC%EB%B7%B0-%EB%8C%80-%EC%BB%B4%ED%8F%AC%EB%84%8C%ED%8A%B8-%EA%B5%AC%EC%84%B1-%E2%99%BB%EF%B8%8F)

- CompHashList : 필터 리스트 + 검색 구성
- CompReviewContentCard : 리뷰 카드구성
- CompStarCard: 별점 상세 카드 구성


## 3. API 구성
[API 구성](https://github.com/hokim2407/mmd_sub/wiki/3.-API-%EA%B5%AC%EC%84%B1)
- dotenv 설정
- GetHospitalList API
- GetReviewList API


## 4. Redux 구성
[Redux 구성](https://github.com/hokim2407/mmd_sub/wiki/4.-Redux)
- useContext 설명
- Redux 세팅 및 사용
