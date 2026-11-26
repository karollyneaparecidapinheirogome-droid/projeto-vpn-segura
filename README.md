# Implementação de Servidor VPN Gateway com WireGuard e Linux

Projeto prático de infraestrutura e cibersegurança voltado para a criação de um túnel criptografado (VPN), acesso remoto seguro e hardening de rede com firewall.

## 🎯 Objetivo do Projeto
Implementar e validar um gateway VPN funcional em ambiente virtualizado, garantindo criptografia de tráfego, controle rigoroso de portas e comunicação segura entre cliente e servidor.

## 🛠️ Tecnologias e Ferramentas Utilizadas
* **Sistema Operacional:** Debian GNU/Linux 13 (ambiente virtualizado via Oracle VirtualBox).
* **Protocolo VPN:** WireGuard (`wg0` configurado na porta `51820/udp`).
* **Acesso Remoto:** SSH (`ssh`) para administração segura do servidor gateway.
* **Segurança e Firewall:** UFW (*Uncomplicated Firewall*) ativo, com regras restritivas liberando apenas SSH (`22/tcp`) e WireGuard (`51820/udp`).

## ✅ Resultados e Validação Técnica
* **Túnel VPN Ativo:** Handshake estabelecido com sucesso (`latest handshake: Now`) e tráfego bidirecional validado (`3.22 MiB` recebidos / `19.29 MiB` enviados).
* **Endereçamento Virtual:** Atribuição de IP interno dedicado (`10.8.0.2/32`) para o peer autenticado por chaves criptográficas.
* **Firewall Operacional:** Regras de filtragem aplicadas para IPv4 e IPv6, bloqueando conexões não autorizadas.

## 📸 Evidência de Funcionamento
<img width="1600" height="1204" alt="Image 2026-11-15 at 17 07 29" src="https://github.com/user-attachments/assets/598b3603-ff0c-49de-a26d-d38767be5281" />
