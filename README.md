# 📚 One Bite Books – Server

이 프로젝트는 개인 창작물이 아닌,  
인프런 강의 「**한입 크기 Next.js**」의 실습 과정에서 제공된 **백엔드 서버 코드를 분리하여 관리하기 위한 학습용 레포지토리**입니다.

본 레포지토리는 기존 **One Bite Books** 프로젝트에서  
👉 **서버(API) 부분만을 분리**하여  
프런트엔드와 백엔드를 **독립적으로 배포·운영하는 구조를 경험하고 정리**하는 것을 목표로 합니다.

> ⚠️ 서버 코드는 **강의에서 제공된 파일을 수정 없이 그대로 사용**합니다.

---

## 📖 Reference

- 강의명: 한입 크기 Next.js  
- 강의 링크: https://inf.run/AfmqK

---

## ✨ Features

- 도서 목록 조회 API 제공
- 추천 도서 목록 조회 API 제공
- 도서 상세 조회 API 제공
- REST API 기반 데이터 응답
- Prisma ORM을 통한 데이터베이스 연동

본 서버는 **프런트엔드에서 사용하는 API 제공 역할만 담당**합니다.

---

## 🗂️ Repository Structure
```
one-bite-books-server
├── src
│   ├── modules
│   ├── prisma
│   └── main.ts
├── prisma
├── package.json
└── README.md
```

---

## 🛠 Tech Stack

### Backend
- NestJS
- TypeScript
- Prisma
- REST API

### Database
- Supabase (PostgreSQL)

### Dev / Infra
- Git & GitHub
- Vercel

---

## 🔧 Local Development

### 서버 실행

npm install  
npm run dev  

.env 파일에는 Supabase PostgreSQL 연결 정보가 필요합니다.

---

## 🚀 Deployment

- 본 서버는 **프런트엔드와 분리된 독립 서버**로 배포됩니다.
- 프런트엔드에서는 **Production API Endpoint만 사용**합니다.
- Preview URL은 내부 테스트 및 개발 확인 용도로만 사용합니다.

---

## 📌 Purpose of This Repository

- 강의 제공 서버 코드를 **독립 레포지토리로 분리 관리**
- 프런트엔드 / 백엔드 **분리 배포 구조 이해**
- NestJS + Prisma 기반 API 서버 구조 파악
- Vercel을 활용한 서버 배포 경험

---

## 📎 Notes

- 본 프로젝트의 서버 코드는 인프런 강의 「**한입 크기 Next.js**」에서 제공된 내용을 기반으로 합니다.
- 비즈니스 로직, 데이터베이스 스키마 및 초기 데이터는 **수정 없이 그대로 사용**했습니다.
- 데이터베이스 설계보다는 **프런트엔드와 연동되는 API 서버 구조 이해**를 목표로 합니다.
- 학습 목적의 레포지토리이며, 상업적 사용을 목적으로 하지 않습니다.

---

## 🙌 Author

- 학습 및 서버 분리 배포 정리  
- https://github.com/y-jh107
