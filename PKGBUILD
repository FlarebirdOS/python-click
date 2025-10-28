pkgname=python-click
pkgver=8.2.1
pkgrel=1
pkgdesc="Simple wrapper around optparse for powerful command line utilities"
arch=('x86_64')
url='https://click.palletsprojects.com/'
license=("BSD-3-Clause")
depends=("python")
makedepends=(
    'python-flit-core'
    'python-build'
    'python-installer'
)
source=(https://github.com/pallets/click/archive/${pkgver}/${pkgname#*-}-${pkgver}.tar.gz)
sha256sums=(6291b189a045bc4c7c989b6752fcc60cd10a9a0a29e20ca195578d9267b99cfd)

build() {
    cd ${pkgname#*-}-${pkgver}

    python3 -m build --wheel --no-isolation
}

package() {
    cd ${pkgname#*-}-${pkgver}

    python3 -m installer -d ${pkgdir} dist/*.whl
}
