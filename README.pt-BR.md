# Controle de Caixas EDA / Colonoscopia

> [Read in English](README.md)

Aplicação web criada para dar rastreabilidade à montagem diária, lacração, consumo de medicamentos, reposição e passagem de plantão de **25 caixas padronizadas** utilizadas em Endoscopia Digestiva Alta (EDA) e Colonoscopia.

> **Demonstração pública:** https://danielmoreira-dev.github.io/Endoscopy-Colonoscopy-Kit-Tracker-/
>
> ⚠️ **Use somente dados fictícios.** A demonstração pública é uma versão de portfólio. Nunca insira dados reais de pacientes, profissionais ou da instituição.

## Status do projeto

A aplicação foi desenvolvida a partir de uma rotina real da farmácia hospitalar e está **em avaliação para possível implantação institucional**. Este repositório público contém a versão de portfólio/demonstração, separada de qualquer ambiente operacional restrito e de sua base de dados.

## O problema operacional

Antes deste projeto, não havia um registro estruturado e confiável mostrando, para cada caixa:

- quem abriu ou conferiu;
- quando foi utilizada;
- quais medicamentos e materiais foram consumidos;
- quais lacres amarelos e vermelhos foram retirados e aplicados;
- o que ainda precisava ser reposto para a caixa voltar a ficar pronta.

Essa lacuna é especialmente sensível quando a caixa contém medicamentos controlados sujeitos à **Portaria 344/98**. Anotações soltas entre turnos e postos de trabalho dificultam a conferência dos lacres, das pendências de reposição e do histórico de consumo.

O sistema centraliza essa rotina em um fluxo desenhado a partir do processo real da equipe da farmácia.

## O que a aplicação faz

- **Painel das 25 caixas:** status das caixas `01` a `25` como **Pronta** ou **Com Pendências**, lacres amarelos e vermelhos atuais e anteriores, última movimentação, filtros e busca.
- **Registro de consumo:** medicamentos controlados e gerais registrados em relação à quantidade padrão de cada caixa.
- **Fluxo de reposição:** os itens consumidos permanecem visíveis como pendência até a reposição ser confirmada.
- **Troca de lacre e conferência:** registra caixas abertas sem consumo de medicação, como conferência de validade, rompimento acidental ou inspeção de rotina, junto com o motivo e os novos lacres de fechamento.
- **Validação de lacres:** lacres numéricos com quantidade variável de dígitos; lacres removidos ficam travados, lacre ativo não pode ser reutilizado em outra caixa, caixa pendente pode ficar aberta ou registrar lacres novos opcionais e caixa reposta só fecha com os dois lacres novos, amarelo e vermelho.
- **Histórico de plantão:** registro de movimentações pesquisável, com data/hora, responsável, caixa, tipo de movimentação, transição de lacres e itens consumidos.
- **Persistência local e sincronização:** o estado é salvo no navegador com `localStorage`. Uma implantação configurada pode sincronizar os registros por meio do Google Apps Script para uma Planilha Google restrita, sinalizar falhas como pendentes e tentar o reenvio.
- **Exportação CSV:** o histórico de consumo pode ser exportado em formato CSV compatível com Excel.
- **Fichas A4 de auditoria/reposição:** fichas imprimíveis com códigos de barras Code 128, incluindo opção para imprimir as 25 caixas com os lacres atuais.
- **Modo Criador:** controles administrativos protegidos por chave para backup/restauração em JSON e limpeza do histórico local com dupla confirmação.

## Como funciona

```text
Posto de trabalho da farmácia
        │
        ▼
Aplicação web (HTML + JavaScript Vanilla)
        │
        ├── Armazenamento local no navegador
        │
        └── Endpoint do Google Apps Script
                    │
                    ▼
          Planilha Google restrita
          (histórico operacional)
```

A demonstração pública não está conectada a uma base institucional. Em uma implantação configurada, a planilha de dados deve permanecer restrita às pessoas autorizadas, sem permitir que os usuários editem diretamente os registros da base.

## Tecnologias

- **Frontend:** HTML5, JavaScript Vanilla e Tailwind CSS
- **Códigos de barras:** JsBarcode (Code 128)
- **Sincronização:** Google Apps Script e Planilhas Google
- **Hospedagem:** GitHub Pages

## Como executar localmente

Clone o repositório e abra o arquivo `index.html` no navegador, ou sirva a pasta com qualquer servidor de arquivos estáticos:

```bash
python -m http.server 8000
```

Depois, acesse `http://localhost:8000`.

A sincronização exige um endpoint do Google Apps Script configurado separadamente. Não utilize endpoint de produção nem dados operacionais reais em testes locais.

## Testes

O fluxo principal foi testado com dados fictícios em 20 cenários automatizados, incluindo:

- registro de consumo de medicamentos gerais e controlados;
- atualização do status das caixas e dos indicadores do painel;
- persistência dos dados após recarregar a página;
- busca e filtros de caixas e histórico;
- troca de lacres;
- confirmação de reposição;
- exportação do histórico em CSV.

## Próximos passos

- Fortalecer a confirmação de sincronização, a idempotência e o tratamento de conflitos em implantações configuradas.
- Adicionar campo de procedimento ao registro de consumo.
- Adicionar capturas de tela e um vídeo curto de demonstração.
- Continuar as melhorias de acessibilidade e de uso em telas menores.

## Privacidade e escopo

Este repositório contém apenas o código-fonte da aplicação web e a documentação de portfólio. Ele **não** contém dados de pacientes, informações clínicas, registros operacionais nem conteúdo de bases institucionais.

Quem testar a demonstração pública deve usar somente dados fictícios. Uma implantação real exige autorização institucional, controle de acesso, procedimentos de backup e conformidade com os requisitos locais de proteção de dados em saúde e controle de medicamentos.

## Autor

Desenvolvido por **Daniel Jardim Moreira** — Farmacêutico Hospitalar e Engenheiro de Software.

- GitHub: https://github.com/DanielMoreira-dev
- LinkedIn: https://www.linkedin.com/in/moreira-97
