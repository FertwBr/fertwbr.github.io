# Política de Privacidade do Pixel Compass

**Última atualização:** 25 de dezembro de 2026

Bem-vindo ao Pixel Compass! Esta Política de Privacidade explica como **fertwbr** ("nós", "nos" ou "nosso") trata as informações quando você utiliza o aplicativo Pixel Compass em dispositivos móveis Android (telefones, tablets e dobráveis) e smartwatches **Wear OS** (em conjunto, o "Serviço").

O nosso compromisso é com a sua privacidade. O Pixel Compass é **100% livre de anúncios** e projetado como uma ferramenta utilitária técnica: nós processamos os dados de sensores e de contexto pessoal localmente no seu dispositivo sempre que possível e minimizamos a transmissão externa de dados.

Esta Política de Privacidade reflete a conformidade com as leis brasileiras de privacidade e proteção digital, incluindo a **Lei Geral de Proteção de Dados (LGPD)** e a **Lei nº 15.211/2025 ("ECA Digital")**, que estabelece proteções adicionais para menores de idade em ambientes digitais.

## 1. Informações que Processamos

Para fornecer navegação precisa, previsões do tempo, alertas inteligentes e widgets na tela inicial, o Serviço processa as seguintes categorias de informações:

### a) Dados de Localização (Precisa)

**Finalidade:** Os recursos principais dependem das coordenadas precisas do seu dispositivo (latitude e longitude) para:

- Exibir as suas coordenadas geográficas e o nome do local obtido por geocodificação reversa.
- Calcular localmente no seu dispositivo o **Norte Verdadeiro** (declinação magnética), as posições do **Sol e da Lua**, o rumo da **Qibla** e os rumos de **Pontos de Passagem GPS**.
- Buscar condições climáticas locais, previsões e dados topográficos de elevação.
- Ancorar calibrações manuais de altitude localmente para o mecanismo de **Autocura de Altitude**.
- Alimentar **Widgets da Tela Inicial**, **Blocos e Complicações do Wear OS** e **Alertas Inteligentes de Clima** em segundo plano (quando ativados).

**Processamento e Compartilhamento:**

- **Processamento Local:** A declinação magnética (`GeomagneticField`), as trajetórias celestes, a Qibla, os Pontos de Passagem GPS e as âncoras de Autocura de Altitude são calculados inteiramente no seu dispositivo.
- **APIs Externas de Clima e Elevação:** As suas coordenadas são transmitidas com segurança por meio do nosso proxy em **Firebase Cloud Functions** para a **Google Weather API** e para a **Google Maps Elevation API** — ou para o **OpenWeatherMap** como contingência automática em regiões não cobertas pelo Google Weather — estritamente para retornar dados ambientais ao seu dispositivo.

**Gatilho de Coleta:**

A localização é acessada enquanto o aplicativo está aberto em primeiro plano, ou periodicamente por meio de tarefas em segundo plano apenas quando você tem widgets ativos, blocos ou complicações do Wear OS ou Alertas Inteligentes de Clima ativados. As chamadas da API de Elevação são estritamente restritas ao uso em primeiro plano. **Nós nunca rastreamos, registramos nem armazenamos o seu histórico de localização em servidores externos.**

### b) Dados de Sensores (Apenas Locais)

**Tipos:** Magnetômetro (Bússola), Acelerômetro, Acelerômetro Linear, Sensor de Gravidade, Vetor de Rotação e Barômetro (Pressão Atmosférica).

**Finalidade:** Necessários para calcular Azimute, Inclinação Longitudinal, Inclinação Lateral, fusão de sensores para Velocidade, inclinação de Nível, detecção de interferência magnética e altitude barométrica.

**Processamento:** Processados **100% localmente na memória do dispositivo**. Fluxos brutos de sensores nunca são gravados, armazenados em servidores externos nem transmitidos para nós.

### c) Insights Inteligentes e Integrações do Sistema (Apenas Locais)

**Finalidade:** Para alimentar o widget **At a Glance** e os insights contextuais, o aplicativo pode solicitar acesso opcional a recursos do sistema:

