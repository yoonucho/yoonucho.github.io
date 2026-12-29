# Ruby 런타임 업그레이드 계획

## 목적

PR #23에서 갱신한 `addressable 2.10.0`의 런타임 보안 전제를 검증·배포 환경에 반영한다. 현재 검증 Workflow는 Ruby 2.7.8을 사용하고, 배포용 Dockerfile은 `ruby:2-slim` 및 Bundler 2.0.2를 사용한다. `Gemfile.lock`은 Bundler 2.0.1을 기록한다.

현재의 Jekyll 빌드 성공은 Ruby 2.7에서 의존성을 설치하고 사이트를 생성했다는 뜻이다. Addressable 2.10.0의 Ruby 3.3 미만 URI-template ReDoS 제약을 해소했다는 뜻은 아니다.

## 변경 범위

- PR 검증 Workflow의 Ruby와 Bundler 버전을 호환되는 조합으로 갱신한다.
- 배포 Dockerfile의 Ruby 베이스 이미지와 Bundler 버전을 함께 갱신한다.
- `Gemfile.lock`의 `BUNDLED WITH`를 선택한 Bundler에 맞춘다.
- PR 설명에 보안 의존성 수정, 검증 Workflow, 런타임 변경 및 관련 검증을 반영한다.
- 기존 배포 Workflow의 트리거와 배포 절차는 변경하지 않는다. 컨테이너 런타임 변경만 별도로 적용한다.

## 진행 단계

1. **기준 상태 기록**
   - 현재 PR head SHA, Ruby/Bundler/Jekyll 및 잠긴 gem 버전을 기록한다.
   - 배포 Workflow와 Dockerfile의 현 상태를 보존하고 변경 범위를 확인한다.

2. **호환성 사전 점검**
   - Ruby 3.3에서 Bundler 버전을 선택하고 lockfile과 일치시키는 방법을 확인한다.
   - Jekyll 4.0.0, `sassc 2.2.1`, `ffi`, EventMachine 등 네이티브 확장 gem의 설치·빌드 가능성을 확인한다.
   - Ruby 3.3에서 의존성 설치 또는 빌드가 안 되면 오류 원인을 분리한다. 무관한 gem을 일괄 업그레이드하지 않는다.

3. **PR 검증 Workflow 갱신**
   - Ruby 3.3 이상과 선택한 Bundler로 의존성 설치 및 production Jekyll build를 실행한다.
   - 산출물은 검증만 하고 배포하거나 gh-pages에 push하지 않는다.

4. **배포 이미지 갱신**
   - Dockerfile의 Ruby 이미지를 고정된 Ruby 3.3 패치 버전으로 지정한다.
   - Bundler 설치 버전과 `Gemfile.lock`의 `BUNDLED WITH`를 일치시킨다.
   - 기존 배포 Workflow는 수정하지 않는다.

5. **검증**
   - PR Workflow에서 `bundle install`과 `JEKYLL_ENV=production bundle exec jekyll build`가 모두 성공하는지 확인한다.
   - 배포 Docker 이미지 빌드와 기존 build action 실행을 확인한다.
   - gem native extension 관련 경고·오류, Jekyll 출력 변화, 배포 경로 및 권한 변화가 없는지 확인한다.
   - 실패 시 로그와 원인을 기록하고 성공으로 간주하지 않는다.

6. **정리**
   - PR 설명을 실제 파일 변경 및 검증 결과에 맞게 수정한다.
   - Copilot 리뷰 두 코멘트의 해결 여부를 확인한다.
   - CI와 배포 이미지 검증이 모두 통과하기 전에는 PR을 병합하지 않는다.

## 주요 위험과 대응

| 위험 | 영향 | 대응 |
| --- | --- | --- |
| 오래된 Jekyll 또는 Ruby gem이 Ruby 3.3과 호환되지 않음 | 설치·빌드 실패 또는 사이트 산출물 변화 | 우선 실패 gem을 특정하고 최소 변경만 검토 |
| 네이티브 확장 컴파일 실패 | Docker 이미지 빌드 중단 | 빌드 도구/헤더와 Ruby ABI를 확인하고 CI 및 Docker에서 재현 |
| Bundler와 lockfile 버전 불일치 | 잠금 파일 갱신 또는 설치 실패 | 두 환경에서 같은 Bundler 버전을 고정 |
| Ruby 이미지의 태그 변경으로 재현성 저하 | 추후 빌드 결과 차이 | Ruby 3.3 패치 버전 태그를 고정하고 변경 이력을 기록 |
| 런타임 변경에 따른 배포 회귀 | 사이트 배포 실패 또는 렌더링 차이 | 배포 전 production build를 검증하고 기존 이미지로 되돌릴 수 있게 기록 |

## 롤백 기준

다음 중 하나라도 발생하면 런타임 변경을 배포하지 않거나 변경을 되돌린다.

- 잠긴 의존성을 선택한 Ruby/Bundler 조합에서 설치할 수 없음
- production Jekyll build가 실패하거나 기존 대비 의미 있는 산출물 회귀가 확인됨
- 배포용 Docker 이미지 또는 기존 build action이 실패함
- 해결되지 않은 보안 또는 호환성 경고가 남음

롤백은 Ruby 베이스 이미지, Bundler 버전, lockfile의 Bundler 메타데이터를 마지막 검증된 조합으로 함께 되돌린다.

## 완료 조건

- PR 검증 Workflow가 선택한 Ruby/Bundler 조합에서 성공한다.
- Docker 이미지와 기존 배포 build action이 성공한다.
- 기존 배포 Workflow의 트리거와 배포 동작은 그대로 유지된다.
- PR 설명과 리뷰 지적 상태가 실제 변경 사항과 일치한다.
