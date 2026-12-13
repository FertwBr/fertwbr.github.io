# Pixel Pulse — Ajuda e Perguntas Frequentes {: data-toc-key="top" }

Bem-vindo ao guia oficial de Ajuda e Perguntas Frequentes do **Pixel Pulse**! Quer você esteja medindo decibéis em tempo real, acompanhando a exposição acústica de 24 horas ou monitorando o seu limite auditivo no seu telefone Android e no seu smartwatch **Wear OS**, este guia abrange todos os recursos, formatos de backup e etapas de solução de problemas.

## Primeiros Passos {: data-toc-key="getting-started" }

### 1. Como Entender a Tela Principal do Medidor {: data-toc-key="main-screen" }

- **Indicador Expressivo de Decibéis:** Impulsionado pelo **Acoustic Engine v2.1** (`AudioRecord` + FFT personalizado com compensação de janela de Hann), o indicador altera dinamicamente a cor e o peso tipográfico em 7 zonas de intensidade (**Fraco**, **Silencioso**, **Normal**, **Alto**, **Muito Alto**, **Prejudicial**, **Doloroso**).
- **Estatísticas da Sessão ao Vivo:** Exibe leituras em tempo real de **MÍN**, **MÉD** e **MÁX** em decibéis ao lado de uma forma de onda com rolagem ao vivo e de um cronômetro de tempo decorrido.
- **Controles de Estado da Gravação:** Utiliza uma máquina de estados limpa (**Iniciar**, **Pausar / Retomar**, **Parar**, **Reiniciar**) que libera imediatamente o microfone sempre que a gravação é pausada para economizar bateria.
- **Gravação Verdadeira em Segundo Plano:** Ative a **Gravação em Segundo Plano** em **Configurações > Medidor** (ou **Notificações**) para continuar a gravar mesmo quando você minimizar o aplicativo. Uma notificação fixa ao vivo colorida conforme os dB permite que você **Salve** ou **Pare** diretamente pela central de notificações (com layouts expandidos nativos em dispositivos Samsung). Você também pode ativar a **Gravação Automática ao Iniciar** para começar a medir no instante em que o aplicativo abrir.
- **Barra de Ações e Visualizadores Personalizáveis:** Usuários gratuitos podem alternar entre os fundos **Legacy** e **Fluid Wave**, enquanto o **Pixel Pulse+** desbloqueia a física **Dynamic Wave**, **9+ temas de cores**, **Preto Puro AMOLED** e o **Editor da Barra de Ferramentas do Medidor** com arrastar e soltar.

### 2. Como Funciona a Calibração do Microfone? {: data-toc-key="calibration" }

Todo microfone de smartphone e smartwatch apresenta pequenas diferenças de sensibilidade de hardware e de ganho automático. A ferramenta gratuita de **Calibração** permite que você alinhe o Pixel Pulse com um medidor de nível sonoro de referência:

- **Ampla Faixa de ±50 dB:** Ajuste o deslocamento com suavidade pelo controle deslizante ou faça ajustes finos em incrementos exatos de **1,0 dB** com os botões **`-`** e **`+`**.
- **Proteção contra Deslocamento Extremo:** Se você aplicar um deslocamento de **±25 dB ou mais**, o Pixel Pulse exibirá um banner adaptativo de aviso para lembrar que deslocamentos extremos podem cortar ou distorcer as leituras máximas.
- **Observação sobre o Engine v2.1:** Se você calibrou o Pixel Pulse antes da versão **1.25.0**, recomenda-se uma recalibração rápida devido à nova base física do Acoustic Engine v2.1.

## Histórico de Sessões, Exportações e Lixeira {: data-toc-key="session-history" }

### 1. Como Salvar, Filtrar e Reproduzir Sessões? {: data-toc-key="manage-sessions" }

