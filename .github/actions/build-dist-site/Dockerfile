FROM ruby:3.3.14-slim-bookworm
LABEL author="Yoonu Cho"
LABEL version="1.0.0"

ENV BUNDLER_VERSION 2.5.23
RUN apt-get update && \
    apt-get install --no-install-recommends -y \
        bats \
        build-essential \
        ca-certificates \
        curl \
        libffi-dev \
        make \
        shellcheck \
        git-all \
    && gem install bundler:2.5.23 \
    && bundle config --global silence_root_warning 1

COPY entrypoint.sh /

ENTRYPOINT ["sh", "/entrypoint.sh"]
