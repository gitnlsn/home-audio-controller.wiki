# Plano de Implementação: Controle de Áudio Bluetooth para Ubuntu (Node.js)

Este plano detalha as fases de desenvolvimento, divididas em sprints, para a criação da aplicação de controle de áudio em Node.js, expondo uma API HTTP e gerenciando perfis e agendamento para dispositivos Bluetooth no Ubuntu.

## Sprint 1: Fundação da Aplicação e Controle Básico de Áudio

**Objetivo:** Estabelecer a estrutura do projeto Node.js, configurar o servidor HTTP e implementar o controle fundamental de volume e mute/unmute usando `pactl`.

### Tarefas:

**Configuração Inicial:**
- Criar um novo projeto Node.js
- Inicializar o repositório Git
- Configurar a estrutura de pastas (ex: `src/`, `config/`, `routes/`, `services/`)
- Instalar dependências básicas (Express.js para a API, child_process para exec/spawn)

**Servidor API HTTP Básico:**
- Configurar um servidor Express.js simples
- Criar um endpoint `GET /status` para verificar se a API está online
- Definir uma porta padrão para a API

**Integração pactl (Controle de Volume e Mute):**
- Implementar funções em `services/audioControl.js` para:
  - Listar sinks/sources disponíveis (`pactl list sinks short`, `pactl list sources short`)
  - Obter e definir o volume (`pactl set-sink-volume`, `pactl set-source-volume`)
  - Mute/Unmute (`pactl set-sink-mute`, `pactl set-source-mute`)
- Expor endpoints na API (`routes/audio.js`):
  - `GET /audio/devices`: Listar dispositivos
  - `POST /audio/volume`: Ajustar volume
  - `POST /audio/mute`: Mutar/Desmutar

**Testes Unitários/Integração (Básico):**
- Escrever testes simples para endpoints e funções de controle

## Sprint 2: Seleção de Dispositivos Padrão e Reprodução de Mídia

**Objetivo:** Adicionar capacidade de definir dispositivos padrão e integrar reprodução de áudio via `mpv`.

### Tarefas:

**Integração pacmd (Dispositivos Padrão):**
- Aprimorar `services/audioControl.js` para:
  - Obter/definir sink/source padrão (`pacmd set-default-sink`, `pacmd set-default-source`)
- Expor endpoints (`routes/audio.js`):
  - `GET /audio/default-devices`: Obter dispositivos padrão
  - `POST /audio/set-default-output`: Definir saída padrão
  - `POST /audio/set-default-input`: Definir entrada padrão

**Integração mpv (Reprodução de Áudio):**
- Implementar `services/mediaPlayback.js` para:
  - Reproduzir arquivos com `mpv`
  - Parar reprodução
  - Controlar volume do mpv
- Expor endpoints (`routes/media.js`):
  - `POST /media/play`: Iniciar reprodução
  - `POST /media/stop`: Parar reprodução

**Tratamento de Erros e Logs:**
- Implementar middleware de tratamento de erros
- Configurar sistema de logging básico

## Sprint 3: Gerenciamento de Perfis de Áudio

**Objetivo:** Implementar lógica para criar, salvar, carregar e ativar perfis de configuração.

### Tarefas:

**Modelo e Persistência de Perfis:**
- Definir modelo para perfis (JSON com sinks/sources, volumes, mute states)
- Implementar `services/profileManager.js` para:
  - Carregar/salvar perfis (`config/profiles.json`)
  - Gerenciar CRUD de perfis

**Aplicação de Perfis:**
- Função central para aplicar perfis (executar comandos `pactl/pacmd` necessários)
  - Definir dispositivos padrão
  - Ajustar volumes
  - Mute/Unmute
  - Gerenciar `module-combine-sink`

**Endpoints da API para Perfis:**
- Expor endpoints (`routes/profiles.js`):
  - `GET /profiles`: Listar perfis
  - `POST /profiles`: Criar perfil
  - `PUT /profiles/:name`: Atualizar perfil
  - `DELETE /profiles/:name`: Remover perfil
  - `POST /profiles/:name/activate`: Ativar perfil

**Refatoração:**
- Revisar código de controle de áudio para integração com perfis

## Sprint 4: Agendamento Tipo Cron e Polimento

**Objetivo:** Integrar agendamento de tarefas e melhorias gerais.

### Tarefas:

**Integração de Agendamento (Cron):**
- Instalar biblioteca (ex: `node-cron`)
- Implementar `services/scheduler.js` para:
  - Gerenciar tarefas agendadas
  - Persistir tarefas (JSON)
- Tipos de tarefas:
  - Ativar áudio com `mpv`
  - Desativar áudio
  - Mudar perfil

**Endpoints da API para Agendamento:**
- Expor endpoints (`routes/scheduler.js`):
  - `GET /schedule`: Listar tarefas
  - `POST /schedule`: Adicionar tarefa (sintaxe cron + parâmetros)
  - `DELETE /schedule/:id`: Remover tarefa

**Monitoramento de Conexão Bluetooth (Opcional):**
- Pesquisar como monitorar estado via `bluetoothctl info <MAC>` ou DBus

**Documentação da API:**
- Iniciar documentação (JSDoc ou Swagger/OpenAPI)

**Testes Finais e Melhorias:**
- Testes de integração completos
- Otimização de performance
- Tratamento de casos extremos

## Próximos Passos (Pós-Plano Base)

1. **Interface Gráfica (Web UI):** Desenvolver interface web para interação com a API
2. **Autenticação/Autorização:** Adicionar segurança se API for exposta
3. **Notificações:** Implementar notificações de status (logs/webhooks)
4. **Empacotamento:** Criar script/Dockerfile para deploy no Ubuntu