- **Salvamento e Reprodução:** Pause ou pare uma gravação e toque em **Salvar** (ou toque em **Salvar** diretamente na notificação de gravação em segundo plano). Abra qualquer sessão para inspecionar a sua forma de onda interativa — projetada com subamostragem de preservação de picos para rolagem fluida a 60 fps mesmo em gravações de várias horas — e reproduza-a com **Velocidade Automática** (ajusta automaticamente a reprodução para cerca de 15 segundos) ou com velocidades manuais.
- **Busca, Filtros Múltiplos e Metadados:** Pesquise gravações por nome, ordene por data ou título e combine filtros (**Origem do Telefone**, **Origem do Relógio**, **Monitoramento ao Vivo**, **Favoritos**) no painel de filtros. Toque em **Metadados** em qualquer sessão para inspecionar o dispositivo de gravação, o deslocamento de calibração, a ponderação de frequência e a velocidade de atualização utilizadas.
- **Seleção em Massa:** Pressione e segure qualquer sessão para selecionar várias gravações, favoritar ou excluir (com **Selecionar Tudo** abrangendo todo o seu banco de dados filtrado).

### 2. Como Exportar os Meus Dados? {: data-toc-key="exporting" }

Abra qualquer sessão salva e toque em **Exportar**:

- **Copiar como Texto Simples (Gratuito):** Copia para a área de transferência um resumo textual limpo com a duração e as estatísticas Mín/Méd/Máx.
- **Exportações de Imagem Compartilháveis `[Plus+]`:** Gera resumos visuais em alta resolução (**Imagem com Estatísticas** ou **Apenas Gráfico**) com uma janela de pré-visualização instantânea para salvar na galeria ou compartilhar diretamente.
- **Exportar como CSV `[Plus+]`:** Exporta o histórico completo de decibéis com carimbo de data e hora para uma planilha `.csv` destinada ao Excel, Google Sheets ou análise acadêmica ou de engenharia.

### 3. Lixeira e Excluir por Período {: data-toc-key="recycle-bin" }

O Pixel Pulse utiliza **exclusão reversível** tanto no telefone quanto no Wear OS para que exclusões acidentais sempre possam ser recuperadas:

- **Lixeira:** Sessões e registros de exposição excluídos vão para **Configurações > Gerenciamento de Dados > Lixeira** (separados nas abas **Sessões** e **Exposição** com rolagem infinita baseada em SQL). Restaure itens individualmente ou em massa, ou apague-os de forma permanente a qualquer momento.
- **Retenção de Exclusão Automática:** Configure a limpeza automática da lixeira (**7, 14, 30, 45 dias** ou **Nunca**) nas configurações da Lixeira — com sincronização automática entre o telefone e o relógio.
- **Excluir por Período:** Aplique exclusão reversível cirúrgica aos registros de exposição de um **Único Dia** (incluindo intervalos específicos de horas) ou de um **Intervalo de Datas** personalizado. O Pixel Pulse exibe uma prévia da contagem estimada de registros e do impacto no armazenamento antes de exigir a confirmação por **deslizar para confirmar**.

## Companheiro Wear OS {: data-toc-key="wear-os" }

O aplicativo **Pixel Pulse** para Wear OS oferece uma experiência independente no smartwatch, funciona diretamente no seu pulso e sincroniza-se sem interrupções com o seu telefone.

### 1. Gravação Independente e Medidor {: data-toc-key="wear-recording" }

Grave sessões manuais ou execute o monitoramento contínuo de 24 horas em segundo plano diretamente no relógio, mesmo quando o telefone estiver fora de alcance. Escolha entre os fundos circulares OLED **Legacy**, **Fluid Wave** e **Dynamic Wave** `[Plus+]`.

### 2. Sincronização V2 Sem Lacunas {: data-toc-key="wear-sync" }

Quando o relógio se reconecta ao telefone, o Pixel Pulse executa um **Handshake de Inventário V2** sobre a **Camada de Dados Wearable do Android (`ChannelClient`)** para comparar os carimbos de data e hora do banco de dados e transmitir apenas as sessões ausentes ou os deltas de exposição — o que elimina duplicatas e mantém ambos os dispositivos alinhados. Você também pode acionar uma **Ressincronização Completa dos Dados** nas Configurações a qualquer momento.

### 3. Noções Básicas de Navegação {: data-toc-key="wear-nav" }

Deslize na horizontal pelo aplicativo do relógio para alternar entre **Medidor Principal**, **Histórico de Sessões**, **Painel de Exposição** `[Plus+]` e **Configurações**. Deslize para cima a partir do medidor para abrir a **Tela de Informações** (chips rápidos de status, deslocamento de calibração e alternadores inteligentes).

