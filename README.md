# マイチークカラーマップ (일본어 버전) 새 앱 배포 가이드

이 폴더가 통째로 하나의 독립된 정적 사이트예요. 기존 한국어 앱과 따로 배포하면 돼요.

## 1. Supabase 선택
- **기존 프로젝트를 같이 쓰기:** config.js를 그대로 쓰면 돼요. 같은 계정·같은 데이터가 두 앱에서 보여요. SQL 실행은 필요 없어요.
- **새 프로젝트로 분리하기:** Supabase에서 새 프로젝트를 만들고 SQL Editor에 supabase-schema.sql을 Run한 뒤, config.js의 URL과 키를 새 프로젝트 값으로 바꿔요.

## 2. 올리기
- Netlify: https://app.netlify.com/drop 에 이 폴더를 통째로 끌어다 놓아요. (새 사이트 = 새 주소)
- Vercel / Cloudflare Pages / GitHub Pages: 이 폴더를 새 저장소로 올려요.

## 3. 로그인 주소 등록
Supabase > Authentication > URL Configuration의 Site URL / Redirect URLs에 새 주소를 넣어요.
기존 앱 주소를 쓰고 있다면 지우지 말고 새 주소를 추가해요(같은 Supabase를 같이 쓰는 경우).
