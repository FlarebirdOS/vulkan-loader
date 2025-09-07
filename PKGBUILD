pkgname=vulkan-loader
pkgver=1.4.326
pkgrel=1
pkgdesc="Vulkan Installable Client Driver (ICD) Loader"
arch=('x86_64')
url="https://www.khronos.org/vulkan"
license=('Apache-2.0')
groups=('vulkan-devel')
depends=('glibc')
makedepends=( 
    'cmake'
    'libx11'
    'libxrandr'
    'ninja'
    'python-lxml'
    'vulkan-headers'
    'wayland'
)
source=(https://github.com/KhronosGroup/Vulkan-Loader/archive/v${pkgver}/Vulkan-Loader-${pkgver}.tar.gz)
sha256sums=(86772b60eeef6f510586636b7cf7a0e0eabd9e9920bcabf6e8f3b1c2a634a4cc)

build() {
    cd Vulkan-Loader-${pkgver}

    local cmake_args=(
        -B flarebird-build
        -G Ninja
        -D CMAKE_BUILD_TYPE=Release
        -D CMAKE_INSTALL_PREFIX=/usr
        -D CMAKE_INSTALL_LIBDIR=lib64
        -D CMAKE_SKIP_INSTALL_RPATH=ON
    )

    cmake "${cmake_args[@]}"

    cmake --build flarebird-build
}

package() {
    cd Vulkan-Loader-${pkgver}

    DESTDIR=${pkgdir} cmake --install flarebird-build
}
