# ICS2 Multiplayer — Português (Brasil)

[English](../README.md) · [Русский](README.ru.md) · [Türkçe](README.tr.md) · [Deutsch](README.de.md) · [Español](README.es.md) · **Português (Brasil)** · [简体中文](README.zh-CN.md)

**Mod cooperativo online para dois jogadores de Internet Cafe Simulator 2.** Administre a mesma lan house com um amigo: monte PCs, atenda clientes, compre equipamentos, prepare pedidos e explore a cidade. Uma caixa compartilhada, um mundo e progresso salvo pelo anfitrião.

[Downloads / Releases](https://github.com/huntspiree/ICS2-Multiplayer/releases) · [Relatar bug](https://github.com/huntspiree/ICS2-Multiplayer/issues/new/choose) · [Notas da RC3](RELEASE_NOTES.md)

> **1.0 RC3 — versão de pré-lançamento para testes.** Plugin `0.9.9.3`, protocolo de rede documentado `18`. A versão estável 1.0 está em preparação, sem data anunciada. A interface do mod está em russo. Os dois jogadores precisam da mesma DLL. Quando houver pacote disponível, ele aparecerá em Releases; o ZIP do código-fonte do repositório não é o pacote do mod.

## Desenvolvedores

[@huntspiree](https://github.com/huntspiree) · [@rostislav56565](https://github.com/rostislav56565)

## Como instalar e jogar

1. Ambos precisam de Internet Cafe Simulator 2 para Windows (Steam), BepInEx 5 e a mesma compilação. Feche o jogo, faça backup dos saves cooperativos e retire a DLL antiga da pasta plugins.
2. Extraia a pasta BepInEx do arquivo do mod em `windows_content`, ao lado de `Internet Cafe Simulator 2.exe`. Se recebeu uma DLL avulsa, coloque em `BepInEx/plugins/ICS2Coop/ICS2Coop.dll`. Mantenha apenas uma cópia.
3. **Anfitrião:** «Сетевая игра» (Multijogador) → «Создать комнату» (Criar sala). Escolha slot, personagem, apelido, porta e opcionalmente senha, PvP e colisões. Clique em «Открыть комнату» (Abrir sala) e conclua a configuração do mundo.
4. **Convidado:** «Сетевая игра» → «Подключиться» (Conectar). Informe o IPv4 do anfitrião, a mesma porta e senha, se houver. Escolha personagem e clique em «Войти в кафе хоста» (Entrar no café do anfitrião). Não é preciso carregar seu próprio café.
5. Antes de sair, solte os objetos, durmam juntos e aguardem a mudança de dia e o salvamento.

**Rede:** porta padrão `27880/UDP`. Em LAN use o IPv4 local do anfitrião; no Porthole use o IPv4 dele na rede virtual compartilhada. `127.0.0.1` só funciona para dois processos no mesmo PC. O mod não configura Porthole nem criptografa o tráfego. Use redes confiáveis e não exponha a porta à internet pública.

## Funcionalidades

RC3 inclui lógica de rede para as mecânicas a seguir. Algumas ações são executadas apenas pelo anfitrião; nem todos os cenários foram testados.

### Sala e jogadores
- Conexão direta, porta configurável, senha opcional, verificação do protocolo, indicadores de conexão/ping/jogadores, aviso de perda de conexão e uma tentativa automática após timeout.
- Mundo do anfitrião e cópia temporária na memória do convidado; saída da sala e retorno ao menu, pausa geral pelo anfitrião e menu do convidado sem pausar o mundo.
- Apelidos e 12 personagens com prévia 3D, seleção salva e troca de modelo no jogo. Direção do olhar, caminhada, agachar, golpes, gestos, itens nas mãos e posição no elevador; nome oculto por obstáculos.
- Colisão e dano entre jogadores (PvP) opcionais; saúde individual, reação a golpe, nocaute, recuperação e interação com NPC.
- Sono em conjunto com indicador de prontidão; os dois confirmam a passagem do dia.

### Café, dinheiro e clientes
- Saldo compartilhado, compras e ganhos; confirmação do anfitrião, IDs de solicitações compatíveis contra execução repetida.
- Abrir/fechar café, placa, porta da garagem, luzes e quadro elétrico.
- Pedidos de sessão no PC, duração, prorrogação, aceite/recusa, associação e ocupação dos postos.
- Pagamentos, notificações, gorjetas, status e tempo de quem sai sem pagar; avaliações e comentários.
- Pedidos de jogos, aceite/cancelamento, espera, entrega do disco correto e pagamento; pedidos de comida, preparo, serviço e cobrança.

### Móveis, computadores e compras
- Pegar, carregar, jogar e colocar itens; posição, rotação, itens carregados e restauração da disposição ao entrar.
- Mesas, cadeiras, monitores, gabinetes, teclados, mouses, TVs, consoles e controles; associação de equipamento à mesa.
- Máquinas Catch Up: instância validada pelo anfitrião, posição fixa, conferência da lista e interrupção do serviço por falta de energia.
- Lojas físicas e de usados, estoque compartilhado e atualização de catálogo; Zamazor: carrinho, confirmação, fila de entrega, caixas e abertura.
- Máquinas de bebidas e lanches, compra de equipamentos de mineração conforme desbloqueios; IDs do café e objetos salvos.

### Gerenciamento, progressão e funcionários
- PC de gerenciamento, estado de janelas, download de aplicativos, compras de jogos, tarifas; antivírus, remoção de vírus, Premium e compra de aceite automático.
- Dois sistemas de progressão: 28 nós da árvore de habilidades e 5 habilidades melhoráveis encontrados na versão testada. Pontos, níveis, desbloqueios e validação de compras pelo anfitrião.
- Melhorias, acabamento, cor LED; contratar/demitir, ocupação e dias de trabalho; segundo café, cabines extras, melhorias, luz e gerente.
- Mineração no jogo, rigs, placas de vídeo e energia; player de música, faixa, repetição e aleatório.

### Cidade, cotidiano e missões
- Multidão controlada pelo anfitrião: surgimento, movimento, rotação, animações, vida e ações; suavização, coordenadas alternativas em atrasos e recuperação de caminhos aos postos.
- Gatos, cães e camelo; ladrão, furto de equipamento, explosões, incêndios e extinção.
- Hora, mudança de dia, clima e temperatura; chuva considera se cada jogador está sob cobertura.
- Portas, porta de casa após nocaute, elevador/andares/portas; sons por distância de algumas fontes como portas, PCs, ventiladores, ar-condicionado, animais e NPCs.
- Sujeira, limpeza, cheiro e spray; ar-condicionado manual/automático, ventilador e temperaturas por cômodo.
- Armários, forno/pizza, pão/torradeira, cafeteira, jarra e enchimento de xícaras.
- Melhorias da casa, alimentos na geladeira e estados da família (trabalho, dinheiro e humor da esposa); tutorial e algumas missões da cidade, etapas e marcadores.

### Minijogos
- Blackjack: dealer comum, mãos/decisões individuais, apostas da caixa compartilhada, resultado pelo anfitrião.
- Corridas de cavalos: corrida e vencedor comuns, $100 em moeda do jogo por clique, limite compartilhado de $1.000 por cavalo, pagamento pelo anfitrião.
- Caça-níqueis do clube: rolos e ocupação; nem todos os pagamentos foram confirmados. Todas as apostas são exclusivamente moeda do jogo.

## Controles

**E:** interação contextual (comprar, cobrar, servir, entregar disco, apostar). **Esc:** menu padrão, pausa geral pelo anfitrião. **F8:** painel co-op: função, conexão, ping, caixa, NPCs, elevador, pedidos e móveis; responder pedidos de PC, mudar personagem/modelo, salvar relatório ou sair.

## Saves

Três slots multijogador do anfitrião, separados dos saves individuais. Comece do zero, carregue um mundo existente ou importe uma cópia do progresso individual. Recomenda-se slot vazio no primeiro teste.

```text
%USERPROFILE%\AppData\LocalLow\Cheesecake Dev\Internet Cafe Simulator 2\ICS2Multiplayer\
```

Arquivos `coop-1.save` a `coop-3.save`; abrir slot ocupado atualiza `.save.bak`; excluir antes de abrir a sala preserva `.deleted-….bak`. Para restaurar, feche o jogo, mova o arquivo atual e copie o backup como `coop-N.save`. Não sobrescreva `save-data.save`. Para voltar de versão, ambos devem usar a mesma DLL antiga e o anfitrião restaurar backup se necessário.

## Testes e limitações

Segundo os registros do projeto, com dois processos locais: compra simultânea do último mouse → um item e débito de $152; quatro Catch Up mantiveram posições após retorno; falta de luz impediu novos usos; após dormir/reiniciar coincidiram dia, saldo e 35 itens; depois 37 itens, $14.736 e 125 posições de estoque; após 19 s de perda simulada houve reconexão; corrida com final forçado teve um pagamento; fechar sala retornou o convidado ao menu com cursor livre. Compras foram verificadas com E; demais cenários, em grande parte, com código de testes.

Ainda em testes: sessões longas Porthole, latência, queda ao carregar itens, NPCs/animais distantes, desembalagem manual de máquinas idênticas, término natural da corrida, porta após nocaute, animações e áudio. A relação dos erros Unity de iluminação/descarregamento com o mod é desconhecida. F8 ainda mostra `RC3 / 17`. Sem matchmaking Steam, salas de quatro pessoas ou competição entre cafés.

## Suporte e bugs

Menu não aparece? Verifique BepInEx e caminho da DLL. Não conecta? Confirme mesma versão, IPv4, porta, senha e rede compartilhada. Em [Issues](https://github.com/huntspiree/ICS2-Multiplayer/issues/new/choose) informe versão, papéis, rede, dia, passos e resultado de cada jogador. Antes de reiniciar, guarde `BepInEx/LogOutput.log` de ambos e o relatório F8 `BepInEx/ICS2Coop_RuntimeDump.txt`. Remova dados pessoais, endereços e senhas.

Mod comunitário não oficial desenvolvido com auxílio de IA (vibe coding). Exige o jogo base e não inclui seus arquivos.
