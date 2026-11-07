# Maintainer: Chris <goabonga@pm.me>

pkgname=mixer-gpd
pkgver=0.1.0
pkgrel=1
_ctui=0.1.0
pkgdesc='Audio mixer for the GPD Pocket with a per-application mixing daemon'
arch=('x86_64')
url='https://github.com/goabonga/mixer-gpd'
license=('MIT')
depends=('glibc'
         'alsa-lib'
         'ncurses')
makedepends=('pkgconf')
checkdepends=('python')
optdepends=('ttf-meslo-nerd: Powerline glyphs')
# It is the former gpd-pocket-mixer, which owned the same files.
conflicts=('gpd-pocket-mixer' 'pocket-mixer')
replaces=('gpd-pocket-mixer')
options=('!debug')
backup=('etc/alsa/conf.d/99-mixer.conf')
install=mixer-gpd.install
# ctui is linked statically: its sources are only needed to build.
source=("$pkgname-$pkgver.tar.gz::$url/archive/refs/tags/v$pkgver.tar.gz"
        "ctui-$_ctui.tar.gz::https://github.com/goabonga/ctui/archive/refs/tags/v$_ctui.tar.gz")
# Provisional: set the checksum of mixer-gpd once the tag v$pkgver exists.
sha256sums=('SKIP'
            '7b5a52a0d4fed9a50f253a6ea9d647b0d7cc92c7e1e75241207c3ff26d026dbc')

build() {
  cd "$pkgname-$pkgver"
  make WERROR= CTUI_DIR="$srcdir/ctui-$_ctui"
}

check() {
  cd "$pkgname-$pkgver"
  # -Werror and the sanitizers are development options of upstream: a new compiler
  # warning must not break the package
  make WERROR= CTUI_DIR="$srcdir/ctui-$_ctui" SANITIZE= test
}

package() {
  cd "$pkgname-$pkgver"
  make WERROR= CTUI_DIR="$srcdir/ctui-$_ctui" DESTDIR="$pkgdir" PREFIX=/usr install
  install -Dm644 README.md -t "$pkgdir/usr/share/doc/$pkgname/"
  install -Dm644 LICENSE -t "$pkgdir/usr/share/licenses/$pkgname/"
}
