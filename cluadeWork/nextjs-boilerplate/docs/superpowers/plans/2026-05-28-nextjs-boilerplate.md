# Next.js Boilerplate Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Next.js 15 App Router 기반의 최소형 보일러플레이트 — Tailwind v3, shadcn/ui, Auth.js v5 (Google OAuth), PostgreSQL/Prisma (Neon), Vercel 배포 준비 완료.

**Architecture:** App Router Route Groups으로 `(auth)`와 `(protected)`를 분리. Auth.js v5의 JWT 세션 전략을 사용해 서버리스 환경에서 DB 조회 없이 세션 검증. `middleware.ts`가 `/dashboard/**` 경로 전체를 보호하며 미인증 요청을 `/login`으로 리다이렉트.

**Tech Stack:** Next.js 15, Tailwind CSS v3, shadcn/ui, Auth.js v5 (next-auth), @auth/prisma-adapter, Prisma, PostgreSQL (Neon), Vitest

---

## File Map

```
package.json                              # scripts에 "test" 추가
next.config.ts                            # create-next-app 기본값 사용
tailwind.config.ts                        # shadcn init이 생성 (CSS variable 기반)
postcss.config.mjs                        # tailwind init이 생성
components.json                           # shadcn init이 생성
tsconfig.json                             # create-next-app 기본값 사용
vitest.config.ts                          # @/* alias + jsdom 환경
vitest.setup.ts                           # @testing-library/jest-dom 등록
.env.example                              # 필수 환경변수 목록 (값 없음)
.gitignore                                # .env* 포함 확인
README.md                                 # Neon + Vercel 배포 가이드

prisma/
  schema.prisma                           # Auth.js 어댑터 4개 모델 + User

lib/
  utils.ts                                # cn 유틸 (shadcn init 생성)
  db.ts                                   # Prisma 클라이언트 싱글턴
  auth.ts                                 # NextAuth({ Google, PrismaAdapter, jwt })

middleware.ts                             # /dashboard 진입 시 세션 체크 → 리다이렉트

app/
  globals.css                             # shadcn CSS 변수 + Tailwind directives
  layout.tsx                              # 루트 HTML/body 레이아웃
  page.tsx                                # / → session 여부로 redirect

app/(auth)/
  layout.tsx                              # flex 중앙 정렬 래퍼
  login/
    page.tsx                              # Card + Google signIn Server Action

app/(protected)/
  layout.tsx                              # passthrough 래퍼
  dashboard/
    page.tsx                              # auth() 조회 + Header(Avatar) + Cards

app/api/auth/[...nextauth]/
  route.ts                                # handlers 재-export

components/ui/
  button.tsx                              # shadcn 생성
  card.tsx                                # shadcn 생성
  avatar.tsx                              # shadcn 생성
  dropdown-menu.tsx                       # shadcn 생성
  separator.tsx                           # shadcn 생성

__tests__/
  lib/utils.test.ts                       # cn() 유닛 테스트 3개
```

---

## Task 1: Next.js 프로젝트 스캐폴드

**Files:**
- Create: `package.json`, `next.config.ts`, `tsconfig.json`, `app/globals.css`, `app/layout.tsx`, `app/page.tsx`

- [ ] **Step 1: create-next-app 실행**

```bash
npx create-next-app@latest . --typescript --eslint --no-tailwind --no-src-dir --app --import-alias "@/*" --no-turbopack
```

"The directory . contains files that could conflict" 프롬프트가 뜨면 `y` 입력 (기존 `.claude/`, `docs/` 는 영향 없음).

Expected: `Success! Created your Next.js app`

- [ ] **Step 2: 기본 실행 확인**

```bash
npm run dev
```

`http://localhost:3000` 에서 Next.js 기본 페이지 확인. `Ctrl+C`로 종료.

- [ ] **Step 3: Commit**

```bash
git add -A
git commit -m "chore: scaffold Next.js 15 project"
```

---

## Task 2: Tailwind CSS v3 설치 및 설정

**Files:**
- Create: `tailwind.config.ts`, `postcss.config.mjs`
- Modify: `app/globals.css`

- [ ] **Step 1: Tailwind v3 설치**

```bash
npm install -D tailwindcss@3 postcss autoprefixer
npx tailwindcss init -p --ts
```

Expected: `tailwind.config.ts`와 `postcss.config.mjs` 생성.

- [ ] **Step 2: tailwind.config.ts content 경로 수정**

