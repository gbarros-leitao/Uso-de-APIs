# Coleta de Dados da Taxa SELIC - API Banco Central
Este projeto consiste em um script Python automatizado para extrair dados históricos da taxa SELIC (Série 11) diretamente do Sistema Gerenciador de Séries Temporais (SGS) do Banco Central do Brasil. O script realiza o consumo da API, o tratamento dos tipos de dados e a exportação para um arquivo CSV estruturado.

## Funcionalidades
- ``Consumo de API``: Faz requisições HTTP para o endpoint do Banco Central.

- ``Processamento de Dados``: Utiliza a biblioteca pandas para converter strings em formatos numéricos e de data (datetime).

- ``Automação de Diretórios``: Verifica a existência e cria automaticamente a estrutura de pastas necessária para salvar os arquivos.

- ``Exportação: Gera um arquivo`` .csv codificado em utf-8-sig (compatível com Excel).

## Tecnologias Utilizadas
- [Python 3.x](https://www.python.org/)

- [Pandas](https://pandas.pydata.org/): Manipulação e análise de dados.

- [Requests](https://requests.readthedocs.io/en/latest/): Biblioteca HTTP para Python.

- [Pathlib](https://docs.python.org/3/library/pathlib.html): Manipulação de caminhos de arquivos de forma orientada a objetos.
## Pré-requisitos
### Antes de executar o script, você precisará instalar as bibliotecas necessárias. Você pode fazer isso via terminal/cmd utilizando o pip:
````Bash
pip install pandas requests
````
## Configuração e Uso
- ``Caminho de Saída``: No script, a variável out_dir está configurada para o caminho:
"Uso_APSi\Uso de APIs".

- ``Período de Consulta``: O script está configurado para buscar dados entre 01/01/2024 e 20/03/2024. Você pode alterar as variáveis no dicionário parametros para o período desejado.

- ``Execução``:
````Bash
python nome_do_seu_arquivo.py
````

## Estrutura dos Dados
#### O arquivo CSV gerado contém as seguintes colunas 
| Coluna |            Descrição                  | Tipo de Dado |
|--------|---------------------------------------|--------------|
|  data  | Data da apuração (formato AAAA-MM-DD) |   Datetime   |
|  valor |       Valor da taxa SELIC no dia      |     Float    |

## Notas do Desenvolvedor
1. O uso de timeout=30 na requisição garante que o script não fique travado caso a API do Banco Central esteja instável.

2. O encoding utf-8-sig foi escolhido para garantir que caracteres especiais e a formatação de colunas sejam abertos corretamente no Microsoft Excel.
