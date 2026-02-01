pkgname=picom-gui
pkgver=0.1.0
pkgrel=1
pkgdesc="YAD-based graphical configuration manager for picom-ftlabs and other similar animation supported picom forks."
arch=('any')
url="https://github.com/rdbhvr-001/picom-gui"
license=('MIT')

depends=(
  'bash'
  'yad'
  'sed'
  'bc'
)

optdepends=(
  'picom-ftlabs-git: picom fork with animation support'
  'sedscripts: key-value parser required for config editing'
)

source=("picom-gui-$pkgver.tar.gz::$url/archive/v$pkgver.tar.gz")
sha256sums=('SKIP')

package() {
  cd "$srcdir/picom-gui-$pkgver"

  # main executable
  install -Dm755 picom-gui "$pkgdir/usr/bin/picom-gui"

  # documentation
  install -Dm644 readme.md "$pkgdir/usr/share/doc/$pkgname/README.md"

  # license
  install -Dm644 LICENSE "$pkgdir/usr/share/licenses/$pkgname/LICENSE"
}
