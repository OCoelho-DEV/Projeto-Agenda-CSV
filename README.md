# Agenda CSV

Agenda de contatos para o terminal, feita em **Python**. Cadastre, busque, edite e apague contatos, com salvamento automático em arquivo CSV e opção de importar e exportar listas.

> Projeto de estudo para praticar funções, decoradores, dicionários, leitura e escrita de arquivos e tratamento de erros em Python.

## Funcionalidades

- **Listar** todos os contatos de uma vez.
- **Buscar** um contato pelo nome.
- **Adicionar e editar** contatos com nome, telefone, e-mail e endereço. O nome é o identificador: ao salvar um contato com um nome que já existe, os dados dele são atualizados.
- **Remover** contatos.
- **Salvamento automático:** depois de adicionar, editar ou remover, a agenda é salva em `Projeto_Agenda_Solyd/database.csv` e carregada de novo quando o programa abre.
- **Exportar** a agenda para um arquivo CSV com o nome que você escolher.
- **Importar** contatos de um arquivo CSV.
- **Validação e tratamento de erros:** um decorador confere se os dados recebidos são texto, e a importação e a exportação tratam problemas como arquivo não encontrado ou linhas fora do formato.
- **Terminal limpo** a cada ação, em Windows, Linux e macOS.

## Menu

```
------------------------------------------
1 - Show all contacts
2 - Search contact
3 - Add contact
4 - Edit contact
5 - Delete contact
6 - Export contacts to CSV
7 - Import contacts from CSV
0 - Close schedule
------------------------------------------
```

Digite o número da opção e pressione Enter. Depois de cada ação, o programa espera você apertar `[ENTER]` para voltar ao menu. A interface do programa está em inglês.

## Como rodar

**Requisito:** Python **3.10 ou superior** (o projeto usa `match/case`). Não precisa instalar bibliotecas externas, só o módulo `os` da biblioteca padrão.

O programa salva os contatos em `Projeto_Agenda_Solyd/database.csv`, então clone o repositório com esse nome de pasta e rode a partir da pasta acima dela:

```bash
git clone https://github.com/OCoelho-DEV/Projeto-Agenda-CSV.git Projeto_Agenda_Solyd
python Projeto_Agenda_Solyd/main.py
```

## Formato do CSV

Uma linha por contato, sem cabeçalho, com quatro campos separados por vírgula: nome, telefone, e-mail e endereço.

```
Maria Silva,(21) 99999-0000,maria@exemplo.com,Rua das Flores 10
João Souza,(21) 98888-1111,joao@exemplo.com,Av. Central 200
```

Não use vírgulas dentro dos campos (por exemplo, em um endereço como "Rua A, 10"), porque a vírgula é o que separa as colunas.

## Estrutura do projeto

| Arquivo | Para que serve |
| --- | --- |
| `main.py` | Todo o código: menu, funções de cadastro, busca, edição e remoção, importação, exportação, salvar e carregar |
| `database.csv` | Arquivo onde os contatos ficam salvos |

## O que este projeto pratica

- Dicionários para organizar os contatos na memória
- Funções e decoradores (`validate_string`)
- Leitura e escrita de arquivos CSV
- Tratamento de exceções
- Menu interativo com `match/case`

## Autor

**Rafael Coelho**, estudante de Ciência da Computação na UERJ.

- GitHub: [OCoelho-DEV](https://github.com/OCoelho-DEV)
- LinkedIn: [rafael-coelho-66b081379](https://www.linkedin.com/in/rafael-coelho-66b081379)
