# teste-medusa-dvwa
Testando o Medusa no Kali Linux contra o login do DVWA
# teste-medusa-dvwa

Acompanhei as aulas do desafio e fui montando o laboratório aqui no computador, seguindo os passos do curso no VirtualBox em rede host-only, com o Kali Linux e o Metasploitable alvo (`192.168.56.101`) 

![VirtualBox]

## O que tem aqui

```
teste-medusa-dvwa/
├── README.md
├── wordlists/
│   ├── users.txt
│   ├── pass.txt
│   ├── smb_users.txt
│   └── senhas_spray.txt
└── images/
```

## Como as etapas do desafio entraram no meu teste

- **Reconhecimento:** como o ambiente já estava montado nas minhas VMs locais na rede host-only, não fiz coleta externa — fui direto para os endereços e serviços da própria bancada.
- **Escaneamento e enumeração:** conferi o IP do Metasploitable alvo (`192.168.56.101`) e testei listagem de compartilhamentos com `smbclient -L //192.168.56.101 -U msfadmin`, além de entender melhor como o Medusa funciona
- **Análise de vulnerabilidades:** observei o comportamento da autenticação nos testes e o quanto a configuração do comando influencia o resultado, usando as credenciais passadas e as que eu precisava para validar o projeto.
- **Exploração:** rodei os testes com o Medusa seguindo o que vi na aula e fui ajustando para entender o que estava acontecendo; não avancei para pós-exploração nem outros caminhos porque ainda estou no começo e prefiro manter tudo bem contido
  
- **Documentação:** é este `README.md`, reunindo os comandos que executei e o que deu para aprender com cada tentativa

## A confusão com os vários `[SUCCESS]` no `-M http`

Quando rodei o comando com `-M http`, `PAGE`, `FORM` e `FAIL`:

```
medusa -h 192.168.56.101 -U users.txt -P pass.txt -M http \
  -m PAGE:'dvwa/login.php' \
  -m FORM:'username=^USER^&password=^PASS^&Login=Login' \
  -m 'FAIL=Login failed' -t 6
```

![Teste inicial com Medusa -M http]

No começo, ver aquele monte de `[SUCCESS]` na tela me confundiu bastante. Fui pesquisar e ler melhor o que estava acontecendo e percebi que precisava entender melhor os parâmetros do módulo antes de sair confiando no resultado — apareceram vários `WARNING: Invalid method` para `PAGE`, `FORM` e `FAIL`, sinal de que o módulo `http` não estava tratando aquilo como eu imaginava.

## Teste com `-M smbnt` e enumeração SMB

Também testei o `smbclient` contra `192.168.56.101` para ver os compartilhamentos disponíveis (`print$`, `tmp`, `opt`, `IPC$`, `ADMIN$`, `msfadmin`) e rodei um password spray com o módulo `smbnt`

![Enumeração SMB e IP]

```
medusa -h 192.168.56.101 -U smb_users.txt -P senhas_spray.txt -M smbnt -t 2 -T 50
```

![Password spray com Medusa -M smbnt]

Nesse teste, `msfadmin` com `msfadmin` retornou `[SUCCESS] (ADMIN$ - Access Allowed)`.

## Limitações, cuidados e o que eu gostaria de testar

Eu até gostaria de testar de outras maneiras para aprofundar o que aprendi nas aulas, mas a minha limitação de conhecimento ainda não me permite ir muito além com segurança — e honestamente, tenho receio de fazer algo errado ou que não seja permitido. Por isso prefiro ficar só aqui por enquanto, dentro do que é seguro e autorizado

Pelo que vi até aqui, dois pontos chamam atenção: não dá para aceitar `[SUCCESS]` de ferramenta sem conferir o que o serviço realmente devolve, e senhas padrão ou fracas continuam sendo o caminho mais direto quando não há bloqueio ou boa política de autenticação.

## Ainda o melhor a se fazer é>

- Trocar senhas padrão e exigir senhas fortes.
- Limitar tentativas de autenticação e monitorar falhas repetidas.
- Restringir acessos administrativos e compartilhamentos apenas a quem realmente precisa deles.

Prints da tela nos PNG's
