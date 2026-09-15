# Desafio de Projeto #2 do curso da DIO Santander Cibersegurança 2025

## Simulação de Ransomware e Keylogger (Ambiente Educacional)

Este repositório contém o desenvolvimento e a estruturação de um laboratório prático voltado para estudos de **Segurança Ofensiva e Defensiva**, demonstrando o funcionamento conceitual de ameaças comuns como **Ransomware** e **Keyloggers** desenvolvidos em Python. O objetivo principal é a conscientização técnica, análise de comportamento de malwares e estudo de métodos de mitigação.

---

## 🛠️ Estrutura do Repositório

```text
├── Keylogger/
│   ├── keylogger.py            # Script básico de captura de teclas
│   ├── keylogger_email.py      # Script de keylogger com exfiltração por e-mail
│   └── log.txt                 # Arquivo de registro de teclas capturadas
├── Malware/
│   ├── test_files/             # Arquivos de teste isolados (dados e senhas)
│   ├── ransomware.py           # Script de criptografia simulada de arquivos
│   ├── descriptografar.py      # Script para reversão da criptografia (chave simétrica)
│   ├── chave.key               # Chave de criptografia gerada
│   └── LEIA ISSO.txt           # Nota de resgate simulada
├── README.md                   # Documentação do projeto
└── ...
```

### 🔍 Visão Geral dos Módulos

#### 1. Módulo Ransomware (`/Malware`)
Simula o ciclo de vida básico de um ransomware voltado a arquivos locais de teste:
* **Criptografia (`ransomware.py`):** Varre diretórios de testes específicos, lê os arquivos confidenciais ou de texto e aplica criptografia simétrica utilizando bibliotecas de manipulação de chaves.
* **Nota de Resgate (`LEIA ISSO.txt`):** Simula o aviso de extorsão deixado tipicamente na máquina comprometida.
* **Descriptografia (`descriptografar.py`):** Utiliza a chave gerada (`chave.key`) para reverter o processo de criptografia de forma controlada nos arquivos de testes.

#### 2. Módulo Keylogger (`/Keylogger`)
Demonstra técnicas de monitoramento de entradas de teclado:
* **Captura Local (`keylogger.py`):** Utiliza escutas de eventos de teclado para registrar em texto plano (`log.txt`) as teclas digitadas no sistema.
* **Exfiltração (`keylogger_email.py`):** Evolução do script básico que empacota e envia os logs capturados para um endereço de e-mail configurado pelo atacante.

---

### 🛡️ Mitigação e Defesa Cibernética
O estudo de ameaças simuladas é essencial para a criação de barreiras de segurança eficientes. Medidas preventivas comuns contra esses ataques incluem:

* **Backup Regular e Isolado (Air-Gapped):** A principal defesa contra ransomware, garantindo recuperação de dados sem necessidade de pagamento de resgates.
* **Monitoramento de Endpoints (EDR/Antivírus):** Ferramentas comportamentais capazes de detectar varreduras em massa de arquivos e criptografia súbita.
* **Princípio do Menor Privilégio:** Restringir permissões de escrita em pastas críticas do sistema para contas de usuários comuns.
* **Análise de Tráfego de Rede:** Bloqueio de conexões suspeitas de saída (exfiltração de dados por portas não padronizadas em keyloggers).

---

### ⚠️ Aviso Legal (Disclaimer)
> Este repositório foi desenvolvido estritamente para fins educacionais, de pesquisa acadêmica e de testes de segurança autorizados em laboratórios isolados. A execução de códigos de ransomware ou spyware em redes de produção ou sem consentimento explícito é estritamente ilegal. O autor não se responsabiliza pelo uso indevido do código disponibilizado.