`tailwind.config.ts` 전체를 아래로 교체:

```ts
import type { Config } from "tailwindcss"

const config: Config = {
  content: [
    "./app/**/*.{ts,tsx}",
    "./components/**/*.{ts,tsx}",
  ],
  theme: { extend: {} },
  plugins: [],
}
export default config
```

- [ ] **Step 3: globals.css에 Tailwind directives 추가**

`app/globals.css` 맨 위에 아래 3줄 추가 (기존 내용 앞에):

```css
@tailwind base;
@tailwind components;
@tailwind utilities;
```

- [ ] **Step 4: 빌드 확인**

```bash
npm run build
```

Expected: 오류 없이 빌드 성공.

- [ ] **Step 5: Commit**

```bash
git add tailwind.config.ts postcss.config.mjs app/globals.css
git commit -m "chore: add Tailwind CSS v3"
```

---

## Task 3: shadcn/ui 초기화 및 컴포넌트 추가

**Files:**
- Create: `components.json`, `lib/utils.ts`, `components/ui/button.tsx`, `components/ui/card.tsx`, `components/ui/avatar.tsx`, `components/ui/dropdown-menu.tsx`, `components/ui/separator.tsx`
- Modify: `tailwind.config.ts`, `app/globals.css`

- [ ] **Step 1: shadcn init 실행**

```bash
npx shadcn@latest init
```

프롬프트 응답:
- Style → **Default**
- Base color → **Neutral**
- CSS variables → **Yes**

이 명령이 `tailwind.config.ts`(CSS 변수 색상 추가), `app/globals.css`(CSS 변수 추가), `components.json`, `lib/utils.ts`를 생성/수정.

- [ ] **Step 2: 필요 컴포넌트 추가**

```bash
npx shadcn@latest add button card avatar dropdown-menu separator
```

Expected: `components/ui/` 아래에 파일 5개 생성.

- [ ] **Step 3: 빌드 확인**

```bash
npm run build
```

Expected: 오류 없이 빌드 성공.

- [ ] **Step 4: Commit**

```bash
git add -A
git commit -m "chore: add shadcn/ui with Button, Card, Avatar, DropdownMenu, Separator"
```

---

## Task 4: Prisma 설치 및 스키마 정의

**Files:**
- Create: `prisma/schema.prisma`, `lib/db.ts`
- Modify: `.gitignore`

- [ ] **Step 1: Prisma 설치**

```bash
npm install prisma @prisma/client
npx prisma init
```

Expected: `prisma/schema.prisma`와 `.env` 파일 생성.

- [ ] **Step 2: 생성된 .env 삭제**

```bash
del .env
```

`.gitignore`에 `.env*` 패턴이 있는지 확인. 없으면 아래 두 줄 추가:

```
.env*
!.env.example
```

- [ ] **Step 3: prisma/schema.prisma 작성**

파일 전체를 아래로 교체:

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
  id                String  @id @default(cuid())
  userId            String
  type              String
  provider          String
  providerAccountId String
  refresh_token     String? @db.Text
  access_token      String? @db.Text
  expires_at        Int?
  token_type        String?
  scope             String?
  id_token          String? @db.Text
  session_state     String?
  user              User    @relation(fields: [userId], references: [id], onDelete: Cascade)

  @@unique([provider, providerAccountId])
}

model Session {
  id           String   @id @default(cuid())
  sessionToken String   @unique
  userId       String
  expires      DateTime
  user         User     @relation(fields: [userId], references: [id], onDelete: Cascade)
}

model VerificationToken {
  identifier String
  token      String
  expires    DateTime

  @@unique([identifier, token])
}
```

- [ ] **Step 4: lib/db.ts 작성**

```ts
import { PrismaClient } from "@prisma/client"

const globalForPrisma = globalThis as unknown as {
  prisma: PrismaClient | undefined
}

export const prisma =
  globalForPrisma.prisma ??
  new PrismaClient({
    log: process.env.NODE_ENV === "development" ? ["query", "error", "warn"] : ["error"],
  })

