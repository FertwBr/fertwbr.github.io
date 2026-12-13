# Pixel Compass — Ajuda e Perguntas Frequentes

Bem-vindo ao guia oficial de Ajuda e Perguntas Frequentes do **Pixel Compass**! Quer você esteja utilizando o Pixel Compass em um telefone Android, tablet, dobrável ou smartwatch **Wear OS**, este guia abrange todos os recursos, ferramentas de sensores, opções de personalização e etapas de solução de problemas para que você tenha a experiência mais precisa e confiável possível.

## Primeiros Passos {: data-toc-key="getting_started" }

### 1. Quais permissões o Pixel Compass precisa e por quê?

O Pixel Compass utiliza a **Localização Precisa** para os seus recursos ambientais e geográficos principais:

- **Norte Verdadeiro e Declinação Magnética:** Calcula a declinação magnética local por meio do `GeomagneticField` do Android para que a sua bússola aponte para o Norte Verdadeiro geográfico em vez do Norte Magnético.
- **Azimutes Celestes, da Qibla e de Pontos de Passagem:** Calcula em tempo real e localmente no seu dispositivo as direções do Sol, da Lua, da Qibla e de pontos de passagem GPS.
- **Clima, Nome do Local e Altitude:** Obtém condições climáticas hiperlocais, previsões, nomes de locais por geocodificação reversa e linhas de base topográficas de altitude.
- **Widgets em Segundo Plano e Alertas Inteligentes (Localização em Segundo Plano Opcional):** Permite que os Widgets da Tela Inicial, os Blocos e Complicações do Wear OS e os Alertas Inteligentes de Clima permaneçam atualizados quando o aplicativo estiver fechado.

Para os **Insights do Sistema At a Glance** e utilitários opcionais, o aplicativo pode solicitar:

- **Notificações (Opcional):** Exibe o status do sensor em primeiro plano e os Alertas Inteligentes de Clima.
- **Acesso a Notificações (Opcional):** Lê contagens regressivas ao vivo de **Cronômetros** em execução e **Alarmes** próximos (dentro de 1 hora) nos aplicativos nativos de relógio do Google, Samsung, OnePlus, Oppo, Huawei, Vivo e outros fabricantes.
- **Calendário (Opcional):** Exibe o seu próximo evento de calendário nas próximas 24 horas no widget At a Glance.
- **Conexão Bluetooth (Opcional):** Detecta fones de ouvido, fones intra-auriculares e caixas de som conectados para exibir nomes de dispositivos e níveis de bateria.
- **Câmera / Lanterna (Opcional):** Detecta se a lanterna ficou acesa (no widget At a Glance) e aciona pulsos opcionais de LED no modo de nivelamento **Flip-to-Align**. O Pixel Compass **nunca** captura fotos nem vídeos.

> **Privacidade em Primeiro Lugar:** Fluxos de sensores, eventos de calendário, cronômetros, alarmes e estados de Bluetooth são processados **100% localmente no seu dispositivo** e nunca são enviados ou rastreados. O Pixel Compass é **100% livre de anúncios** em todos os planos.

### 2. Como Entender a Tela Principal da Bússola

- **Rosa dos Ventos de 16 Pontos:** Exibe direções detalhadas (como `NNE`, `SSW`, `WSW`) ao lado do seu rumo ao vivo em **Graus (360°)** ou **Mils da OTAN (6400)**, com **compensação automática de inclinação** ao segurar o telefone na vertical (inclinação acima de 45°).
- **Arcos Circulares de Dados:** Quatro arcos personalizáveis nos cantos ao redor do mostrador que podem exibir **Altitude**, **Inclinação**, **Latitude**, **Longitude**, **Velocidade** (usando fusão de sensores Acelerômetro + GPS), **Pressão Atmosférica**, **Hora** ou permanecer **Vazios**.
- **Bússola Interativa e Toque Longo:** Toque na bússola para abrir o **Painel de Detalhes da Bússola** (precisão do sensor, alternância do Norte Verdadeiro, calibração) ou **mantenha a bússola pressionada** para alternar o Norte Verdadeiro instantaneamente.
- **Indicador Inteligente de Status e Painel de Status:** Toque no indicador de status na barra superior (por exemplo, *Calibração Necessária*, *Norte Verdadeiro*, *Baixo Consumo*, *Status de Altitude*) para expandir um **Painel de Status** interativo com explicações e controles de um toque.
- **Cartões Dinâmicos de Informações e Paginador Contextual:** Uma grade personalizável abaixo da bússola que exibe localização ao vivo, métricas climáticas, pressão, hora e insights inteligentes com rotação automática. Toque em qualquer cartão para abrir o painel de detalhes interativo correspondente.
- **Barra de Ação Flutuante Personalizada (FAB):** Arraste e solte as suas ações rápidas favoritas — Norte Verdadeiro, Calibração, Alternância de Tema, Manter Tela Ligada, Resposta Tátil Mecânica, Modo de Baixo Consumo — em **Configurações > Personalização**, ou oculte a FAB por completo para uma visualização sem distrações.
- **Modo de Edição Interativo:** Acesse o Modo de Edição pela barra superior para arrastar e soltar Cartões Dinâmicos, tocar em elementos individuais (Bússola, Arcos, Cartões, Ícones de Status) para personalizá-los em tempo real e usar **Desfazer / Refazer / Redefinir** antes de salvar.
- **Dobráveis, Tablets e Telas Personalizadas do Aplicativo:** Oferece suporte a **Trilho de Navegação**, **Modo de Mesa** e **Modo Livro** em dobráveis, além da opção **Espelhar Layouts** em **Configurações > Experiência do Usuário**. Você também pode ocultar ou reativar as abas **Clima** ou **Nível** a qualquer momento em **Configurações > Experiência do Usuário > Telas do Aplicativo**.

