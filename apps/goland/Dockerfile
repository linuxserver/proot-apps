ARG REPO
FROM ghcr.io/${REPO}:debian-trixie AS rootfs
ARG REPO

# Install packages
RUN \
  echo "**** install packages ****" && \
  apt-get update && \
  apt-get install -y --no-install-recommends \
    fontconfig \
    git \
    libatk-bridge2.0-0t64 \
    libatk1.0-0t64 \
    libatspi2.0-0t64 \
    libcups2t64 \
    libfreetype6 \
    libnss3 \
    libwayland-cursor0 \
    libxcomposite1 \
    libxext6 \
    libxi6 \
    libxkbcommon0 \
    libxrender1 \
    libxtst6 \
    openssh-client && \
  echo "**** download goland ****" && \
  mkdir /opt/goland && \
  ARCH=$(uname -m| sed 's/x86_64/linux/g'| sed 's/aarch64/linuxARM64/') && \
  curl -o \
    /tmp/goland.tar.gz -L \
    "https://download.jetbrains.com/product?code=GO&latest&distribution=${ARCH}" && \
  tar -xf \
    /tmp/goland.tar.gz -C \
    /opt/goland --strip-components=1 && \
  echo "**** desktop file ****" && \
  DESKTOP_FILE=/usr/share/applications/goland-pa.desktop && \
  echo '[Desktop Entry]' > ${DESKTOP_FILE} && \
  echo 'Type=Application' >> ${DESKTOP_FILE} && \
  echo 'Name=GoLand PA' >> ${DESKTOP_FILE} && \
  echo 'Icon=goland' >> ${DESKTOP_FILE} && \
  echo 'Exec=/bin/sh -c "$HOME/.local/bin/proot-apps run ghcr.io/'${REPO}':goland %U"' >> ${DESKTOP_FILE} && \
  echo "**** record upstream versions ****" && \
  echo "goland $(jq -r '.version' /opt/goland/product-info.json)" > /upstream-versions && \
  echo "**** set bin name ****" && \
  echo "goland-pa" > /bin-name && \
  echo "**** cleanup ****" && \
  apt-get autoclean && \
  rm -rf \
    /root/.cache \
    /var/lib/apt/lists/* \
    /var/tmp/* \
    /tmp/*

COPY ./entrypoint /entrypoint
COPY ./install /install
COPY ./remove /remove

FROM scratch
COPY --from=rootfs / /
