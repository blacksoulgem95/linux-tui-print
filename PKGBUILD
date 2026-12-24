# Maintainer: Sofia Vicedomini (blacksoulgem95) <sofia@vicedominisoftworks.com>

pkgname=linux-tui-print
pkgver=0.1.7
pkgrel=1
pkgdesc='Modern TUI for printing PDFs on CUPS printers'
arch=('any')
url='https://github.com/blacksoulgem95/linux-tui-print'
license=('MIT')
depends=('python' 'python-textual' 'cups' 'poppler')
optdepends=('avahi: printer discovery via mDNS')
source=("$pkgname-$pkgver.tar.gz::$url/archive/refs/tags/v$pkgver.tar.gz")
sha256sums=('SKIP')

package() {
  cd "$srcdir/$pkgname-$pkgver"
  install -Dm755 linux-tui-print "$pkgdir/usr/bin/linux-tui-print"
  install -Dm644 LICENSE "$pkgdir/usr/share/licenses/$pkgname/LICENSE"
  install -Dm644 README.md "$pkgdir/usr/share/doc/$pkgname/README.md"
}
