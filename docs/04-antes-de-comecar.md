<div style="display: flex; justify-content: flex-end; align-items: center; gap: 8px; margin: 10px 0;">
 <span style="font-size: 14px; color: #555; font-weight: bold;">Tamanho do texto:</span>
 <button onclick="diminuirFonte()" title="Diminuir texto" style="padding: 6px 12px; font-weight: bold; cursor: pointer; border: 1px solid #ccc; border-radius: 4px; background: #f8f9fa;">A-</button>
 <button onclick="resetarFonte()" title="Tamanho normal" style="padding: 6px 12px; font-weight: bold; cursor: pointer; border: 1px solid #ccc; border-radius: 4px; background: #f8f9fa;">A</button>
 <button onclick="aumentarFonte()" title="Aumentar texto" style="padding: 6px 12px; font-weight: bold; cursor: pointer; border: 1px solid #ccc; border-radius: 4px; background: #f8f9fa;">A+</button>
 
<button onclick="window.print()" style="background-color: #0056b3; color: white; padding: 6px 16px; border: none; border-radius: 5px; font-size: 14px; cursor: pointer; box-shadow: 0 2px 4px rgba(0,0,0,0.2); margin-left: 10px;">
 🖨️ Imprimir ou baixar esta página
 </button>
</div>

# 4. Antes de começar: o que reunir

Cinco insumos alimentam o modelo TDABC. Todos são rotineiros e nenhum exige sistema especializado. Uma extração da folha, uma extração da despesa e um questionário resolvem tudo.

| Insumo | Onde obter (exemplo federal) | Para que serve |
| :--- | :--- | :--- |
| **Folha de pagamento anual, com rendimentos brutos e benefícios por servidor** | Unidade de gestão de pessoas (ex.: SIAPE) | Calcular remuneração e benefícios medianos de cada perfil |
| **Taxa efetiva de contribuição patronal** | Gestão de pessoas ou contabilidade | Encargos sobre a remuneração no CCR |
| **Despesa corrente liquidada do exercício (GND 3, Grupo de Natureza de Despesa 3, outras despesas correntes)** | Setor de orçamento e finanças (ex.: Tesouro Gerencial) | Calcular o overhead |
| **Lotação dos servidores por setor** | Unidade de gestão de pessoas | Formar os pools de cada perfil e contar a base do overhead |
| **Respostas do questionário de tempos** | Aplicação aos servidores; no federal, tipicamente via LimeSurvey | Medianas de horas por etapa |
| **Distribuição dos processos por complexidade (opcional)** | Seus registros no PNCP ou controle interno | Pesos de ponderação; na falta, use o padrão federal pré-carregado |

!!! warning "Atenção · tratamento dos dados"
    A extração da folha contém dado pessoal e a coleta de tempos produz resposta individualizada. Trate a base de folha com acesso restrito à equipe de apuração e descarte-a ao final. Divulgue os tempos apenas de forma agregada, por etapa e perfil, sem atribuição nominal, e informe isso aos respondentes no convite. Além de ser a conduta correta sob a Lei nº 13.709/2018, o compromisso de agregação é o que sustenta a franqueza das respostas.

!!! tip "Planilhas do kit"
    **Dica:** Faça o download das planilhas de cálculo para acompanhar o passo a passo:

    * [Planilha de Custo — Pregão Eletrônico (.xlsx)](planilhas/2-planilha-de-custo-pregao-final.xlsx)
    * [Planilha de Custo — Dispensa de Licitação em Razão do Valor (.xlsx)](planilhas/3-planilha-de-custo-dispensa-final.xlsx)

<br>
<div style="text-align: right; margin: 10px 0;">
 <button onclick="window.print()" style="background-color: #0056b3; color: white; padding: 10px 20px; border: none; border-radius: 5px; font-size: 16px; cursor: pointer; box-shadow: 0 2px 4px rgba(0,0,0,0.2);">
 🖨️ Imprimir ou baixar esta página
 </button>
</div>
