# LIFT — Liga de Inteligência Financeira e Tecnologia

Landing page oficial da **LIFT**, liga acadêmica da **UNEB** (DCET, Campus I, Salvador/BA) dedicada a inteligência financeira, ciência de dados e tecnologia.

🔗 **Site:** https://lift-uneb.vercel.app

---

## Sobre o projeto

Site de página única (*one-page*), feito com HTML e CSS puros, sem frameworks nem etapa de build. Apresenta:

- **Hero** com a proposta da liga e chamada para participar
- **Faixa de dados** institucionais (UNEB, eixos de atuação, diretorias, grupo de pesquisa)
- **Manifesto** e vínculo institucional com a UNEB e o grupo PIMAT
- **Pilares** da liga
- **Projetos**, com os mascotes HERMES, TAURUS e INPULSE
- **Atuação**: formação, pesquisa e prática
- **Quem somos**: liderança, diretorias e docente orientador, com botões do LinkedIn e descrições ao passar o mouse
- **Contato**: pop-up com as opções de e-mail e Instagram
- **Rodapé** com as logos da LIFT e do PIMAT, redes sociais e aviso institucional

## Estrutura

```
lift-site/
├── index.html              # página completa (HTML + CSS + JS embutidos)
├── README.md
└── assets/
    ├── falcao-claro.png    # mascote / marca d'água
    ├── favicon.png         # ícone da aba do navegador
    ├── grupo-lift.jpg      # foto da equipe (seção Manifesto)
    ├── lideranca-1.png     # fotos recortadas da liderança (1 a 6)
    ├── ...
    ├── lockup-escuro.png   # logo LIFT (cabeçalho e rodapé)
    └── logo-pimat.png      # logo do PIMAT (rodapé)
```

> As imagens precisam ficar dentro de `assets/` com esses nomes exatos. Se uma imagem faltar, a página continua abrindo, mas aquele trecho aparece vazio ou com texto de reserva.

## Como visualizar localmente

Não é preciso instalar nada. Baixe o projeto e abra o `index.html` no navegador (duplo clique ou arrastar para o Chrome).

## Publicação

O site está hospedado na **Vercel**, conectado a este repositório:

1. Cada `git push` para a branch `main` gera um novo deploy automaticamente.
2. Não há configurações de build: o projeto é tratado como site estático.

## Identidade visual

Segue o **Manual de Marca LIFT 2026**:

| Uso | Fonte |
|---|---|
| Títulos | Poppins (SemiBold / Bold) |
| Texto corrido | Liberation Sans |
| Legendas | Liberation Mono |

**Paleta principal:** tinta `#12140F`, musgo escuro `#3E4A32`, musgo `#5C6E48`, sálvia `#B9C6A8` e creme `#F2F0E6`.

Ao usar as logos, utilize sempre os arquivos oficiais, sem recolorir, distorcer ou recompor o wordmark.

## Pontos a atualizar

Itens que dependem de informações futuras:

- [ ] **LinkedIn dos integrantes:** os 6 botões na seção *Quem somos* abrem uma **busca** no LinkedIn. Trocar pelos perfis reais no atributo `href` de cada `<a class="linkedin">`.
- [ ] **LinkedIn da LIFT:** o botão no rodapé ainda tem `href="#"`. Trocar pela página oficial da liga.
- [ ] **Descrições da liderança:** cada card tem o texto provisório `Descrição em breve.` (classe `bio`).
- [ ] **Endereço e mapa do campus:** a seção *Onde estamos* tem o espaço "Mapa do campus em breve".
- [ ] **Processos seletivos:** o botão "Fale com a LIFT" abre um pop-up com e-mail (`diretorialift@gmail.com`) e Instagram (`@liftuneb`).

## Tecnologias

- HTML5 semântico
- CSS3 (variáveis, Grid, Flexbox, animações e `clip-path`)
- JavaScript puro, apenas para o pop-up de contato
- Google Fonts (Poppins e Montserrat)

## Contato

📧 diretorialift@gmail.com
📸 [@liftuneb](https://www.instagram.com/liftuneb)

---

*A LIFT é uma agremiação acadêmica estudantil, sem fins lucrativos. Suas atividades têm caráter de ensino, pesquisa e extensão e não constituem recomendação, oferta ou intermediação de investimentos.*
