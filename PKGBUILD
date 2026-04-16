# Maintainer: Hildigerr Vergaray <Maintainer at YmirSystems dot com>

_pkgname=alpha-centauri
pkgname=(alpha-centauri alpha-centauri-data)
pkgver=6.0
pkgrel=2
arch=('x86_64')
url="https://www.gog.com/en/game/sid_meiers_alpha_centauri"
license=('unknown')
depends=()
options=(!strip)
source=(
  'https://archive.org/download/loki-linux-game-isos/%5BLinux%5D%20Alpha%20Centauri/Alpha_Centauri.iso'
  "${pkgname}.desktop"
)
md5sums=(
  'b5e765028456de46a2343c996c3a0583'
  '3dbdcf0de1f44f9c0699a69cb9a8a762'
)
package_alpha-centauri() {
  pkgdesc="Sid Meier's Planetary Pack"
  depends=('xdg-launcher' 'alpha-centauri-data')
  cd "${srcdir}"
  install -Dm755 "bin/x86/smac" "${pkgdir}/opt/${pkgname}/smac"
  install -Dm755 "bin/x86/smacx" "${pkgdir}/opt/${pkgname}/smacx"
  install -Dm755 "bin/x86/smacpack" "${pkgdir}/opt/${pkgname}/smacpack"
  install -Dm644 "setup.data/splash.xpm" "${pkgdir}/usr/share/doc/${pkgname}/splash.xpm"
  install -Dm644 "Alien_Crossfire_Manual.pdf" "${pkgdir}/usr/share/doc/${pkgname}/Alien_Crossfire_Manual.pdf"
  install -Dm644 "Alpha_Centauri_Manual.pdf" "${pkgdir}/usr/share/doc/${pkgname}/Alpha_Centauri_Manual.pdf"
  install -Dm644 "icon.bmp" "${pkgdir}/usr/share/icons/hicolor/48x48/apps/${pkgname}.bmp"
  install -Dm644 "icon.xpm" "${pkgdir}/usr/share/icons/hicolor/48x48/apps/${pkgname}.xpm"
  install -Dm644 "QuickStart.txt" "${pkgdir}/usr/share/doc/${pkgname}/QuickStart.txt"
  install -Dm644 "README" "${pkgdir}/usr/share/doc/${pkgname}/README"
  install -Dm644 "${srcdir}/${pkgname}.desktop" "${pkgdir}/usr/share/applications/${pkgname}.desktop"
}
package_alpha-centauri-data() {
  pkgdesc="Sid Meier's Planetary Pack (data)"
  cd "${srcdir}"
  find data -type f -exec install -Dm644 "{}" "${pkgdir}/opt/${_pkgname}/{}" \;
  tar -xzvf "data.tar.gz" --mode=0644 --directory="${pkgdir}/opt/${_pkgname}"
  chown -R root:root "${pkgdir}/opt/${_pkgname}"
}

