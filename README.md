# Laboratório de Ataques de Força Bruta com Kali Linux e Medusa

## 1. Introdução

Este projeto tem como objetivo demonstrar, em um ambiente controlado e isolado, o funcionamento de ataques de força bruta (*Brute Force*) e *Password Spraying*, utilizando Kali Linux e a ferramenta Medusa.

A atividade foi desenvolvida como parte de um desafio prático da Digital Innovation One (DIO), com o propósito de explorar vulnerabilidades relacionadas à autenticação, compreender técnicas de ataques automatizados contra serviços e aplicações e identificar medidas de prevenção e mitigação.

Os experimentos foram realizados em máquinas virtuais, utilizando ambientes intencionalmente vulneráveis, garantindo que os testes permanecessem restritos ao laboratório.

## 2. Objetivos

- Compreender o funcionamento de ataques de força bruta e Password Spraying.
- Utilizar a ferramenta Medusa para auditoria de autenticação.
- Identificar riscos relacionados a mecanismos de autenticação vulneráveis.
- Avaliar diferentes cenários envolvendo serviços FTP, SMB e aplicações Web.
- Analisar os resultados dos testes e propor medidas de mitigação.
- Documentar procedimentos e evidências técnicas de forma organizada.

## 3. Ambiente de laboratório

O laboratório foi construído utilizando máquinas virtuais no VirtualBox, com uma rede isolada para permitir a comunicação entre os ambientes de teste.

### Tecnologias utilizadas

| Tecnologia | Finalidade |
|---|---|
| Kali Linux | Sistema operacional utilizado para os testes de segurança. |
| Medusa | Ferramenta para auditoria automatizada de autenticação. |
| Metasploitable 2 | Máquina virtual intencionalmente vulnerável para testes. |
| DVWA | Aplicação Web vulnerável utilizada para estudos de segurança. |
| VirtualBox | Plataforma de virtualização. |

### Configuração da rede

As máquinas virtuais foram configuradas em uma rede isolada do ambiente externo, permitindo a comunicação entre os sistemas envolvidos nos experimentos.

**Informações do laboratório:**

- IP do Kali Linux: [INSERIR IP]
- IP do Metasploitable 2: [INSERIR IP]
- Rede configurada: [INSERIR TIPO DE REDE]
- Aplicação DVWA: [INSERIR ENDEREÇO LOCAL]

## 4. Fundamentação teórica

### 4.1 Brute Force

O ataque de força bruta consiste na realização de múltiplas tentativas de autenticação utilizando diferentes combinações de usuários e senhas, com o objetivo de identificar credenciais válidas.

Esse tipo de ataque pode explorar senhas fracas, reutilizadas ou padrões previsíveis de autenticação.

### 4.2 Password Spraying

O Password Spraying é uma técnica na qual uma mesma senha, geralmente comum ou previsível, é testada contra diferentes contas de usuário.

Diferentemente da força bruta tradicional, que pode concentrar diversas tentativas em uma única conta, essa abordagem distribui as tentativas entre diferentes usuários, podendo dificultar a identificação de comportamentos suspeitos quando os mecanismos de monitoramento são insuficientes.

### 4.3 Medusa

O Medusa é uma ferramenta de código aberto utilizada para auditoria de autenticação em diferentes serviços de rede.

Sua arquitetura modular permite avaliar mecanismos de autenticação em serviços compatíveis, sendo útil em testes controlados de segurança e identificação de políticas de credenciais inadequadas.

## 5. Metodologia e cenários de teste

Os experimentos foram organizados em três cenários, contemplando diferentes mecanismos de autenticação.

### 5.1 Cenário 1 — Autenticação FTP

**Objetivo:** Avaliar a segurança do mecanismo de autenticação FTP presente no ambiente Metasploitable 2.

**Procedimento:**
- Identificação do serviço FTP disponível no laboratório.
- Verificação da disponibilidade do serviço.
- Preparação de credenciais fictícias para os testes.
- Avaliação controlada do mecanismo de autenticação.
- Registro dos resultados e evidências.

**Resultado observado:**

[DESCREVER SE HOUVE IDENTIFICAÇÃO DE CREDENCIAIS VÁLIDAS, FALHAS DE AUTENTICAÇÃO OU OUTROS RESULTADOS.]

**Análise:**

O cenário permitiu observar os riscos associados à utilização de credenciais fracas e à ausência de mecanismos adequados de proteção contra tentativas repetidas de autenticação.

### 5.2 Cenário 2 — Formulário de autenticação Web (DVWA)

**Objetivo:** Avaliar a resistência de um formulário Web de autenticação contra tentativas automatizadas de login.

**Procedimento:**
- Configuração e acesso à aplicação DVWA.
- Seleção do nível de segurança utilizado no experimento.
- Preparação de credenciais fictícias.
- Avaliação do comportamento do formulário diante de tentativas de autenticação.
- Registro das respostas da aplicação.

**Resultado observado:**

