Simulação de Ransomware e Keylogger com Python — Bootcamp Santander & DIO

«⚠️ Aviso Legal e Ético: Este projeto possui finalidade exclusivamente educacional. As atividades foram desenvolvidas com o objetivo de estudar o funcionamento de ameaças cibernéticas em ambientes controlados. A utilização dessas técnicas em dispositivos ou sistemas sem autorização é ilegal e antiética.»

---

📌 Sobre o Projeto

Este projeto foi desenvolvido como parte dos desafios práticos do Bootcamp de Cibersegurança Santander & DIO.

O objetivo é explorar conceitos relacionados ao funcionamento de dois tipos de ameaças digitais: Ransomware e Keylogger, compreendendo suas características, formas de atuação e possíveis riscos para a segurança da informação.

Além da parte prática, o projeto busca demonstrar a importância de identificar comportamentos suspeitos e conhecer medidas de prevenção e proteção contra ataques cibernéticos.

🛠️ Ambiente de Desenvolvimento

- Sistema Operacional: Kali Linux (VirtualBox)
- Linguagem de Programação: Python 3
- Editor de Código: Visual Studio Code
- Bibliotecas e ferramentas utilizadas:
  - "cryptography (Fernet)" — utilizada para estudar criptografia simétrica.
  - "pynput" — utilizada para trabalhar com eventos do teclado.
  - "smtplib" e "email.mime.text" — recursos para comunicação via e-mail.
  - "threading" — utilizado para compreender a execução de tarefas em segundo plano.
  - "os" — utilizado para manipulação e navegação de diretórios.

---

📂 Estrutura do Repositório

.
├── ransomware/
│   ├── ransomware.py
│   ├── descriptografar.py
│   └── test_files/
├── keylogger/
│   ├── keylogger_txt.py
│   └── keylogger_email.py
├── images/
├── .gitignore
└── README.md

🧪 Atividades Desenvolvidas

1. Simulação de Ransomware

Nesta etapa, foi estudado o funcionamento básico de um ransomware, utilizando a biblioteca "cryptography" e o método de criptografia simétrica Fernet.

Principais conceitos trabalhados:

- Geração e utilização de chaves criptográficas.
- Leitura e manipulação de arquivos.
- Funcionamento da criptografia e descriptografia.
- Compreensão do impacto desse tipo de ameaça sobre os dados.
- Importância de manter cópias de segurança.

Os testes foram direcionados a arquivos fictícios em um diretório específico de laboratório.

2. Simulação de Keylogger

Nesta etapa, foram estudados os conceitos relacionados ao monitoramento de entradas do teclado utilizando Python e a biblioteca "pynput".

Foram abordadas duas possibilidades:

- Registro local: estudo do funcionamento do registro de eventos do teclado em arquivos de texto.
- Comunicação por e-mail: compreensão dos conceitos de transmissão de informações por SMTP e execução periódica de tarefas.

A atividade permitiu entender os riscos relacionados à captura indevida de informações e à exposição de dados pessoais.

---

🛡️ Segurança e Medidas de Proteção

Durante o desenvolvimento do projeto, foi possível compreender a importância de algumas medidas para proteger sistemas contra ameaças digitais.

Entre as principais estão:

- Antivírus e EDR: ferramentas capazes de identificar atividades suspeitas e comportamentos associados a malwares.
- Firewall: controle das conexões de rede e bloqueio de comunicações não autorizadas.
- Backups: manutenção de cópias de segurança para possibilitar a recuperação de arquivos.
- Ambientes isolados: utilização de máquinas virtuais para realizar testes com maior segurança.
- Menor privilégio: limitar as permissões concedidas a usuários e programas.
- Autenticação multifator (MFA): adicionar uma camada extra de proteção às contas.
- Conscientização digital: reconhecer tentativas de phishing, arquivos suspeitos e possíveis golpes virtuais.

📚 Aprendizados

A realização deste projeto proporcionou contato prático com conceitos importantes da área de cibersegurança, como:

- Fundamentos de criptografia simétrica utilizando Python.
- Manipulação de arquivos e diretórios.
- Funcionamento de eventos do teclado.
- Conceitos de comunicação via SMTP.
- Importância do gerenciamento seguro de informações e credenciais.
- Identificação de possíveis comportamentos maliciosos.
- Aplicação de conceitos de prevenção e defesa cibernética.

O desafio também contribuiu para ampliar minha compreensão sobre segurança da informação e sobre a importância da atuação defensiva na proteção de sistemas.

---

👤 Autor

Gustavo Henrique Peres de Souza

Projeto desenvolvido como parte do Bootcamp de Cibersegurança Santander & DIO.

"GitHub" (https://github.com/Guxt4P)