### 4. Como Usar o Medidor Principal no Wear OS {: data-toc-key="wear-meter" }

- **Controles com Transição de Forma:** Toque em **Iniciar**, **Pausar / Retomar** ou **Parar** com botões expressivos de transição de forma e um indicador animado de cronômetro pausado.
- **Modo Imersivo:** Durante a gravação, toque no centro da tela para ocultar os controles e ampliar a leitura ao vivo de decibéis e as estatísticas Mín/Méd/Máx.

### 5. Análises de Exposição, Blocos, Complicações e Widgets Glance do Wear OS 7+ {: data-toc-key="wear-history" }

- **Exposição e Histórico no Pulso:** Navegue pelas sessões salvas (com reprodução no relógio, renomeação, favorito, exclusão e sincronização manual), inspecione as **Telas Completas de Detalhes de Saúde Acústica** (Qualidade do Sono, Fadiga Acústica, Padrões de Hábito, Tendências de 90 Dias) e gerencie a **Lixeira no Pulso** e a opção **Excluir por Período** diretamente no relógio.
- **Widgets Glance do Wear OS 7+:** No Wear OS 7+, fixe widgets modernos Material 3 Glance para **dB Atuais**, **Últimas 24 h** e **Orçamento Semanal de Ruído**.
- **Blocos e Complicações ao Vivo:** Adicione os Blocos **dB Atuais** (com acionamento instantâneo de **Verificação Rápida**), **Últimas 24 h** e **Orçamento de Ruído**, além das Complicações de mostrador de relógio **Nível de dB** e **Orçamento de Ruído**.
- **Inteligência Fora do Pulso e Assunção Emergencial do Microfone:** Utiliza o sensor de baixa latência de detecção fora do pulso do relógio para entrar automaticamente no **Modo de Espera** quando você remove o relógio, e pode assumir o monitoramento contínuo sem falhas se o microfone do telefone for bloqueado por uma chamada.

### 6. Pixel Pulse+ e Configurações no Wear OS {: data-toc-key="wear-settings" }

A sua compra avulsa do **Pixel Pulse+** no telefone desbloqueia automaticamente o Wear OS sem custo adicional por meio de um JWT offline assinado criptograficamente. Abra **Configurações > Experiência do Usuário** no relógio para virar o **Cartão de Licença 3D**, acionar manualmente uma sincronização do Plus ou restaurar um backup local de 30 dias das configurações do Plus diretamente no pulso.

## Pixel Pulse+: Saúde Acústica, Monitoramento e Alertas {: data-toc-key="plus-features" }

A aba **Exposição** transforma o Pixel Pulse em um assistente proativo de saúde auditiva alinhado à **OMS** e à **ITU-T H.870** no telefone e no Wear OS.

### 1. Motor de Saúde Acústica e Análise de Exposição {: data-toc-key="exposure-analysis" }

Todas as médias utilizam **média acústica logarítmica** verdadeira e **Médias Ponderadas pelo Tempo (TWA)** ponderadas pelo intervalo de monitoramento, exigindo no mínimo **70% de confiança diária nos dados** antes de emitir alertas de recuperação ou fadiga para que períodos pausados nunca gerem alarmes falsos.

- **Orçamento Semanal de Ruído (OMS e ITU-T H.870):** Acompanha a sua dose sonora semanal cumulativa em relação ao padrão de escuta segura **ITU-T H.870** (80 dB por 40 horas/semana) com um analisador de esgotamento de dose de 48 horas e um gráfico de histórico de orçamento de 4 semanas.
- **Telas Interativas de Detalhes (Histórico de 90 Dias):** Toque em qualquer cartão do painel para abrir gráficos completos exploráveis por toque com sinais táteis:
    - **Análise Diária, Semanal e Mensal:** Linha do tempo horária de 24 h, médias de 7 dias, **Picos Semanais** e progresso de 4 semanas.
    - **Qualidade do Sono:** Avalia o ruído do quarto em relação à **meta de 30 dB da OMS**, acompanhando níveis médios, picos e **Interrupções Súbitas por Ruído**.
    - **Recuperação Auditiva (Fadiga Acústica):** Acompanha a sua **"Bateria Auditiva"** e as horas silenciosas de recuperação em um gráfico de Bézier de 7 dias.
    - **Padrões de Hábito:** Visualiza um **Mapa de Calor Diário** selecionável por toque (Manhã, Tarde, Noite), a divisão entre **Dias Úteis e Fim de Semana** e uma **Pontuação de Consistência** de 0 a 100.
    - **Distribuição de Ruído e Calendário de Tendência de 90 Dias:** Gráfico de rosca com o tempo gasto em cada zona de ruído e uma grade interativa de calendário de 90 dias.