- **Calendário:** Exibe o seu próximo evento nas próximas 24 horas.
- **Leitor de Notificações:** Lê contagens regressivas ativas de cronômetros em execução e alarmes próximos em aplicativos de relógio compatíveis.
- **Bluetooth:** Detecta periféricos conectados (fones intra-auriculares, caixas de som) e exibe os respectivos níveis de bateria.
- **Estado da Bateria:** Exibe estimativas de tempo de carregamento, avisos de bateria baixa e o status da Economia de Bateria.
- **Câmera (Lanterna):** Detecta se a lanterna está ativa (para o widget At a Glance) e aciona pulsos do LED da câmera durante o modo opcional de nível **Flip-to-Align**.

**Processamento:** Todos os dados de Insights Inteligentes são processados **estritamente de forma local no seu dispositivo** e descartados da memória imediatamente após a exibição. Nós nunca armazenamos, registramos nem transmitimos os seus eventos de calendário, notificações ou nomes de dispositivos Bluetooth para servidores externos. A permissão de Câmera é utilizada exclusivamente para controlar ou verificar a lanterna LED — **nenhuma foto nem vídeo é capturado**.

### d) Infraestrutura de Backend, Autenticação Anônima e Integridade do Aplicativo

**Finalidade:** O acesso à internet é utilizado para intermediar solicitações de API com segurança, verificar compras, buscar prévias dinâmicas de papéis de parede de widgets e metadados de políticas legais, além de proteger o Serviço contra adulterações não autorizadas.

**Tecnologias Utilizadas:**

- **Firebase Cloud Functions:** Intermedia solicitações de clima, elevação, verificação de compras e feedback voluntário para que as chaves de API de terceiros fiquem protegidas.
- **Firebase Anonymous Authentication:** Gera automaticamente um ID de Usuário (UID) aleatório e anônimo por instalação sem exigir conta, nome ou endereço de e-mail. Esse UID anônimo é utilizado estritamente para autenticar solicitações nas Cloud Functions e aplicar limites de taxa.
- **Google Play Integrity API e Firebase App Check:** Verifica se o aplicativo é uma instalação oficial e não modificada em execução em um ambiente confiável.
- **Verificação do Relógio do Sistema:** Quando ocorre um erro de segurança ou de certificado TLS, o aplicativo pode verificar a configuração local do sistema Android `AUTO_TIME` unicamente para exibir uma mensagem útil de solução de problemas caso a data ou a hora do dispositivo estejam dessincronizadas.

### e) Compras no Aplicativo, Direitos de Acesso e Sincronização com o Wear OS

**Finalidade:** Gerencia o acesso ao **Pixel Compass+** (Assinatura Mensal, Compra Vitalícia ou Licença Legada) no seu telefone e no relógio Wear OS pareado.

- **Faturamento do Google Play:** Todos os detalhes de pagamento e mensagens transacionais no aplicativo são processados exclusivamente pelo Google Play. Nós nunca vemos nem armazenamos informações de cartão de crédito ou dados bancários.
- **Verificação de Compra no Servidor (Cloud Firestore):** Para evitar fraudes, os tokens de compra são verificados na Google Play Developer API por meio do Firebase Cloud Functions. Registros mínimos e não pessoais de direito de acesso (`isPlus`, carimbos de data e hora de expiração ou validade) são armazenados no **Cloud Firestore** vinculados unicamente ao seu UID anônimo do Firebase.
- **Token Offline e Sincronização com o Wear OS:** Após a verificação, o backend emite um JSON Web Token (JWT) assinado criptograficamente (RS256) armazenado em cache local no Jetpack DataStore. Esse token viabiliza o acesso ao Plus offline e é sincronizado com o relógio Wear OS pareado por meio da **Google Play Services Wearable Data Layer** (e enviado opcionalmente com solicitações de clima ou elevação do Wear OS para que o relógio receba o roteamento de API do nível Plus).

### f) Feedback Opcional, Registros de Diagnóstico e Anexos

O Pixel Compass oferece um sistema **voluntário** de feedback dentro do aplicativo e no nosso site para relatos de bugs, consultas de reembolso e sugestões de recursos.

Ao enviar feedback, você pode optar por incluir:

