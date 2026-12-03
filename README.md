# ✊✋✌️ JokenPô Multiplayer com Java RMI

Jogo de pedra, papel e tesoura para **dois jogadores em máquinas diferentes**, comunicando-se pela rede com **Java RMI (Remote Method Invocation)**. Foi desenvolvido na disciplina de Sistemas Distribuídos.

## 🎮 Como funciona

- O **servidor** publica o serviço remoto `JokenPo` no RMI Registry (porta `1099`).
- Cada **cliente** se conecta ao servidor, informa se é o jogador 1 ou 2 e escolhe uma jogada por rodada.
- A partida tem **5 rodadas**. O servidor só calcula o resultado de uma rodada quando os dois jogadores já jogaram.
- No fim, o servidor envia o **placar final** com vitórias, empates e o vencedor.

```
 Jogador 1 (cliente) ──┐
                       ├──▶  RMI Registry :1099  ──▶  ServidorJokenPo
 Jogador 2 (cliente) ──┘                              (estado da partida)
```

## 🧠 Conceitos aplicados

- Interface remota (`JokenPoService extends Remote`) e objeto remoto (`UnicastRemoteObject`)
- Registro e busca de serviços com `LocateRegistry` e `Registry`
- **Sincronização entre clientes** com métodos `synchronized` e `wait()`, para que um jogador espere o outro se conectar
- Estado compartilhado no servidor: jogadas, placar e rodada atual
- Enums para jogadas (`PEDRA`, `PAPEL`, `TESOURA`) e resultados

## 📁 Estrutura

```
src/
├── RMI/
│   ├── JokenPoService.java     # Interface remota
│   ├── ServidorJokenPo.java    # Implementação e regras do jogo
│   └── IniciarServidor.java    # Sobe o RMI Registry e publica o serviço
├── Cliente/
│   └── IniciarCliente.java     # Cliente de terminal do jogador
└── Enuns/
    ├── Jogada.java
    └── Resultado.java
```

## ▶️ Como executar

1. Em `IniciarServidor.java`, troque o valor de `java.rmi.server.hostname` pelo IP da máquina do servidor.
2. Em `Cliente/IniciarCliente.java`, coloque esse mesmo IP em `LocateRegistry.getRegistry(...)`.
3. Rode `IniciarServidor` na máquina servidora.
4. Rode `IniciarCliente` em duas máquinas (ou dois terminais). Um jogador escolhe **1** e o outro **2**.

> Requer Java 8+ e que as máquinas estejam na mesma rede, com a porta `1099` liberada.
