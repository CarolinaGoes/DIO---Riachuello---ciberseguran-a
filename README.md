# 🛡️ Cybersecurity Lab: Auditoria de Serviços com Medusa

## 📖 Sobre o Projeto
Este repositório documenta minha jornada de aprendizado no desafio prático da **DIO (Digital Innovation One)**. O foco aqui não é apenas a execução de ferramentas, mas o entendimento real de como ataques de força bruta funcionam em diferentes protocolos e, principalmente, como podemos nos defender deles.

O projeto simula um cenário de **Pentest (Teste de Intrusão)** controlado, utilizando o Kali Linux para auditar a força das credenciais em um ambiente vulnerável (Metasploitable 2).

---

## 🛠️ Tecnologias e Ferramentas
* **Kali Linux:** Sistema operacional focado em segurança ofensiva.
* **Medusa:** Ferramenta modular e veloz para ataques de força bruta (brute-force) via rede.
* **Metasploitable 2:** Máquina virtual intencionalmente vulnerável para fins educacionais.
* **VirtualBox:** Gerenciador de virtualização para isolamento da rede de teste.

---

## 🧠 Aprendizados e Reflexões

### 1. A Lógica do Ataque de Força Bruta
Durante os estudos, compreendi que ataques de força bruta não são apenas "tentativa e erro" aleatórios. Eles se dividem em estratégias específicas:
* **Ataque de Dicionário:** Utiliza listas de senhas pré-existentes (Wordlists). É eficiente contra usuários que utilizam senhas comuns.
* **Password Spraying:** Uma técnica sofisticada onde testamos uma senha comum contra vários usuários, evitando o bloqueio de contas por excesso de tentativas em um único perfil.

### 2. Análise de Protocolos
Pude analisar como diferentes serviços respondem a tentativas de autenticação:
* **FTP (Porta 21):** Um protocolo antigo que trafega dados em texto claro, facilitando não apenas o brute-force, mas também o sniffing de rede.
* **SMB (Porta 445):** Crucial em ambientes Windows. Aprendi que a enumeração correta de usuários é o primeiro passo para um ataque bem-sucedido neste serviço.

---

## 💻 Exemplos de Implementação (Documentação Técnica)

Abaixo, listo os comandos fundamentais que estudei e a explicação do que cada parâmetro faz, demonstrando o domínio da sintaxe da ferramenta.

### Auditoria de FTP
```bash
medusa -h 192.168.56.102 -u admin -P /usr/share/wordlists/rockyou.txt -M ftp

medusa -h 192.168.56.102 -U lista_usuarios.txt -p Senha123 -M smbnt

