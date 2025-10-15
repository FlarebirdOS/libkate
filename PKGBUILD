pkgname=libkate
pkgver=0.4.3
pkgrel=1
pkgdesc="A karaoke and text codec for embedding in ogg"
arch=('x86_64')
url="https://gitlab.xiph.org/xiph/kate"
license=('BSD-3-Clause')
depends=(
    'glibc'
    'libogg'
    'liboggz'
    'libpng'
    'python'
)
source=(https://gitlab.xiph.org/xiph/kate/-/archive/${pkgname#lib}-${pkgver}/${pkgname#lib}-${pkgname#lib}-${pkgver}.tar.gz)
sha256sums=(451fceba0caf53f01c5a47c93585a4442996747002647be6378e21b61e7241bf)

prepare() {
    cd ${pkgname#lib}-${pkgname#lib}-${pkgver}

    autoreconf -fiv
}

build() {
    cd ${pkgname#lib}-${pkgname#lib}-${pkgver}

    local configure_args=(
        --disable-static
        --disable-doc
        ${configure_options}
    )

    ./configure "${configure_args[@]}"

    make
}

package() {
    cd ${pkgname#lib}-${pkgname#lib}-${pkgver}

    make DESTDIR=${pkgdir} install
}
