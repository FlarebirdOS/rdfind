pkgname=rdfind
pkgver=1.7.0
pkgrel=1
pkgdesc="Redundant data find - a program that finds duplicate files"
arch=('x86_64')
url="https://rdfind.pauldreik.se"
license=('GPL-2.0-only')
depends=(
    'gcc-libs'
    'glibc'
    'nettle'
)
source=(https://rdfind.pauldreik.se/${pkgname}-${pkgver}.tar.gz)
sha256sums=(78c463152e1d9e4fd1bfeb83b9c92df5e7fc4c5f93c7d426fb1f7efa2be4df29)

build() {
    cd ${pkgname}-${pkgver}

    local configure_args=(
        ${configure_options}
    )

    ./configure "${configure_args[@]}"

    make
}

package() {
    cd ${pkgname}-${pkgver}

    make DESTDIR=${pkgdir} install
}
