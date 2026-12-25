# 반짝 두뇌 놀이터 12.26.6 — 정적 호스팅 / PWA 패키지

이 패키지는 Google Apps Script의 상단 경고 배너와 `iframe` 마이크 차단을 없앤 **단독 실행형 웹앱(PWA)** 입니다.

## 포함 파일
- `index.html` (전체 앱 단일 파일, 외부 광고·추적·iframe 없음)
- `manifest.json` (iPad/모바일 홈 화면 추가용)
- `icon.svg` (앱 아이콘)

## 무료 배포 방법 (택 1)
1. **GitHub Pages (무료·추천)**
   - 새 비공개/공개 저장소에 이 3개 파일(`index.html`, `manifest.json`, `icon.svg`)을 올리고
   - `Settings` → `Pages` → `Deploy from a branch` (`main` / `/ (root)`) 선택
   - 발급된 `https://<아이디>.github.io/<저장소명>/` 주소를 iPad Safari로 열기
2. **Cloudflare Pages / Netlify Drop**
   - 압축을 푼 폴더를 그대로 드래그 앤 드롭하면 HTTPS 주소가 즉시 발급됩니다.

## iPad 홈 화면에 앱처럼 추가
- Safari로 발급된 주소를 연 뒤 **공유 버튼 → 홈 화면에 추가**를 누르면 주소창·배너 없이 전체 화면으로 실행되며, `따라 말하기` 마이크 권한(`SpeechRecognition`)도 정상적으로 뜹니다.

## 참고
- 모든 진행 기록·언어 설정·난이도 고정·부모 모드 PIN(`0000`)은 기기 브라우저(`localStorage`)에 자동 저장됩니다.
- 별도 Google Sheet 연동(`콘텐츠_데이터` 탭)이 필요할 때는 기존 GAS 버전을 병행 사용하시면 됩니다.