- O seu endereço de e-mail de contato (utilizado para enviar uma confirmação automática e responder ao seu chamado)
- Descrição por escrito e categoria do feedback
- Capturas de tela ou anexos de arquivo opcionais (até 7 MB no total)
- Registro operacional opcional de depuração (`app_debug_log.txt`, armazenado localmente e estritamente limitado a 512 KB)
- Diagnósticos técnicos opcionais não sensíveis (modelo do dispositivo, versão do Android, versão do aplicativo e localidade)

Exemplo de informações de diagnóstico:

> Device: Google Pixel  
> Android Version: 16 (API 36)  
> App Version: 2.0.0  
> Locale: en_US

Os envios de feedback são encaminhados por meio do Firebase Cloud Functions e despachados usando **Resend** exclusivamente para entregar o seu relato à nossa caixa de suporte e enviar a você um e-mail automático de confirmação. Você pode revisar ou remover qualquer anexo ou dado de diagnóstico antes de enviar.

## 2. Permissões

Algumas permissões são necessárias para a operação principal, enquanto outras são totalmente opcionais:

- **Localização Precisa:** Necessária para Norte Verdadeiro, rumos celestes, da Qibla ou de Pontos de Passagem, Clima e Elevação.
- **Localização em Segundo Plano (Opcional):** Utilizada apenas se você ativar atualizações em segundo plano para Widgets da Tela Inicial ou Alertas Inteligentes de Clima.
- **Internet:** Necessária para Clima, Elevação, Verificação de Compra, Integridade do Aplicativo e Feedback.
- **Serviço em Primeiro Plano:** Mantém os sensores ativos de bússola e nível e as atualizações em segundo plano confiáveis durante a execução.
- **Notificações (Opcional):** Exibe o status do serviço em primeiro plano e os Alertas Inteligentes de Clima.
- **Calendário (Opcional):** Exibe os próximos eventos no widget At a Glance.
- **Acesso a Notificações (Opcional):** Exibe contagens regressivas ao vivo de cronômetros e alarmes no widget At a Glance.
- **Conexão Bluetooth (Opcional):** Exibe o status de bateria de periféricos conectados no widget At a Glance.
- **Câmera (Opcional):** Utilizada exclusivamente para ler ou alternar a lanterna LED (nunca captura imagens nem vídeo).

## 3. Provedores de Serviços de Terceiros e Divulgação

Nós **não** vendemos, alugamos nem comercializamos as suas informações pessoais, e **não** incluímos SDKs de publicidade nem redes de anúncios de terceiros.

Dados técnicos específicos são compartilhados apenas com os seguintes provedores de infraestrutura para operar o Serviço:

- **Google Cloud e Firebase (Functions, Anonymous Auth, Firestore, App Check):** Intermediação segura de backend, autenticação anônima de sessão, armazenamento anônimo de direitos de acesso e verificação contra abusos.
- **Google Weather API e Google Maps Elevation API:** Recebem coordenadas unicamente para retornar dados de clima e elevação.
- **OpenWeatherMap:** Recebe coordenadas unicamente como contingência automática em regiões não suportadas pelo Google Weather.
- **Google Play Services (Billing, Play Integrity, Wearable Data Layer):** Processa pagamentos, verifica a integridade do aplicativo e sincroniza tokens de direito de acesso entre telefone e Wear OS.
- **Resend:** Entrega e-mails voluntários de suporte ou feedback e respostas automáticas de chamados.
- **Requisitos Legais:** Podemos divulgar informações se for necessário para cumprir a lei aplicável ou solicitações governamentais válidas.

## 4. Segurança de Dados, Retenção e Exclusão

**Segurança:**

Todas as comunicações de rede utilizam **criptografia HTTPS/TLS**, protegida por Firebase App Check e Play Integrity. Dados de sensores e Insights Inteligentes locais são processados na memória e descartados imediatamente.

**Armazenamento Local e Retenção:**

