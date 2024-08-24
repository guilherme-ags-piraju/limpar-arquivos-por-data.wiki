# PRJ002_CLEANING_FILES

## Visão Geral

O PRJ002_CLEANING_FILES é um script Python automatizado que auxilia na limpeza de arquivos antigos de um diretório específico, com base na data de modificação e no tamanho dos nomes dos arquivos. O objetivo principal é encontrar e excluir arquivos com nomes específicos de 40 caracteres e que tenham sido modificados há mais de um determinado número de dias.

## Funcionalidades

Listar Arquivos: Listagem de arquivos modificados antes de uma data limite e com nomes de exatamente 40 caracteres.
Excluir Arquivos: Excluir arquivos e suas respectivas pastas, conforme critérios de data de modificação e comprimento do nome.
Configurabilidade: Configuração simplificada através de um arquivo .ini.
Estrutura do Projeto

### PRJ002_CLEANING_FILES/

### │

### ├── README.md

### ├── config.ini

### ├── main.py

### └── app.py

## Arquivos Principais

config.ini: Arquivo de configuração que define o diretório base e a data limite para exclusão dos arquivos.
main.py: Script principal que contém a lógica de interface com o usuário e chama as funções necessárias.
app.py: Contém as funções que realizam a listagem e exclusão dos arquivos com base nas configurações fornecidas.

## Instalação

Clone este repositório em sua máquina local:
`git clone https://github.com/seu-usuario/PRJ002_CLEANING_FILES.git`

## Dependências

O projeto utiliza bibliotecas padrão do Python, então não é necessário instalar dependências adicionais.

## Configuração

### Antes de executar o script, ajuste o arquivo config.ini conforme suas necessidades:
[CONFIGURACOES]

local_arquivo = D:\Projetos\PRJ002\PRJ002_CLEANING_FILES\OMBR

data_modificacao = 30

local_arquivo: Caminho do diretório onde os arquivos e pastas a serem analisados estão localizados.
data_modificacao: Número de dias de modificação dos arquivos. Arquivos mais antigos que este número de dias serão considerados para exclusão.

## Execução

Para executar o script, utilize o comando:
`python main.py`

### Ao executar, você verá a interface de linha de comando que permitirá:

Listar arquivos no diretório
Apagar os arquivos
Sair do programa
Escolha a opção desejada e siga as instruções na tela.

## Funcionalidades Detalhadas
Listar Arquivos
Esta função (funcao_listador_arquivos) lista os arquivos e pastas que atendem aos critérios de exclusão, exibindo informações relevantes antes de qualquer ação de exclusão ser tomada.

## Excluir Arquivos
Esta função (funcao_filtrar_e_excluir) filtra e exclui os arquivos e pastas com base nas condições especificadas (data de modificação e comprimento do nome do arquivo).

## Histórico de Revisões:

v1.0 - 2024-08-23 - Guilherme Augusto

Criação do arquivo inicial

Validação das funções principais do programa

Testes na prática

Validação do programa

## Contribuindo

Sinta-se à vontade para abrir issues ou pull requests se encontrar problemas ou desejar adicionar novas funcionalidades.

Este README fornece uma introdução abrangente ao projeto, explicando como ele funciona, como configurá-lo e como usá-lo. Você pode ajustar os detalhes conforme necessário para melhor refletir as especificidades de seu projeto.