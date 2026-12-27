pkgname=teamspeak3-wayland
pkgver=3.6.2
pkgrel=1
_archrel=7
_qtcommit=605b8bc942ab263b9d1892af33a81b408f522ccc
_client="teamspeak3-$pkgver-$_archrel-x86_64.pkg.tar.zst"
pkgdesc='TeamSpeak 3 client with native Wayland windows and a private Qt 5 EGL integration'
arch=(x86_64)
url='https://www.teamspeak.com/'
license=('LicenseRef-TeamSpeak' 'LGPL-3.0-only')
depends=(alsa-lib glib2 glibc libc++ libglvnd libx11 qt5-base qt5-svg
         'qt5-wayland>=5.15.19' qt5-webchannel qt5-webengine qt5-websockets
         wayland xorg-xwayland)
optdepends=('libpulse: PulseAudio support')
provides=("teamspeak3=$pkgver-$_archrel")
conflicts=(teamspeak3)
options=(!strip !debug)
source=("https://archive.archlinux.org/packages/t/teamspeak3/$_client"
        "https://invent.kde.org/qt/qt/qtwayland/-/archive/$_qtcommit/qtwayland-$_qtcommit.tar.gz"
        qtwayland-surfaceless-context.patch
        teamspeak3)
noextract=("$_client")
sha256sums=('358de92474e1626cdd38a4b74dae9aaaddb3488ee5591654d576fcecc14748d2'
            '2e5a1b98f3ae036f0631572e2b2d57ef4fc25fac611dacab49a907c84ae2df67'
            '02ed87a8c0122a3ce9653c2a053d81c60a7ee48063870f3796bcad97de788031'
            '958c8cdffbde394c3a6b62bb6e17c3c98d8a6360507d56586867d21792acc3f8')

prepare() {
    patch -d "qtwayland-$_qtcommit" -Np1 --fuzz=0 < qtwayland-surfaceless-context.patch
}

build() {
    cd "qtwayland-$_qtcommit/src/plugins/hardwareintegration/client/wayland-egl"
    qmake-qt5
    make
}

package() {
    local app="$pkgdir/opt/teamspeak3"
    bsdtar --no-same-owner -xf "$_client" -C "$pkgdir" \
        opt/teamspeak3/{CHANGELOG,error_report,gfx,html,libquazip.so,openglblacklist.json,package_inst,sound,soundbackends,translations,ts3client_linux_amd64,update} \
        usr/share/applications/teamspeak3.desktop usr/share/icons
    install -d "$pkgdir/usr/share/licenses/$pkgname"
    bsdtar -xOf "$_client" usr/share/licenses/teamspeak3/LICENSE > "$pkgdir/usr/share/licenses/$pkgname/LICENSE"
    sed -i -e '/^Encoding=/d' -e 's/^Categories=.*/Categories=Network;Chat;/' \
        -e 's/^StartupWMClass=.*/StartupWMClass=ts3client_linux_amd64/' \
        "$pkgdir/usr/share/applications/teamspeak3.desktop"
    install -Dm755 teamspeak3 "$pkgdir/usr/bin/teamspeak3"
    install -Dm755 "qtwayland-$_qtcommit/plugins/wayland-graphics-integration-client/libqt-plugin-wayland-egl.so" \
        "$app/plugins/wayland-graphics-integration-client/libqt-plugin-wayland-egl.so"
}
