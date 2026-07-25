# Maintainer: Pierre Schmitz <pierre@archlinux.de>

pkgname=openssl-3
_pkgname=openssl
pkgver=3.5.7
pkgrel=1
pkgdesc='The Open Source toolkit for cryptography and Transport Layer Security; Version 3.5 LTS'
arch=('x86_64')
url='https://www.openssl.org'
license=('Apache-2.0')
depends=('brotli' 'glibc' 'zlib' 'zstd')
makedepends=('perl')
provides=('libcrypto.so' 'libssl.so')
source=("https://github.com/${_pkgname}/${_pkgname}/releases/download/${_pkgname}-${pkgver}/${_pkgname}-${pkgver}.tar.gz"{,.asc}
        'ca-dir.patch')
sha256sums=('a8c0d28a529ca480f9f36cf5792e2cd21984552a3c8e4aa11a24aa31aeac98e8'
            'SKIP'
            '0a32d9ca68e8d985ce0bfef6a4c20b46675e06178cc2d0bf6d91bd6865d648b7')
validpgpkeys=('B146647E45A7B33947AB226B2A2C87D161692D40'
              'BA5473A2B0587B07FB27CF2D216094DFD0CB81EF')

prepare() {
	cd "$srcdir/$_pkgname-$pkgver"

	# set ca dir to /etc/ssl by default
	patch -Np1 -i "$srcdir/ca-dir.patch"
}

build() {
	cd "$srcdir/$_pkgname-$pkgver"

	local _platform="linux-$CARCH"
	case "${CARCH}" in
	"riscv64")
		_platform="linux64-$CARCH"
		;;
	esac


	./Configure --prefix=/usr --openssldir=/etc/ssl --libdir=lib/openssl-3 \
		shared enable-ktls enable-brotli enable-zlib enable-zstd \
		enable-ec_nistp_64_gcc_128 ${_platform} \
		no-docs

	make depend
	make build_libs
}

check() {
	cd "$srcdir/$_pkgname-$pkgver"

	# the test fails due to missing write permissions in /etc/ssl
	# revert this patch for make test
	patch -Rp1 -i "$srcdir/ca-dir.patch"

	if [[ "${CARCH}" == "riscv64" ]] || [[ "${CARCH}" == "aarch64" ]]; then
		# https://github.com/openssl/openssl/issues/12242
		make HARNESS_JOBS=$(nproc) TESTS=-test_afalg test
	else
		make HARNESS_JOBS=$(nproc) test
	fi


	patch -Np1 -i "$srcdir/ca-dir.patch"
	# re-run make to re-generate CA.pl from the patched .in file.
	make apps/CA.pl
}

package() {
	cd "$srcdir/$_pkgname-$pkgver"

	make DESTDIR="$pkgdir" install_dev

	# Move some files around
	install -m755 -d "$pkgdir/usr/include/openssl-3"
	mv "$pkgdir/usr/include/openssl" "$pkgdir/usr/include/openssl-3/"
	mv "$pkgdir/usr/lib/openssl-3/libcrypto.so.3" "$pkgdir/usr/lib/"
	mv "$pkgdir/usr/lib/openssl-3/libssl.so.3" "$pkgdir/usr/lib/"
	ln -sf ../libssl.so.3 "$pkgdir/usr/lib/openssl-3/libssl.so"
	ln -sf ../libcrypto.so.3 "$pkgdir/usr/lib/openssl-3/libcrypto.so"

	# Update includedir in .pc files
	sed -e 's|/include$|/include/openssl-3|' -i "$pkgdir"/usr/lib/openssl-3/pkgconfig/*.pc

	install -D -m644 LICENSE.txt "$pkgdir/usr/share/licenses/$pkgname/LICENSE.txt"
}