## Rastreadores da Bússola, Navegação Celeste e por Pontos de Passagem {: data-toc-key="compass_trackers" }

O Pixel Compass projeta indicadores direcionais ao vivo diretamente na borda da bússola. Configure-os na aba **Rastreadores** do Editor da Bússola ou em **Configurações > Bússola > Rastreadores e Indicadores** (tanto no telefone quanto no Wear OS).

- **Rastreadores do Sol e da Lua (Gratuito):** Projeta o azimute e a elevação solar e lunar em tempo real ao redor do mostrador, com ícones vetoriais dinâmicos que refletem a **Fase da Lua** atual e o estado crepuscular.
- **Direção da Qibla (Gratuito):** Calcula o rumo exato em Grande Círculo em direção a Meca. Ela é **ativada automaticamente por padrão** para usuários em regiões elegíveis (com base no SIM ou na localidade), e **qualquer pessoa em qualquer lugar do mundo pode ativá-la ou desativá-la a qualquer momento** diretamente na aba Rastreadores ou nas Configurações da Bússola — sem exigir nenhum modo especial.
- **Indicador de Direção do Vento (Plus):** Adiciona um biruta ao vivo diretamente na rosa dos ventos para mostrar a direção de onde o vento sopra.
- **Navegação por Pontos de Passagem GPS (Plus):** Insira qualquer **Latitude e Longitude** de destino para projetar no mostrador um rumo ao vivo em Grande Círculo rumo ao destino.
    - **No Telefone:** Utiliza um campo segmentado de entrada de GPS compatível com **DD** (Graus Decimais), **DDM** (Graus e Minutos Decimais) e **DMS** (Graus, Minutos e Segundos), além de um botão de **Área de Transferência Inteligente** que interpreta automaticamente coordenadas coladas.
    - **No Wear OS:** Utiliza **RemoteInput** nativo (teclado ou digitação por voz) com validação instantânea de formato.
    - *Observação:* O rastreamento de pontos de passagem fornece um rumo geográfico em linha reta e não calcula rotas rodoviárias nem obstáculos do terreno.
- **Agrupamento Periférico Inteligente:** Quando vários ícones de rastreadores se sobrepõem entre si ou às letras cardeais (`N`, `E`, `S`, `W`), o Pixel Compass os agrupa e desloca automaticamente ao longo de hastes limpas de repulsão para que cada ícone permaneça legível.
- **Prioridade de Layout da Bússola:** Escolha entre **Equilibrado**, **Enfatizar Dados (Arcos)** ou **Enfatizar Bússola** para dimensionar dinamicamente a rosa dos ventos, os arcos e os ícones periféricos tanto no telefone quanto no Wear OS.

## Tela Dedicada de Clima e Editor de Layout {: data-toc-key="weather" }

A versão 2.0.0 apresenta uma aba dedicada e personalizável de **Clima** tanto no **Telefone** quanto no **Wear OS**, impulsionada por um mecanismo ambiental de múltiplas camadas.

### 1. Blocos Modulares de Clima (15 Tipos)

