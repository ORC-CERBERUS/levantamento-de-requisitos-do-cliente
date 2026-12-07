# Levantamento de Requisitos do Cliente

Formulário em duas etapas para coletar os dados da empresa e as regras de negócio do cliente antes de configurar o agente de atendimento.

## Como usar

1. Abra o arquivo `LevantamentoDoAgenteDeAtendimento.html` no navegador (é preciso estar conectado à internet para gerar os PDFs).
2. **Etapa 1 · Cadastro da empresa**: preencha os dados (campos com * são obrigatórios) e anexe os documentos.
3. **Etapa 2 · Levantamento de requisitos**: responda as perguntas sobre a empresa e o jeito de atender.
4. Baixe o PDF e envie para quem vai configurar o agente.

## O que o formulário coleta

### Etapa 1 · Cadastro

- Nome, empresa, razão social, CNPJ, ramo, telefone, e-mail, cidade/estado e sócio responsável.
- Documentos (PDF sem senha, JPG ou PNG, até 8 MB cada):
  - documento oficial da empresa com a razão social;
  - documento com foto do sócio, frente e verso, em fundo preto.

### Etapa 2 · Requisitos

- **Sobre a empresa**: o que a empresa faz, regras de negócio que o agente deve seguir e como funciona o atendimento hoje.
- **Jeito de atender**: tom do atendimento, uso de emojis, forma de tratar o cliente, comportamento fora do horário e quando passar o atendimento para uma pessoa.

## Recursos

- Resposta por voz (botão "Falar") nas perguntas abertas, quando o navegador permite.
- Máscara automática para telefone e CNPJ.
- Tema claro e escuro.
- Três PDFs para baixar: etapa 1 (com os documentos anexados), etapa 2 e completo.

Os dados ficam só no navegador: nada é enviado para servidor. Os PDFs são gerados com a biblioteca [pdf-lib](https://pdf-lib.js.org/), carregada por CDN.

## Arquivos

- `LevantamentoDoAgenteDeAtendimento.html`: o formulário de levantamento de requisitos.
