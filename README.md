[![GravaTexto · Leia, pratique e revise no seu ritmo. Duas telas do aplicativo mostram a missão diária e a correção de um exercício.](docs/portfolio/banner.png)](https://orchid-wolverine-830634.hostingersite.com/)

<div align="center">

**[Abrir o GravaTexto](https://orchid-wolverine-830634.hostingersite.com/) · [Escolher uma jornada](https://orchid-wolverine-830634.hostingersite.com/explore) · [Executar localmente](#executar-localmente)**

[![Verificações do projeto](https://github.com/olucasz/GravaTexto/actions/workflows/validar.yml/badge.svg)](https://github.com/olucasz/GravaTexto/actions/workflows/validar.yml)

</div>

# GravaTexto

Um aplicativo de prática bíblica para quem quer lembrar tanto das palavras de um versículo quanto de onde encontrá-lo. Desenvolvi o GravaTexto para sessões curtas no celular, com exercícios interativos, revisões espaçadas e progresso salvo no próprio aparelho.

<table>
<tr>
<td width="26%" align="center"><a href="https://orchid-wolverine-830634.hostingersite.com/"><img src="docs/portfolio/qr.png" width="158" alt="QR Code para abrir a demonstração no celular"></a></td>
<td>

### Experimente em poucos minutos

1. Abra a câmera do celular e leia o QR Code ou [entre pela demonstração](https://orchid-wolverine-830634.hostingersite.com/).
2. Toque em **Conhecer próximo texto** e leia a passagem.
3. Selecione **Vamos praticar**, responda e confira a correção.

Não é preciso criar conta. Para usar offline, aguarde a confirmação no primeiro acesso com internet.

</td>
</tr>
</table>

## Da primeira leitura à revisão

<p align="center">
<a href="docs/portfolio/inicio.png"><img src="docs/portfolio/inicio.png" width="31%" alt="Hoje, com a missão diária e o próximo texto"></a>&nbsp;
<a href="docs/portfolio/explorar.png"><img src="docs/portfolio/explorar.png" width="31%" alt="Explorar, com as duas jornadas disponíveis"></a>&nbsp;
<a href="docs/portfolio/trilha.png"><img src="docs/portfolio/trilha.png" width="31%" alt="Trilha com leituras disponíveis, etapas bloqueadas e uma pausa"></a>
</p>

A tela **Hoje** propõe a próxima atividade. Em **Explorar**, o leitor pode escolher entre *Primeiros versículos* e *Confiança e cuidado*. Cada jornada reúne seis textos em duas unidades. A trilha mostra o que já foi apresentado e quando fazer uma pausa para consolidar a prática.

### Uma passagem, diferentes formas de lembrar

<p align="center">
<a href="docs/portfolio/leitura.png"><img src="docs/portfolio/leitura.png" width="31%" alt="Leitura de 1 Tessalonicenses 5:16 com uma nota de contexto"></a>&nbsp;
<a href="docs/portfolio/pratica.png"><img src="docs/portfolio/pratica.png" width="31%" alt="Exercício de completar uma lacuna com quatro alternativas"></a>&nbsp;
<a href="docs/portfolio/feedback.png"><img src="docs/portfolio/feedback.png" width="31%" alt="Correção com a palavra escolhida e a referência completa"></a>
</p>

O leitor pode reconhecer uma frase e ainda ter dificuldade para localizar a referência. Por isso, o GravaTexto acompanha essas habilidades separadamente. As **92 questões** combinam nove tipos de exercício.

| Habilidade | Atividades |
| --- | --- |
| Associar texto e referência | Localizar a referência, identificar o texto e formar pares |
| Reconstruir a passagem | Completar uma lacuna, escolher a continuação, ordenar trechos e preencher várias lacunas |
| Praticar com menos pistas | Usar iniciais e digitar a resposta |

### Retomar de onde parou

<p align="center">
<a href="docs/portfolio/offline.png"><img src="docs/portfolio/offline.png" width="32%" alt="Exercício retomado sem conexão, com indicação de modo offline"></a>&nbsp;&nbsp;
<a href="docs/portfolio/resultado.png"><img src="docs/portfolio/resultado.png" width="32%" alt="Resumo de uma sessão de teste com acertos, XP e textos para revisar"></a>
</p>

A sessão preserva a ordem das alternativas, as escolhas e a correção mesmo após recarregar a página. No fim, o leitor vê os acertos na primeira tentativa e as próximas revisões. O XP registra respostas corretas independentes. Reconhecer um texto com pistas não comprova que ele já pode ser recitado de memória.

> Capturas da demonstração em celular simulado, com sessões de teste. O progresso fica no navegador, sem sincronização entre dispositivos. Limpar os dados do site pode apagar o histórico.

## Como foi construído

**React · TypeScript · React Router · Vite · Workbox · Vitest · Playwright**

| Decisão | Implementação |
| --- | --- |
| Proteger o texto de referência | O [preparo do conteúdo](scripts/prepare-content.mjs) confere 26 checksums e separa as respostas originais das alternativas incorretas criadas para os exercícios. |
| Separar avaliação e progresso | As regras de [correção](src/evaluation/) e [revisão](src/progress/) ficam fora dos componentes da interface. |
| Preservar a prática | A [sessão](src/session/) e o [armazenamento local](src/storage/) permitem retomar uma atividade sem recalcular respostas concluídas. |
| Permitir uso offline | A [configuração da PWA](vite.config.ts) prepara o cache de rotas, recursos locais e fontes. A tela de exercícios é carregada sob demanda. |

## Executar localmente

Use Node.js 24.14.0 e npm. O projeto inclui a base de conteúdo e não exige banco de dados ou chaves externas.

```sh
git clone https://github.com/olucasz/GravaTexto.git
cd GravaTexto
npm ci
npm run dev
```

Abra o endereço exibido pelo Vite. Para testar a versão de produção, execute `npm run build` e depois `npm run preview`.

<details>
<summary><strong>Verificações e testes</strong></summary>

```sh
npm run content:check
npm run typecheck
npm run lint
npm test
npm run build
npx playwright install chromium webkit
npm run test:e2e
npm run test:pwa
```

Os [testes unitários](tests/unit/) verificam as regras do aplicativo. Os [testes de navegador](tests/e2e/) percorrem jornadas, retomada de sessões, interação por teclado e telas pequenas. A [verificação da PWA](scripts/verify-pwa.mjs) confere o manifesto, os ícones, o service worker e uma rota offline.

</details>

<details>
<summary><strong>Instalação no celular e hospedagem</strong></summary>

Em navegadores compatíveis, abra o menu do navegador ou de compartilhamento e escolha instalar ou adicionar à tela de início. O aplicativo também funciona na aba do navegador.

O build gera a pasta `dist/`. A configuração pressupõe HTTPS e hospedagem na raiz do domínio. Em servidores Apache compatíveis, inclua o arquivo oculto [`.htaccess`](public/.htaccess) na publicação para abrir rotas como `/explore` diretamente. Em outra infraestrutura, configure as rotas da aplicação para retornar `index.html` quando não corresponderem a arquivos existentes.

</details>

## Conteúdo e créditos

Textos da **Bíblia Livre (BLIVRE)**, edição Textus Receptus, fevereiro de 2018, versão 2018.2.0. Copyright © Diego Santos, Mario Sérgio e Marco Teles. [Fonte](https://sites.google.com/site/biblialivre/) · [CC BY 3.0 Brasil](https://creativecommons.org/licenses/by/3.0/br/) · [Atribuição completa](gravatexto-base-v0.1/docs/licenca-e-atribuicao.md).

O GravaTexto organiza os textos em jornadas e exercícios, com recortes e ajustes de apresentação. As alternativas incorretas são material didático. A fonte [Nunito Sans](public/licenses/Nunito-Sans-OFL.txt) segue a SIL Open Font License. Essas licenças se aplicam aos respectivos materiais.

**Próximas validações** · Revisão editorial das questões, testes de instalação em aparelhos físicos e avaliação com leitor de tela.

---

Desenvolvido por [@olucasz](https://github.com/olucasz) · [Abrir a demonstração](https://orchid-wolverine-830634.hostingersite.com/)
