# Quotula: pacotes

Pacotes publicados do Quotula, medidor de cota de IA para Windows e Linux. Este repositório guarda só os binários de cada versão; o código-fonte é privado.

## Ubuntu, Debian, Mint e Zorin (apt)

Instruções em https://apt.pedroadami.com.br

## Arch Linux e CachyOS (makepkg)

A pasta `aur/` tem o `PKGBUILD` do pacote `quotula-bin`, que baixa o zip assinado desta release e confere o hash antes de instalar:

```
git clone https://github.com/pedroadami/quotula-releases
cd quotula-releases/aur
makepkg -si
```

Depois abra "Quotula" no menu ou rode `quotula`. Testado no CachyOS (Plasma 6, Wayland).

## Conferir os pacotes

`SHA256SUMS` lista os hashes dos ZIPs e `SHA256SUMS.sig` é a assinatura ECDSA P-256 desse arquivo. O repositório APT é assinado pela chave `Quotula APT` (impressão digital `5660 8B79 5244 D8CB E265 F31A 81D8 4C0E 0399 C544`).

Projeto independente e não oficial, sem vínculo com Anthropic, OpenAI ou Google.
