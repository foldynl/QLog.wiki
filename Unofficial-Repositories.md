The following instructions describe how to install QLog using non-official repositories.

These repositories have been submitted by users or repository maintainers and are listed here solely for informational purposes. The QLog maintainer does not verify, review, endorse, or take any responsibility for the content, security, accuracy, or continued availability of these third-party sources.

Use them at your own discretion and risk.

Distros packages: https://repology.org/project/qlog/versions

## Gentoo

Gentoo **ebuild** is available via the lemon-lime overlay. Gentoo users can use the following commands:

`sudo eselect repository enable lemon-lime`

`sudo emaint sync -r lemon-lime`

`sudo emerge -av media-radio/qlog`