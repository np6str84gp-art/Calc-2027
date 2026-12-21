# 2027 내 돈 계산기 · 1단계 유입 준비 (검색 등록 체크리스트 + 홍보 초안)

- 라이브 주소: https://np6str84gp-art.github.io/Calc-2027/
- 사이트맵: https://np6str84gp-art.github.io/Calc-2027/sitemap.xml
- robots.txt: https://np6str84gp-art.github.io/Calc-2027/robots.txt
- 기준일: 2026-12-21

---

## 1. 검색엔진 등록 3분 체크리스트

### ① 구글 서치콘솔 (Google Search Console)
1. https://search.google.com/search-console 접속 → Google 계정 로그인
2. 왼쪽 위 **속성 추가** → **URL 접두어** 선택 → 아래 주소 그대로 입력
   `https://np6str84gp-art.github.io/Calc-2027/`
3. **소유권 확인** 화면에서 **HTML 태그** 방식 선택 → 화면에 나오는
   `<meta name="google-site-verification" content="...">` 한 줄을 복사
4. 복사한 메타태그를 피클(나)에게 그대로 보내 주세요 → `index.html` `<head>`에 넣고 바로 다시 배포합니다.
5. 확인이 끝나면 왼쪽 메뉴 **Sitemaps(사이트맵)** → 아래 주소 입력 후 **제출**
   `https://np6str84gp-art.github.io/Calc-2027/sitemap.xml`
6. 상단 **URL 검사**에 `https://np6str84gp-art.github.io/Calc-2027/` 입력 → **색인 생성 요청**

> 참고: 소유권 확인은 HTML 태그 외에 "HTML 파일 업로드" 방식도 있어요. 어느 쪽이든 화면에 나온 파일/태그를 피클에게 보내 주면 처리해 드립니다.

### ② 네이버 서치어드바이저 (Naver Search Advisor)
1. https://searchadvisor.naver.com 접속 → 네이버 계정 로그인
2. **사이트 등록** → `https://np6str84gp-art.github.io/Calc-2027/` 입력
3. **소유확인** → **HTML 태그** 선택 → `<meta name="naver-site-verification" content="...">` 한 줄을 복사
4. 복사한 메타태그를 피클에게 보내 주세요 → `index.html` `<head>`에 넣고 바로 다시 배포합니다.
5. **요청 → 사이트맵 제출** → `sitemap.xml` 입력
   `https://np6str84gp-art.github.io/Calc-2027/sitemap.xml`
6. **요청 → 웹페이지 수집**에서 메인 주소 수집 요청

### 이미 준비된 것 (직접 확인용)
- `robots.txt`에 사이트맵 주소가 들어가 있어요.
- `sitemap.xml`이 라이브 루트에 올라가요 (`lastmod 2026-12-21`, `weekly`, `priority 1.0`).
- `<head>`에 `canonical`, `og:url`, 다국어 `og:locale`, `apple-touch-icon(icon.svg)`, 검색 키워드 메타가 들어가 있어요.

---

## 2. 한국어 홍보 글 초안

### ① 짧은 버전 (스레드 / 인스타 캡션 / 단톡방 공유용)

```
2027년 1월부터 내 월급·세금 진짜 얼마나 바뀌는지 정리해 봤어요.

• 최저임금 시급 10,700원 → 월 2,236,300원 (주 40시간·209시간 기준) 확정
• 국민연금 근로자 4.75% → 5.0% (확정) · 건강보험 3.595% 동결
• 프리랜서 원천징수 3.3% → 2.2% (국회 통과·공포 전)
• 실업급여 하한 하루 68,480원 (확정)
• 월세 세액공제 연 한도 1,400만 원 · 청년 17% (국회 통과·공포 전)

회원가입 없이 10초 만에 계산하고, 캘린더 가계부까지 한곳에 모아 뒀어요.
👉 https://np6str84gp-art.github.io/Calc-2027/

한국어·English·日本語·中文·Español·Tiếng Việt 6개 언어 지원
입력한 내용은 내 브라우저에만 저장돼요.
```

### ② 정보성 버전 (직장인·알바 커뮤니티 / 블로그용)

