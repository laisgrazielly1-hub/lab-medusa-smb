# Teste de força bruta no SMB com Medusa e Kali Linux

Esse repositório é a minha documentação do desafio prático do Bootcamp Santander Cibersegurança (DIO). A ideia foi montar um laboratório simples e isolado para entender na prática como funcionam ataques de força bruta em senhas fracas, especificamente no protocolo SMB, e depois ver como validar o acesso e proteger o ambiente.

Tudo foi feito apenas em ambiente local (VMs no VirtualBox), sem qualquer alvo real.

## O que usei no laboratório

- VirtualBox com rede interna (Host-Only) para isolar as máquinas
- Kali Linux (máquina de ataque)
- Metasploitable 2 (máquina alvo)
- Medusa (para testar as combinações de usuário e senha)
- smbclient (para confirmar se o acesso realmente funcionou)

## Passo a passo do que fiz

### 1. Wordlists

Criei duas listas bem simples dentro da pasta `wordlists/`: uma com nomes de usuário (`users.txt`) e outra com senhas comuns (`passwords.txt`). Em um cenário real essas listas são bem maiores, mas para o teste no laboratório já dá para ver a ferramenta trabalhando.

### 2. Ataque com o Medusa no SMB

Com o IP do Metasploitable 2 identificado na rede interna, rodei o Medusa usando o módulo `smbnt` e algumas threads em paralelo (`-t 4`) para agilizar:

    medusa -h <IP_DO_ALVO> -U wordlists/users.txt -P wordlists/passwords.txt -M smbnt -t 4

Aqui basta substituir `<IP_DO_ALVO>` pelo IP que a VM do Metasploitable 2 pegou no seu VirtualBox.

### 3. Confirmação com smbclient

Um ponto importante que vi no curso é não confiar cegamente no resultado da ferramenta, porque às vezes rola falso-positivo. Então, depois de pegar uma credencial na saída do Medusa, testei o acesso direto com o `smbclient`:

    smbclient -L //<IP_DO_ALVO> -U <USUARIO>
    smbclient //<IP_DO_ALVO>/<COMPARTILHAMENTO> -U <USUARIO>

Quando listou e abriu o compartilhamento sem erro, deu para ter certeza de que a senha estava certa.

## O que aprendi com o teste

- Senha fraca continua sendo uma brecha enorme. Mesmo com ferramentas antigas e simples como o Medusa, se o serviço estiver exposto e mal configurado, o acesso cai rápido.
- Em aplicações web atuais é bem mais difícil fazer isso do jeito tradicional por causa de bloqueio de tentativas, rate limit, CAPTCHA e WAF.
- Sempre vale validar o achado manualmente para não colocar falso-positivo em um relatório.

## Como evitar esse tipo de ataque

- Usar senhas fortes e não repetir a mesma senha em serviços diferentes.
- Ativar MFA sempre que possível.
- Limitar tentativas de login e bloquear temporariamente contas após vários erros.
- Não deixar o SMB aberto à toa; restringir por firewall ou VPN e dar permissão só para quem realmente precisa.
- Acompanhar logs de autenticação para perceber picos de erro de login.

## Organização do repositório

    .
    ├── README.md
    ├── wordlists/
    │   ├── users.txt
    │   └── passwords.txt
    └── images/
