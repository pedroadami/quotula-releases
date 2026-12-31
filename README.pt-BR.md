<p align="center">
  <a href="README.md">English</a> &nbsp;&nbsp; <strong>Português</strong> &nbsp;&nbsp; <a href="README.es.md">Español</a>
</p>

<p align="center">
  <a href="https://pedroadami.com.br/quotula/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="img/quotula-logo-pt-dark.svg">
      <img src="img/quotula-logo-pt-light.svg" width="323" alt="Quotula. Suas cotas de IA. Sempre à vista.">
    </picture>
  </a>
</p>

<p align="center">
  O Quotula mostra na barra do Windows ou do Linux <strong>quanto resta da sua cota de IA</strong> e <strong>quando ela se renova</strong>.
</p>

<p align="center">
  <img src="img/pt-barra-borda.png" width="840" alt="Barra do Quotula na borda da tela com um anel para cada serviço de IA">
</p>

## Como baixar o Quotula

| Sistema | Onde baixar o aplicativo |
| --- | --- |
| **Windows 11 ou Windows 10** (versão 2004 ou posterior) | [Instale pela Microsoft Store](https://apps.microsoft.com/detail/9N5QX3CB9PH2) ou [baixe o instalador x64](https://github.com/pedroadami/quotula-releases/releases/latest/download/Quotula-Setup-x64.exe) |
| **Ubuntu, Debian, Linux Mint ou Zorin OS** | [Siga as instruções do APT](https://apt.pedroadami.com.br) para atualizar o Quotula junto com o sistema |
| **Arch Linux ou CachyOS** | [Instale o `quotula-bin` pela pasta `aur`](aur/) |
| **Extensão do GNOME ou outras distribuições Linux** | [Escolha o pacote na página de versões](https://github.com/pedroadami/quotula-releases/releases) |

Abra as **Preferências** e clique em **Conectar** para entrar na sua conta do Claude Code, do Codex ou do Antigravity. Você também pode ativar o Grok, que vem desligado.

Para instalar no Arch Linux ou CachyOS, rode:

```
git clone https://github.com/pedroadami/quotula-releases
cd quotula-releases/aur
makepkg -si
```

Depois abra o Quotula no menu ou rode `quotula`. Testado no CachyOS (Plasma 6, Wayland).

## O que o Quotula mostra

Escolha entre ver **quanto já usou** e **quanto ainda resta** em cada conta. O painel estima quando a cota vai acabar no ritmo atual e avisa se faltar menos de uma hora.

<p align="center">
  <img src="img/pt-painel.png" width="360" alt="Painel com o consumo e o horário de renovação da cota de cada conta">
</p>

<p align="center">
  <img src="img/pt-tema.png" width="840" alt="Opções de aparência do Quotula com tema claro, escuro ou do sistema">
</p>

No Windows e no aplicativo para Linux, você pode escolher o tema claro, o escuro ou o do sistema.

## Como o Quotula trata seus dados

Você faz login pela ferramenta oficial de cada serviço. O Quotula usa essa mesma ferramenta para consultar sua cota. O histórico de cotas fica no seu computador por 90 dias.

## Como conferir os pacotes

Compare o código SHA-256 do arquivo ZIP que você baixou com o valor em `SHA256SUMS`. O arquivo `SHA256SUMS.sig` contém a assinatura ECDSA P-256 dessa lista.

A chave `Quotula APT` assina o repositório APT. A impressão digital da chave é `5660 8B79 5244 D8CB E265 F31A 81D8 4C0E 0399 C544`.

---

Este repositório contém apenas os pacotes de cada versão. O código-fonte é privado.

O [Quotula](https://pedroadami.com.br/quotula/) é um projeto independente e não oficial, sem vínculo com Anthropic, OpenAI ou Google.
