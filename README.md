# 🛠️ Sistema de Suporte TI (HelpDesk)

![Java](https://img.shields.io/badge/Java_18-047857?style=for-the-badge&logo=openjdk&logoColor=white)
![Java Swing](https://img.shields.io/badge/Java_Swing-10B981?style=for-the-badge&logo=openjdk&logoColor=white)
![FlatLaf](https://img.shields.io/badge/FlatLaf_3.4-065F46?style=for-the-badge&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Maven](https://img.shields.io/badge/Maven-C71A36?style=for-the-badge&logo=apachemaven&logoColor=white)

## 📌 Sobre o Projeto

Este é um protótipo de sistema desktop criado para otimizar a abertura de chamados técnicos em ambientes corporativos (como operações de Call Center). A aplicação visa reduzir o tempo de resposta do suporte, capturando automaticamente os dados da máquina do usuário e enviando a solicitação diretamente para o banco de dados da equipe de TI.

O projeto foi desenvolvido com foco na aplicação de boas práticas de **Programação Orientada a Objetos (POO)** e persistência de dados utilizando **Java puro (JDBC)**.

---

## 💻 Tecnologias e Ferramentas

- **Linguagem:** Java 18
- **Gerenciador de Dependências:** Maven (`pom.xml`)
- **Interface Gráfica (GUI):** Java Swing
- **Estilização de UI:** FlatLaf 3.4 (*Look and Feel* moderno e flat)
- **Banco de Dados:** MySQL (`mysql-connector-j` 8.2.0)
- **Comunicação de Dados:** JDBC (*Java Database Connectivity*)

---

## ⚙️ Arquitetura e Padrões de Projeto

O código foi refatorado para fugir do acoplamento e estruturado no padrão **DAO (Data Access Object)**, dividindo as responsabilidades em quatro pacotes principais:

```text
src/main/java/
├── application/   # Camada visual (TelaSuporte.java) focada em interagir com o usuário e repassar objetos ao DAO
├── connection/    # ConnectionFactory.java para abertura e gerenciamento da conexão JDBC com o MySQL
├── dao/           # Encapsulamento da lógica de persistência e comandos SQL, isolando o banco da interface
└── model/         # Classes de domínio que representam os dados do negócio
```

---

## 🚀 Funcionalidades Principais

- **Captura Automática de Host:** Utilização da classe `InetAddress` para identificar e preencher automaticamente o nome da máquina na rede, evitando erros de digitação do usuário.
- **Interface Moderna:** Substituição do tema nativo do Java pelo **FlatLaf**, entregando uma experiência visual alinhada aos sistemas operacionais atuais (Windows 11).
- **Persistência Segura:** Uso de `PreparedStatement` nas transações com o banco MySQL para evitar vulnerabilidades como *SQL Injection*.

---

## 💻 Como Executar Localmente

1. **Clone o repositório:**
   ```bash
   git clone https://github.com/Gabrielvitori/sistema-helpdesk-java.git
   cd sistema-helpdesk-java
   ```

2. **Configure o banco de dados MySQL:**
   - Crie o banco `db_suporte` no seu MySQL local (`CREATE DATABASE db_suporte;`) com a tabela correspondente ao modelo de chamados.
   - Ajuste o usuário e senha em `src/main/java/connection/ConnectionFactory.java` conforme seu ambiente local (`jdbc:mysql://localhost:3306/db_suporte`).

3. **Compile e execute o projeto:**
   ```bash
   mvn clean compile
   ```
   Em seguida, execute a classe principal `application.TelaSuporte` pela sua IDE (IntelliJ IDEA / Eclipse / VS Code) ou via Maven:
   ```bash
   mvn exec:java -Dexec.mainClass="application.TelaSuporte"
   ```
