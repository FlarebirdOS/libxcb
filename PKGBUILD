pkgname=libxcb
pkgver=1.17.0
pkgrel=1
pkgdesc="X11 client-side library"
arch=('x86_64')
url="https://xcb.freedesktop.org/"
license=('X11')
depends=(
    'glibc'
    'libxau'
    'libxdmcp'
    'xcb-proto'
)
makedepends=(
    'libxslt'
    'python'
    'xorgproto'
    'xorg-util-macros'
)
source=(https://xorg.freedesktop.org/archive/individual/lib/${pkgname}-${pkgver}.tar.xz)
sha256sums=(599ebf9996710fea71622e6e184f3a8ad5b43d0e5fa8c4e407123c88a59a6d55)

build() {
    cd ${pkgname}-${pkgver}

    local configure_args=(
        --enable-xinput
        --enable-xkb
        --disable-static
        --without-doxygen
        --docdir=/usr/share/doc/${pkgname}-${pkgver}
        ${configure_options}
    )

    ./configure "${configure_args[@]}"

    LC_ALL=en_US.UTF-8 make
}

package() {
    cd ${pkgname}-${pkgver}

    make DESTDIR=${pkgdir} install
}
