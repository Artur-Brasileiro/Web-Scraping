# Web scraping: o volume da usina de Três Marias (CEMIG)

Um programa em Python que entra na página da [usina de Três Marias](https://www.cemig.com.br/usina/tres-marias/)
no site da CEMIG, copia a tabela com o nível do reservatório e desenha como o **volume
útil** mudou ao longo do tempo. *Web scraping* é isso: ler uma página como uma pessoa
leria, só que de forma automática.

<p align="center">
  <img src="grafico_volume_util.png" width="680" alt="Gráfico de linha do volume útil do reservatório de Três Marias, que cai de forma contínua de cerca de 72% para cerca de 53% no período da tabela">
</p>

Atividade prática avaliativa da faculdade.

## Os passos

1. **Baixar a página** com `requests` (com um cabeçalho de navegador comum, para o site
   responder normalmente).
2. **Achar a tabela** no HTML com o `BeautifulSoup`.
3. **Copiar** os cabeçalhos e as linhas da tabela.
4. **Montar uma tabela** do `pandas` com esses dados.
5. **Limpar:** datas no formato brasileiro (dd/mm/aaaa) e números com vírgula viram data
   e número de verdade.
6. **Desenhar** o gráfico de linha do "VOL. ÚTIL FINAL (%)" com o `matplotlib`.

## Como rodar

```bash
pip install requests beautifulsoup4 pandas matplotlib jupyter
jupyter notebook scraping_cemig.ipynb
```

O resultado depende do site da CEMIG estar no ar e com a tabela no mesmo formato; se a
página mudar, o passo 2 precisa de ajuste.

## Estrutura

```
Web-Scraping/
├── scraping_cemig.ipynb      # os seis passos, explicados
└── grafico_volume_util.png   # o gráfico gerado
```