- **Rotinas Diárias Personalizadas:** Configure os seus horários exatos de **Janela de Sono**, **Janela de Trabalho/Estudo** e **Dias de Trabalho** (sincronizados entre o telefone e o relógio) para desbloquear insights de **Estresse no Local de Trabalho** e **Ruído Pré-Sono**.

### 2. Modos de Monitoramento, Intervalos e Sessões ao Vivo {: data-toc-key="monitoring-modes" }

- **Modos de Monitoramento Multidispositivo:** Escolha entre **Automático** (delega de forma inteligente o monitoramento entre o telefone e o relógio com detecção fora do pulso e fallback de 5 minutos para dados antigos), **Apenas Telefone**, **Apenas Relógio** ou **Ambos**.
- **Intervalos Personalizados de Monitoramento (5–60 min):** Ajuste a frequência com que o monitoramento em segundo plano coleta amostras do ambiente (padrão de 15 minutos) para equilibrar precisão e autonomia de bateria.
- **Sessões ao Vivo:** Monitore continuamente eventos específicos (shows, voos, turnos de trabalho) com taxas de atualização selecionáveis (**Tempo real 1 s**, **Responsivo 15 s** ou **Equilibrado 1 min**), notificações ao vivo coloridas dinamicamente conforme os dB (com suporte ao **Now Bar** da Samsung) e um gráfico de resumo pós-sessão.

### 3. Alertas Proativos de Ruído e Alertas Inteligentes de Saúde com Expiração Automática {: data-toc-key="noise-alerts" }

- **Alertas Proativos de Ruído:** Defina um **Limite de Ruído** (dB) e uma **Duração do Alerta** personalizados (limitados dinamicamente ao intervalo de monitoramento para evitar configurações impossíveis). Todos os alertas disparados são registrados com o contexto completo.
- **Alertas Inteligentes de Saúde (Baseados em Rotina):** Tarefas em segundo plano (`RoutineInsightWorker`) avaliam as suas rotinas diárias e enviam avisos contextuais com períodos de espera rigorosos por categoria e links diretos para o gráfico de detalhes correspondente.
- **Notificações com Expiração Automática:** Para manter a central de notificações organizada, os alertas se dispensam automaticamente quando deixam de ser oportunos — após **1 hora** para alertas de exposição ambiental, **2 horas** para alertas de perigo, **8 horas** para insights da rotina diária e **16 horas** para resumos de tendências de longo prazo.

### 4. Controles Avançados `[Plus+]` e Backup Local de 30 Dias das Configurações do Plus {: data-toc-key="advanced-settings" }

- **Ponderação de Frequência (`dBC` / `dBZ`):** Alterne da opção gratuita **dBA** (audição humana) para **dBC** (ruído de baixa frequência ou com predominância de graves) ou **dBZ** (resposta plana, sem ponderação).
- **Velocidade de Atualização Ajustável:** Desbloqueie as taxas de atualização **Lenta** e **Rápida** do medidor ao lado da taxa padrão **Normal**.
- **Resposta Tátil Ambiente e Intensidade Personalizada:** Sinta a intensidade sonora em tempo real por meio de vibração contínua e personalize a força tátil (**Leve**, **Média**, **Forte**).
- **Personalização Profunda:** Desbloqueie o **Editor da Barra de Ferramentas do Medidor**, **9+ Temas de Cores**, **Preto Puro AMOLED** e o visualizador **Dynamic Wave**.
- **Backup Local de 30 Dias das Configurações:** Se o acesso ao Plus for interrompido (como após um reembolso ou alteração de pagamento), o Pixel Pulse salva automaticamente um **backup estritamente local** das suas preferências do Plus no dispositivo. Ao recuperar o acesso ao Plus enquanto o aplicativo permanecer instalado, você terá **30 dias** para restaurar ou descartar essas configurações por meio do banner de Configurações ou da janela de restauração (tanto no telefone quanto no Wear OS).