- **Incluídos na Versão Gratuita:** **Condições Atuais** (com Sensação Térmica e barra de Faixa de Temperatura), **Vento** (velocidade, rajadas, direção, escala Beaufort, minibússola interativa), **Precipitação**, **Índice UV** (com orientação de tempo seguro de exposição solar), **Intensidade Solar**, **Umidade** (com análise de conforto térmico), **Nebulosidade**, **Visibilidade**, **Ponto de Orvalho**, **Hora**, **Pressão Atmosférica** e **Localização** (coordenadas, altitude, hemisfério, estação do ano).
- **Desbloqueados com o Pixel Compass+:**
    - Blocos de **Previsão Horária** (próximas 24 horas) e **Previsão Diária** (perspectiva de 7 a 10 dias).
    - **Bloco do Sol e da Lua** com um **Gráfico de Trajetória do Sol e da Lua** interativo e adaptado ao hemisfério (adapta automaticamente as trajetórias da esquerda para a direita ou da direita para a esquerda para os hemisférios Norte e Sul, com domo noturno de fase lunar e contagem regressiva ao vivo).
    - **Gráficos Interativos de Previsão** dentro dos blocos de clima e dos painéis de detalhes — toque e arraste por qualquer gráfico com sinais táteis para inspecionar os valores exatos de cada hora.
    - **Fundos Animados Imersivos e Expandidos:** Céus dinâmicos com colinas volumétricas, flora sazonal, nuvens, física de inclinação da chuva, acúmulo de neve, neblina, raios, noites estreladas, auroras e Easter Eggs sazonais (como boneco de neve derretendo, barcos com lanternas noturnas, aviões e chuvas de meteoros).
    - **Transparência de Vidro Fosco e Layouts Horizontais Atuais:** Desfoque de vidro fosco em tempo real atrás dos cartões e disposições tipográficas horizontais expandidas.

### 2. Como Personalizar o Seu Layout de Clima

- **No Telefone (Editor de Grade em Alvenaria 2D):** Mantenha qualquer bloco de clima pressionado para entrar no Modo de Edição. Arraste e solte blocos para reordená-los, puxe a alça inferior direita para redimensioná-los em **5 formatos** (**Pequeno**, **Largo**, **Alto**, **Grande**, **Extra Grande**), adicione ou remova blocos, altere os **Estilos de Ícones de Clima** (**Legacy**, **Vibrante**, **Imersivo**) e alterne a transparência dos cartões (**Sólido**, **Vidro Fosco**, **Automático**). Os layouts gratuito e Plus ficam salvos em perfis separados, e dispositivos dobráveis podem espelhar layouts compactos ou expandidos ou personalizá-los de forma independente.
- **No Wear OS (Editor no Relógio):** Mantenha um bloco pressionado ou toque no **Edit EdgeButton** na parte inferior da tela de Clima para arrastar e soltar a ordem dos blocos, adicionar ou remover métricas, desfazer ou refazer, ou redefinir o layout do relógio diretamente no pulso.

## Como Usar a Ferramenta de Nível {: data-toc-key="level" }

A Ferramenta de Nível conecta-se diretamente ao **Sensor de Gravidade** dedicado do dispositivo com filtragem passa-baixas e **shaders líquidos nativos AGSL** (Android 13+) para alinhamento de superfícies a 60 fps sem trepidações.

### 1. Modo Plano vs. Modo Linear

- **Modo Plano (Alvo):** Coloque o dispositivo virado para cima sobre uma superfície para nivelar em dois eixos (Inclinação Longitudinal e Lateral). A bolha fluida estica-se dinamicamente e acomoda-se em uma mira central que muda de forma, cercada por métricas curvas em arco.
- **Modo Linear (Vertical):** Segure o telefone na vertical ou na horizontal contra uma parede, prateleira ou porta-retrato para nivelar ao longo de uma única borda. Se o dispositivo inclinar-se para longe da parede ao longo do eixo Z, a bolha esmaece e diminui para alertar sobre imprecisão de profundidade.

### 2. Controles Avançados de Nível e Flip-to-Align