[DESCREVER O COMPORTAMENTO DO FORMULÁRIO E OS RESULTADOS OBTIDOS.]

**Análise:**

O experimento demonstrou a importância de implementar mecanismos de proteção em formulários de autenticação, especialmente controles contra automação, limitação de tentativas e monitoramento de acessos suspeitos.

### 5.3 Cenário 3 — Password Spraying em SMB

**Objetivo:** Estudar os riscos associados à autenticação SMB e à utilização de credenciais fracas em múltiplas contas.

**Procedimento:**
- Identificação do serviço SMB no ambiente de laboratório.
- Análise das informações de usuários disponíveis no ambiente.
- Preparação de credenciais fictícias.
- Avaliação controlada do mecanismo de autenticação.
- Registro dos resultados obtidos.

**Resultado observado:**

[DESCREVER OS RESULTADOS DA ENUMERAÇÃO E DA AVALIAÇÃO DE AUTENTICAÇÃO.]

**Análise:**

O cenário permitiu compreender como a utilização de senhas previsíveis em diferentes contas pode representar um risco para ambientes corporativos, especialmente quando não existem políticas adequadas de autenticação e monitoramento.

## 6. Medidas de mitigação

A partir dos cenários estudados, foram identificadas as seguintes medidas de segurança:

| Risco identificado | Medida de mitigação |
|---|---|
| Senhas fracas ou previsíveis | Implementar políticas de senhas fortes e bloqueio de senhas comprometidas. |
| Tentativas repetidas de autenticação | Aplicar limitação de tentativas e mecanismos de bloqueio progressivo. |
| Ataques automatizados em formulários Web | Implementar rate limiting, CAPTCHA adaptativo e MFA. |
| Exposição de serviços FTP | Substituir FTP sem criptografia por SFTP ou FTPS, conforme a necessidade. |
| Exposição desnecessária do SMB | Restringir o acesso por firewall e segmentação de rede. |
| Tentativas distribuídas entre contas | Monitorar padrões de autenticação e implementar detecção de Password Spraying. |
| Ausência de visibilidade sobre autenticações | Centralizar logs e utilizar ferramentas SIEM para monitoramento e correlação de eventos. |

## 7. Monitoramento e detecção

Além da perspectiva ofensiva, os cenários estudados permitem compreender quais comportamentos devem ser monitorados por equipes de segurança.

Alguns indicadores relevantes são:

- Aumento anormal de falhas de autenticação.
- Múltiplas tentativas de acesso em diferentes contas.
- Tentativas de autenticação originadas de um mesmo endereço IP.
- Acessos bem-sucedidos após uma sequência de falhas.
- Tentativas de acesso a serviços fora do padrão habitual.

Em ambientes corporativos, ferramentas SIEM, como Wazuh, IBM QRadar e Microsoft Sentinel, podem auxiliar na centralização, correlação e análise desses eventos.

## 8. Evidências

As capturas de tela dos experimentos estão organizadas no diretório `images/` deste repositório.

As evidências documentam as etapas de configuração do ambiente, identificação dos serviços, execução dos testes e resultados observados.

**Evidências sugeridas para organização:**

- Configuração das máquinas virtuais.
- Comunicação entre Kali Linux e Metasploitable 2.
- Identificação dos serviços disponíveis.
- Testes de autenticação FTP.
- Testes realizados na aplicação DVWA.
- Avaliação do serviço SMB.
- Resultados e validações finais.

## 9. Conclusão

O desenvolvimento deste laboratório proporcionou uma compreensão prática sobre ataques de força bruta e Password Spraying, demonstrando como mecanismos de autenticação podem ser explorados quando não possuem controles de segurança adequados.

A utilização do Kali Linux e do Medusa permitiu estudar técnicas de auditoria de credenciais em diferentes serviços, enquanto os ambientes Metasploitable 2 e DVWA forneceram uma infraestrutura controlada para a realização dos experimentos.

Além da perspectiva ofensiva, o projeto reforçou a importância de mecanismos preventivos e defensivos, como políticas de senhas, autenticação multifator, limitação de tentativas, segmentação de rede e monitoramento contínuo de eventos.

Conclui-se que a segurança dos mecanismos de autenticação depende não apenas da complexidade das credenciais, mas também da implementação de controles capazes de prevenir, identificar e responder a tentativas de acesso não autorizado.

## 10. Referências

- Kali Linux. Disponível em: https://www.kali.org/
- Medusa. Documentação oficial: http://www.foofus.net/jmk/medusa/medusa.html
- Damn Vulnerable Web Application (DVWA). Disponível em: http://www.dvwa.co.uk/
- Nmap Network Scanning. Disponível em: https://nmap.org/book/
- Digital Innovation One (DIO). Desafio: Criando um Ataque Brute Force de senhas com Medusa e Kali Linux.

---

**Aviso:** Todos os experimentos descritos neste projeto foram destinados a fins educacionais e realizados em ambiente de laboratório controlado, com sistemas intencionalmente vulneráveis.