if (process.env.NODE_ENV !== "production") globalForPrisma.prisma = prisma
```

- [ ] **Step 5: .env.local 생성 (로컬 개발용 플레이스홀더)**

프로젝트 루트에 `.env.local` 파일 생성:

```
AUTH_SECRET=dev-secret-32-chars-minimum-here
AUTH_GOOGLE_ID=placeholder
AUTH_GOOGLE_SECRET=placeholder
DATABASE_URL=postgresql://postgres:password@localhost:5432/boilerplate
DATABASE_URL_UNPOOLED=postgresql://postgres:password@localhost:5432/boilerplate
```

- [ ] **Step 6: Commit**

```bash
git add prisma/schema.prisma lib/db.ts .gitignore package.json package-lock.json
git commit -m "feat: add Prisma schema with Auth.js adapter models"
```

---

## Task 5: Auth.js v5 설정

**Files:**
- Create: `lib/auth.ts`, `app/api/auth/[...nextauth]/route.ts`
- Modify: `package.json`

- [ ] **Step 1: Auth.js v5 + Prisma 어댑터 설치**

```bash
npm install next-auth @auth/prisma-adapter
```

- [ ] **Step 2: Prisma 클라이언트 생성**

```bash
npx prisma generate
```

Expected: `Generated Prisma Client`

- [ ] **Step 3: lib/auth.ts 작성**

```ts
import NextAuth from "next-auth"
import Google from "next-auth/providers/google"
import { PrismaAdapter } from "@auth/prisma-adapter"
import { prisma } from "@/lib/db"

export const { handlers, auth, signIn, signOut } = NextAuth({
  adapter: PrismaAdapter(prisma),
  session: { strategy: "jwt" },
  providers: [Google],
  callbacks: {
    session({ session, token }) {
      if (token.sub) {
        session.user.id = token.sub
      }
      return session
    },
  },
})
```

- [ ] **Step 4: app/api/auth/[...nextauth]/route.ts 작성**

```ts
import { handlers } from "@/lib/auth"
export const { GET, POST } = handlers
```

- [ ] **Step 5: TypeScript 컴파일 확인**

```bash
npx tsc --noEmit
```

Expected: 오류 없음. (`@prisma/client` 관련 경고는 무시 가능)

- [ ] **Step 6: Commit**

```bash
git add lib/auth.ts "app/api/auth/[...nextauth]/route.ts" package.json package-lock.json
git commit -m "feat: add Auth.js v5 with Google provider and Prisma adapter"
```

---

## Task 6: 라우트 보호 미들웨어

**Files:**
- Create: `middleware.ts`

- [ ] **Step 1: middleware.ts 작성**

```ts
import { auth } from "@/lib/auth"
import { NextResponse } from "next/server"

export default auth((req) => {
  const isLoggedIn = !!req.auth
  const isProtectedPath = req.nextUrl.pathname.startsWith("/dashboard")

  if (isProtectedPath && !isLoggedIn) {
    return NextResponse.redirect(new URL("/login", req.url))
  }
})

export const config = {
  matcher: ["/((?!api|_next/static|_next/image|favicon.ico).*)"],
}
```

- [ ] **Step 2: TypeScript 컴파일 확인**

```bash
npx tsc --noEmit
```

Expected: 오류 없음.

- [ ] **Step 3: Commit**

```bash
git add middleware.ts
git commit -m "feat: add middleware to protect /dashboard routes"
```

---

## Task 7: 로그인 페이지

**Files:**
- Create: `app/(auth)/layout.tsx`, `app/(auth)/login/page.tsx`

- [ ] **Step 1: app/(auth)/layout.tsx 작성**

```tsx
export default function AuthLayout({ children }: { children: React.ReactNode }) {
  return (
    <div className="flex min-h-screen items-center justify-center bg-background">
      {children}
    </div>
  )
}
```

- [ ] **Step 2: app/(auth)/login/page.tsx 작성**

```tsx
import { signIn } from "@/lib/auth"
import { Button } from "@/components/ui/button"
import {
  Card,
  CardContent,
  CardDescription,
  CardHeader,
  CardTitle,
} from "@/components/ui/card"

