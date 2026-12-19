# Passaporte comum • Paguei a taxa, mas não consigo agendar

**Decisão central.** A Polícia Federal (PF) deve orientar o cidadão até que ele saiba o que fazer. O primeiro passo é distinguir uma taxa ainda não reconhecida de uma agenda indisponível. Encaminhar todos ao banco deixaria sem resposta quem já teve o pagamento reconhecido.

O recorte abrange adultos brasileiros atendidos no Brasil. A [pesquisa final](B_relatorio_assistente_v3.md) acompanha o pedido até a retirada. Este mapa detalha o ponto escolhido na [rodada 1 da entrevista](C_grill_transcript.md), entre pagar e obter um horário. A retirada importa nessa decisão porque o solicitante volta ao mesmo posto.

## Como ler o mapa

A [PF orienta](https://www.gov.br/pf/pt-br/assuntos/passaporte/documentacao/formulario/pagar-taxa/agendamento/agendar) verificar o pagamento e identificar o protocolo com taxa paga. O [guia federal](https://www.gov.br/pt-br/servicos/obter-passaporte-comum-para-brasileiro) descreve os meios de pagamento e o atendimento no posto. A [Secretaria do Tesouro Nacional](https://www.gov.br/tesouronacional/pt-br/gru-e-pag-tesouro/pagtesouro/sobre-o-pagtesouro) gerencia o PagTesouro.

O diagrama representa a **proposta da entrevista**. As setas indicam ações e trocas de informação. A consulta entre órgãos, as notificações e os canais complementares dependem de validação operacional. A pesquisa não identificou quem responde formalmente pela sincronização dos sistemas.

```mermaid
flowchart TD
    C["Cidadão"] -->|consulta o protocolo| P["Portal da PF"]
    P -->|mostra o estado da taxa e da agenda| C
    C -->|pede ajuda por telefone ou no posto| A["Atendente da PF"]
    A -->|explica a próxima ação| C
    A -->|encaminha divergência| F["Polícia Federal"]
    F -->|consulta o pagamento digital aplicável| T["PagTesouro"]
    S["Secretaria do Tesouro Nacional"] -->|gerencia| T
    T -->|informa situação disponível| F
    F -->|encaminha erro persistente| E["Equipe técnica"]
    E -->|devolve diagnóstico| F
    F -->|atualiza orientação| P
    F -->|avisa por e-mail e SMS| C
    C -->|registra reclamação persistente| O["Ouvidoria da PF"]
    O -->|encaminha caso e temas recorrentes| G["Gestão do serviço"]
    G -->|devolve providências| O
    O -->|acompanha e responde| C
    C -->|avalia a experiência| G
    U["Representantes dos usuários"] -->|relatam barreiras e desistências| G
    I["Representantes de inclusão digital"] -->|testam alternativas de acesso| G
    G -->|prioriza correções| F
```

## Quem intervém e quando

| Ator | Categoria | Papel e limite | Entrada → saída | Rodada |
|---|---|---|---|---|
| Cidadão | Solicitante | Confere a taxa e procura um horário viável. Pode desistir antes de chegar ao posto. | Pagamento → confirmação ou interrupção | 1, 7 |
| Polícia Federal | Órgão responsável | Centraliza a orientação e aciona a retaguarda conforme o problema. | Pedido de ajuda → devolutiva | 2, 3 |
| Portal da PF | Canal digital | Distingue o estado da taxa da disponibilidade da agenda. | Consulta → mensagem ou confirmação | 3, 4 |
| Atendente da PF | Atendimento humano | Oferece apoio telefônico ou presencial e encaminha o que não consegue resolver. | Contato → orientação ou encaminhamento | 5, 6 |
| PagTesouro | Sistema de pagamento | Informa o estado da operação quando aplicável. Não controla vagas. | Pagamento digital → consulta do estado | 2, 3 |
| Secretaria do Tesouro Nacional | Gestora da plataforma | Gere o PagTesouro. Sua competência não inclui escolher o posto do cidadão. | Gestão contínua da plataforma | 2 |
| Equipe técnica | Suporte | Investiga erros de integração ou carregamento e relata o diagnóstico à PF. | Incidente → retorno técnico | 3 |
| Ouvidoria da PF | Escuta institucional | Acompanha reclamações persistentes, cobra retorno e reúne padrões. | Reclamação → resposta ao cidadão | 6, 8 |
| Gestão do serviço | Decisão administrativa | Compara resultados, identifica gargalos e prioriza mudanças. | Encaminhamento ou revisão periódica → decisão | 6, 7, 8 |
| Representantes dos usuários | Participação social | Trazem experiências de quem tentou agendar, inclusive de quem desistiu. | Consulta → avaliação da proposta | 8 |
| Representantes de inclusão digital | Apoio à acessibilidade | Identificam barreiras de conexão e avaliam canais alternativos. | Teste assistido → recomendação | 5, 8 |

## Decisões em casos concretos

- **Taxa não reconhecida (rodadas 2 e 3).** A PF confere o protocolo com o cidadão. Para pagamento via PagTesouro, propõe-se consultar a situação da operação. Outras modalidades exigem verificar o canal correspondente. A equipe técnica investiga divergências persistentes. Não se presume necessidade de novo pagamento.
- **Taxa reconhecida (rodadas 1, 4 e 5).** Se a tela não carregar, registrar falha técnica. Se carregar sem horários adequados, orientar sobre datas e postos. O portal mantém o estado e a próxima ação. E-mail e SMS avisam sobre atualizações sem expor dados do pedido. O atendente oferece orientação por telefone ou presencialmente.
- **Problema recorrente (rodadas 6 e 8).** A Ouvidoria leva o caso à gestão e acompanha a resposta. A gestão cruza os temas das reclamações com pesquisas de satisfação e escuta dos dois grupos representativos. Uma pesquisa só com agendamentos concluídos excluiria justamente quem abandonou o serviço.

## Como avaliar a mudança (rodadas 7 e 8)

**Indicador escolhido:** percentual de cidadãos que agendam após pagar. Para o piloto, proponho uma janela de sete dias, sujeita à validação da gestão.

Em cada mês, dividir o número de solicitantes distintos com agendamento confirmado até sete dias após o pagamento pelo total de solicitantes distintos que pagaram naquele mês. Multiplicar por 100. Aguardar sete dias após o fechamento do mês e contar cada pessoa uma vez, tomando o primeiro pagamento válido do período. Por exemplo, 80 confirmações entre 100 pagantes representam 80%.

O denominador precisa incluir pagamentos ainda sem reconhecimento na PF. Se a conciliação não permitir identificar esse grupo, divulgar a limitação e separar o indicador restrito a taxas reconhecidas. A gestão deve receber apenas totais agregados. O exemplo é ilustrativo e não contém dados reais.

A gestão pode querer reduzir o volume de atendimentos, enquanto o cidadão precisa resolver o pedido. Menos ligações também podem indicar desistência. Antes de concluir que houve melhora, comparar o indicador com a oferta de vagas, as falhas técnicas e os relatos de quem não conseguiu concluir.
