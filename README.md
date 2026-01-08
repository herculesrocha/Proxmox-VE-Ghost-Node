# Proxmox-VE-Ghost-Node (Nó Fantasma)
![Proxmox VE](https://img.shields.io/badge/Proxmox-VE-E57000?logo=proxmox&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-Server-FCC624?logo=linux&logoColor=black)
![Virtualization](https://img.shields.io/badge/Virtualization-KVM-blue)
![Runbook](https://img.shields.io/badge/Type-Runbook-informational)
![Status](https://img.shields.io/badge/Status-Production--Ready-success)
![Standalone](https://img.shields.io/badge/Scope-Standalone%20Node-blueviolet)
![No--Corosync](https://img.shields.io/badge/Cluster-No%20Corosync-lightgrey)

Ao me deparar com um erro visível no Server View do Proxmox VE, onde um membro da equipe tentou renomear o PVE, vivenciamos **que não é suportada renomeação de node (nó) em produção** quando a tentativa e alterar o hostname do sistema.
Resolvi então documentar as decições e procedimentos que executei para solucionar o problema.

## 🎯 Objetivo

- Documentar procedimentos seguros para Proxmox VE
- Ajudar administradores a diagnosticar problemas estruturais
- Padronizar respostas a incidentes comuns
- Servir como material de referência para times de infraestrutura

---

## 📚 Wiki – Runbooks Disponíveis

A documentação completa está organizada na **Wiki do GitHub**, separada por temas e etapas operacionais.

### 🧠 Incidentes e Correções
- 🔗 [Ghost Node — Rename Incorreto de Node](../../wiki/Ghost-Node-%E2%80%94-Rename-Incorreto-de-Node)
- 🔗 [Diagnóstico Inicial](../../wiki/Diagnostico-Inicial)
- 🔗 [Procedimento de Correção](../../wiki/Procedimento-de-Correcao)

### ⚠️ Erros e Comportamentos Comuns
- 🔗 [Erros Comuns e Explicações](../../wiki/Erros-Comuns)

### ✅ Validação e Pós-Incidente
- 🔗 [Validação e Pós-Correção](../../wiki/Validacao-e-Pos-Correcao)

### 🛡️ Boas Práticas
- 🔗 [Boas Práticas e Prevenção](../../wiki/Boas-Praticas)

---

## ⚠️ Aviso Importante

> Os procedimentos descritos nesta wiki devem ser executados **somente por administradores com conhecimento em Linux e Proxmox VE**.

- ❌ Não execute comandos sem entender o impacto
- ❌ Não edite `/etc/pve` sem diagnóstico
- ❌ Não reinicie o host durante incidentes sem orientação clara

---

## 🧩 Escopo do Conteúdo

- Proxmox VE standalone
- Ambientes sem cluster (sem corosync)
- Pequenos clusters (quando aplicável)
- Incidentes envolvendo `/etc/pve`, hostname e metadados

---

## 📌 Boas Práticas Reforçadas

- Proxmox **não suporta rename de node em produção**
- Mudança de nome exige:
  - Reinstalação do host  
  **ou**
  - Cluster + migração de VMs
- Sempre manter backup de `/etc/pve`
- Documentar alterações de infraestrutura

---

## 📄 Licença

Este projeto é disponibilizado para fins educacionais e operacionais.  
Use por sua conta e risco em ambientes de produção.

---

## ✍️ Autor

**Hercules Rocha**  
Administrador de Sistemas | Infraestrutura | Virtualização  

---

## 🤝 Contribuições

Contribuições são bem-vindas via:
- Issues
- Pull Requests
- Sugestões de novos runbooks

Antes de contribuir, revise a Wiki e mantenha o padrão técnico adotado.