export default function LoginPage() {
  return (
    <Card className="w-full max-w-sm">
      <CardHeader className="text-center">
        <CardTitle className="text-2xl">환영합니다</CardTitle>
        <CardDescription>로그인하여 시작하세요</CardDescription>
      </CardHeader>
      <CardContent>
        <form
          action={async () => {
            "use server"
            await signIn("google", { redirectTo: "/dashboard" })
          }}
        >
          <Button type="submit" variant="outline" className="w-full gap-2">
            <svg
              xmlns="http://www.w3.org/2000/svg"
              viewBox="0 0 24 24"
              className="h-4 w-4"
            >
              <path
                d="M22.56 12.25c0-.78-.07-1.53-.2-2.25H12v4.26h5.92c-.26 1.37-1.04 2.53-2.21 3.31v2.77h3.57c2.08-1.92 3.28-4.74 3.28-8.09z"
                fill="#4285F4"
              />
              <path
                d="M12 23c2.97 0 5.46-.98 7.28-2.66l-3.57-2.77c-.98.66-2.23 1.06-3.71 1.06-2.86 0-5.29-1.93-6.16-4.53H2.18v2.84C3.99 20.53 7.7 23 12 23z"
                fill="#34A853"
              />
              <path
                d="M5.84 14.09c-.22-.66-.35-1.36-.35-2.09s.13-1.43.35-2.09V7.07H2.18C1.43 8.55 1 10.22 1 12s.43 3.45 1.18 4.93l2.85-2.22.81-.62z"
                fill="#FBBC05"
              />
              <path
                d="M12 5.38c1.62 0 3.06.56 4.21 1.64l3.15-3.15C17.45 2.09 14.97 1 12 1 7.7 1 3.99 3.47 2.18 7.07l3.66 2.84c.87-2.6 3.3-4.53 6.16-4.53z"
                fill="#EA4335"
              />
            </svg>
            Google로 로그인
          </Button>
        </form>
      </CardContent>
    </Card>
  )
}
```

- [ ] **Step 3: TypeScript 컴파일 확인**

```bash
npx tsc --noEmit
```

Expected: 오류 없음.

- [ ] **Step 4: Commit**

```bash
git add "app/(auth)"
git commit -m "feat: add login page with Google OAuth button"
```

---

## Task 8: 대시보드 페이지

**Files:**
- Create: `app/(protected)/layout.tsx`, `app/(protected)/dashboard/page.tsx`

- [ ] **Step 1: app/(protected)/layout.tsx 작성**

```tsx
export default function ProtectedLayout({ children }: { children: React.ReactNode }) {
  return <>{children}</>
}
```

- [ ] **Step 2: app/(protected)/dashboard/page.tsx 작성**

```tsx
import { auth, signOut } from "@/lib/auth"
import { redirect } from "next/navigation"
import { Avatar, AvatarFallback, AvatarImage } from "@/components/ui/avatar"
import { Button } from "@/components/ui/button"
import { Card, CardContent, CardHeader, CardTitle } from "@/components/ui/card"
import {
  DropdownMenu,
  DropdownMenuContent,
  DropdownMenuItem,
  DropdownMenuLabel,
  DropdownMenuSeparator,
  DropdownMenuTrigger,
} from "@/components/ui/dropdown-menu"

export default async function DashboardPage() {
  const session = await auth()
  if (!session) redirect("/login")

  return (
    <div className="min-h-screen bg-background">
      <header className="border-b">
        <div className="container flex h-16 items-center justify-between px-4">
          <span className="font-semibold">My App</span>
          <DropdownMenu>
            <DropdownMenuTrigger asChild>
              <Button variant="ghost" className="h-8 w-8 rounded-full p-0">
                <Avatar className="h-8 w-8">
                  <AvatarImage
                    src={session.user?.image ?? ""}
                    alt={session.user?.name ?? ""}
                  />
                  <AvatarFallback>
                    {session.user?.name?.[0]?.toUpperCase() ?? "U"}
                  </AvatarFallback>
                </Avatar>
              </Button>
            </DropdownMenuTrigger>
            <DropdownMenuContent align="end" className="w-56">
              <DropdownMenuLabel>
                <div className="flex flex-col space-y-1">
                  <p className="text-sm font-medium leading-none">
                    {session.user?.name}
                  </p>
                  <p className="text-xs leading-none text-muted-foreground">
                    {session.user?.email}
                  </p>
                </div>
              </DropdownMenuLabel>
              <DropdownMenuSeparator />
              <DropdownMenuItem asChild>
                <form
                  action={async () => {
                    "use server"
                    await signOut({ redirectTo: "/login" })
                  }}
                >
                  <button type="submit" className="w-full cursor-pointer text-left">
                    로그아웃
                  </button>
                </form>
              </DropdownMenuItem>
            </DropdownMenuContent>
          </DropdownMenu>
        </div>
      </header>
      <main className="container px-4 py-8">
        <h1 className="mb-8 text-2xl font-bold">
          안녕하세요, {session.user?.name} 님
        </h1>
        <div className="grid gap-4 md:grid-cols-2">
          <Card>
            <CardHeader>
              <CardTitle>Card 1</CardTitle>
            </CardHeader>
            <CardContent>
              <p className="text-muted-foreground">여기에 내용을 추가하세요.</p>
            </CardContent>
          </Card>
          <Card>
            <CardHeader>
              <CardTitle>Card 2</CardTitle>
            </CardHeader>
            <CardContent>
              <p className="text-muted-foreground">여기에 내용을 추가하세요.</p>
            </CardContent>
          </Card>
        </div>
      </main>
    </div>
  )
}
```

- [ ] **Step 3: TypeScript 컴파일 확인**

```bash
npx tsc --noEmit
```

Expected: 오류 없음.

- [ ] **Step 4: Commit**

```bash
git add "app/(protected)"
git commit -m "feat: add dashboard page with session info and sign-out"
```

---

## Task 9: 루트 리다이렉트 페이지

**Files:**
- Modify: `app/page.tsx`

- [ ] **Step 1: app/page.tsx 교체**

파일 전체를 아래로 교체:

```tsx
import { auth } from "@/lib/auth"
import { redirect } from "next/navigation"

