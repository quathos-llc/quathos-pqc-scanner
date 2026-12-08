# Quathos PQC — scanner local

O scanner do [Quathos PQC](https://pqc.quathos.com): faz o inventário criptográfico de um código, de servidores e de endpoints, onde eles estão, e grava um CycloneDX (CBOM). Ele só lê: não executa o código, não testa nem enfraquece a criptografia e não envia nada a lugar nenhum. O que você manda ao Quathos PQC é só o inventário (algoritmo, arquivo e linha, sem trecho de código).

The Quathos PQC local scanner: builds the cryptographic inventory of code, servers and endpoints where they are, and writes a CycloneDX CBOM. It only reads; it sends nothing anywhere.

## Uso

Precisa só de Python 3.9 ou mais novo. Baixe `quathos-pqc-scan.pyz` da [última versão](../../releases), confira o SHA-256 publicado ao lado e rode:

```bash
python3 quathos-pqc-scan.pyz scan /caminho/do/codigo -o cbom.json
python3 quathos-pqc-scan.pyz --help
```

No GitHub, o workflow que o painel do Quathos PQC mostra em Integrações roda este scanner no runner do seu repositório e sobe só o inventário.

Uma linha que só cita um algoritmo (um rótulo, um dado de exemplo) pode ser marcada com `quathos-pqc: ignore` num comentário: ela é contada como descartada, não como uso.

## Licença

Apache-2.0. Veja [LICENSE](LICENSE) e [NOTICE](NOTICE).
