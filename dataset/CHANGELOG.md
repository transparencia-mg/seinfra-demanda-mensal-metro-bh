Este conjunto de dados apresenta a demanda mensal de passageiros por estação do Metrô de Belo Horizonte, sob gestão da Secretaria de Estado de Infraestrutura, Mobilidade e Parcerias (SEINFRA/MG).

Os dados são consolidados a partir das validações registradas nos bloqueios de entrada do sistema de bilhetagem do Metrô BH, somadas por estação em cada mês de referência. Entram todas as formas de pagamento, inclusive gratuidades e integrações. Só são publicados meses com todos os dias de bilhetagem carregados.

Arquivos: um recurso por mês de referência, com o nome demanda-mensal-metro-bh_AAAA-MM (CSV, separador ponto e vírgula, UTF-8). Granularidade: uma linha por estação no mês. Atualização mensal, a partir de janeiro de 2026.

Dicionário de dados

mes_referencia – string (AAAA-MM): mês de referência. linha – string: linha do metrô em que fica a estação. Valores: Linha 1, Linha 2. estacao – string: nome da estação. passageiros – integer: total de validações nos bloqueios de entrada da estação no mês.

Observações

As estações aparecem na ordem da linha. Estação sem validação no mês não aparece no arquivo (em 2026, 19 estações em janeiro, 20 de fevereiro a maio e 22 a partir de junho). O total de estações e de passageiros de cada mês está na descrição do recurso. As alterações e reprocessamentos de cada publicação estão registrados no histórico de alterações abaixo.

# CHANGELOG - Controle de alterações

Documentação das principais alterações deste repositório.
Baseado na filosofia [Mantenha um Changelog](https://keepachangelog.com/pt-BR/1.0.0/).

### [1.0.0] - 20XX-XX-XX

- Versão inicial
