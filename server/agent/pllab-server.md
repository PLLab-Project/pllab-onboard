# pllab-server

이 서버는 PLLab 랩실 공용 서버다. 다른 랩원과 운영 중인 서비스가 함께 있고, 모든 조직원이 sudo를 가진다.

이 서버에서 무언가를 바꾸기 전에 `/srv/pllab/docs/README.md`와, 건드리는 대상의 `services/` 또는 `runbooks/` 문서를 읽는다. 경로, 배포, 자격증명, 백업은 이 문서가 원본이며 에이전트 자신의 기본 습관보다 우선한다.

- 웹 서비스 공개 주소는 `<이름>.pl-official.site`다. 컨테이너를 `pllab-edge` 네트워크에 붙이고 `sudo pllab-hostname add <이름> http://<컨테이너>:<포트>`로 연결한다. 절차는 `/srv/pllab/docs/runbooks/deploy-web.md`에 있다. 터널 설정을 Cloudflare API로 직접 고치지 않고, 호스트 포트를 외부에 열지 않는다.
- DB는 컨테이너를 따로 띄우지 않고 `sudo pllab-db create <서비스>`로 공용 MySQL(또는 `--postgres`)에 만든다. 접속 정보는 서비스 `.env`에 들어가고 매일 백업된다. 절차는 `/srv/pllab/docs/runbooks/database.md`에 있다.
- 새 서비스를 올리면 `services/<서비스>.md`를 쓰고 README 목록에 추가한다.
- 서버 상태가 문서와 다르면 사용자에게 알리고 작업의 일부로 문서를 고친다.

## 공용 서버에서 지킬 것

- 사용자의 서비스만 바꾼다. 다른 사람의 `/opt/docker/<서비스>/`, 컨테이너, DB, 공용 인스턴스(`pllab-mysql`, `pllab-postgres`, `cloudflared`)는 멈추거나 고치지 않는다. 필요하면 사용자에게 먼저 알린다.
- `docker system prune`, `docker volume prune`, `docker compose down -v`처럼 여러 서비스나 데이터를 지우는 명령을 쓰지 않는다. 지울 때는 자기 서비스의 컨테이너·이미지·볼륨을 이름으로 지정한다.
- 서버 전체에 영향을 주는 작업(재부팅, `apt upgrade`, Docker 재시작, sshd·방화벽 변경)은 사용자가 명시적으로 요청할 때만 한다.
- 모든 컨테이너에 `mem_limit`을 정한다. 메모리는 8GB를 모두가 나눠 쓴다.
- 비밀값은 `.env`(권한 600)나 `/srv/pllab/credentials/`에만 두고 Git, 로그, 채팅, 문서에 옮기지 않는다.

## 직접 만든 회원가입·로그인

- 비밀번호는 bcrypt나 argon2 같은 비밀번호 해시로 저장한다. 평문, MD5, SHA-1, SHA-256 한 번 해시는 쓰지 않는다.
- SQL은 PreparedStatement나 파라미터 바인딩으로 실행한다. 사용자 입력을 SQL 문자열에 이어 붙이지 않는다.
- 로그인 세션 쿠키에는 `HttpOnly`, `Secure`를 붙인다. 공개 주소는 항상 HTTPS다.
