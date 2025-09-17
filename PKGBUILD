pkgname=openexr
pkgver=3.4.0
pkgrel=1
pkgdesc="A high dynamic-range image file format library"
arch=('x86_64')
url="https://www.openexr.com"
license=('BSD-3-Clause')
depends=(
    'gcc-libs'
    'glibc'
    'imath'
    'libdeflate'
)
makedepends=(
    'cmake'
)
source=(https://github.com/AcademySoftwareFoundation/openexr/releases/download/v${pkgver}/${pkgname}-${pkgver}.tar.gz)
sha256sums=(1d4bddda2d22571f63db5f067c5741b50c8d41231f360ab17063176eb710a670)

build() {
    cd ${pkgname}-${pkgver}

    local cmake_args=(
        -B flarebird-build
        -D CMAKE_BUILD_TYPE=Release
        -D CMAKE_INSTALL_PREFIX=/usr
        -D CMAKE_INSTALL_LIBDIR=lib64
    )

    cmake "${cmake_args[@]}"

    cmake --build flarebird-build
}

package() {
    cd ${pkgname}-${pkgver}

    DESTDIR=${pkgdir} cmake --install flarebird-build
}
