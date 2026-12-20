# keylogger

# 🛡️ Simulação de Malwares em Python: Ransomware e Keylogger

> ⚠️ **Aviso Legal (Disclaimer):** Este projeto foi desenvolvido exclusivamente para fins educacionais e de pesquisa em segurança cibernética. Todos os scripts foram testados em um ambiente isolado e controlado (máquina virtual/pasta de testes) utilizando arquivos fictícios. Não utilize este código para atividades maliciosas ou sem autorização expressa.

---

## 📋 Sobre o Projeto

Este repositório documenta a implementação prática e a análise de funcionamento de dois tipos comuns de malwares — **Ransomware** e **Keylogger** — desenvolvidos em Python. O objetivo principal é compreender como essas ameaças operam na prática, quais brechas técnicas e humanas exploram e como estruturar mecanismos eficazes de defesa e mitigação.

### 🎯 Objetivos de Aprendizagem
- Compreender a arquitetura e o fluxo de execução de um Ransomware e de um Keylogger.
- Identificar vulnerabilidades técnicas e vetores de engenharia social explorados por invasores.
- Desenvolver scripts funcionais em Python em ambiente seguro e controlado.
- Propor estratégias de prevenção, detecção e resposta a incidentes.

---

## 🗂️ Estrutura do Repositório

```text
├── malware/               # Scripts do Ransomware (criptografia e descriptografia)
│   ├── ransonware.py      # Script de criptografia e geração de chave
│   └── descriptografar.py # Script de recuperação dos arquivos (ajuste o nome conforme seu arquivo)
├── keylogger/             # Scripts do Keylogger (ajuste o nome da pasta conforme seu projeto)
│   └── keylogger.py       # Script de captura de teclas
├── images/                # Capturas de tela dos testes realizados em ambiente controlado
└── README.md              # Documentação técnica do projeto
```

---

## ⚙️ Funcionamento Técnico

### 1. Ransomware Simulado
O script utiliza criptografia simétrica (biblioteca `cryptography` com o módulo `Fernet`) para demonstrar o sequestro de dados:
1. **Geração de Chave:** Cria uma chave criptográfica única (`chave.key`) necessária para cifrar e decifrar os dados.
2. **Varredura de Arquivos:** Percorre o diretório de teste alvo, ignorando o próprio script e o arquivo da chave.
3. **Criptografia:** Lê o conteúdo original dos arquivos de teste e os sobrescreve com os dados criptografados, exibindo uma mensagem de resgate simulada.
4. **Descriptografia:** Utiliza a chave gerada para reverter o processo e restaurar os arquivos ao estado original.

### 2. Keylogger Simulado
O script monitora eventos de entrada do teclado para demonstrar a captura silenciosa de informações:
1. **Escuta de Eventos:** Utiliza bibliotecas de monitoramento de periféricos (como `pynput`) para interceptar cada tecla pressionada pelo usuário.
2. **Registro (Log):** Formata as teclas capturadas (tratando espaços, quebras de linha e teclas especiais) e as armazena em um arquivo de texto local (`log.txt`) ou envia de forma simulada.

---

## 🔍 Vulnerabilidades e Brechas Exploradas

Malwares raramente dependem apenas de falhas complexas de sistema; na maioria dos incidentes reais, eles exploram combinações de falhas técnicas e comportamentais:
- **Engenharia Social e Phishing:** Uso de e-mails falsos, anexos maliciosos (faturas, currículos, comprovantes) e links enganosos para induzir a vítima a executar o arquivo.
- **Falta de Privilégio Mínimo:** Usuários operando diariamente com contas de administrador permitem que scripts alterem ou criptografem arquivos críticos sem bloqueios.
- **Softwares Desatualizados:** Sistemas operacionais e aplicativos sem patches de segurança facilitam a execução remota de código e a escalada de privilégios.
- **Ausência de Monitoramento de Processos:** Execução de scripts não assinados em segundo plano sem alertar o usuário ou o sistema.

---

## 🛡️ Estratégias de Defesa e Prevenção

Para mitigar os riscos apresentados nas simulações, recomendam-se as seguintes camadas de proteção:

- **Contra Ransomware:**
  - **Backups Regulares e Isolados (Regra 3-2-1):** Manter cópias de segurança offline ou imutáveis garante a recuperação dos dados sem ceder a extorsões.
  - **Segmentação de Rede e Controle de Acesso:** Restringir permissões de escrita apenas às pastas estritamente necessárias para cada usuário.
- **Contra Keyloggers:**
  - **Autenticação Multifator (MFA):** Mesmo que uma senha seja capturada pelo registro de teclas, o invasor não conseguirá acessar a conta sem o segundo fator.
  - **Teclados Virtuais e Gerenciadores de Senhas:** O preenchimento automático evita a digitação física de credenciais sensíveis.
- **Defesa Geral:**
  - **EDR / Antivírus Atualizado:** Soluções modernas detectam comportamentos anômalos, como leitura/gravação em massa de arquivos (típico de ransomware) ou hooks de teclado (típico de keyloggers).
  - **Conscientização (Security Awareness):** Treinamento contínuo das equipes para identificar tentativas de phishing e engenharia social.

---

## 🚀 Como Executar os Testes (Ambiente Controlado)

1. Clone este repositório em uma **Máquina Virtual** ou pasta isolada:
   ```bash
   git clone https://github.com
   cd SEU-REPOSITORIO
   ```
2. Instale as dependências necessárias:
   ```bash
   pip install cryptography pynput
   ```
3. Crie arquivos fictícios (ex: `teste.txt`) dentro da pasta de destino antes de executar os scripts.

---

## 📸 Evidências dos Testes

*(Adicione aqui as capturas de tela salvas na pasta `/images` mostrando os arquivos antes e depois da criptografia, e o arquivo de log gerado pelo keylogger).*

```markdown
![Execução do Ransomware](images/teste_ransomware.png)
![Log do Keylogger](images/teste_keylogger.png)
```
