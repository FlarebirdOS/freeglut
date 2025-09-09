pkgname=freeglut
pkgver=3.6.0
pkgrel=1
pkgdesc="Free OpenGL Utility Toolkit"
arch=('x86_64')
url="https://freeglut.sourceforge.net/"
license=('X11')
depends=(
    'glibc'
    'libx11'
    'libxi'
    'libxrandr'
    'libxxf86vm'
    'mesa'
)
makedepends=(
    'cmake'
    'glu'
    'ninja'
)
source=(https://downloads.sourceforge.net/freeglut/${pkgname}-${pkgver}.tar.gz)
sha256sums=(9c3d4d6516fbfa0280edc93c77698fb7303e443c1aaaf37d269e3288a6c3ea52)

prepare() {
    cd ${pkgname}-${pkgver}

    sed -e '/Context/s/()/(SFG_PlatformDisplay, SFG_WindowContextType)/' \
        -i src/egl/fg_init_egl.h
}

build() {
    cd ${pkgname}-${pkgver}

    local cmake_args=(
        -B flarebird-build
        -G Ninja
        -D CMAKE_BUILD_TYPE=Release
        -D CMAKE_INSTALL_PREFIX=/usr
        -D CMAKE_INSTALL_LIBDIR=lib64
        -D CMAKE_POLICY_VERSION_MINIMUM=3.5
        -D FREEGLUT_BUILD_DEMOS=OFF
        -D FREEGLUT_BUILD_STATIC_LIBS=OFF
        -W no-dev
    )

    cmake "${cmake_args[@]}"

    cmake --build flarebird-build
}

package() {
    cd ${pkgname}-${pkgver}

    DESTDIR=${pkgdir} cmake --install flarebird-build
}
