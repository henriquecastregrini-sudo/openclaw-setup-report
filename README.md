# OpenClaw Setup Diagnosis Report

## Sistema Operacional
- **OS**: Linux pop-os 6.18.7-76061807-generic (Pop!_OS 24.04 LTS)
- **Arquitetura**: x86_64

## Processador
- **Modelo**: 11th Gen Intel(R) Core(TM) i5-11400H @ 2.70GHz
- **Núcleos**: 6 núcleos físicos (12 threads)

## Memória RAM
- **Total**: 15GiB
- **Disponível**: ~6.6GiB

## Placa de Vídeo (GPU)
- **Integrada**: Intel Corporation TigerLake-H GT1 [UHD Graphics]
- **Dedicada**: NVIDIA Corporation TU117M [GeForce GTX 1650 Mobile / Max-Q]

## Armazenamento Disponível
- **Disponível em /**: 60G

## Versões de Software
- **Python**: 3.12.3
- **Node**: v24.15.0
- **npm**: 11.12.1
- **Git**: 2.43.0
- **FFmpeg**: 6.1.1-3ubuntu5
- **Docker**: 29.1.3

## Configuração do OpenClaw
- **Caminho de Instalação**: /usr/local/bin/openclaw
- **Arquivos de Configuração**:
  - exec-approvals.json
  - openclaw.json
  - workspace-state.json
  - update-check.json
- **Agentes Disponíveis**:
  - main
- **Skills Disponíveis**:
  - auto-reel-editor
  - gsap
  - hyperframes
  - hyperframes-cli
  - hyperframes-registry
  - remotion-to-hyperframes
  - website-to-hyperframes

## Provedores de Modelos e LLMs
- **Modelos Configurados**:
  - openai-codex/gpt-5.5 (Status: Default, Configurado)
- **Configuração para Codex**: Encontrada (openai-codex)
- **Configuração para Gemini CLI**: Ativa no ambiente (GEMINI_CLI=1)
- **Configuração para OpenRouter**: Não detectada no `models list` atual.

## Segurança e Ambiente
- **Arquivos .env**: Nenhum arquivo `.env` detectado na raiz do usuário.
- **Segurança**: Todas as chaves e tokens foram omitidos deste relatório.
