# Ritmo Progressivo 3.2

Aplicação web instalável (PWA) para iPhone, com interface discreta de bem-estar.

## Novidades
- Modo Privacidade e botão rápido de ocultação.
- Início minimalista, seis modos de treino e temporizador circular.
- Sinal sonoro opcional. Vibração apenas se o navegador suportar a API; no iPhone pode não funcionar.
- Regularidade em 7, 30 ou 90 dias e calendário mensal.
- Avaliação semanal simplificada, resumo mensal, conquistas e metas configuráveis.
- Temas Natureza, Noite e Minimal.
- Histórico local, exportação CSV, cópia/restauro JSON e lembretes via calendário ICS.

## Atualizar o GitHub Pages
1. Na aplicação atual, abre Definições > Cópia JSON e guarda a cópia num local seguro.
2. Extrai este ZIP e envia os oito ficheiros para a raiz do repositório `kergel`, substituindo os anteriores.
3. Mantém a publicação GitHub Pages no ramo `main` e na pasta `/ (root)`.
4. Abre `https://62pwdn8gp7-lgtm.github.io/kergel/` no Safari e verifica o título `Ritmo Progressivo 3.2`.
5. Se a aplicação instalada ainda mostrar a versão anterior, volta a abrir o Safari e verifica a atualização. Evita apagar a aplicação antes de guardar os dados.

## Dados e privacidade
- Usa a chave de armazenamento `kegel-nav-v2`, igual à versão 3.1, para tentar manter os registos na mesma origem e instalação.
- Importa registos semanais antigos para a escala simplificada apenas como aproximação. Confirma a avaliação pessoal.
- O histórico está apenas no dispositivo. Limpar dados ou reinstalar pode eliminá-lo.
- Os ficheiros da aplicação publicados em GitHub Pages são públicos; não coloques dados pessoais no repositório.
- Os lembretes são ficheiros `.ics` para importar no calendário. Não existem notificações push autónomas.

## Aviso
Ferramenta educativa, não dispositivo médico. Não aumentes a intensidade se sentires dor ou agravamento. A progressão não foi validada clinicamente.
