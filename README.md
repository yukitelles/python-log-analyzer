# Log Analyzer — Blue Team

Ferramenta em Python para analisar arquivos locais de log de autenticação e identificar padrões que podem indicar tentativas repetidas de acesso malsucedidas.

Projeto educacional desenvolvido durante meus estudos de Python, Redes e Segurança da Informação, com foco em atividades comuns de análise defensiva e SOC.

> **Escopo:** a ferramenta processa somente arquivos de log fornecidos localmente. Não realiza ataques, varreduras ou conexões com sistemas externos. Um alerta representa um indício para investigação, não uma confirmação de ataque.

## Objetivo

Praticar o fluxo básico de análise de logs:

- interpretar registros de autenticação;
- separar logins bem-sucedidos e malsucedidos;
- agrupar falhas por endereço IP;
- identificar IPs que atingem um limite de tentativas;
- apresentar um resumo para apoiar a investigação.

## Funcionalidades

- Leitura de um arquivo de log informado no terminal;
- Reconhecimento dos eventos `LOGIN_FAILED` e `LOGIN_SUCCESS`;
- Validação de endereços IPv4 e IPv6;
- Contagem de falhas por IP;
- Geração de alerta quando um IP registra **5 ou mais falhas**;
- Resumo com total de eventos, logins bem-sucedidos, falhas e IPs analisados;
- Tratamento de arquivo ausente, conteúdo inválido e ausência de eventos válidos;
- Testes automatizados com `pytest`.

## Tecnologias

- Python 3
- `re` — identificação do padrão de cada linha;
- `ipaddress` — validação de endereços IP;
- `pytest` — testes automatizados.

Os módulos `re` e `ipaddress` fazem parte da biblioteca padrão do Python.

## Como executar

Clone o repositório e entre na pasta:

```bash
git clone https://github.com/yukitelles/python-log-analyzer.git
cd python-log-analyzer
```

Instale as dependências de desenvolvimento:

```bash
pip install -r requirements.txt
```

Execute o analisador:

```bash
python main.py
```

Quando solicitado, informe o caminho do arquivo de log. Para utilizar o arquivo de exemplo incluído no repositório, digite:

```text
sample.log
```

## Executar os testes

Na pasta raiz do projeto:

```bash
pytest -v
```

Os testes verificam, entre outros pontos, o reconhecimento de eventos, a rejeição de linhas e IPs inválidos, a contagem de falhas e a aplicação do limite de alertas.

## Estrutura do projeto

```text
python-log-analyzer/
├── README.md
├── requirements.txt
├── .gitignore
├── sample.log
├── main.py
├── log_parser.py
├── analyzer.py
├── reporter.py
└── test_analyzer.py
```

| Arquivo | Responsabilidade |
|---|---|
| `main.py` | Entrada do programa e integração dos módulos |
| `log_parser.py` | Leitura, interpretação e validação das linhas de log |
| `analyzer.py` | Contagem de eventos e identificação de IPs que atingem o limite |
| `reporter.py` | Exibição do relatório no terminal |
| `test_analyzer.py` | Testes automatizados |
| `sample.log` | Dados de exemplo para executar a análise |

## Limitações

- O formato de entrada precisa seguir o padrão esperado pelo parser;
- O limite de cinco falhas é uma regra simples de laboratório, não uma política universal de detecção;
- O resultado não considera contexto adicional, como identidade do usuário, origem do acesso ou eventos de outros sistemas;
- A identificação de um IP pelo limite definido não comprova, isoladamente, uma tentativa de força bruta.

## Próximas melhorias

- [ ] Incluir uma captura de tela de uma execução real;
- [ ] Adicionar exemplos documentados de diferentes cenários de log;
- [ ] Evoluir os critérios de correlação sem transformar alertas em conclusões automáticas.

---

Desenvolvido para fins educacionais e como projeto de portfólio em Blue Team / Cybersecurity.
