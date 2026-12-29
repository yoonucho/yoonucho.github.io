# Ruby 런타임 업그레이드 계획 및 결과

## 목적

PR #23에서 갱신한 `addressable 2.10.0`의 런타임 보안 전제를 검증·배포 환경에 반영한다. 기존에는 PR 검증 Workflow가 Ruby 2.7.8, 배포용 Dockerfile이 `ruby:2-slim` 및 Bundler 2.0.2, `Gemfile.lock`이 Bundler 2.0.1을 사용했다.

Ruby 2.7에서의 빌드 성공만으로 Addressable 2.10.0의 Ruby 3.3 미만 URI-template ReDoS 제약이 해소되지는 않는다.

## 변경 내용

- PR 검증 Workflow와 배포 Dockerfile을 Ruby 3.3.14 및 Bundler 2.5.23으로 맞췄다.
- `Gemfile.lock`의 `BUNDLED WITH`를 2.5.23으로 변경했다.
- 기존 배포 Workflow의 트리거와 배포 절차는 수정하지 않았다.
- PR 검증에서는 의존성 설치와 Jekyll production build 후 배포 액션 Docker 이미지만 빌드한다. 배포 entrypoint는 실행하지 않으며 gh-pages push를 하지 않는다.
- PR 설명에 Workflow, 런타임, lockfile 및 검증 범위를 반영했다.

## 검증 결과

실행: [GitHub Actions run 52573844853](https://github.com/yoonucho/yoonucho.github.io/actions/runs/52573844853)

| 단계 | 결과 |
| --- | --- |
| Ruby 3.3.14 / Bundler 2.5.23 설정 | 성공 |
| `bundle install` | 성공 |
| `JEKYLL_ENV=production bundle exec jekyll build` | 성공 |
| 배포 액션 Docker 이미지 빌드 | 성공 |
| 실제 gh-pages 배포 실행 | 수행하지 않음 |

이 검증은 배포 이미지 생성과 동일한 Dockerfile의 빌드를 확인한다. 실제 배포 entrypoint를 실행해 gh-pages에 push하는 검증은 포함하지 않는다.

## Copilot 리뷰 반영

- Addressable 2.10.0 런타임 관련 지적: CI와 Docker 이미지 모두 Ruby 3.3.14로 올리고 Bundler를 일치시켰다.
- PR 설명에 Workflow 변경이 누락됐다는 지적: PR summary와 validation 항목에 반영했다.
- 두 리뷰 스레드는 변경 및 설명 반영 후 해결 처리했다.

## 롤백 참고

배포 문제가 발생하면 Ruby 베이스 이미지, Bundler 버전, lockfile의 Bundler 메타데이터를 마지막 검증된 조합으로 함께 되돌린다. 기존 배포 Workflow 자체는 변경하지 않았으므로 배포 트리거/절차의 복구는 필요하지 않다.
