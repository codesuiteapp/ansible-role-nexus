# Nexus Repository 설정

[시작 가이드](getting-started.md)의 `site.yml`에서 `vars` 아래 값을 조정합니다. 서로 다른 서비스를 같은 호스트에 배포할 때는 이미지와 경로, 네트워크 변수를 role별로 분리하세요.

| 변수 | 기본값 또는 입력 조건 | 동작 |
| --- | --- | --- |
| `nexus_port` | 8081 | 호스트에 게시하는 포트입니다. |
| `nexus_home` | /app/nexus-docker | Compose 프로젝트 경로입니다. |
| `nexus_image` / `nexus_ver` | sonatype/nexus3 / latest | 배포 전에 검증한 이미지 태그를 고정하세요. |
| `use_dkr_net` / `dkr_network` | false / devops_net | 활성화 시 기존 외부 네트워크에 연결합니다. |
| `nexus_user` | 200 | 데이터 디렉터리의 소유자와 그룹에 모두 사용합니다. |
| `nexus_data` | /data/nexus | vars/main.yml의 경로가 defaults/main.yml보다 우선합니다. 컨테이너 /nexus-data에 연결합니다. |
| `use_traefik_tls` | false | Traefik과 함께 사용할 TLS 옵션입니다. |

외부 네트워크를 사용하려면 먼저 [Docker role](https://github.com/codesuiteapp/ansible-role-docker)에서 네트워크를 생성하세요. 대상 VM에서 `sudo docker network inspect devops_net`으로 확인합니다.

[기본 변수](../defaults/main.yml) · [경로 변수](../vars/main.yml) · [Compose 템플릿](../templates/docker-compose.yml.j2)

[README로 돌아가기](../README.md)
