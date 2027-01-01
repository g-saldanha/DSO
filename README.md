# Claviculário: controle de chaves e veículos

Aplicação desktop em Java para controlar quem retira e devolve as chaves dos veículos de uma empresa. Trabalho em grupo da disciplina de Desenvolvimento de Sistemas Orientados a Objetos (INE5605), na UFSC, em 2017.

## O que faz

- Cadastra funcionários e veículos (carro, moto e caminhonete)
- Registra a retirada e a devolução de chaves
- Mostra o histórico de acessos
- Guarda os funcionários em arquivo, por serialização

## Organização

O código fica em `Trabalho2/src`, no pacote `br.ufsc.ine5605.grupo3`:

| Pacote | Conteúdo |
|---|---|
| `entidades` | Funcionário, veículos, chave e registro |
| `controladores` | Regras e acesso aos dados |
| `apresentacao` | Telas em modo texto |
| `apresentacaoJFrame` | Telas em Swing |

## Como executar

Com o JDK 8 ou mais novo:

```bash
mkdir -p out
find Trabalho2/src -name '*.java' > fontes.txt
javac -encoding UTF-8 -d out @fontes.txt
java -cp out br.ufsc.ine5605.grupo3.controladores.Claviculario
```

## Também neste repositório

`TCC_multiAspectClustering.ipynb` é um notebook de estudo sobre agrupamento de trajetórias com múltiplos aspectos, com dados do Foursquare. Usa Python, pandas, scikit-learn e Plotly. Os dados não estão incluídos.
