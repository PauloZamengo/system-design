# DNS

## O que eu acho que acontece

1. Digito google.com
    - O navegador busca o dominio digitado e o dns traduz isso para o IP
2. O navegador descobre o IP
    - Navegador obtém o IP
    - Navegador abre conexão TCP
    - Se HTTPS, realiza handshake TLS
    - Só então envia a requisição HTTP
3. Conecta ao servidor
    - o servidor está com esse ip exposto para receber a requisição
4. Recebe a página


## Dúvidas

- Como o IP é encontrado?
- Como o dns traduz para o ip?
- Quem sabe o IP?
- o ip está exposto para receber as requisições?
- O navegador guarda isso?

## Anotações do estudo

- É a lista telefônica da internet, convertendo google.com em IPs numéricos como 142.250.191.46
- 

## Como o DNS encontra o IP

1. Verifica cache local
2. Consulta servidor DNS configurado
3. Se necessário consulta Root Server
4. Consulta servidor TLD (.com)
5. Consulta servidor autoritativo
6. Recebe o IP
7. Retorna ao navegador

