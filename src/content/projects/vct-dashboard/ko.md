---
title: "VCT Dashboard"
summary: "Valorant Champions Tour의 경기, 결과, 팀, 대회와 즐겨찾는 팀을 모아 보는 웹 대시보드."
role: "개인 프로젝트"
context: "대학 프로젝트, 풀스택 개발 수업"
---

**문제:** 수업의 과제는 웹 앱을 만드는 것이었는데, 날씨 앱이나 비슷한 API를 쓰는 흔한 과제 대신 제 아이디어를 구현하고 싶었습니다. 그래서 이 프로젝트에 딱 맞는 API를 찾아, 개인 맞춤형 Valorant e스포츠 트래커를 만들었습니다.

**기술적 결정:** Next.js와 Prisma는 강의에서 소개하고 설명한, 프로젝트의 필수 조건이었습니다. 데이터에는 아이디어에 맞는 vlrggapi를 선택했습니다.

VCT Dashboard는 Valorant Champions Tour 소식을 한곳에 모읍니다. 예정 경기와 최근 결과, 지역별 대회, 지역 필터가 있는 팀 페이지, 검색, 즐겨찾는 팀 목록을 제공합니다.

**구성:** 로컬 Python 서비스인 오픈소스 스크레이퍼 vlrggapi가 vlr.gg에서 데이터를 읽어 옵니다. 웹 앱은 Next.js와 TypeScript로 만들었고, 자체 API 라우트를 통해 데이터를 가져오며 브라우저에서는 TanStack Query를 사용합니다. 계정과 즐겨찾는 팀은 Prisma를 통해 SQLite에 저장합니다.

**제 역할:** 아이디어는 제가 냈습니다. 앱은 직접 살펴보고 대략적으로 테스트했으며, 눈에 띄는 문제는 직접 수정했습니다.