- **Flip-to-Align (Nivelamento Sensorial Sem Visão — Telefone):** Vire o telefone com a tela para baixo ou meça fora do campo de visão. O Pixel Compass guia você até `0,0°` usando **bipes sonoros com panorama estéreo** (que aceleram conforme você se aproxima do nivelamento e tocam um acorde quando alinhado), **resposta tátil de precisão** e **pulsos opcionais da lanterna LED**. Deslize para revelar o **Controle Deslizante de Volume** flutuante e ajustar ou silenciar o áudio instantaneamente. *(Evite ativar o auxílio da lanterna se você tiver sensibilidade a luzes piscantes.)*
- **Zero Personalizado (Tara):** Toque em **Calibrar** sobre uma superfície de referência levemente inclinada para definir esse ângulo como a sua nova linha de base relativa de `0,0°`.
- **Manter Medição:** Congele o ângulo atual na tela e bloqueie temporariamente a orientação da tela para que você possa ler as medições em espaços apertados.
- **Tela Cheia Imersiva e Manter Tela Ligada:** Oculte as barras de navegação para ter uma tela sem distrações que respeita recortes de câmera, e mantenha a tela ativa durante projetos longos.
- **Tutoriais 3D sob Demanda:** Mantenha pressionado qualquer botão principal de controle do Nível (Manter, Resposta Tátil, Manter Tela Ligada, Virar, Calibrar) para ver um painel interativo de tutorial em 3D.
- **Nível no Wear OS:** Alterna automaticamente com transição suave entre os modos **Bolha Plana** e **Onda Líquida Linear** no relógio. **Toque uma vez** para manter ou congelar o ângulo, **toque duas vezes** para definir um zero personalizado, ou toque na tela para abrir a sobreposição de ações rápidas.

## Pixel Compass no Wear OS {: data-toc-key="wearos" }

O aplicativo do Wear OS é executado como uma **experiência independente no relógio** utilizando os sensores nativos do smartwatch, enquanto sincroniza sem interrupções o seu acesso ao Pixel Compass+ a partir do telefone pareado.

- **Experiência Nativa Completa de Clima e Bússola:** Deslize entre as telas **Bússola**, **Nível**, **Clima** e **Informações** — ou oculte as telas que você não utiliza em **Configurações > Experiência do Usuário > Telas do Aplicativo**.
- **Widgets Glance do Wear OS 7+, Blocos e Complicações ao Vivo:**
    - No **Wear OS 7+**, os modernos **Widgets Glance** para Bússola e Altitude substituem automaticamente os Blocos legados.
    - Nas versões anteriores do Wear OS, adicione os Blocos **Bússola** e **Altitude** ao carrossel do relógio para obter leituras instantâneas.
    - Adicione as Complicações **Bússola ao Vivo** e **Altitude ao Vivo** ao mostrador do relógio, com a opção **Ocultar Unidades** para mostradores minimalistas e pausa automática com consumo zero quando a tela apaga ou entra no Modo Ambiente.
- **Temas, Estilos e Controles no Pulso:** Escolha entre **9+ Temas de Cores** (incluindo **Preto Puro AMOLED** e **Visão Noturna / Luz Vermelha** gratuita), formatos de bússola (**Padrão**, **Moderno**, **Solar**, **Cookie**), **Indicador Vermelho de Norte**, **Inversão da Bússola (180°)** para quem usa no pulso direito, **4 Arcos nos Cantos** personalizáveis e **Modo de Exibição de Hora**.
- **Ciclo de Vida Inteligente da Bateria e dos Sensores:** Os sensores são desligados automaticamente quando você desliza para fora da bússola ou do nível, e as **Configurações de Energia** permitem forçar o Baixo Consumo o tempo todo, substituir a Economia de Bateria do sistema ou **Forçar AMOLED Preto Puro** no relógio.
- **Pixel Compass+ no Seu Pulso:** As licenças ativas Plus, Vitalícia ou Legada sincronizam-se automaticamente a partir do telefone via Google Play Services (Wearable Data Layer) usando um JWT criptográfico verificável offline — desbloqueando gráficos de previsão no relógio, blocos expandidos de clima, Alertas Inteligentes de Clima, rastreadores de Vento e Ponto de Passagem no mostrador e um Cartão de Licença 3D giratório em **Configurações > Experiência do Usuário**.

## Pixel Compass+ e Widgets {: data-toc-key="plus" }

### 1. O que é o Pixel Compass+ e por que o aplicativo é 100% livre de anúncios?

**O Pixel Compass é 100% livre de anúncios em todas as edições, incluindo a versão gratuita.** Fazer upgrade para o **Pixel Compass+** desbloqueia personalização avançada, previsões completas do tempo, widgets na tela inicial e ferramentas premium do Wear OS — enquanto cobre diretamente os custos contínuos de APIs de terceiros para Clima e Altitude para que o aplicativo principal continue gratuito e livre de anúncios.

### 2. Planos e Licenças (Plus, Vitalícia e Legada)

