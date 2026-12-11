# 반짝반짝 말랑 키즈 쿠킹 스튜디오 🍳

초등 저학년용 **스퀴시북 만들기 놀이**를 폰에서 그대로 해 볼 수 있게 만든 웹 게임입니다.
`work/malang-cooking/` 의 「반짝반짝 말랑 키즈 쿠킹 스튜디오」 16P 배경 5장·오리기 조각 54종을
그대로 옮겼습니다.

- 친구 6명(소율·나린·예나·아린·도윤·시우) + 펫 2마리(쿠키·버터)
- 의상 11벌 · 머리장식 6종 · 구두 3켤레 · 조리도구 12종 · 재료·브런치 소품 12종 · 말랑 스퀴시 2종
- 4단계: 🎨 도안 고르기 → 1 ✂️ 오리기 → 2 ☁️ 솜·테이프 → 3 🍳 꾸미기
- 코너 5곳: 쿠킹 스튜디오 입구 · 재료 손질 & 싱크대 · 오븐 베이킹 & 반죽 · 브런치 플레이팅 & 디저트 · 미니 푸드 포토존
- 코너 놀이: 재료 **쓱싹 씻기**, 도마 위 **톡톡 다지기**, 반죽 **치대기**, 오븐에 **노릇노릇 굽기**, 접시에 **한 상 차림**, 타이머 **띵!**
- 코너마다 미션 3가지(모두 15개) → 다 채우면 브런치 파티 완성
- `📸 놀이판 사진 저장`(1280×1280) · BGM 60.000초 원형 루프

- 라이브: **https://jongimallang.github.io/malang-cooking-squishy/** (저장소 `jongimallang/malang-cooking-squishy`, `main`·`gh-pages` 같은 커밋)
- 블로그: https://blog.naver.com/ultralove486/224512253873

만든 곳: 종이말랑 (https://blog.naver.com/ultralove486)

## 다시 만들기

```bash
python3 work/malang-cooking-game/prep_assets.py        # 조각·배경 webp + data.js + 66조합 실측
python3 work/malang-cooking-game/make_page.py          # 게임 페이지 생성
python3 work/malang-cooking-game/make_bgm_cooking.py   # 60.000초 루프 BGM
```

## 검수

```bash
LD_LIBRARY_PATH=/workspace/.chromium-libs/usr/lib/x86_64-linux-gnu \
  python3 work/malang-cooking-game/test_flow.py         # 360·1180 전 과정
LD_LIBRARY_PATH=/workspace/.chromium-libs/usr/lib/x86_64-linux-gnu \
  python3 work/malang-cooking-game/check_dress_game.py  # 66+36+18조합 실착 검수
LD_LIBRARY_PATH=/workspace/.chromium-libs/usr/lib/x86_64-linux-gnu \
  python3 work/malang-cooking-game/verify_site.py       # 배포 패키지 검수 (--url 로 라이브)
```
