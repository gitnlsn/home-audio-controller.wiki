**Proposta**: Aplicação Node.js para Controle de Áudio Bluetooth no Ubuntu (Atualizado)
Este documento descreve as funcionalidades principais de uma aplicação Node.js proposta para gerenciar e controlar dispositivos de áudio Bluetooth conectados a uma máquina Ubuntu host, incluindo um robusto sistema de perfis de áudio.

# Controle de Áudio Centralizado
A aplicação terá recursos robustos para manipulação do áudio do sistema, com foco na flexibilidade e automação:

Gerenciamento de Volume com pactl: Utilização da ferramenta de linha de comando pactl para ajustar e controlar o volume de áudio do sistema e de dispositivos específicos.
Saída de Áudio Multi-Dispositivo: Capacidade de rotear e ativar o áudio para múltiplos dispositivos Bluetooth simultaneamente, permitindo uma experiência de áudio compartilhada. Isso será implementado através da manipulação de sinks (saídas de áudio) do PulseAudio/PipeWire, potencialmente usando module-combine-sink.
Perfis de Áudio Customizáveis e Selecionáveis: Implementação de funcionalidade para criar, salvar e gerenciar múltiplas configurações (perfis) predefinidas de áudio. Cada perfil poderá definir:
O(s) dispositivo(s) de saída padrão.
O(s) volume(s) para os dispositivos selecionados.
A ativação de dispositivos agregados (como module-combine-sink).
Configurações de mute/unmute para sinks/sources.
Isso permitirá alternar rapidamente entre diferentes cenários de saída de áudio (e.g., "Sala de Estar - Caixas + Fones", "Escritório - Fone USB", "Modo Apresentação - Apenas HDMI"). A escolha do perfil será via API.

# Automação e Agendamento
A automação será uma parte fundamental para gerenciar o áudio de forma programada:

Agendamento Tipo Cron: Definição de regras de agendamento com uma sintaxe similar ao cron para ativar, desativar o áudio, ou mudar para um perfil de áudio específico em horários e datas predefinidas.

# Acesso e Interatividade (API)
A aplicação será acessível e controlável remotamente:

API HTTP Exposta: Exposição de uma API RESTful via protocolo HTTP. Isso permitirá que outras aplicações ou serviços controlem a ativação, desativação do áudio, seleção de perfis de áudio, e gerenciamento de volume conforme a necessidade.
Controle de Ativação/Desativação: Através da API, será possível ativar e desativar a reprodução de áudio a qualquer momento, e também alternar entre os perfis de áudio.
Reprodução de Mídia via mpv: Utilização do reprodutor de mídia mpv para iniciar e gerenciar a reprodução de arquivos de áudio, com a saída controlada pelos dispositivos selecionados e perfis ativos.

# Integração com o Sistema
A comunicação entre o Node.js e o sistema operacional será feita da seguinte forma:

Comunicação Node.js com Ubuntu: Interação com o sistema operacional Ubuntu por meio dos módulos exec ou spawn do Node.js para executar comandos de linha de comando como:
pactl e pacmd para gerenciamento de áudio (volume, sinks, sources, mute, dispositivos agregados).
mpv para reprodução de mídia.
bluetoothctl ou outros comandos relevantes para o gerenciamento de dispositivos Bluetooth (pareamento, conexão, etc., se necessário).
Essa aplicação visa criar uma solução flexível e poderosa para o controle centralizado de áudio Bluetooth em ambientes Ubuntu, permitindo uma automação avançada e personalização através de perfis de configuração.