- **Assinatura Plus:** Assinatura mensal flexível gerenciada pelo Google Play. Cancele a qualquer momento nas configurações da sua Conta do Google no Google Play.
- **Compra Vitalícia:** Compra única que desbloqueia o conjunto de recursos do Pixel Compass+ sem cobranças recorrentes.
- **Licença Legada:** Os primeiros apoiadores que adquiriram o upgrade avulso **antes da versão 1.7.2** mantêm automaticamente o acesso vitalício ao conjunto de recursos do Pixel Compass+.
- *Observação:* Atualmente, as assinaturas Plus e as licenças Vitalícia e Legada incluem o mesmo conjunto principal de recursos do Plus (complementos separados ou níveis futuros poderão ser introduzidos de forma independente).

### 3. Backup Local de Configurações (Janela de Restauração de 30 Dias)

Se a sua assinatura do Pixel Compass+ expirar, o aplicativo salva automaticamente um **backup local** das suas personalizações do Plus (grades personalizadas de clima, transparência de cartões, estilos e preferências) diretamente no dispositivo.

- O backup é armazenado **estritamente de forma local no seu dispositivo** (nunca é enviado para servidores na nuvem).
- Se você reativar o Plus enquanto o aplicativo permanecer instalado, terá **30 dias** para restaurar ou descartar as configurações salvas pelo banner de Configurações ou em **Configurações > Experiência do Usuário**.
- Desinstalar o aplicativo ou limpar o armazenamento do aplicativo exclui permanentemente esse backup local.

### 4. Widgets da Tela Inicial e Central do Sistema At a Glance (Telefone)

1. **Adicionar um Widget:** Mantenha a tela inicial pressionada, escolha **Widgets** e selecione **Pixel Compass** ou **At a Glance**.
2. **Widgets Clássicos e de Relógio:** Configure **Bússola** (Mostrador Giratório ou Norte Fixo para Cima), **Altitude**, **Localização**, **Clima** ou o **Conjunto Nativo de Widgets de Relógio** eficiente em bateria (mostradores Analógico e Digital) nos formatos **Clássico**, **Moderno**, **Cookie**, **Pílula** e **Arco**, além de papéis de parede de pré-visualização na nuvem disponíveis para download.
3. **Central do Sistema At a Glance:** Exibe clima ao vivo e insights inteligentes ao lado de integrações locais opcionais do sistema — **eventos do Calendário**, **Cronômetros ao Vivo** (suporte entre fabricantes), **Alarmes Próximos**, **bateria de periféricos Bluetooth**, **alerta de Lanterna** e **insights de Bateria** experimentais opcionais — com detecção automática de **contraste de luminância do papel de parede** para que o texto permaneça nítido sobre qualquer fundo.
4. **Boas Práticas para Atualizações Confiáveis:** Defina o Pixel Compass como **Sem restrições** nas Configurações de Bateria do Android, conceda a permissão de localização **Permitir o tempo todo** se utilizar atualizações de widgets em segundo plano e ative as permissões opcionais para as integrações do sistema que você habilitar.

## Insights Inteligentes e Alertas de Clima {: data-toc-key="smart_alerts" }

### 1. Insight Engine 7.0 (Cartões Dinâmicos, Tela de Clima e Widgets)

Em vez de exibir apenas números brutos, o **Insight Engine 7.0** cruza as condições atuais com as previsões horárias e de vários dias para apresentar orientações práticas e sem duplicações, adaptadas à superfície de exibição:

- **Segurança e Alertas:** Risco de tempestade com raios, chuva ou neve forte, risco de aquaplanagem, neblina densa, UV extremo, gelo negro, congelamento de tubulações, geada no para-brisa, quedas rápidas de temperatura (maior ou igual a 8 °C) e mudanças repentinas de vento.
- **Saúde:** Estresse térmico extremo de bulbo úmido, alertas de congelamento por sensação térmica, quedas rápidas da pressão barométrica (alerta de enxaqueca), lembretes de hidratação, alertas de noite tropical ou sono seco e proteção para pele seca.
- **Conforto:** Efeito Forno, Efeito Sauna, Frio Cortante, Umidade Penetrante, Ar Limpo, risco de frizz no cabelo, eletricidade estática, recomendações de vestuário e dicas de ventilação por janelas.
- **Atividades e Observação:** Melhor momento para lavar o carro (verifica os próximos 3 dias em busca de chuva), clima para piquenique, praia, esqui ou corrida, secagem de roupas ao ar livre, Hora Dourada, céus vibrantes, brilho solar e noites de fase lunar limpa.
- **Filtrar Categorias:** Escolha exatamente quais categorias aparecem em **Configurações > Cartões Dinâmicos** (ou **Alertas Inteligentes** no Wear OS).

