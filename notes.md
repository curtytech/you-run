Requisitos Funcionais (RF)
RF01 – Controle da Sessão de Corrida: O sistema deve exibir um botão principal "Correr" para iniciar o rastreamento e, durante a atividade, disponibilizar controles para Pausar, Retomar e Finalizar a corrida.

RF02 – Rastreamento GPS em Tempo Real: Após o início, o sistema deve capturar continuamente as coordenadas geográficas (latitude, longitude e timestamp) do usuário através da API de Geolocalização do navegador.

RF03 – Cálculo de Métricas ao Vivo: O sistema deve calcular e exibir em tempo real:

Distância total percorrida (em km).

Tempo total (cronômetro no formato HH:MM:SS).

Velocidade atual e média (em km/h).

Pace atual e médio (em min:seg /km).

RF04 – Visualização do Mapa Final: Ao finalizar a corrida, o sistema deve renderizar um mapa interativo (ex: Leaflet.js + OpenStreetMap) exibindo o trajeto completo desenhado (polyline), com marcadores de início e fim.

RF05 – Resumo da Atividade: Junto ao mapa final, o sistema deve exibir um card de resumo consolidado com distância, tempo total, pace médio, velocidade média e estimativa de calorias gastas.

RF06 – Exportação de Imagem com Marca "You Run": O sistema deve gerar e permitir o download de uma imagem (PNG/JPG) contendo o mapa/fundo da corrida, os dados consolidados (km, tempo, pace) e a assinatura visual/marca "You Run".

RF07 – Compartilhamento em Redes Sociais: A tela de resumo deve oferecer botões para compartilhar o resultado no Instagram, Facebook e WhatsApp (usando a Web Share API nativa em celulares e fallbacks de link/download no desktop).

Requisitos Não Funcionais (RNF)
RNF01 – Arquitetura Minimalista e Sem Build: O front-end deve rodar em arquivo único (.html) utilizando Vue.js 3, Tailwind CSS e bibliotecas auxiliares (Leaflet.js, html2canvas) carregados via CDN  .

RNF02 – Design Mobile-First e Alto Contraste: A interface deve ser otimizada para uso em smartphones durante atividades físicas ao ar livre, com botões grandes e métricas de fácil leitura sob luz solar.

RNF03 – Resiliência e Persistência Local: Os dados da corrida em andamento (array de coordenadas, tempo e status) devem ser salvos automaticamente no localStorage para evitar perda em caso de recarregamento acidental da página.

RNF04 – Baixo Consumo de Memória e Bateria: O polling de GPS deve utilizar configurações equilibradas de precisão (enableHighAccuracy: true, maximumAge: 1000) e o mapa só deve ser renderizado/atualizado de forma eficiente ao pausar ou finalizar.

RNF05 – Responsividade e PWA-Ready: O layout deve se adaptar bem a diferentes tamanhos de tela e incluir meta tags adequadas para tela cheia em dispositivos móveis.

RNF06 - Gerenciador de pacotes Bun 

Regras de Negócio (RN)
RN01 – Cálculo de Distância (Fórmula de Haversine): A distância entre dois pontos GPS consecutivos deve ser calculada pela fórmula de Haversine para considerar a curvatura da Terra.

RN02 – Filtro de Ruído (Anti-Drift de GPS): Pontos com variação de precisão (accuracy) superior a 25 metros ou saltos irreais entre leituras consecutivas (ex.: velocidade instantânea > 35 km/h ou deslocamento < 2 metros parado) devem ser descartados para não inflar a quilometragem.

RN03 – Cálculo de Pace: Quando a velocidade for zero ou a distância acumulada for inferior a 50 metros, o pace deve exibir --:-- /km para evitar divisão por zero ou valores distorcidos.

RN04 – Pausas: Enquanto a corrida estiver Pausada, o cronômetro deve parar e as coordenadas GPS capturadas não devem ser somadas à distância nem desenhadas como linha reta no retorno.

