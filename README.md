# younggam-map-site
영감맵 사이트 (younggam-map.github.io)

## 유입·팔로우 측정 (GoatCounter: younggam.goatcounter.com)

인스타 바이오 링크는 하나뿐이라, **새 릴스·캐러셀을 올릴 때마다 바이오 링크의 `utm_campaign`을 그 게시물 이름으로 바꿔요.**

| 어디에 거는 링크 | 주소 |
|---|---|
| 바이오 링크 | `https://younggam-map.github.io/?utm_source=ig&utm_medium=bio&utm_campaign=YYMMDD-장소` |
| 스토리 링크 스티커 | `https://younggam-map.github.io/?utm_source=ig&utm_medium=story&utm_campaign=YYMMDD-장소#p-장소id` |

- 예: `utm_campaign=1213-saytouche` (영문 소문자·숫자·하이픈만)
- GoatCounter **Campaigns** 위젯에 게시물별 방문 수가 자동으로 쌓여요.
- 이벤트
  - `follow/<campaign>/<home|article|place>`: 사이트에서 인스타 프로필(팔로우) 버튼 클릭. 캠페인 없이 들어오면 `none`
  - `ig-post/<reel|card>/<장소id>`: 사이트에서 영감매거진 릴스·카드 게시물 열기
- 릴스 자체에서 프로필 방문·팔로우가 몇 번 일어났는지는 인스타 앱 게시물 인사이트(프로필 활동 → 팔로우)에서 봐요.
