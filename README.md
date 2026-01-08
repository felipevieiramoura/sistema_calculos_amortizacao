### Fluxo do Sistema da Calculadora de Amortização Financeira

Este sistema é composto por uma aplicação Dash interativa (`simula_amortizacao.py`) que utiliza uma classe de lógica financeira (`classe_amortizacao.py`) para simular planos de amortização de empréstimos, incorporando diversas variáveis financeiras.

**1. Aplicação Dash de Simulação de Amortização (`simula_amortizacao.py`)**

*   **Propósito:** Este script principal cria um dashboard web interativo usando a biblioteca Dash, permitindo aos usuários simular diferentes cenários de amortização de empréstimos.
*   **Interface do Usuário (UI):** Oferece campos de entrada e menus suspensos (dropdowns) para o usuário especificar os seguintes parâmetros:
    *   **Tipo de Amortização:** SAC (Sistema de Amortização Constante) ou PRICE (Sistema Francês de Amortização).
    *   **Valor Aplicado:** O valor principal do empréstimo.
    *   **Taxa de Juros:** A taxa de juros periódica.
    *   **Estimativa TR:** Um índice de reajuste estimado para correção monetária.
    *   **Data da Aplicação:** A data de início do empréstimo.
    *   **Prazo:** O número de períodos do empréstimo.
    *   **Outros Custos:** Custos periódicos adicionais.
    *   **Postecipado/Antecipado:** Define se os pagamentos são feitos no final ou no início do período.
    *   **Carência:** O número de períodos de carência antes do início dos pagamentos.
    *   **Simula Quitação:** Uma opção para simular a quitação antecipada do empréstimo.
    *   **Parcelas Pagas:** O número de parcelas já pagas antes da simulação de quitação.
    *   **Valor Quitação:** O valor pago na quitação antecipada.
    *   **Escolha Parcelas Quitação:** Permite selecionar parcelas específicas para a simulação de quitação.
    *   **Tipo Quitação:** Define o efeito da quitação antecipada: "Reduz Parcela" (reduz o valor das parcelas futuras) ou "Reduz Prazo" (reduz o número de parcelas futuras).
*   **Lógica Central:** A aplicação instancia a classe `GeraPlanoAmortizacao` (definida em `classe_amortizacao.py`) e passa a ela todos os parâmetros definidos pelo usuário.
*   **Visualização:** Gera duas saídas principais utilizando a biblioteca Plotly:
    *   Um gráfico de barras que detalha os componentes de amortização e juros para cada parcela ao longo do tempo.
    *   Uma tabela Plotly que exibe o extrato detalhado do plano de amortização, incluindo período, data, índice de reajuste, saldo devedor inicial, amortização, juros, valor da parcela, saldo devedor final, outros componentes e valor total da parcela.
*   **Exportação de Dados:** O plano de amortização gerado é exportado para um arquivo CSV (`amortizacao.csv`).

**2. Lógica de Cálculo de Amortização (`classe_amortizacao.py`)**

*   **Propósito:** Este arquivo define a classe `GeraPlanoAmortizacao`, que contém toda a inteligência financeira para calcular os diferentes cronogramas de amortização.
*   **Inicialização (`__init__`):** O construtor da classe recebe e armazena todos os parâmetros do empréstimo (principal, taxa de juros, prazo, datas, custos, opções de quitação, etc.). Ele também valida e clona a lista de parcelas de quitação.
*   **Método `retorna_df_de_amortização_SAC`:**
    *   Implementa o cálculo do plano de amortização pelo método **SAC (Sistema de Amortização Constante)**. Neste sistema, o valor da amortização é constante, e o valor dos juros e da parcela total diminuem ao longo do tempo.
    *   Considera períodos de carência, correção monetária (utilizando a função externa `retorna_serie_bacen` do `utils_bacen.py`) e simulações de quitação antecipada, ajustando o saldo devedor e a amortização conforme necessário.
    *   Suporta pagamentos postecipados e antecipados.
*   **Método `retorna_df_de_amortização_PRICE`:**
    *   Implementa o cálculo do plano de amortização pelo método **PRICE (Sistema Francês de Amortização)**. Neste sistema, o valor da parcela (sem considerar correção monetária) é constante, enquanto a porção de amortização aumenta e a porção de juros diminui ao longo do tempo.
    *   Utiliza a função `retorna_pmt_serie_uniforme` (provavelmente de `utils_math.py`) para calcular o valor da parcela constante.
    *   Assim como no SAC, incorpora períodos de carência, correção monetária e simulações de quitação antecipada, ajustando a parcela e o saldo devedor conforme a escolha do usuário.
    *   Suporta pagamentos postecipados e antecipados.
*   **Dependências:** Importa funções utilitárias de outros módulos: `retorna_serie_bacen` de `utils_bacen.py` (para índices de correção monetária do Banco Central), `retorna_pmt_serie_uniforme` de `utils_math.py` (para cálculo de pagamentos uniformes), e funções relacionadas a datas como `converte_data_para_ultimo_dia_do_mes` e `obtem_diferenca_em_data` de `utils_date.py`.

**Fluxo Geral:**

1.  O usuário interage com a aplicação Dash (`simula_amortizacao.py`) através da interface, inserindo os parâmetros do empréstimo.
2.  Esses parâmetros são coletados e usados para instanciar a classe `GeraPlanoAmortizacao` (definida em `classe_amortizacao.py`).
3.  Com base no tipo de amortização selecionado (SAC ou PRICE), o objeto `GeraPlanoAmortizacao` calcula o plano de amortização completo, utilizando seus métodos internos e as funções auxiliares importadas.
4.  O cronograma de amortização calculado é retornado como um DataFrame pandas para a aplicação Dash.
5.  A aplicação Dash então visualiza este DataFrame em um gráfico de barras e uma tabela detalhada na interface web, oferecendo uma simulação interativa do empréstimo.
6.  Os dados de amortização também são salvos em um arquivo CSV para uso externo.

Os outros arquivos na pasta `calculadora_matematica_financeira` (`classe_aplicacoes_juros.py`, `utils_bacen.py`, `utils_date.py`, `utils_math.py`) provavelmente fornecem funcionalidades adicionais de cálculo financeiro ou funções utilitárias que servem de apoio à `classe_amortizacao.py` ou a outras ferramentas financeiras futuras dentro deste projeto.
