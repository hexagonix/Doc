
<!-- Vamos adicionar o logotipo do sistema -->

<p align="center">
<img align="center" src="https://github.com/hexagonix/Doc/blob/main/Img/banner.png">
</p>

<div align="center">

![](https://img.shields.io/github/license/hexagonix/hexagonix.svg)
![](https://img.shields.io/github/stars/hexagonix/hexagonix.svg)
![](https://img.shields.io/github/issues/hexagonix/hexagonix.svg)
![](https://img.shields.io/github/issues-closed/hexagonix/hexagonix.svg)
![](https://img.shields.io/github/issues-pr/hexagonix/hexagonix.svg)
![](https://img.shields.io/github/issues-pr-closed/hexagonix/hexagonix.svg)
![](https://img.shields.io/github/downloads/hexagonix/hexagonix/total.svg)
![](https://img.shields.io/github/release/hexagonix/hexagonix.svg)
[![](https://img.shields.io/twitter/follow/hexagonixOS.svg?style=social&label=Follow%20%40HexagonixOS)](https://twitter.com/hexagonixOS)

</div>

<!-- Vai funcionar como <hr> -->

<img src="https://raw.githubusercontent.com/hexagonix/Doc/refs/heads/main/Img/hr.png" width="100%" height="2px" />

<div align="center">

## :uk: English

</div>

<table align="center">
<tr>
<td><a href="https://github.com/hexagonix/Doc/blob/main/Hexagonix/Hexagonix.en.md">About Hexagonix</a></td>
<td><a href="https://github.com/hexagonix/Doc">Documentation</a></td>
<td><a href="https://github.com/hexagonix/Doc/blob/main/Hexagonix/Hexagonix.en.md#-screenshots">Screenshots</a></td>
<td><a href="https://github.com/hexagonix/Doc/blob/main/Hexagonix/Hexagonix.en.md#contribute-and-report-bugs">Contribute</a></td>
<td><a href="https://github.com/hexagonix/Doc/blob/main/Hexagonix/README.pt.md">Download</a></td>
</tr>
</table>

<div align="justify">

Anyone can contribute to Hexagonix, and contributions are welcome and encouraged. As an open source project, the community has the power to improve Hexagonix, in addition to using the code already developed as a basis for other projects, as long as the [software license](LICENSE) is respected.

So far, Hexagonix is a one-person project. Human contributions and discussions are very welcome and come first.

### The spirit of the project

Hexagonix has grown in a human way over the years, written by hand and understood line by line. Contributions should keep it that way.

- The goal is not to build a complex system. Hexagonix tries to modernize old concepts while staying simple, readable and well documented.
- Clear code is worth more than clever code. Small, well understood changes are better than large rewrites.
- Explain the why before the how. A good contribution starts from the problem, not from the solution.

### References

Depending on the feature, the references for design decisions are **Version 7 UNIX** and **older BSD systems**. The project is moving towards BSD systems as its main reference, since Version 7 UNIX lacks many concepts that matter for a more modern operating system.

### Before you start

Opening an issue before a pull request is optional, but it makes the review much easier, especially for changes to the kernel, system calls, file formats such as HAPP or the boot loader.

### Contributing code

You can submit code for any Hexagonix component, using the supported development languages for each component.

- Code, comments and messages are written in English.
- Comments are short and describe the current behavior. The history of a change belongs in the commit message.
- When changing what a routine receives or returns in registers, find and update every caller.

Code submitted in x86 Assembly must follow formatting standards to facilitate organization, readability and uniformity with the current code base of the system. Here is a commented code example:

```assembly
VERSION equ "1.1" ;; Constant values ​​must be declared on the same line.

gapp: ;; name of a symbol

.hellomessage: ;; A variable with content, which belongs to `gapp`.
db 10, 10, "This is a sample Hexagonix(R) graphical HAPP application!", 10, 10
db 10, 10, "Press any key to end this program...", 10, 10, 0

;; As seen above, the contents in character form (string) must always be
;; be started below the name, facilitating readability and organization
;; in codes with many variables.

.tty0: ;; Another example of content with a string.
db "tty0", 0 ;; Contents of gapp.tty0

;; Numeric variables and constants must be declared on the same line, as below:

.day: dd 5 ;; Declaring a numerical variable (gapp.dya) in the same line.
```

In the header of the file, it must contain the author's name, with copyright, as below:

```
Copyright (c) 2025 Author
All rights reserved.
```

A complete style guide is being prepared.

### Testing

- Build and test every change in QEMU before opening a pull request.
- Test the main path, which is booting, logging in, using the shell and switching terminals, besides the area you changed.
- Changes to disk, video or other hardware should also be tested in VirtualBox or on a real machine.
- Describe in the pull request what you tested and how.

### Use of artificial intelligence

Hexagonix has been actively developed since 2014, and it even reuses code its author has been writing since 2012. Most of the system was built before AI tools existed, written and reviewed by hand. Still, AI is a tool, and its use is not forbidden, as long as it is used responsibly and with purpose. It is accepted only when:

- You understand every line you submit and can explain it during review.
- You tested your changes looking for regressions and side effects.
- You take responsibility for the code, not the tool.
- You state in the pull request, in an ethical and transparent way, that AI was used and for what.

The generated code cannot bring in code from other projects under licenses incompatible with BSD-3-Clause. Answer review comments in your own words.

### What will not be accepted

- Contributions that add nothing, such as simple comment edits or variable renames with no real purpose.
- Fake contributions made only to be added to the contributors list.
- Pull requests that look generated without understanding: large, generic or untested.
- Prejudiced terms of any kind, in code, comments, documentation or discussions. Use, for example, manager/subsidiary instead of master/slave.

### Commits and pull requests

- One subject per commit, with a descriptive message in English.
- The pull request explains the problem, the solution and the tests done.
- Update the documentation and manual pages together with the code.

### Contributor License Agreement

**Contributors should be aware that any contribution must comply with the [license](LICENSE) and will be released under the license that governs Hexagonix.** For more information, read the license, available in this repository.

Add your name and email to the [authors](AUTHORS) file, and your details to the [credits](CREDITS) file.

### Code of conduct

Participation in the project follows the [code of conduct](CODE_OF_CONDUCT.md).

</div>

<!-- Vai funcionar como <hr> -->

<img src="https://raw.githubusercontent.com/hexagonix/Doc/refs/heads/main/Img/hr.png" width="100%" height="2px" />

<div align="center">

## :brazil: Português (Brasil)

</div>

<table align="center">
<tr>
<td><a href="https://github.com/hexagonix/Doc/blob/main/Hexagonix/Hexagonix.pt.md">Sobre o Hexagonix</a></td>
<td><a href="https://github.com/hexagonix/Doc">Documentação</a></td>
<td><a href="https://github.com/hexagonix/Doc/blob/main/Hexagonix/Hexagonix.pt.md#-capturas-de-tela">Screenshots</a></td>
<td><a href="https://github.com/hexagonix/Doc/blob/main/Hexagonix/Hexagonix.pt.md#contribuir-e-reportar-erros">Contribuir</a></td>
<td><a href="https://github.com/hexagonix/Doc/blob/main/Hexagonix/README.pt.md">Download</a></td>
</tr>
</table>

<div align="justify">

Qualquer pessoa pode contribuir com o Hexagonix, e essas contribuições são desejadas e incentivadas. Como projeto de código aberto, a comunidade tem o poder de melhorar o Hexagonix, além de utilizar o código já desenvolvido como base de outros projetos, desde que respeitada a [licença de software](LICENSE).

Até o momento, o Hexagonix é um projeto de uma pessoa só. Contribuições e discussões humanas são muito bem-vindas e têm prioridade.

### O espírito do projeto

O Hexagonix vem crescendo de forma humana ao longo dos anos, escrito à mão e entendido linha por linha. As contribuições devem manter isso.

- O objetivo não é construir um sistema complexo. O Hexagonix tenta modernizar conceitos antigos sem deixar de ser simples, legível e bem documentado.
- Código claro vale mais que código esperto. Mudanças pequenas e bem entendidas são melhores que grandes reescritas.
- Explique o porquê antes do como. Uma boa contribuição começa pelo problema, não pela solução.

### Referências

A depender da funcionalidade, as referências para decisões de design são o **Version 7 UNIX** e **sistemas BSD mais antigos**. O projeto está migrando para os sistemas BSD como referência principal, já que o Version 7 UNIX não tem muitos conceitos importantes para um sistema operacional mais moderno.

### Antes de começar

Abrir uma issue antes do pull request é opcional, mas facilita muito a revisão, principalmente em mudanças no kernel, nas chamadas de sistema, em formatos de arquivo como o HAPP ou no carregador de inicialização.

### Contribuindo com código

Você pode submeter código para qualquer componente do Hexagonix, utilizando as linguagens suportadas para o desenvolvimento de cada um deles.

- Código, comentários e mensagens são escritos em inglês.
- Comentários são curtos e descrevem o comportamento atual. O histórico de uma mudança fica na mensagem de commit.
- Ao mudar o que uma rotina recebe ou devolve em registradores, procure e ajuste todos os chamadores.

O código submetido em Assembly x86 deve seguir normas de formatação para facilitar a organização, legibilidade e uniformidade com a base de código atual do sistema. Para isso, aqui vai um exemplo de código comentado:

```assembly
VERSAO equ "1.1" ;; Os valores de constantes devem ser declarados na mesma linha.

gapp: ;; Nome de um símbolo

.mensagemOla: ;; Uma variável com conteúdo, que pertence a `gapp`.
db 10, 10, "Este e um exemplo de aplicativo HAPP grafico do Hexagonix(R)!", 10, 10
db 10, 10, "Pressione qualquer tecla para finalizar este programa...", 10, 10, 0 

;; Como visto acima, os conteúdos em forma de caractere (string) devem sempre
;; ser iniciados abaixo do nome, facilitando a legibilidade e organização
;; em códigos com muitas variáveis.

.tty0: ;; Outro exemplo de conteúdo com uma string.
db "tty0", 0 ;; Conteúdo de gapp.tty0

;; Variáveis e contantes numéricas devem ser declaradas na mesma linha, como abaixo:

.dia: dd 5 ;; Declarando uma variável numérica (gapp.dia) em uma mesma linha.
```

No cabeçalho do arquivo, deve conter o nome do autor, com copyright, como abaixo:

```
Copyright (c) 2025 Autor
Todos os direitos reservados.
```

Um guia de estilo completo está sendo preparado.

### Testes

- Construa e teste toda mudança no QEMU antes de abrir o pull request.
- Teste o caminho principal, que é inicializar, fazer login, usar o shell e trocar de terminal, além da área alterada.
- Mudanças em disco, vídeo ou outro hardware devem ser testadas também no VirtualBox ou numa máquina real.
- Descreva no pull request o que foi testado e como.

### Uso de inteligência artificial

O Hexagonix é desenvolvido ativamente desde 2014 e reaproveita até código que o autor escreve desde 2012. A maior parte do sistema nasceu antes de existirem ferramentas de IA, escrita e revisada à mão. Ainda assim, a IA é uma ferramenta, e o seu uso não é proibido, desde que seja feito com responsabilidade e propósito. Ele só é aceito quando:

- Você entende cada linha enviada e consegue explicá-la na revisão.
- Você testou as alterações em busca de regressões e efeitos colaterais.
- A responsabilidade pelo código é sua, não da ferramenta.
- Você informa no pull request, de forma ética e transparente, que usou IA e para quê.

O código gerado não pode trazer trechos de outros projetos com licença incompatível com a BSD-3-Clause. Responda às revisões com as suas próprias palavras.

### O que não será aceito

- Contribuições que não agregam, como alterações simples em comentários ou renomeação de variáveis sem propósito real.
- Contribuições falsas, feitas só para entrar na lista de contribuidores.
- Pull requests que pareçam gerados sem compreensão: grandes, genéricos ou sem testes.
- Termos preconceituosos de qualquer tipo, no código, nos comentários, na documentação ou nas discussões. Use, por exemplo, manager/subsidiary em vez de master/slave.

### Commits e pull requests

- Um assunto por commit, com mensagem descritiva em inglês.
- O pull request explica o problema, a solução e os testes feitos.
- Atualize a documentação e as páginas de manual junto com o código.

### Contrato de licença do colaborador

**Os colaboradores devem estar cientes de que qualquer contribuição deve respeitar a [licença](LICENSE) e será liberada sob a licença que governa o Hexagonix.** Para mais informações, leia a licença, disponível neste repositório.

Adicione o seu nome e email no arquivo de [autores](AUTHORS), e os seus dados no arquivo de [créditos](CREDITS).

### Código de conduta

A participação no projeto segue o [código de conduta](CODE_OF_CONDUCT.md).

</div>