### 2. Alertas Inteligentes de Clima (Notificações Push — Plus)

Disponíveis tanto no **Telefone** quanto no **Wear OS**, os Alertas Inteligentes de Clima monitoram condições meteorológicas severas, transições de precipitação (início, parada, chuva ou neve prolongada), riscos à saúde e **eventos Astronômicos** (60 minutos antes do nascer ou do pôr do sol).

- **Notificações Auto-Descartáveis:** Alertas sensíveis ao tempo expiram e desaparecem automaticamente assim que o evento meteorológico começa, para que você nunca veja notificações obsoletas.
- **Intervalos de Espera Inteligentes por Categoria:** Evita a fadiga de notificações durante tempestades de vários dias, garantindo que avisos críticos nunca sejam suprimidos por alertas de menor prioridade.
- **Links Diretos (Deep Links):** Tocar em uma notificação de clima abre exatamente o cartão ou a visualização detalhada relacionada.

## Altitude e Calibração {: data-toc-key="altitude" }

### 1. Como a altitude é calculada?

O Pixel Compass utiliza um mecanismo de altitude de múltiplas fontes projetado para precisão e compatibilidade de hardware:

- **Barômetro (Principal):** Utiliza o sensor de pressão atmosférica do dispositivo com cálculos de **Pressão ao Nível do Mar (P0)** para acompanhar variações suaves de elevação em tempo real.
- **API de Elevação do Google (Linha de Base):** Busca periodicamente a elevação topográfica do solo enquanto o aplicativo está em primeiro plano para estabelecer uma linha de base precisa para o barômetro.
- **Contingência Híbrida via GPS (Sem Necessidade de Barômetro):** Se o telefone ou relógio não tiver um barômetro físico, o Pixel Compass acompanha automaticamente a elevação usando uma linha de base matemática de deslocamento por GPS capturada no momento da calibração — sem travamentos e sem telas quebradas.

### 2. Calibração Manual, Níveis de Confiança e Autocura

- **Automática vs. Atualização Inteligente:** Na maior parte do tempo, a altitude é calibrada automaticamente quando você percorre distâncias significativas. Você pode disparar uma atualização manual em **Configurações > Altitude** (o aplicativo informará se a sua referência já está otimizada para economizar bateria).
- **Calibração Manual (Metros ou Pés):** Se você souber a sua elevação exata (a partir de uma placa de início de trilha ou mapa topográfico), insira-a manualmente em **Configurações > Altitude** para substituir as verificações automáticas.
- **Níveis de Confiança (Deriva Barométrica):** Como as frentes meteorológicas alteram a pressão atmosférica ao longo do tempo, o Pixel Compass monitora a idade da calibração e exibe um indicador de confiança **Alta**, **Média** ou **Baixa** com avisos de deriva.
- **Autocura de Altitude:** Quando você calibra a altitude manualmente, o Pixel Compass ancora essas coordenadas localmente. Se você sair e depois retornar a um raio de **50 metros** desse ponto de ancoragem, a **Autocura** atualiza silenciosamente a sua linha de base de pressão barométrica para eliminar a deriva de forma automática.

### 3. Como Calibrar a Bússola (Magnetômetro) e Lidar com Interferência Magnética

Se o ponteiro estiver travado, apresentando deriva ou impreciso:

1. Remova qualquer **capa magnética de telefone, acessório MagSafe ou pulseira magnética de relógio**, e afaste-se de mesas metálicas, carros, caixas de som ou cabos de energia.
2. Toque em **Calibrar** na tela da Bússola e movimente o dispositivo em um movimento lento em **forma de oito (∞)** enquanto o gira nos três eixos.
3. **Detecção ao Vivo de Interferência Magnética:** O Pixel Compass mede a intensidade bruta do campo magnético em microteslas (`µT`). Se a interferência ultrapassar **85 µT**, um banner de aviso ao vivo de **Interferência Magnética** aparece com orientações passo a passo.

## Modos de Energia, Formatos Regionais e Exibição de Hora {: data-toc-key="power_units" }

