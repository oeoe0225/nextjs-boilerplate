# Next.js Boilerplate — Design Spec

**Date:** 2026-05-28

## Overview

Next.js 15 기반의 최소형 보일러플레이트. 새 프로젝트를 시작할 때 Auth, DB, UI 기반 설정 없이 바로 기능 개발에 집중할 수 있도록 한다.

**핵심 스택**
- Next.js 15 (App Router)
- Tailwind CSS v3
- shadcn/ui
- Auth.js v5 (NextAuth) — Google OAuth
- PostgreSQL + Prisma (Neon 호스팅)
- 배포: Vercel + Neon

---

## 폴더 구조

```
nextjs-boilerplate/
├── app/
│   ├── (auth)/
│   │   └── login/
│   │       └── page.tsx          # Google 로그인 페이지
│   ├── (protected)/
│   │   └── dashboard/
│   │       └── page.tsx          # 인증된 사용자 전용
│   ├── api/
│   │   └── auth/
│   │       └── [...nextauth]/
│   │           └── route.ts      # Auth.js 라우트 핸들러
│   ├── globals.css
│   ├── layout.tsx                # 루트 레이아웃
│   └── page.tsx                  # / → 세션 여부에 따라 리다이렉트
├── components/
│   └── ui/                       # shadcn 컴포넌트 (Button, Card, Avatar 등)
├── lib/
│   ├── auth.ts                   # NextAuth 설정
│   ├── db.ts                     # Prisma 클라이언트 싱글턴
│   └── utils.ts                  # cn 유틸 (shadcn 기본)
├── prisma/
│   └── schema.prisma
├── middleware.ts                 # 보호 라우트 처리
├── .env.example
└── README.md
```

Route Group `(auth)` 과 `(protected)` 으로 레이아웃을 분리한다. 로그인 페이지와 대시보드는 각자 독립된 레이아웃을 가진다.

---

## 인증 (Auth.js v5)

### 흐름

```
사용자 → /login → signIn("google") → Google OAuth → 콜백
→ Prisma에 User/Account 저장 → /dashboard 리다이렉트
```

### 세션 방식

JWT 세션을 사용한다. DB 세션 대신 JWT를 선택한 이유는 Vercel 서버리스 환경에서 매 요청마다 DB를 조회하지 않아도 되기 때문이다. Prisma 어댑터는 OAuth Account/User 정보 저장 목적으로만 사용한다.

### middleware.ts

`(protected)` 경로 전체(`/dashboard/**`)를 세션 체크로 보호한다. 비로그인 시 `/login`으로 리다이렉트한다.

### lib/auth.ts 핵심 설정

```ts
export const { handlers, auth, signIn, signOut } = NextAuth({
  adapter: PrismaAdapter(prisma),
  session: { strategy: "jwt" },
  providers: [Google],
  callbacks: {
    session({ session, token }) {
      session.user.id = token.sub!
      return session
    },
  },
})
```

`session.user.id`를 콜백으로 노출해야 서버 컴포넌트에서 현재 사용자 ID를 바로 사용할 수 있다.

---

## 데이터베이스 (PostgreSQL + Prisma)

### Prisma 스키마

Auth.js Prisma 어댑터 공식 스펙을 따른다.

```prisma
datasource db {
  provider  = "postgresql"
  url       = env("DATABASE_URL")
  directUrl = env("DATABASE_URL_UNPOOLED")
}

generator client {
  provider = "prisma-client-js"
}

model User {
  id            String    @id @default(cuid())
  name          String?
  email         String?   @unique
  emailVerified DateTime?
  image         String?
  accounts      Account[]
  sessions      Session[]
  createdAt     DateTime  @default(now())
  updatedAt     DateTime  @updatedAt
}

model Account {
  userId            String
  type              String
  provider          String
  providerAccountId String
  refresh_token     String?
  access_token      String?
  expires_at        Int?
  token_type        String?
  scope             String?
  id_token          String?
  session_state     String?
  user              User    @relation(fields: [userId], references: [id], onDelete: Cascade)
  @@id([provider, providerAccountId])
}

model Session {
  sessionToken String   @unique
  userId       String
  expires      DateTime
  user         User     @relation(fields: [userId], references: [id], onDelete: Cascade)
}

model VerificationToken {
  identifier String
  token      String
  expires    DateTime
  @@id([identifier, token])
}
```

### Neon 연결

Neon은 pooled URL과 unpooled URL을 분리해서 제공한다.
- `DATABASE_URL` — pooled (런타임 쿼리용)
- `DATABASE_URL_UNPOOLED` — direct (Prisma migrate, introspect용)

`lib/db.ts`는 개발 환경의 핫 리로드로 인한 클라이언트 중복 생성을 방지하는 싱글턴 패턴을 사용한다.

---

## UI & 페이지

### 포함 shadcn 컴포넌트

`Button`, `Card`, `CardHeader`, `CardContent`, `Avatar`, `DropdownMenu`, `Separator`

### /login 페이지

- 중앙 정렬 Card 레이아웃
- Google 로그인 버튼 (Button variant="outline")
- Server Action으로 `signIn("google")` 호출

### /dashboard 페이지

- 헤더: 앱 이름 + 우측 Avatar (클릭 시 DropdownMenu)
- DropdownMenu: 사용자 이름/이메일 + 로그아웃 항목
- 본문: `auth()` 서버 컴포넌트에서 세션 직접 조회 후 환영 메시지 + 예시 Card 2개
- 로그아웃: DropdownMenu에서 Server Action으로 `signOut()` 호출

### 루트 페이지 (/)

세션 있으면 `/dashboard`, 없으면 `/login`으로 서버사이드 리다이렉트.

---

## 환경 변수 (.env.example)

```
# Auth.js
AUTH_SECRET=                    # openssl rand -base64 32
AUTH_GOOGLE_ID=
AUTH_GOOGLE_SECRET=

# Database (Neon)
DATABASE_URL=                   # pooled connection string
DATABASE_URL_UNPOOLED=          # direct connection string
```

---

## 배포 가이드 (README)

README에 다음 단계를 포함한다:

1. **Neon** — 프로젝트 생성 → connection strings 복사
2. **Google Cloud Console** — OAuth 2.0 클라이언트 생성, Authorized redirect URI: `{배포URL}/api/auth/callback/google`
3. **Vercel** — GitHub 연결, 환경 변수 설정
4. **Prisma migrate** — `npx prisma migrate deploy` (CI/CD 또는 수동)
5. **로컬 개발** — `.env.local` 설정, `npm run dev`

---

## 포함하지 않는 것

- 이메일/패스워드 로그인 (확장 시 Credentials provider 추가 가능)
- 회원가입 페이지 (Google OAuth는 첫 로그인 시 자동 계정 생성)
- 결제, 역할 기반 권한(RBAC), 다국어(i18n)
- 랜딩 페이지
