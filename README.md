# country

[Blade Cup 게임 열기](https://country.bladegames.workers.dev/)

24개국 중 두 나라를 선택해 대결합니다. 랜덤 모드를 켜면 경기마다 규칙이 바뀌고 돌발 이벤트가 발생합니다.

## 배포

- 게임 파일은 `public/index.html`입니다. 별도 빌드 과정은 없습니다.
- Cloudflare Workers Builds에서 `country` Worker의 프로덕션 브랜치를 `main`으로 연결합니다.
- 저장소 루트에서 `npx wrangler deploy`를 실행하면 `wrangler.jsonc`에 지정한 `public` 폴더가 배포됩니다.
- 배포 후 나라 선택 화면에서 고유 기술 옆의 랜덤 모드 설정을 확인합니다.