- **Sistema Adaptativo de Energia:** Equilibra automaticamente precisão e autonomia de bateria em quatro modos — **Normal**, **Baixo Consumo**, **Offline** e **Offline e Baixo Consumo**. Em **Configurações > Energia**, você pode forçar manualmente o Baixo Consumo, substituir a Economia de Bateria do sistema, desativar animações ou **Forçar AMOLED Preto Puro**.
- **Formatos Regionais Inteligentes:** Configura automaticamente **Temperatura (°C / °F)**, **Distância e Velocidade (Métrico / Imperial, km/h, mph, Nós, escala Beaufort)**, **Pressão (hPa, inHg, mbar, mmHg, atm)**, **relógio de 12/24 horas**, **Hemisfério** e **Estação Astronômica** a partir do seu SIM ou localidade — ou permite desativar a chave principal para substituir cada unidade individualmente.
- **Modo de Exibição de Hora (Telefone e Wear OS):** Localizado em **Configurações > Exibição e Unidades**, permite escolher se os gráficos de clima e os carimbos de data e hora exibem a **Hora Local do Dispositivo** ou a **Hora Baseada na Localização** (formatada automaticamente no fuso horário IANA da localização consultada).

## Recursos Experimentais {: data-toc-key="experimental_features" }

Os **Recursos Experimentais** formam um modo opcional de adesão criado para usuários avançados e testadores que desejam acesso antecipado a ferramentas futuras, protótipos e utilitários de diagnóstico antes que passem a integrar os recursos padrão.

- **Como Ativar:** Abra **Configurações > Sobre e Ajuda** e **mantenha pressionada a versão do aplicativo** para revelar a opção oculta de Recursos Experimentais (bem como o `versionCode` detalhado da compilação, útil ao relatar bugs).
- **O Que Desbloqueia:**
    - **Recursos em Estágio Inicial:** Permite testar funcionalidades em desenvolvimento marcadas com o selo **Beta / Experimental**, como **Insights de Bateria** no widget At a Glance (exibindo estimativas de carregamento, avisos de bateria baixa e status da Economia de Bateria).
    - **Diagnósticos de Widgets:** Desbloqueia o **Painel de Depuração de Widgets** dentro das Configurações de Widgets para que você inspecione IDs ativos de widgets, configurações e estados de sincronização.
    - **Opções de Pré-Visualização:** Ocasionalmente expõe opções futuras de personalização ou comportamento enquanto ainda estão sendo refinadas.
- **Bom Saber:** Como os recursos experimentais ainda estão em desenvolvimento ativo, eles podem mudar, comportar-se de maneira diferente entre fabricantes de Android ou ser removidos em atualizações futuras. Você pode desativar os Recursos Experimentais a qualquer momento sem afetar as suas configurações principais.

## Solução de Problemas e Perguntas Frequentes {: data-toc-key="troubleshooting" }

### Erros de Verificação do Aplicativo e Segurança

- **"Data e Hora Incorretas" (`CLOCK_SKEW`):**
    - Certificados HTTPS seguros e tokens de autenticação do Firebase exigem um relógio preciso. Se a data ou a hora do telefone ou smartwatch estiverem dessincronizadas, a verificação de clima, altitude e compra falhará.
    - **Solução:** Toque em **Configurações de Data e Hora** na tela de erro (ou abra **Configurações > Sistema > Data e hora** no dispositivo ou relógio), ative **Data e hora automáticas** (e **Fuso horário automático**) e abra o aplicativo novamente.
- **"Versão Não Oficial Detectada" / Falha na Verificação do Aplicativo (`UNAUTHENTICATED`, `FAILED_PRECONDITION` ou erro do Play Integrity):**
    - O Pixel Compass utiliza **Google Play Integrity** e **Firebase App Check** para proteger os serviços de backend de clima, altitude e faturamento contra APKs modificados ou piratas.
    - **Solução:** Certifique-se de que o Pixel Compass foi instalado diretamente da **Google Play** oficial, de que o Google Play Services está atualizado e de que a data e a hora do dispositivo estão configuradas automaticamente. Se você estiver legitimamente offline, o Pixel Compass **não** bloqueará o seu acesso — os sensores offline e os recursos Plus já verificados continuam utilizáveis sem internet.

### Sincronização do Pixel Compass+ e do Wear OS

- **Os meus recursos Plus não aparecem no Wear OS (ou a sincronização informa "Dispositivo Inacessível"):**
    - Certifique-se de que o Pixel Compass esteja instalado **tanto** no telefone Android quanto no relógio Wear OS pareado, e de que o relógio esteja conectado ativamente via Bluetooth ou Wi-Fi.
    - Abra o Pixel Compass no telefone para que ele verifique a sua licença do Google Play e atualize o seu token offline assinado; em seguida, abra **Configurações > Experiência do Usuário** no relógio e toque em **Sincronizar**.
- **Reinstalei o aplicativo ou limpei o armazenamento e perdi o meu status Plus:**
    - Abra **Configurações > Experiência do Usuário** no telefone e toque em **Restaurar Compras** enquanto estiver conectado à conta do Google usada na compra. Depois de restaurado no telefone, o status será sincronizado automaticamente de volta para o relógio.