RN05 – Confirmação de Finalização: O botão "Finalizar" deve exigir um segundo clique ou confirmação rápida (modal) se a corrida tiver mais de 1 minuto, evitando encerramentos acidentais no bolso.

RN06 – Marca d'água Obrigatória: Toda imagem exportada ou compartilhada pelo sistema deve conter obrigatoriamente o selo/logotipo "You Run" junto com a data e as métricas principais.

RN07 – Comportamento de Compartilhamento:

No celular com suporte à navigator.share com arquivos, acionar o menu nativo já enviando a imagem gerada da corrida.

No WhatsApp (fallback), abrir [https://wa.me/?text=](https://wa.me/?text=)... com os dados formatados em texto.

No Instagram e Facebook (fallback web), baixar a imagem automaticamente e exibir um aviso orientando o usuário a postar nos Stories/Feed.


Prompts-----------

Atue como um desenvolvedor Full-Stack Sênior especialista em Vue.js, Tailwind CSS e aplicações Web Mobile-First.

Crie um aplicativo web completo em um ÚNICO arquivo HTML (sem build step) chamado "You Run" para monitoramento de corridas usando GPS do navegador.

Stack obrigatória (via CDN):
- Vue.js 3 (Composition API via global build CDN)
- Tailwind CSS (via CDN)
- Leaflet.js (CSS + JS via CDN com tiles do OpenStreetMap para o mapa final)
- html2canvas (via CDN para exportar o card da corrida como imagem PNG)
- Ícones via SVG inline limpos ou Lucide Icons CDN

Funcionalidades e Fluxo de Telas:
1. Tela Inicial / Pronto:
   - Branding "You Run" (visual moderno, esportivo, dark mode de alto contraste com destaque em verde-limão ou laranja vibrante).
   - Botão grande e central "CORRER".
   - Verificação visual do status do GPS (aguardando sinal / pronto).
   - Incluir um botão opcional discreto "Simular Corrida (Modo Teste)" para que eu possa testar o mapa, métricas e exportação mesmo parado no computador.

2. Tela de Corrida em Andamento:
   - Métricas grandes e legíveis: Distância (km), Tempo (HH:MM:SS), Pace médio (min:seg/km) e Velocidade atual/média (km/h).
   - Botões grandes para Pausar/Retomar e Finalizar (com modal de confirmação).
   - Persistência automática no localStorage caso a página recarregue.

3. Tela de Resumo Final:
   - Card estilizado ("Share Card") pronto para exportação contendo:
     * Mapa interativo Leaflet centralizado automaticamente no trajeto (polyline) com marcadores de Início e Fim.
     * Resumo das métricas (Distância, Tempo, Pace, Velocidade Média, Calorias estimadas).
     * Data da corrida e a marca/selo "YOU RUN" em destaque.
   - Botões de ação:
     * "Exportar Foto" (gera e baixa o PNG do Share Card usando html2canvas com scale: 2).
     * Compartilhar no Instagram (usa Web Share API se disponível com imagem, ou baixa a foto e exibe toast orientando a postar nos Stories).
     * Compartilhar no Facebook (Web Share API ou link de compartilhamento).
     * Compartilhar no WhatsApp (Web Share API ou link wa.me com texto formatado da corrida).
     * "Nova Corrida" (limpa a sessão e volta para o início).

Regras Técnicas Obrigatórias:
- Use a fórmula de Haversine para calcular a distância entre coordenadas.
- Aplique filtro anti-ruído de GPS: ignore leituras com accuracy > 25m ou deslocamentos < 2m / velocidade > 35km/h.
- Trate divisões por zero no cálculo do pace (exibir "--:--" quando distância < 0.05 km ou tempo = 0).
- Não some distância nem trace linha reta entre pontos coletados antes e depois de uma pausa (use segmentos de polyline no Leaflet se houver pausas).
- Configure o mapa Leaflet com `crossOrigin: true` nos tiles para evitar tela em branco na exportação com html2canvas.

Entregue apenas o código HTML completo, limpo, bem organizado e pronto para abrir no navegador.