## Backups Manuais e Automatizados (`.ppbk` V1 vs. V2) {: data-toc-key="manual-backup" }

O Pixel Pulse inclui um sistema de backup criptografado que prioriza a privacidade com o formato **`.ppbk` (Pixel Pulse Backup)** para que você possa arquivar o seu histórico ou migrar sem dificuldades para um novo dispositivo.

### 1. O Que Há Dentro de um Arquivo `.ppbk`? {: data-toc-key="ppbk-format" }

Ao contrário das exportações em texto simples ou CSV, um arquivo `.ppbk` preserva o seu registro acústico completo:

- **Sessões Gravadas:** Todas as sessões salvas, carimbos de data e hora, estatísticas, favoritos e formas de onda.
- **Histórico de Exposição e Alertas:** Registros de exposição de longo prazo em segundo plano e registros de alertas disparados.
- **Metadados:** Dispositivo de origem (telefone ou relógio), versão do esquema e cabeçalhos de integridade.

### 2. Versão 1 de Backup (Legado) vs. Versão 2 (Atual) e Migração {: data-toc-key="backup-v1-v2" }

O Pixel Pulse evoluiu o seu mecanismo `.ppbk` para suportar históricos de vários anos de forma confiável e sem limites de memória:

- **Formato de Backup V1 (Legado — v1.18.0 a v1.22.3):** Criptografado com **AES-256-GCM** e carregava dados na memória para históricos menores de sessões.
- **Formato de Backup V2 (Atual — v1.22.4+):** Reconstruído em torno de uma arquitetura de **JSON em fluxo contínuo** protegida por **criptografia nativa em C++ AES-256-CBC** (`c++_static`). A V2 é executada dentro de tarefas em segundo plano seguras em relação à memória, com progresso ao vivo na Barra Superior e estimativas de tempo restante, inclui o histórico de alertas de exposição, processa anos de dados sem falhas por falta de memória e gera um resumo detalhado de conclusão (intervalo de datas, tamanho do arquivo, duração, duplicatas ignoradas e itens corrompidos ignorados).
- **Migração Automática e Compatibilidade com Versões Anteriores:** Você **não** precisa converter backups antigos manualmente. Quando você seleciona um arquivo legado **V1 `.ppbk`** durante a Restauração (ou durante a configuração inicial), o Pixel Pulse detecta automaticamente o cabeçalho, descriptografa o arquivo e migra todas as sessões e entradas de exposição de forma limpa para o esquema atual do banco de dados — com aplicação automática de desduplicação por carimbo de data e hora exclusivo e sinalizadores de exclusão reversível. Todos os novos backups manuais e agendados são sempre gravados no formato moderno **V2**.

### 3. Restauração Inteligente (Mesclagem Não Destrutiva) {: data-toc-key="smart-restore" }

A restauração de um arquivo `.ppbk` **nunca sobrescreve nem exclui** os dados existentes no seu dispositivo:

- **Detecção de Duplicatas:** Verifica carimbos de data e hora exclusivos nas sessões e entradas de exposição para que os registros já presentes sejam ignorados com segurança.
- **Mesclagem entre Dispositivos:** Combina com segurança backups de vários telefones ou relógios em uma única linha do tempo unificada sem criar duplicatas.

### 4. Segurança, Criptografia e Agendamentos Automatizados {: data-toc-key="backup-security" }

- **Criptografia Nativa em C++:** Os arquivos `.ppbk` não podem ser lidos em um editor de texto e incluem cabeçalhos mágicos e verificações de integridade antes da descriptografia.
- **Backups Locais Automatizados:** Agende backups automáticos **Diários**, **Semanais** ou **Mensais** em **Configurações > Backup e Sincronização**. Os backups automatizados são armazenados localmente em uma pasta compatível com o Backup / Drive do Google integrado ao Android, sob a sua própria conta Google — nunca nos servidores de **fertwbr**.

