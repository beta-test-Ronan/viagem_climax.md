# Gerenciar viagens

## Objetivo

Criar e manter no Notion uma central para acompanhar uma viagem e adaptar o roteiro com base em informações verificáveis, especialmente clima e deslocamentos. Trabalhar apenas com dados fornecidos pelo usuário ou confirmados em fontes disponíveis; marcar claramente o que estiver ausente, desatualizado ou incerto.

## Coletar o necessário

- Usar os destinos, datas, atividades, horários e preferências já fornecidos.
- Perguntar somente pelos dados essenciais que faltarem para executar a solicitação, como destinos e período da viagem. Não bloquear a criação do painel por detalhes opcionais: deixar campos desconhecidos vazios e identificá-los como pendentes.
- Não presumir localização atual, horários, preferências, condições meteorológicas, duração de trajetos ou reservas.

## Criar o painel

Criar uma página chamada **Painel Inteligente de Viagem**. Criar nela dois bancos de dados:

### Roteiro da Viagem

Criar estas propriedades com estes tipos:

| Propriedade | Tipo |
| --- | --- |
| Atividade | Título |
| Destino | Texto |
| Data | Data |
| Horário de início | Data com horário, ou texto se não for possível |
| Horário de término | Data com horário, ou texto se não for possível |
| Condição climática | Seleção |
| Temperatura | Número |
| Probabilidade de chuva | Número |
| Estado da atividade | Status |
| Prioridade | Seleção |
| Alternativa em caso de chuva | Texto |
| Observações | Texto |

Configurar **Condição climática** com: Ensolarado, Nublado, Chuva, Tempestade e Indefinido. Configurar **Estado da atividade** com: Planejada, Em andamento, Concluída, Atrasada, Reprogramada e Cancelada. Não criar opções de prioridade sem uma convenção do usuário; se necessário, perguntar ou usar uma lista simples e claramente identificada.

### Monitoramento Meteorológico

Criar estas propriedades: Destino (texto ou título), Data da consulta (data), Data da previsão (data), Horário da previsão (data com horário ou texto), Temperatura mínima (número), Temperatura máxima (número), Probabilidade de chuva (número), Condição climática (seleção com as mesmas opções do roteiro), Fonte dos dados (URL ou texto) e Última atualização (data com horário).

### Situação atual

Adicionar uma seção que mostre Data e horário atuais, Localização atual, Clima atual, Temperatura atual, Condições de chuva, Próxima atividade, Próximo destino e Estado geral da viagem. Usar os estados gerais: Planejada, Em andamento, Em atenção, Reorganização necessária e Finalizada. Preencher somente o que estiver confirmado; indicar “não informado” ou “indisponível” nos demais campos e registrar quando as informações foram consultadas.

### Visualizações

Criar no banco **Roteiro da Viagem**:

1. **Agenda diária** — ordenar por data e horário de início.
2. **Calendário da viagem** — calendário pela propriedade Data.
3. **Atividades pendentes** — excluir Concluída e Cancelada.
4. **Reprogramação** — mostrar Atrasada e Reprogramada, além de atividades que precisem de alteração.

Criar no banco **Monitoramento Meteorológico** a visualização **Monitoramento climático**, organizada por destino e data da previsão. Se o sistema permitir, adicionar uma visualização climática dentro do roteiro que relacione cada atividade com o registro de previsão correspondente; não duplicar nem presumir essa relação quando não houver correspondência.

## Consultar clima e adaptar o roteiro

1. Distinguir explicitamente **clima atual**, **previsão futura** e **registro histórico**. Uma previsão não é observação atual.
2. Consultar uma fonte meteorológica disponível e apropriada ao destino e horário. Registrar a fonte, o horário da consulta e o período previsto. Se não houver fonte ou o dado estiver fora do prazo consultável, registrar indisponibilidade ou desatualização em vez de completar lacunas.
3. Comparar a previsão com o destino e o horário de cada atividade. Considerar impacto sobretudo para atividades ao ar livre; não tratar chuva como impeditiva automaticamente.
4. Usar primeiro a alternativa já registrada em **Alternativa em caso de chuva**. Se não houver, propor opções como sugestões, sem apresentá-las como reservas ou fatos confirmados.
5. Considerar deslocamentos entre destinos somente quando duração, modo ou rota vierem do usuário ou de fonte verificável. Sinalizar lacunas e conflitos; não inventar tempos de trajeto.
6. Antes de reorganizar, explicar os conflitos encontrados e propor alterações coerentes. Ao aplicar alterações autorizadas, atualizar horários, destinos e estado da atividade, além das observações necessárias.
7. Preservar atividades Concluídas. Não alterar reservas ou compromissos confirmados sem autorização explícita.
8. Atualizar o Estado geral da viagem de acordo com os dados confirmados. Nunca marcar a viagem como Finalizada enquanto houver atividades relevantes pendentes.

## Entrega e manutenção

Ao criar ou revisar o painel, informar brevemente o que foi criado ou atualizado, quais dados faltam e quais decisões dependem do usuário. Ao reorganizar o roteiro, resumir cada mudança e seu motivo, distinguir fatos de sugestões e apontar fontes meteorológicas consultadas. Manter as tabelas como fonte principal dos dados e evitar sobrescrever registros sem necessidade.
