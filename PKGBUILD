# Maintainer: Shadichy <shadichy@blisslabs.org>

pkgname=cros-disks
pkgver=0.1
pkgrel=1
pkgdesc='Disk mounting daemon for ChromiumOS'
arch=('x86_64')
url='https://chromium.googlesource.com/chromiumos/platform2/+/HEAD/cros-disks'
license=('BSD-3-Clause')
provides=('cros-dbus-provider-disks')
conflicts=('cros-shim-udisks2')
optdepends=('cros-fdo-bridge-disks: expose org.freedesktop.UDisks2 to standard Linux file managers')
depends=(
  'cros-libbrillo'
  'cros-libchrome'
  'cros-metrics'
  'cros-minijail'
  'cros-rootdev'
  'cros-dbus-client-headers'
  'cros-system-api'
  'glibc'
  'systemd-libs'
  'util-linux-libs'
)
makedepends=(
  'clang'
  'compiler-rt'
  'cros-common-mk'
  'cros-dbus-bindings'
  'git'
  'gn'
  'lld'
  'llvm'
  'ninja'
  'pkgconf'
  'python'
)
options=('!lto')

_local_src_dir=""

_resolve_local_src() {
  _local_src_dir=""
  if [[ -n "${CROS_LOCAL_SRC:-}" ]]; then
    if [[ -d "${CROS_LOCAL_SRC}/tree/src/platform2/cros-disks" ]]; then
      _local_src_dir="${CROS_LOCAL_SRC}/tree/src/platform2"
    elif [[ -d "${CROS_LOCAL_SRC}/src/platform2/cros-disks" ]]; then
      _local_src_dir="${CROS_LOCAL_SRC}/src/platform2"
    elif [[ -d "${CROS_LOCAL_SRC}/platform2/cros-disks" ]]; then
      _local_src_dir="${CROS_LOCAL_SRC}/platform2"
    elif [[ -d "${CROS_LOCAL_SRC}/cros-disks" ]]; then
      _local_src_dir="${CROS_LOCAL_SRC}"
    fi
  fi
}

_resolve_local_src
if [[ -n "${_local_src_dir}" ]]; then
  source=(
    'cros-disks.service'
    'LICENSE'
    '0001-arch-gn-seccomp.patch'
  )
  sha256sums=(
    'a999954f8243e8b6730f9aba864312382994d1f86aa191bb374fe6c0e6581577'
    'd20e000b94db73939f262badd4994a6451c7f61ddd192e13c90f48399af2c9c6'
    'b49bea76171e0fe201383514136cfc2f3213e333de0b2da30a5dbdb56209f03c'
  )
else
  source=(
    "platform2::git+https://chromium.googlesource.com/chromiumos/platform2.git#branch=main"
    'cros-disks.service'
    'LICENSE'
    '0001-arch-gn-seccomp.patch'
  )
  sha256sums=(
    'SKIP'
    'a999954f8243e8b6730f9aba864312382994d1f86aa191bb374fe6c0e6581577'
    'd20e000b94db73939f262badd4994a6451c7f61ddd192e13c90f48399af2c9c6'
    'b49bea76171e0fe201383514136cfc2f3213e333de0b2da30a5dbdb56209f03c'
  )
fi

prepare() {
  local src_dir="${srcdir}/platform2"

  _resolve_local_src
  if [[ -n "${_local_src_dir}" ]]; then
    src_dir="${_local_src_dir}"
  fi

  rm -rf "${srcdir}/work" "${srcdir}/out"
  mkdir -p "${srcdir}/work" "${srcdir}/out"

  install -Dm644 "${src_dir}/LICENSE" "${srcdir}/work/LICENSE"
  tar -C "${src_dir}" \
    --exclude='./.git' \
    --exclude='__pycache__' \
    --exclude='*.pyc' \
    -cf - cros-disks | tar -C "${srcdir}/work" -xf -

  cd "${srcdir}/work/cros-disks"
  patch -Np1 -i "${srcdir}/0001-arch-gn-seccomp.patch"
}

build() {
  export CC=clang
  export CXX=clang++
  export AR=llvm-ar
  export PKG_CONFIG_IGNORE_CONFLICTS=1
  # libc++ no longer includes <cstring>/<cstdint> transitively.
  export CXXFLAGS="${CXXFLAGS:-} -include cstring -include cstdint"

  platform2-arch-build \
    --pkg cros-disks \
    --src "${srcdir}/work/cros-disks" \
    --out "${srcdir}/out" \
    --libdir /usr/lib \
    --action deviterate

  platform2-arch-build \
    --pkg cros-disks \
    --src "${srcdir}/work/cros-disks" \
    --out "${srcdir}/out" \
    --libdir /usr/lib \
    --action install > "${srcdir}/install.cmds"
}

package() {
  cros-install-to-pkgdir --pkgdir "${pkgdir}" --usr-merge "${srcdir}/install.cmds"
  rm -rf "${pkgdir}/etc/init"
  ln -sfn cros-disks "${pkgdir}/usr/bin/disks"
  install -Dm644 "${srcdir}/cros-disks.service" "${pkgdir}/usr/lib/systemd/system/cros-disks.service"
  install -Dm644 "${srcdir}/work/LICENSE" "${pkgdir}/usr/share/licenses/${pkgname}/LICENSE"
}
