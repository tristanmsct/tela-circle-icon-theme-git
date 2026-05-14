# Maintainer: Mark Wagie <mark dot wagie at proton dot me>
pkgname=tela-circle-icon-theme-git
pkgver=2025.02.10.r693.g519a4e0
pkgrel=1
pkgdesc="A flat colorful design icon theme"
arch=('any')
url="https://github.com/tristanmsct/Tela-circle-icon-theme"
license=('GPL-3.0-or-later')
depends=(
  'gtk-update-icon-cache'
  'hicolor-icon-theme'
)
makedepends=('git')
provides=("${pkgname%-git}")
conflicts=("${pkgname%-git}")
options=('!strip')
source=('git+https://github.com/tristanmsct/Tela-circle-icon-theme.git')
sha256sums=('SKIP')

pkgver() {
  cd Tela-circle-icon-theme
  printf "2025.02.10.r%s.g%s" "$(git rev-list --count HEAD)" "$(git rev-parse --short=7 HEAD)"
}

prepare() {
	cd Tela-circle-icon-theme

	# Disable running gtk-update-icon-cache
  sed -i '/gtk-update-icon-cache/d' install.sh
}

package() {
  cd Tela-circle-icon-theme
  install -d "$pkgdir/usr/share/icons"
  ./install.sh -c black blue brown green grey orange pink purple red yellow dracula manjaro ubuntu nord -d "$pkgdir/usr/share/icons"
  rm -rf "$pkgdir"/usr/share/icons/Tela-circle-*-light
  rm -rf "$pkgdir"/usr/share/icons/Tela-circle-*-dark
}