export default async function RootPage() {
  const session = await auth()
  redirect(session ? "/dashboard" : "/login")
}
```

- [ ] **Step 2: TypeScript 컴파일 확인**

```bash
npx tsc --noEmit
```

Expected: 오류 없음.

- [ ] **Step 3: Commit**

```bash
git add app/page.tsx
git commit -m "feat: redirect root to /dashboard or /login based on session"
```

---

## Task 10: Vitest 설정 및 유틸 테스트

**Files:**
- Create: `vitest.config.ts`, `vitest.setup.ts`, `__tests__/lib/utils.test.ts`
- Modify: `package.json`

- [ ] **Step 1: Vitest 및 테스팅 라이브러리 설치**

```bash
npm install -D vitest @vitejs/plugin-react jsdom @testing-library/react @testing-library/jest-dom
```

- [ ] **Step 2: 실패 테스트 먼저 작성**

`__tests__/lib/utils.test.ts` 생성:

```ts
import { describe, it, expect } from "vitest"
import { cn } from "@/lib/utils"

describe("cn", () => {
  it("merges class names", () => {
    expect(cn("foo", "bar")).toBe("foo bar")
  })

  it("handles conditional classes", () => {
    expect(cn("foo", false && "bar", "baz")).toBe("foo baz")
  })

  it("resolves Tailwind conflicts in favor of the last value", () => {
    expect(cn("text-red-500", "text-blue-500")).toBe("text-blue-500")
  })
})
```

- [ ] **Step 3: 테스트 실패 확인 (vitest 미설정 상태)**

```bash
npx vitest run __tests__/lib/utils.test.ts
```

Expected: FAIL — `Cannot find module '@/lib/utils'` 또는 alias 오류.

- [ ] **Step 4: vitest.config.ts 작성**

```ts
import { defineConfig } from "vitest/config"
import react from "@vitejs/plugin-react"
import path from "path"

export default defineConfig({
  plugins: [react()],
  test: {
    environment: "jsdom",
    globals: true,
    setupFiles: ["./vitest.setup.ts"],
  },
  resolve: {
    alias: {
      "@": path.resolve(__dirname, "."),
    },
  },
})
```

- [ ] **Step 5: vitest.setup.ts 작성**

```ts
import "@testing-library/jest-dom"
```

- [ ] **Step 6: package.json scripts에 test 추가**

`package.json`의 `"scripts"` 섹션에 추가:

```json
"test": "vitest run",
"test:watch": "vitest"
```

- [ ] **Step 7: 테스트 통과 확인**

```bash
npm test
```

Expected:
```
✓ __tests__/lib/utils.test.ts (3)
  ✓ cn > merges class names
  ✓ cn > handles conditional classes
  ✓ cn > resolves Tailwind conflicts in favor of the last value

Test Files  1 passed
Tests       3 passed
```

- [ ] **Step 8: Commit**

```bash
git add vitest.config.ts vitest.setup.ts __tests__/ package.json package-lock.json
git commit -m "chore: add Vitest with cn utility unit tests"
```

---

## Task 11: 환경변수 템플릿 및 README

**Files:**
- Create: `.env.example`, `README.md`

- [ ] **Step 1: .env.example 작성**

```
# Auth.js
# 생성: npx auth secret  또는  openssl rand -base64 32
AUTH_SECRET=

