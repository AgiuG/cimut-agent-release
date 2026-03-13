# CIMut Agent — Releases

Repositório oficial de distribuição do CIMut Agent.

## Instalação

Execute o comando abaixo no servidor alvo:

```bash
curl -fsSL https://github.com/AgiuG/cimut-agent-releases/releases/latest/download/install.sh | sudo bash
```

O script irá:
1. Solicitar a URL do servidor CIMut e o nome do agente
2. Baixar e instalar o binário em `/opt/cimut/`
3. Registrar e iniciar o serviço automaticamente via systemd

**Requisitos:** Linux com systemd e `curl` instalado. Não é necessário ter Python.

## Após a instalação

```bash
systemctl status cimut-agent       # ver status
journalctl -u cimut-agent -f       # ver logs em tempo real
systemctl restart cimut-agent      # reiniciar
systemctl stop cimut-agent         # parar
```

## Releases

Cada release contém:

| Arquivo | Descrição |
|---|---|
| `local_agent_linux` | Binário para Linux (x86_64) |
| `local_agent_windows.exe` | Executável para Windows |
| `install.sh` | Script de instalação para Linux |