```
[2027년 돈·세금 바뀌는 것 총정리] 월급·실업급여·프리랜서·월세 공제, 10초 계산

2027년 1월부터 최저임금, 국민연금, 프리랜서 원천징수, 실업급여 하한액 등이 바뀝니다.
내 조건에 맞게 얼마가 달라지는지 직접 계산해 볼 수 있는 무료 계산기를 만들어 봤어요.

■ 2027년 확정·예정 변화 한눈에
1) 최저임금: 시급 10,700원 (확정) → 주 40시간(월 209시간) 기준 월 2,236,300원
2) 국민연금: 근로자 4.75% → 5.0% (확정)
3) 건강보험: 근로자 3.595% 동결 (결정)
4) 고용보험: 근로자 0.9% → 1.0% 정부안 (공포 전)
5) 프리랜서 원천징수: 3.3% → 2.2% (국회 통과·공포 전, 지급일 기준)
6) 실업급여 하한액: 하루 68,480원 (확정) · 상한액 103% 연동안 (공포 전)
7) 근로장려금: 2027년 소득분부터 단독 2,600만·홑벌이 3,700만·맞벌이 5,200만 기준(최대 180·310·360만) (공포 전)
8) 월세 세액공제: 연 한도 1,400만 원, 청년 무관 17% (국회 통과·공포 전)
9) 퇴직금·대출이자·연봉 실수령·4대보험도 같은 화면에서 계산

■ 이런 분들께
- "2027년에 내 월급 실수령이 얼마나 바뀌지?" 궁금한 직장인
- 알바·아르바이트 월급, 주휴수당 포함 금액을 확인하고 싶은 분
- 프리랜서·프리랜서 사업자, 2027년 1월 정산 금액이 궁금한 분
- 퇴직금, 실업급여, 근로장려금, 월세 공제, 대출 이자를 한 번에 비교해 보고 싶은 분

■ 쓸 수 있는 기능
- 연봉 실수령(2026년 vs 2027년 매달 변화)
- 4대보험 비교(보험별 2026년 → 2027년)
- 프리랜서 3.3% → 2.2% 실수령 비교
- 실업급여 예상 총액(퇴직 전 평균 급여·가입기간별)
- 대출이자(원리금균등·원금균등·만기일시)
- 근로장려금(단독·홑벌이·맞벌이)
- 퇴직금(세전 예상액)
- 최저임금 월급(주휴수당 포함·제외)
- 월세 세액공제
- 캘린더 가계부(수입·지출 기록)

■ 쓰는 방법
주소를 열면 바로 계산돼요. 회원가입·앱 설치 없어요.
입력값과 가계부 기록은 서버로 보내지 않고 내 기기(브라우저)에만 저장됩니다.
한국어·English·日本語·中文·Español·Tiếng Việt 6개 언어를 지원해요.

👉 https://np6str84gp-art.github.io/Calc-2027/

※ 계산 결과는 2026년 12월 21일 기준 참고용이고, "공포 전" 항목은 최종 관보에 따라 달라질 수 있어요.
```

---

## 3. 외국인용 짧은 홍보 글 초안 (3종)

### English (expats / workers in Korea)

```
Korea 2027 money changes — check your own numbers in 10 seconds.

• Minimum wage: ₩10,700/hr (confirmed) → ₩2,236,300/month at 40 hrs/week
• National pension: worker 4.75% → 5.0% (confirmed); health insurance 3.595% frozen
• Freelance withholding: 3.3% → 2.2% (passed, not yet enacted — based on payment date)
• Unemployment benefit floor: ₩68,480/day (confirmed)
• Rent tax credit: cap ₩14M/year, 17% for youth (passed, not yet enacted)

No sign-up. Net salary, social insurance, severance, loan interest, EITC, minimum wage and rent credit, plus a calendar ledger — all in one page.
👉 https://np6str84gp-art.github.io/Calc-2027/

Available in English, 한국어, 日本語, 中文, Español, Tiếng Việt.
Everything you enter stays in your browser.
```

### 日本語 (韓国で働く外国人向け)

```
韓国・2027年の給料と税金の変化を10秒でチェック。

• 最低賃金：時給10,700ウォン（確定）→ 週40時間で月2,236,300ウォン
• 国民年金：労働者 4.75% → 5.0%（確定）／健康保険 3.595% 据え置き
• フリーランス源泉徴収：3.3% → 2.2%（国会通過・公布前、支給日基準）
• 失業給付の下限：1日68,480ウォン（確定）
• 家賃税額控除：年間上限1,400万ウォン、青年は所得に関係なく17%（公布前）

会員登録なし。手取り給与・4大保険・退職金・ローン利息・勤労奨励金・最低賃金・家賃控除に、カレンダー家計簿もひとつのページで。
👉 https://np6str84gp-art.github.io/Calc-2027/

日本語・한국어・English・中文・Español・Tiếng Việt 対応。
入力した内容はお使いのブラウザにのみ保存されます。
```

### Tiếng Việt (người nước ngoài làm việc tại Hàn Quốc)

```
Người lao động tại Hàn Quốc: thay đổi tiền lương & thuế năm 2027 — tính thử trong 10 giây.

• Lương tối thiểu: 10.700 KRW/giờ (đã chốt) → 2.236.300 KRW/tháng (40 giờ/tuần)
• Lương hưu quốc gia: người lao động 4,75% → 5,0% (đã chốt); bảo hiểm y tế 3,595% giữ nguyên
• Khấu trừ thuế thu nhập (freelance): 3,3% → 2,2% (đã thông qua, chưa ban hành — tính theo ngày nhận tiền)
• Trợ cấp thất nghiệp mức sàn: 68.480 KRW/ngày (đã chốt)
• Giảm trừ thuế tiền thuê nhà: trần 14 triệu KRW/năm, 17% cho thanh niên (chưa ban hành)

Không cần đăng ký. Lương thực nhận, bảo hiểm 4 loại, trợ cấp thôi việc, lãi vay, trợ cấp EITC, lương tối thiểu, khấu trừ tiền thuê nhà và sổ chi tiêu theo lịch — tất cả trong một trang.
👉 https://np6str84gp-art.github.io/Calc-2027/

Hỗ trợ Tiếng Việt, 한국어, English, 日本語, 中文, Español.
Mọi dữ liệu bạn nhập chỉ lưu trên trình duyệt của bạn.
```

---

## 4. 올릴 때 참고

- 같은 문구를 여러 곳에 올릴 때는 제목만 조금씩 바꾸면 스팸으로 보일 가능성이 줄어요.
- 댓글로 "2027년 최저임금 얼마예요?" 같은 질문이 오면 답에 계산기 링크를 함께 달아 주세요.
- 링크는 항상 `https://np6str84gp-art.github.io/Calc-2027/` 한 주소만 사용해요.
- "확정"과 "공포 전" 표시는 꼭 유지해요. 공포 전 항목을 확정처럼 쓰지 않습니다.