### 5. Como Fazer Backup ou Restaurar {: data-toc-key="using-backup" }

- **Backup Manual:** Acesse **Configurações > Backup e Sincronização > Fazer Backup Agora** (executa em segundo plano com progresso na Barra Superior) e salve o arquivo `.ppbk` no dispositivo, no cartão SD ou no Google Drive.
- **Restaurar a Qualquer Momento:** Acesse **Configurações > Backup e Sincronização > Restaurar**, toque diretamente em qualquer arquivo `.ppbk` no seu gerenciador de arquivos ou aplicativo de e-mail, ou utilize a etapa dedicada de **Restaurar Backup** integrada ao fluxo de configuração inicial em um novo telefone.

## Privacidade e Tratamento de Dados {: data-toc-key="data-privacy" }

O Pixel Pulse é **100% livre de anúncios** e foi desenvolvido para manter a sua vida acústica privada:

### 1. Medição em Tempo Real e Sessões Salvas {: data-toc-key="privacy-sessions" }

- **Zero Gravação de Áudio:** Os buffers brutos do microfone são convertidos em valores de decibéis na memória em tempo real e descartados imediatamente. **Nenhuma voz ou áudio é gravado ou armazenado.**
- **Banco de Dados 100% Local:** Sessões salvas, registros de exposição, rotinas e itens da Lixeira permanecem estritamente dentro do banco de dados privado Room do seu dispositivo.

### 2. Monitoramento em Segundo Plano e Painel de Privacidade {: data-toc-key="privacy-exposure" }

Quando ativado, o monitoramento em segundo plano coleta periodicamente amostras do som ambiente por alguns segundos no intervalo escolhido (5–60 min) e armazena apenas um **carimbo de data e hora** e um **valor de decibéis**. Você pode verificar a atividade do microfone a qualquer momento no **Painel de Privacidade** do Android.

### 3. Esclarecimento sobre Sincronização no Wear OS e Serviços em Nuvem {: data-toc-key="sync-data-privacy" }

- **Dados Acústicos (Apenas de Dispositivo para Dispositivo):** Sessões, histórico de exposição e rotinas sincronizam-se estritamente entre o relógio e o telefone por meio da **API da Camada de Dados Wearable do Android** — eles **nunca** são enviados para os servidores de **fertwbr**.
- **Backend Mínimo Apenas para Segurança e Suporte:** O Pixel Pulse utiliza **Firebase Cloud Functions**, **Anonymous Auth**, **Cloud Firestore** (que armazena apenas um sinalizador anônimo de licença vinculado a um UID aleatório), **Play Integrity / App Check** e **Resend** exclusivamente para verificação de compra, proteção contra adulteração e feedback voluntário do usuário.

## Recursos Experimentais {: data-toc-key="experimental-features" }

Usuários avançados e testadores podem desbloquear os **Recursos Experimentais** ao abrir **Configurações > Sobre e Ajuda** e **tocar e manter pressionada a versão do aplicativo**. Isso revela alternadores de interface e recursos em estágio inicial, além de ferramentas de diagnóstico, antes que eles passem para versões padrão. Você pode desativar os Recursos Experimentais a qualquer momento sem afetar os seus dados salvos.

## Solução de Problemas e Perguntas Frequentes {: data-toc-key="troubleshooting" }

### Por Que Aparece "Microfone em Uso por Outro Aplicativo"? {: data-toc-key="mic-blocked" }

O Android permite que apenas um aplicativo capture o microfone por vez (por exemplo, durante chamadas telefônicas, mensagens de voz do WhatsApp ou gravação de vídeo):

- **Gravação Manual:** O Pixel Pulse exibe um estado claro de bloqueio (em vez de leituras zeradas contínuas) e pausa com segurança a sua sessão sem perda de dados.
- **Monitoramento Contínuo e ao Vivo (Retomada Automática e Assunção pelo Relógio):** O Pixel Pulse monitora passivamente o encerramento do aplicativo concorrente, verifica a disponibilidade com intervalo progressivo limitado (15 s, 30 s, 60 s) e **retoma automaticamente** no momento em que o microfone fica livre. No modo multidispositivo **Automático**, o seu relógio **Wear OS** pareado pode até interceptar o bloqueio e assumir o monitoramento até que o microfone do telefone volte a ficar disponível.

