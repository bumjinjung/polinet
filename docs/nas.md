# NAS 서빙 구성

polinet 사이트가 NAS 에서 어떻게 서비스되는지. `nginx.conf`나 DSM 설정을 바꿀 때 읽는다.

- 사이트는 NAS의 Docker 컨테이너 `polinet-nginx`(`nginx:stable-alpine`, 로컬 포트 8081)가 서비스한다. `/web/polinet/site`는 `/usr/share/nginx/html`에, 저장소 루트의 `nginx.conf`는 `/etc/nginx/conf.d/default.conf`에 읽기 전용으로 연결되어 있다.
- 앞단은 DSM 역방향 프록시(제어판 → 로그인 포털 → 고급)다. `polinet.co.kr`과 `www.polinet.co.kr`의 http(80)와 https(443) 규칙 4개가 모두 `http://127.0.0.1:8081`로 보낸다. http 규칙 두 개에는 사용자 지정 머리글 `X-Forwarded-Proto: http`가 있고, `nginx.conf`는 이 헤더를 보고 `https://www.polinet.co.kr`로 301 리디렉트한다.
- 인증서는 DSM이 Let's Encrypt로 받는다. http의 `/.well-known/acme-challenge/`는 DSM이 프록시 전에 직접 처리하므로 리디렉트와 상관없이 갱신된다.
- **`nginx.conf`를 바꾸면 배포만으로는 적용되지 않는다.** 배포 작업은 파일만 올리므로, DSM의 Docker → `polinet-nginx` → 터미널에서 `nginx -t && nginx -s reload`를 실행해야 반영된다(재시작은 필요 없다). 터미널의 "생성 → 명령으로 실행"에 `sh -c "nginx -t && nginx -s reload && echo OK; sleep 60"`을 넣으면 검사가 통과할 때만 reload되고 결과가 화면에 남는다.
