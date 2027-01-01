<p align="center">
  <img src="../.github/assets/cafe.webp" width="100%" alt="ICS2 Multiplayer — Internet Cafe Simulator 2">
</p>

<p align="center">
  <a href="../README.md">English</a> · <a href="README.ru.md">Русский</a> · <a href="README.tr.md">Türkçe</a> · <a href="README.de.md">Deutsch</a> · <a href="README.es.md">Español</a> · <strong>Português (BR)</strong> · <a href="README.zh-CN.md">简体中文</a>
</p>

<p align="center">
  Administrem uma lan house em dupla no <strong>Internet Cafe Simulator 2</strong> com um caixa compartilhado.<br>
  <a href="https://github.com/huntspiree/ICS2-Multiplayer/releases/tag/v1.1"><strong>1.1 Preview</strong></a> · Windows / Steam · <a href="https://github.com/BepInEx/BepInEx/releases/tag/v5.4.23.6">BepInEx 5</a>
</p>

<p align="center">
  <a href="https://github.com/huntspiree/ICS2-Multiplayer/releases/download/v1.1/ICS2_Multiplayer_1.1.zip"><img width="31%" src="../.github/assets/download-pt-BR.svg" alt="Baixar ICS2_Multiplayer_1.1.zip"></a>
  <a href="#como-instalar-e-jogar"><img width="31%" src="../.github/assets/play-pt-BR.svg" alt="Como jogar"></a>
  <a href="../BOOSTY.md"><img width="31%" src="../.github/assets/boosty.svg" alt="Boosty"></a>
</p>

<p align="center">
  <a href="#funcionalidades">Funcionalidades</a> · <a href="#controles">Controles</a> · <a href="#saves">Saves</a> · <a href="https://github.com/huntspiree/ICS2-Multiplayer/issues/new?template=bug_report.md">Relatar bug</a> · <a href="RELEASE_1.1.md">Notas da 1.1</a>
</p>

> [!IMPORTANT]
> Faça backup dos saves e use um espaço vazio.

Projeto gratuito e não oficial da comunidade para duas pessoas. Cada jogador precisa da própria licença de Internet Cafe Simulator 2 no Steam, do Steam online e da mesma versão **1.1.0.4**. O menu está em russo.

## Como instalar e jogar

1. Nos dois PCs, abra o jogo pelo Steam e feche-o. Extraia o [BepInEx 5.4.23.6 para Windows x64](https://github.com/BepInEx/BepInEx/releases/tag/v5.4.23.6) em `windows_content`, ao lado do executável. Inicie o jogo até o menu e saia.
2. Mova as cópias antigas do mod para fora da pasta de plugins. Mescle a pasta `BepInEx` do ZIP com a do jogo. Mantenha uma única cópia de `BepInEx/plugins/ICS2Coop/ICS2Coop.dll`.
3. Selecione **Сетевая игра → Steam / 2**. O anfitrião escolhe **Создать комнату**, um espaço vazio e uma senha. **Друзья** restringe o acesso aos amigos do Steam por padrão. Abra com **Открыть комнату** e copie o código em **Esc → Сетевая игра → Копировать код комнаты**. Envie os dados em particular.
4. O convidado escolhe **Подключиться**, digita o código e a senha e clica em **Войти в кафе хоста**. Para aparecer na lista, o anfitrião escolhe **Публичная** e um nome sem a senha antes de abrir a sala. O convidado usa **Список комнат Steam → Обновить**, digita a senha e clica em **Войти**.
5. Para UDP / Porthole, ambos mudam de modo manualmente e usam o IPv4 do anfitrião na mesma rede confiável e a porta UDP 27880. O tráfego UDP não é criptografado. F8 também abre o painel.

## Funcionalidades

1.1 inclui lógica de rede para as mecânicas a seguir. Algumas ações são executadas apenas pelo anfitrião; nem todos os cenários foram testados.

### Sala e jogadores
- **UDP** · Conexão direta, porta configurável, senha opcional, verificação do protocolo, indicadores de conexão/ping/jogadores, aviso de perda de conexão e uma tentativa automática após timeout.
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

Dois jogadores confirmaram o acesso por código na LAB3. Na 1.1, testamos localmente filtros, lógica de menu, UDP e compras simuladas. A lista, a cobrança por item e a posição do esfregão e do termômetro nas mãos ainda precisam de testes em dois PCs. Convites do Steam podem falhar. O anfitrião pode perder o controle após dormir e reconectar.

[Relatar um erro](https://github.com/huntspiree/ICS2-Multiplayer/issues/new?template=bug_report.md) · [GitHub Releases](https://github.com/huntspiree/ICS2-Multiplayer/releases)

## Desenvolvedores

[@huntspiree](https://github.com/huntspiree) · [@furikDev](https://github.com/furikDev) · [Boosty](../BOOSTY.md)

[v1.1](https://github.com/huntspiree/ICS2-Multiplayer/releases/tag/v1.1) · [1.1 Preview](RELEASE_1.1.md) · [v1.0](https://github.com/huntspiree/ICS2-Multiplayer/releases/tag/v1.0)
