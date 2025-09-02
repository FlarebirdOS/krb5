pkgname=krb5
pkgver=1.22.1
pkgrel=1
pkgdesc="The Kerberos network authentication system"
arch=('x86_64')
url="https://web.mit.edu/kerberos/"
license=('custom')
depends=(
    'bash'
    'e2fsprogs'
    'glibc'
    'keyutils'
    'libldap'
    'openssl'
    'libverto'
    'lmdb'
)
makedepends=('perl')
backup=(etc/krb5.conf
    var/lib/krb5kdc/kdc.conf)
options=('!emptydirs')
source=(https://kerberos.org/dist/krb5/${pkgver%.*}/${pkgname}-${pkgver}.tar.gz
    krb5-kadmind.service
    krb5-kdc.service
    krb5-kpropd.service
    krb5-kpropd@.service
    krb5-kpropd.socket)
sha256sums=(1a8832b8cad923ebbf1394f67e2efcf41e3a49f460285a66e35adec8fa0053af
    5f2b7844e2c9767c6de41a465bd34f00f4b23c6a63c571d7e52ad5f83ea28743
    b9c7295d275f9e5fe0d9f3d1e0742e0aa1a27f68ed3dfb43aca3146d3b052f71
    90589d9a4d836f59a2dca535ac00d931a30d0cb687642dd9781230f512e955ba
    ff79461404876db93ea75139e34896000e784ca496479c81d827dfb11876d276
    443387e026cff95ccead1d89d9b0c1079ba977752c4adb0d52d7472c722696d0)

prepare() {
    cd ${pkgname}-${pkgver}

    sed -i -e '/eq 0/{N;s/12 //}' src/plugins/kdb/db2/libdb2/test/run.test

    sed -i "/KRB5ROOT=/s/\/local//" src/util/ac_check_krb5.m4
}

build() {
    cd ${pkgname}-${pkgver}/src

    local configure_args=(
        --sysconfdir=/etc
        --localstatedir=/var/lib
        --runstatedir=/run
        --with-system-et
        --with-system-ss
        --with-system-verto
        --enable-dns-for-realm
        --disable-rpath
        --with-ldap
        --with-lmdb
        --without-tcl
        --enable-shared
        ${configure_options}
    )

    export CFLAGS+=" -fPIC -fno-strict-aliasing -fstack-protector-all"
    # export CPPFLAGS+=" -I/usr/include/et"

    ./configure "${configure_args[@]}"

    make
}

package() {
    cd ${pkgname}-${pkgver}/src

    make DESTDIR=${pkgdir}  EXAMPLEDIR=/usr/share/doc/${pkgname}-${pkgver}/examples install

    install -m 644 plugins/kdb/ldap/libkdb_ldap/kerberos.{ldif,schema} ${pkgdir}/usr/share/doc/${pkgname}-${pkgver}/examples

    install -Dm 644 util/ac_check_krb5.m4 -t ${pkgdir}/usr/share/aclocal

    install -Dpm 644 config-files/krb5.conf -t ${pkgdir}/etc
    install -Dpm 644 config-files/kdc.conf -t ${pkgdir}/var/lib/krb5kdc

    sed -i 's|/usr/local/var/krb5kdc|/var/lib/krb5kdc|g' ${pkgdir}/var/lib/krb5kdc/kdc.conf

    install -Dm 644 ${srcdir}/krb5-{kadmind.service,kdc.service,kpropd.service,kpropd@.service,kpropd.socket}  \
      -t ${pkgdir}/usr/lib/systemd/system
}