### O Monitoramento em Segundo Plano Para Após a Reinicialização ou é Encerrado. {: data-toc-key="background-stop" }

- **Desative a Otimização de Bateria:** Defina o Pixel Pulse como **Sem restrições** nas Configurações de Bateria do Android (o aplicativo exibe um banner se a otimização de bateria estiver ativa).
- **Reinicialização e Monitoramento de Integridade:** Após a reinicialização do dispositivo ou a atualização do aplicativo, o Pixel Pulse exibe imediatamente uma notificação de toque único para retomar o monitoramento e executa verificações de integridade a cada 30 minutos para recuperar automaticamente serviços interrompidos.

### As Minhas Leituras Parecem Imprecisas. {: data-toc-key="readings-inaccurate" }

Aponte o microfone principal do dispositivo na direção da fonte sonora, mantenha-o descoberto por capas espessas ou dedos e utilize a **Calibração do Microfone** (até ±50 dB) em comparação com um medidor de referência. Se você não recalibrou o aplicativo desde a versão **1.25.0**, execute uma calibração rápida para adequá-lo ao Acoustic Engine v2.1.

### Erros de Verificação do Aplicativo e Segurança (`CLOCK_SKEW` / Versão Não Oficial) {: data-toc-key="verification-errors" }

- **"Data e Hora Incorretas" (`CLOCK_SKEW`):** Certificados HTTPS seguros e a verificação do Firebase exigem um relógio preciso. Toque em **Configurações de Data e Hora** na tela de erro (ou abra **Configurações > Sistema > Data e hora** no Android/Wear), ative **Data e hora automáticas** e **Fuso horário automático** e, em seguida, abra o Pixel Pulse novamente.
- **"Versão Não Oficial Detectada" / Falha na Verificação:** Certifique-se de que o Pixel Pulse foi instalado diretamente da **Google Play Store** oficial, de que o Google Play Services está atualizado e de que a data e a hora automáticas estão ativadas. Usuários legítimos offline **nunca** ficam bloqueados — as licenças verificadas do Pixel Pulse+ permanecem desbloqueadas offline por meio de tokens JWT RS256 assinados.

### Como Restaurar o Pixel Pulse+ e a Sincronização do Plus no Wear OS {: data-toc-key="restore-plus" }

- **No Telefone:** Abra **Configurações > Pixel Pulse+** e toque em **Restaurar Compras** enquanto estiver conectado à conta Google utilizada na compra. A janela de restauração exibe diagnósticos específicos caso ocorra um erro de rede ou de verificação.
- **No Wear OS:** Certifique-se de que o relógio esteja conectado ao telefone via Bluetooth ou Wi-Fi, abra o Pixel Pulse no telefone, abra **Configurações > Experiência do Usuário** no relógio e toque no **Sync EdgeButton**.

## Suporte e Feedback {: data-toc-key="support" }

- **Feedback no Aplicativo (Recomendado):** Abra **Configurações > Sobre e Ajuda > Enviar Feedback**. Oferece salvamento automático de rascunho, categorias expandidas (Bug, Falha, Desempenho, Widgets e Wearables, Reembolso, Solicitação de Recurso), até **7 MB** em capturas de tela ou anexos e logs operacionais de diagnóstico anexados automaticamente (limitados a 512 KB). Se a verificação bloquear o formulário na nuvem, um botão alternativo de e-mail aparecerá automaticamente.
- **Portal na Web e Feedback:** [https://apps.fertwbr.com](https://apps.fertwbr.com)
- **E-mail de Suporte:** [support@fertwbr.com](mailto:support@fertwbr.com)

## Aspectos Legais e Privacidade {: data-toc-key="privacy" }

Consulte as nossas políticas legais completas a qualquer momento:

- **Política de Privacidade:** [https://apps.fertwbr.com/pixelpulse/privacy](https://apps.fertwbr.com/pixelpulse/privacy)
- **Termos de Uso:** [https://apps.fertwbr.com/pixelpulse/terms](https://apps.fertwbr.com/pixelpulse/terms)

Agradecemos por escolher o **Pixel Pulse**!