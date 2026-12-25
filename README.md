# Brawl Streak

**Português** · [English](README.en.md)

Site que guarda o histórico de contas de Brawl Stars e mostra a evolução em gráficos.

**[Abrir o site](https://brawltracker.duckdns.org)** (a página inicial tem um perfil de exemplo, sem login; por enquanto, melhor no computador)

> O nome é provisório. Este repositório apresenta o projeto; o código fica em um repositório privado.

![Visão geral de uma conta](imagens/pt/visao-geral.png)

## O problema

A API oficial do jogo mostra só o momento atual da conta e as últimas 25 partidas. O Brawl Streak coleta os dados aos poucos, guarda cada mudança e calcula as estatísticas a partir desse histórico.

## O que o site mostra

- Troféus, ranque e prestígio ao longo do tempo
- Taxa de vitória por personagem e por modo
- Horários em que a pessoa mais joga
- Quanto falta para completar a conta
- Visuais desbloqueados, por raridade

O site tem login próprio e com Google, e funciona em português, inglês e espanhol.

| Partidas | Progresso |
|---|---|
| ![Estatísticas de partidas](imagens/pt/batalhas.png) | ![Progresso da conta](imagens/pt/progresso.png) |

![Histórico de troféus](imagens/pt/historico-trofeus.png)

## Como funciona

```mermaid
flowchart LR
    A[API oficial do jogo] --> C[Coletor]
    B[Fontes da comunidade] --> C
    C --> D[(SQLite)]
    D --> E[API do site<br/>Node.js + Express]
    E --> F[Páginas e gráficos<br/>JavaScript + Chart.js]
```

| Parte | Tecnologia |
|---|---|
| Servidor | Node.js e Express |
| Banco | SQLite |
| Interface | JavaScript, HTML e CSS, sem framework |
| Gráficos | Chart.js |
| Hospedagem | Linux no Azure, com Caddy e HTTPS |

## Destaques

- **Posse da conta:** para provar que a conta é sua, você troca o ícone ou a cor do nome dentro do jogo, e o servidor confere pela API oficial.
- **Segurança:** uma auditoria antes da hospedagem apontou 12 riscos, todos corrigidos.
- **Desempenho:** em uma simulação de celular com rede lenta, a primeira visita à Visão geral caiu de 3,54 s para cerca de 2,8 s.
- **Testes:** 46 testes automáticos, com banco vazio e API falsa.
- **Entrega:** um comando publica a versão, e o servidor volta à anterior se a nova não abrir.

## Meu papel e o uso de IA

A maior parte do código foi escrita por agentes de IA, principalmente o Claude Code, sob a minha direção. Ficou comigo:

- definir o produto, as funções e a ordem das versões;
- comparar opções de visual, login e hospedagem, e decidir;
- testar no uso real, apontar erros e pedir uma auditoria com outra ferramenta de IA;
- conseguir a autorização do BSInfo para usar os dados deles.

O principal aprendizado: código gerado precisa de prova. Teste automático, medição e uso de verdade.

## Créditos e aviso legal

Dados da API oficial de Brawl Stars, do [BSInfo](https://bsinfox.com) (uso autorizado) e da BrawlAPI do RemoteAccess. Imagens do Fan Kit da Supercell e do BSInfo.

This material is unofficial and is not endorsed by Supercell. For more information see Supercell's Fan Content Policy: www.supercell.com/fan-content-policy.

---

Luis Gustavo de Brito Lima · [LinkedIn](https://www.linkedin.com/in/luisgustavobl) · [GitHub](https://github.com/luisgustavobl)