# Google OAuth
# 발급: https://console.cloud.google.com/apis/credentials
AUTH_GOOGLE_ID=
AUTH_GOOGLE_SECRET=

# Database (Neon)
# Neon 대시보드 → Connection Details
# Pooled connection string 사용
DATABASE_URL=
# Direct connection string 사용 (Prisma migrate/generate용)
DATABASE_URL_UNPOOLED=
```

- [ ] **Step 2: README.md 작성**

```markdown
# Next.js Boilerplate

Next.js 15 + Tailwind CSS v3 + shadcn/ui + Auth.js v5 (Google OAuth) + PostgreSQL (Neon) + Prisma

## Stack

| 분류 | 기술 |
|------|------|
| Framework | Next.js 15 (App Router) |
| Styling | Tailwind CSS v3 + shadcn/ui |
| Auth | Auth.js v5 (Google OAuth, JWT 세션) |
| Database | PostgreSQL (Neon) + Prisma ORM |
| Deployment | Vercel + Neon |
| Testing | Vitest |

## 로컬 개발 환경 설정

### 1. 의존성 설치

\`\`\`bash
git clone <repo-url>
cd nextjs-boilerplate
npm install
\`\`\`

### 2. Neon 데이터베이스 설정

1. [neon.tech](https://neon.tech) 에서 프로젝트 생성
2. 대시보드 → **Connection Details** 에서 복사:
   - **Pooled connection string** → `DATABASE_URL`
   - **Direct connection string** → `DATABASE_URL_UNPOOLED`

### 3. Google OAuth 설정

1. [Google Cloud Console](https://console.cloud.google.com/apis/credentials) 접속
2. **OAuth 2.0 클라이언트 ID** 생성 (웹 애플리케이션)
3. **Authorized redirect URIs** 추가:
   - 로컬: `http://localhost:3000/api/auth/callback/google`
   - 프로덕션: `https://your-app.vercel.app/api/auth/callback/google`
4. **클라이언트 ID** → `AUTH_GOOGLE_ID`, **클라이언트 보안 비밀** → `AUTH_GOOGLE_SECRET`

### 4. 환경변수 설정

\`\`\`bash
cp .env.example .env.local
\`\`\`

`.env.local` 에 위 값들을 채운 뒤 `AUTH_SECRET` 생성:

\`\`\`bash
npx auth secret
\`\`\`

### 5. 데이터베이스 마이그레이션

\`\`\`bash
npx prisma migrate dev --name init
\`\`\`

### 6. 개발 서버 실행

\`\`\`bash
npm run dev
\`\`\`

[http://localhost:3000](http://localhost:3000) 접속

---

## Vercel + Neon 배포

### 1. Vercel 배포

1. GitHub에 푸시
2. [vercel.com](https://vercel.com) 에서 프로젝트 Import
3. 대시보드 → **Settings** → **Environment Variables** 에 `.env.example` 의 모든 키 추가
4. Deploy

### 2. 프로덕션 마이그레이션

Vercel Build Command를 아래로 설정:

\`\`\`
prisma migrate deploy && next build
\`\`\`

---

## 프로젝트 구조

\`\`\`
app/
  (auth)/login/          # 로그인 페이지 (공개)
  (protected)/dashboard/ # 대시보드 (인증 필요)
  api/auth/[...nextauth] # Auth.js 핸들러
lib/
  auth.ts                # Auth.js 설정 (Google + PrismaAdapter)
  db.ts                  # Prisma 클라이언트 싱글턴
  utils.ts               # Tailwind 클래스 병합 유틸 (cn)
prisma/
  schema.prisma          # User, Account, Session, VerificationToken
middleware.ts            # /dashboard 보호, 미인증 → /login
\`\`\`

## 테스트

\`\`\`bash
npm test
\`\`\`
```

- [ ] **Step 3: .env.local이 gitignore 처리되어 있는지 확인**

```bash
git status
```

Expected: `.env.local`이 untracked files 목록에 **나타나지 않음**.

- [ ] **Step 4: 최종 빌드 확인**

```bash
npm run build
```

Expected: 빌드 성공. (Google OAuth 크리덴셜 없이도 빌드는 통과함)

- [ ] **Step 5: Commit**

```bash
git add .env.example README.md
git commit -m "docs: add .env.example and Neon/Vercel deployment README"
```
