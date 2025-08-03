# Character Evolution NFT

Web3 활동을 기반으로 진화하는 캐릭터 NFT 플랫폼

## 프로젝트 개요

Character Evolution NFT는 사용자의 Web3 활동을 추적하여 캐릭터 NFT가 실시간으로 진화하는 혁신적인 플랫폼입니다. DeFi, NFT, 거버넌스 참여 등의 온체인 활동에 따라 캐릭터의 외형과 능력이 변화하며, 사용자의 Web3 여정을 시각적으로 표현합니다.

## 주요 기능

- 🎨 **동적 캐릭터 생성**: SVG 기반의 고유한 캐릭터 자동 생성
- 📊 **실시간 활동 추적**: Base 체인 및 다양한 블록체인에서의 활동 모니터링
- 🔄 **자동 진화 시스템**: 사용자 활동에 따른 캐릭터 자동 진화
- 🎯 **업적 시스템**: 특별한 활동에 대한 업적 및 보상
- 🚀 **SMIL 애니메이션**: 월렛에서 볼 수 있는 NFT 내장 애니메이션
- 🌐 **소셜 공유**: 캐릭터 진화 및 업적을 소셜 미디어에 쉽게 공유
- 📈 **분석 대시보드**: 상세한 Web3 활동 패턴 및 성장 인사이트

## 기술 스택

- **Frontend**: Next.js 15, React 19, TypeScript
- **Styling**: Tailwind CSS
- **Web3**: OnchainKit (Coinbase), Base 체인
- **Database**: Supabase
- **Authentication**: Coinbase Smart Wallet, MetaMask
- **Deployment**: Vercel

## 시작하기

### 필수 요구사항

- Node.js 18 이상
- npm 또는 yarn
- Git

### 설치 방법

1. 저장소 클론

```bash
git clone https://github.com/yourusername/character-evolution.git
cd character-evolution
```

2. 의존성 설치

```bash
npm install
```

3. 환경변수 설정

```bash
cp .env.example .env.local
# .env.local 파일을 열어 필요한 환경변수를 설정하세요
```

4. 개발 서버 실행

```bash
npm run dev
```

브라우저에서 [http://localhost:3000](http://localhost:3000)을 열어 애플리케이션을 확인하세요.

## 환경변수

다음 환경변수들을 `.env.local` 파일에 설정해야 합니다:

```env
# Base Chain & OnchainKit
NEXT_PUBLIC_ONCHAINKIT_API_KEY=your_onchainkit_api_key

# Supabase
NEXT_PUBLIC_SUPABASE_URL=your_supabase_url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key

# Coinbase
NEXT_PUBLIC_COINBASE_APP_ID=your_coinbase_app_id
```

## 스크립트

- `npm run dev` - 개발 서버 실행
- `npm run build` - 프로덕션 빌드 생성
- `npm run start` - 프로덕션 서버 실행
- `npm run lint` - ESLint 실행
- `npm run type-check` - TypeScript 타입 체크

## 프로젝트 구조

```
src/
├── app/              # Next.js App Router 페이지
├── components/       # 재사용 가능한 React 컴포넌트
├── hooks/            # 커스텀 React 훅
├── types/            # TypeScript 타입 정의
├── utils/            # 유틸리티 함수
└── styles/           # 전역 스타일
```

## 기여 방법

1. 이 저장소를 포크하세요
2. 기능 브랜치를 생성하세요 (`git checkout -b feature/amazing-feature`)
3. 변경사항을 커밋하세요 (`git commit -m 'Add some amazing feature'`)
4. 브랜치에 푸시하세요 (`git push origin feature/amazing-feature`)
5. Pull Request를 열어주세요

## 라이센스

이 프로젝트는 MIT 라이센스 하에 배포됩니다. 자세한 내용은 [LICENSE](LICENSE) 파일을 참조하세요.

## 지원

문제가 발생하거나 질문이 있으시면 [Issues](https://github.com/yourusername/character-evolution/issues)에 등록해 주세요.

---

⭐ 이 프로젝트가 유용하다면 스타를 눌러주세요!
