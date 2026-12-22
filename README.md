# mini-mall-renovacoes

Renovações de licença do [mini-mall](https://github.com/igorttosta/mini-mall-app), o sistema de caixa e gestão para pequenos comércios. O sistema instalado na loja lê este repositório e renova a licença sozinho, sem o cliente trocar a chave.

> Os arquivos daqui são gerados por um aplicativo. Não é preciso baixar nem editar nada.

## Como funciona

```mermaid
flowchart LR
    A[App de licenças<br/>Android] -->|assina e publica| B[(Este repositório)]
    B -->|consulta diária| C[mini-mall<br/>na loja]
    C -->|confere a assinatura| D[Licença renovada]
```

1. O app de licenças assina a renovação e publica o arquivo do computador.
2. Uma vez por dia, o mini-mall procura o arquivo com o código daquele computador.
3. Se a assinatura for válida e a renovação for a mais recente, a nova validade passa a valer.

Sem internet, a loja continua vendendo dentro da validade e da tolerância. A renovação entra quando a conexão voltar.

## Formato

Cada computador tem um arquivo `<código>.txt`, com uma única linha:

```text
MMR1.<dados em base64url>.<assinatura>
```

| Campo | Conteúdo |
|---|---|
| `v` | Versão do formato |
| `maquina` | Código do computador |
| `validade` | Data até quando a licença vale |
| `carencia` | Dias de tolerância depois do vencimento |
| `emitidaEm` | Data e hora da emissão |

## Por que é público

- **Sem dados pessoais:** os arquivos não têm nome de cliente, loja nem contato.
- **Protegido por assinatura:** cada renovação é assinada com Ed25519. A chave privada não fica aqui, e o mini-mall recusa arquivos alterados ou feitos para outro computador.

---

Desenvolvido por [Igor Tosta](https://github.com/igorttosta)
