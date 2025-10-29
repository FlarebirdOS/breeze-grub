pkgname=breeze-grub
pkgver=6.5.0
pkgrel=1
pkgdesc="Breeze theme for GRUB"
arch=('x86_64')
url="https://kde.org/plasma-desktop"
license=('LGPL-2.0-or-later')
depends=('grub')
source=(https://download.kde.org/stable/plasma/${pkgver}/${pkgname}-${pkgver}.tar.xz)
sha256sums=(52e98f3f0a1da8355101f19e4f3c73eedcecb748a6c72295924e6ca76f9c0098)

package() {
    cd ${pkgname}-${pkgver}

    install -d ${pkgdir}/usr/share/grub/themes
    cp -r breeze ${pkgdir}/usr/share/grub/themes
}
