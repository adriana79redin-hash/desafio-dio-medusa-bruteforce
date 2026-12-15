# Simulação de Ataque de Força Bruta com Medusa e Kali Linux

Este repositório documenta a prática de auditoria de segurança e testes de força bruta (Brute Force) e *Password Spraying* utilizando a ferramenta **Medusa** no **Kali Linux**, desenvolvido como desafio de projeto do Bootcamp Santander Cibersegurança (DIO).

## Objetivo
Compreender o funcionamento de ataques automatizados de quebra de credenciais em serviços de rede (como SSH, FTP, SMB e formulários web) em ambiente controlado, além de estruturar medidas eficazes de defesa e mitigação.

## Ambiente e Ferramentas
* **Sistema Operacional:** Kali Linux
* **Ferramenta Principal:** Medusa (auditoria modular e paralela de credenciais)
* **Arquivos Auxiliares:** Wordlists customizadas (`usuarios.txt` e `senhas.txt`)

## Metodologia e Comandos Utilizados

### 1. Criação das Wordlists
Para simular um cenário controlado sem sobrecarga de rede, foram criadas listas reduzidas de usuários e senhas comuns:
```bash
echo -e "kali\admin\root\teste" > usuarios.txt
echo -e "123456\senha\kali" > senhas.txt
```

### 2. Ataque de Força Bruta (Exemplo em Serviço SSH / FTP)
Utilizando o Medusa para testar combinações entre a lista de usuários e senhas contra o alvo:
```bash
medusa -h <IP_DO_ALVO> -U usuarios.txt -P senhas.txt -M ssh -t 4
```
* `-h`: Endereço IP do alvo em ambiente isolado.
* `-U`: Arquivo contendo a lista de usuários.
* `-P`: Arquivo contendo a wordlist de senhas.
* `-M`: Módulo do serviço testado (`ssh`, `ftp`, `smbnt`, `http`).
* `-t`: Número de threads simultâneas.

### 3. Password Spraying (Pulverização de Senhas)
Técnica utilizada para testar uma única senha comum contra vários usuários, evitando o bloqueio imediato de contas (*Account Lockout*):
```bash
medusa -h <IP_DO_ALVO> -U usuarios.txt -p "SenhaPadrao123" -M smbnt
```

## Medidas de Mitigação e Defesa
Para proteger serviços expostos contra ataques de força bruta identificados neste laboratório, recomenda-se:
1. **Autenticação Multifator (MFA):** Exigir um segundo fator além da senha inviabiliza o acesso mesmo que a credencial seja descoberta.
2. **Bloqueio Temporário de Conta (Account Lockout):** Configurar políticas para bloquear o IP ou usuário após um número limite de falhas consecutivas (ex: uso de **Fail2Ban** em servidores Linux).
3. **Política de Senhas Fortes:** Exigir complexidade mínima e proibir senhas previsíveis ou presentes em vazamentos conhecidos.
4. **Desativação de Autenticação por Senha no SSH:** Utilizar exclusivamente chaves criptográficas (par de chaves pública/privada) e desabilitar o login direto como `root`.

## Conclusão
A prática demonstrou a facilidade com que ferramentas automatizadas exploram credenciais fracas em serviços mal configurados, reforçando a importância de controles preventivos como MFA, chaves SSH e monitoramento de logs de autenticação.