- **Caches de Clima e Imagem:** As respostas de clima ficam temporariamente em cache em arquivos locais dedicados (`weather_cache`), e as imagens remotas de pré-visualização são limitadas a um cache local em disco de 8 MB para minimizar o uso de armazenamento e de rede.
- **Preferências e Tokens:** As configurações (temas, unidades, layouts, Norte Verdadeiro) e o seu JWT offline do Plus são armazenados localmente por meio do Jetpack DataStore.
- **Backup Local da Configuração do Plus (Janela de 30 Dias):** Quando uma assinatura do Plus expira, o Pixel Compass pode salvar um backup local das suas preferências do Plus no dispositivo. Ao reativar o Plus, esse backup permanece disponível para restauração por **30 dias** antes de expirar automaticamente. Ele nunca é enviado para os nossos servidores e é removido permanentemente se você desinstalar o aplicativo ou limpar o armazenamento.

**Exclusão:**

- **Dados no Dispositivo:** Desinstalar o Pixel Compass ou limpar o armazenamento do aplicativo nas Configurações do Android exclui imediatamente todas as preferências locais, caches, registros e backups, além de redefinir o UID anônimo do Firebase do dispositivo.
- **Dados no Servidor:** Como o Pixel Compass não utiliza contas pessoais de usuário, os sinalizadores de direito de acesso no servidor no Cloud Firestore ficam vinculados exclusivamente a UIDs anônimos aleatórios e não podem ser associados à sua identidade pessoal. Se você enviou e-mails voluntários de suporte ou feedback e deseja que essa correspondência seja excluída, entre em contato conosco pelo endereço **support@fertwbr.com**.
- **Restauração de Compras:** Limpar os dados do aplicativo exclui o seu token offline local do Plus. Para restaurar o acesso após reinstalar, toque em **Restaurar Compras** nas Configurações (e sincronize com o telefone no caso do Wear OS).

## 5. Aviso de Navegação e Segurança

O Pixel Compass baseia-se em sensores de nível consumidor encontrados em dispositivos móveis e vestíveis.

- **Não Destinado a Navegação Crítica:** Não dependa deste aplicativo para navegação aeronáutica, marítima ou terrestre crítica para a segurança.
- **Interferência Magnética:** Mantenha sempre o dispositivo afastado de ímãs, estruturas metálicas e capas ou pulseiras magnéticas ao realizar leituras com a bússola.

## 6. Privacidade Infantil

O Serviço não é direcionado a crianças menores de **13** anos. Quando acessível a usuários adolescentes entre **13 e 17** anos, o Pixel Compass segue estritamente os princípios de **minimização de dados e privacidade desde a concepção** em conformidade com a **LGPD** e o **ECA Digital (Lei nº 15.211/2025)**:

- Contém **zero anúncios** e não utiliza identificadores de publicidade.
- Não realiza criação de perfis comportamentais nem rastreamento entre aplicativos.
- Não coleta dados pessoais desnecessários além do que é tecnicamente exigido para a funcionalidade principal de sensores e clima.

Se você for pai, mãe ou responsável legal e acreditar que um menor enviou informações pessoais voluntariamente por meio dos nossos canais de suporte, entre em contato conosco pelo endereço **support@fertwbr.com** para que possamos excluí-las prontamente.

## 7. Ausência de Rastreamento Comportamental, Publicidade ou Criação de Perfis

O Pixel Compass é uma **ferramenta utilitária técnica baseada em sensores** e não inclui:

- Criação de perfis por análise comportamental
- Publicidade direcionada ou redes de anúncios
- Rastreamento entre aplicativos ou entre serviços
- Sistemas de manipulação de engajamento

## 8. Alterações Nesta Política de Privacidade

Podemos atualizar esta Política de Privacidade periodicamente. Notificaremos você sobre alterações relevantes por meio da atualização da data de "Última atualização" no topo deste documento e da exibição de um aviso de atualização de política no aplicativo.

## 9. Entre em Contato

Se você tiver dúvidas ou solicitações de privacidade referentes ao Pixel Compass, entre em contato conosco por meio de:

- **E-mail:** [support@fertwbr.com](mailto:support@fertwbr.com)
- **Feedback no Aplicativo:** **Configurações > Sobre e Ajuda > Enviar Feedback**
- **Site:** [https://apps.fertwbr.com](https://apps.fertwbr.com)