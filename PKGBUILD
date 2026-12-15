# Based on the official Arch PKGBUILD by David Runge <dvzrv@archlinux.org>
# https://gitlab.archlinux.org/archlinux/packaging/packages/ironbar
# Adapted to build from a source tree checked out by CI into ./ironbar
# (JakeStanger/ironbar PR #1729 head, or upstream after the PR is merged).

# pkgname is kept as "ironbar" (not a -git/-pr name) so that pacman -Q ironbar,
# IgnorePkg = ironbar and dependants keep working; it replaces the repo package in place.
pkgname=ironbar
_pkgname=ironbar
# _BUILD_LABEL: "r1729" for PR builds, "merged" once the PR is upstream
_label=${_BUILD_LABEL:-r1729}
pkgver=0
pkgrel=1
pkgdesc="Customisable Wayland GTK4 bar written in Rust (with PR #1729: volume app_blacklist)"
arch=(x86_64)
url="https://github.com/JakeStanger/ironbar"
license=(MIT)
depends=(
  cairo
  dbus
  gdk-pixbuf2
  glib2
  glibc
  gtk4
  gtk4-layer-shell
  libevdev
  libgcc
  libinput
  libpulse
  luajit
  lua51-lgi
  pango
  systemd-libs
)
makedepends=(rust git)
optdepends=(
  'networkmanager: for network_manager module'
  'swaync: for notifications module'
  'ttf-font-nerd: for displaying text-based icons'
)
options=(!lto !debug)
source=()

prepare() {
  rm -rf "$srcdir/$_pkgname"
  cp -a "$startdir/$_pkgname" "$srcdir/$_pkgname"
  cd "$_pkgname"
  cargo fetch --locked --target host-tuple
}

pkgver() {
  cd "$_pkgname"
  local _v
  _v=$(sed -n '/^\[workspace.package\]/,/^\[/{s/^version *= *"\(.*\)"/\1/p}' Cargo.toml | head -1)
  [[ -n $_v ]] || _v=$(sed -n 's/^version *= *"\(.*\)"/\1/p' Cargo.toml | head -1)
  printf '%s.%s.%s' "${_v//-/}" "$_label" "$(git rev-parse --short=7 HEAD)"
}

build() {
  cd $_pkgname
  export RUSTFLAGS="${RUSTFLAGS:-} -C target-cpu=haswell"

  # master (0.20.0-pre) is a workspace: daemon `ironbard` (root crate) + CLI `ironbar` (ironbar-cli)
  cargo build --frozen --release --workspace

  local _shell
  for _shell in bash fish zsh; do
    ./target/release/$_pkgname --print-completions "$_shell" > $_pkgname.$_shell
  done
}

check() {
  cd $_pkgname
  export RUSTFLAGS="${RUSTFLAGS:-} -C target-cpu=haswell"
  cargo test --frozen --workspace
}

package() {
  cd $_pkgname
  install -vDm 755 target/release/{ironbar,ironbard} -t "$pkgdir/usr/bin/"
  install -vDm 644 LICENSE -t "$pkgdir/usr/share/licenses/$pkgname/"
  install -vDm 644 {README,CHANGELOG}.md -t "$pkgdir/usr/share/doc/$pkgname/"
  install -vDm 644 $_pkgname.bash "$pkgdir/usr/share/bash-completion/completions/$_pkgname"
  install -vDm 644 $_pkgname.fish -t "$pkgdir/usr/share/fish/vendor_completions.d/"
  install -vDm 644 $_pkgname.zsh "$pkgdir/usr/share/zsh/site-functions/_$_pkgname"
  install -vDm 644 $_pkgname.service -t "$pkgdir/usr/lib/systemd/user/"
  cp -rv examples "$pkgdir/usr/share/doc/$pkgname/"
}
