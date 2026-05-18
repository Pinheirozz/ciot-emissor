# Agente Emissor de CIOT — Hold Transporte Pesado

Sub-agente do Claude Code que emite CIOTs (Contratos Intermediários de
Operação de Transporte) via API TruckPad para a Hold Transporte Pesado.

## O que faz

Recebe a pasta de um frete (CNH, ANTT, CRLV, NF, Contrato), extrai os
dados, monta o payload e chama a API TruckPad. Baixa o PDF do CIOT
emitido de volta para a pasta. Tudo seguindo o protocolo v4 com os 8
bugs conhecidos da API mapeados.

## Como instalar (cada pessoa do time)

### 1. Clone esse repo
```bash
git clone https://github.com/gabrielppcgomes108-pixel/ciot-emissor.git ~/ciot-emissor
```

### 2. Faça o symlink pro Claude Code reconhecer o agente
```bash
mkdir -p ~/.claude/agents
ln -sf ~/ciot-emissor/.claude/agents/ciot-emissor.md ~/.claude/agents/ciot-emissor.md
```

### 3. Atualizar quando sair versão nova
```bash
cd ~/ciot-emissor && git pull
```
O symlink pega a versão nova automaticamente.

## Como usar

Em qualquer sessão do Claude Code, mencione CIOT/TruckPad/frete ou envie
documentos de um motorista. O agente é invocado automaticamente. Ou
chame explicitamente:

```
@ciot-emissor 37367 PADRAO DATA: 12/05
```

## Pré-requisitos

- Token JWT válido da TruckPad (copiar do DevTools em fms.truckpad.com.br)
- Acesso à pasta do frete (Google Drive sincronizado ou local)

## Protocolo

Ver `.claude/agents/ciot-emissor.md` — protocolo completo v4 com 14
seções (identidade, dados fixos, bugs, regras de extração, payloads TAC
e Padrão, tabela de categorias, conversões, erros, checklist).