### Compatibilidade de Hardware e Reembolsos

- **Por que o Google Play informa que o meu dispositivo é incompatível? (Requisito de Magnetômetro na v1.19+)**
    - A partir da versão **1.19.0**, o Pixel Compass exige estritamente um **magnetômetro físico (sensor de bússola)** para que usuários sem hardware de bússola não sejam induzidos a instalar um aplicativo de bússola que não pode funcionar.
    - **Posso continuar usando a v1.18.3?** Se você já tiver a v1.18.3 instalada em um dispositivo sem magnetômetro, os recursos que não dependem de bússola (como Nível e Clima) continuam funcionando até que essa versão seja eventualmente descontinuada, embora não receba atualizações mais recentes.
    - **Reembolso para usuários Plus em dispositivos incompatíveis:** Entre em contato conosco pelo e-mail **support@fertwbr.com** com o seu **ID do Pedido** do Google Play (por exemplo, `GPA.xxxx-xxxx-xxxx-xxxxx`) e teremos prazer em ajudar com um reembolso manual mesmo que o prazo padrão de reembolso do Google Play tenha expirado.

### Sensores, Widgets e Provedores de Clima

- **A minha bússola está travada ou apontando para a direção errada:**
    - Verifique se há **acessórios MagSafe, fechos magnéticos, capas metálicas ou pulseiras de relógio** e, em seguida, execute a calibração em forma de oito longe de aparelhos eletrônicos. No Wear OS, confira se **Configurações > Bússola > Inverter Bússola (180°)** corresponde ao pulso e à orientação da coroa que você utiliza.
- **Os meus Widgets da Tela Inicial pararam de atualizar:**
    - Defina o Pixel Compass como **Sem restrições** nas Configurações de Bateria do Android, verifique se a permissão de localização está definida como **Permitir o tempo todo** para atualizações em segundo plano e confira o painel de integridade **Status e Integrações** nas Configurações de Widgets.
- **Como funcionam a contingência entre o Google Weather e o OpenWeatherMap?**
    - O Pixel Compass utiliza o **Google Weather** como provedor principal. Se o seu país ou as suas coordenadas atuais não forem suportados pelo Google Weather, o aplicativo alterna automaticamente para o **OpenWeatherMap One Call 3.0** para que as previsões continuem ativas — você verá o provedor ativo indicado no rodapé.
    - Pequenas diferenças nas métricas disponíveis entre provedores são normais; os campos ausentes são ocultados de forma limpa em vez de exibirem dados quebrados.
- **Ainda vejo "Localização Não Suportada" (e sou assinante Plus):**
    - Se nem o Google Weather nem o OpenWeatherMap cobrirem as suas coordenadas, você pode ocultar a aba Clima em **Configurações > Experiência do Usuário > Telas do Aplicativo** ou entrar em contato com **support@fertwbr.com** informando as suas coordenadas para que possamos investigar. Se o clima foi o motivo principal da sua assinatura, fale conosco com o seu **ID do Pedido** para obter assistência com reembolso.

## Suporte e Feedback {: data-toc-key="support" }

- **Feedback no Aplicativo (Recomendado):** Abra **Configurações > Sobre e Ajuda > Enviar Feedback**. Conta com salvamento automático de rascunhos, categorias dedicadas (Bug, Falha, Desempenho, Widgets e Wearables, Reembolso, Ideia de Recurso), até **7 MB** em capturas de tela ou anexos e registros operacionais de diagnóstico opcionais (limitados a 512 KB). Se a verificação do aplicativo bloquear o formulário na nuvem, um botão alternativo de e-mail aparecerá automaticamente.
- **Portal na Web e Feedback:** [https://apps.fertwbr.com](https://apps.fertwbr.com)
- **E-mail de Suporte:** [support@fertwbr.com](mailto:support@fertwbr.com)

## Aspectos Legais e Privacidade {: data-toc-key="privacy" }

Nós não vendemos os seus dados, não exibimos anúncios nem rastreamos o seu histórico de localização. Consulte os nossos documentos legais completos a qualquer momento:

- **Política de Privacidade:** [https://apps.fertwbr.com/pixelcompass/privacy](https://apps.fertwbr.com/pixelcompass/privacy)
- **Termos de Uso:** [https://apps.fertwbr.com/pixelcompass/terms](https://apps.fertwbr.com/pixelcompass/terms)

Agradecemos por escolher o **Pixel Compass**!