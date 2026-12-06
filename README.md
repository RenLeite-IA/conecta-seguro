# Conecta Seguro

Site de ajuda com segurança digital: lições sobre golpes na internet, um detector de mensagens suspeitas, um desafio com 5 situações reais e um guia de emergência para quem caiu em um golpe.

Site ao vivo: https://conectseguro.netlify.app/

## O que o site faz

- **Lições:** golpes no WhatsApp, proteção de contas, segurança no Pix e links suspeitos, cada uma com um teste rápido.
- **Detector de mensagens:** cole um texto e veja os sinais de alerta. A análise acontece no navegador, nada é enviado.
- **Desafio digital:** 5 situações inspiradas em golpes comuns, com feedback em cada resposta e um passaporte digital ao final.
- **Emergência:** 6 passos para quem caiu em um golpe, com checklist.
- **Cartilha:** 10 dicas para proteger a vida digital. Para receber a cartilha completa, é preciso preencher o formulário, que registra a participação e envia a cartilha por e-mail.

## Como a cartilha chega por e-mail

O botão "Receber a cartilha por e-mail" leva para um Google Form. Cada envio dispara um Apps Script vinculado ao formulário, que envia a cartilha em PDF por e-mail para quem preencheu.

O PDF não fica neste repositório nem no site, de propósito: a cartilha só é entregue depois do preenchimento do formulário, para manter o registro de participantes.

## Tecnologias

- HTML, CSS e JavaScript, em um único arquivo `index.html`
- Sem build e sem dependências de servidor
- Acessibilidade: alto contraste, aumento de texto, modo claro e escuro, navegação por teclado e leitura em voz alta das lições

## Publicação

Site estático. Basta publicar o `index.html` em qualquer hospedagem estática, como Netlify ou GitHub Pages.

## Sobre o projeto

Projeto de extensão universitária do curso de Análise e Desenvolvimento de Sistemas do Centro Universitário Celso Lisboa, focado em educação digital e prevenção contra golpes na internet.
