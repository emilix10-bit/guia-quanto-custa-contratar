<div style="display: flex; justify-content: flex-end; align-items: center; gap: 8px; margin: 10px 0;">
 <span style="font-size: 14px; color: #555; font-weight: bold;">Tamanho do texto:</span>
 <button onclick="diminuirFonte()" title="Diminuir texto" style="padding: 6px 12px; font-weight: bold; cursor: pointer; border: 1px solid #ccc; border-radius: 4px; background: #f8f9fa;">A-</button>
 <button onclick="resetarFonte()" title="Tamanho normal" style="padding: 6px 12px; font-weight: bold; cursor: pointer; border: 1px solid #ccc; border-radius: 4px; background: #f8f9fa;">A</button>
 <button onclick="aumentarFonte()" title="Aumentar texto" style="padding: 6px 12px; font-weight: bold; cursor: pointer; border: 1px solid #ccc; border-radius: 4px; background: #f8f9fa;">A+</button>
 
<button onclick="window.print()" style="background-color: #0056b3; color: white; padding: 6px 16px; border: none; border-radius: 5px; font-size: 14px; cursor: pointer; box-shadow: 0 2px 4px rgba(0,0,0,0.2); margin-left: 10px;">
 🖨️ Imprimir ou baixar esta página
 </button>
</div>

<p style="font-weight: bold; color: #0056b3; margin-top: -5px; margin-bottom: 20px;">SECRETARIA DE GESTÃO E INOVAÇÃO/MGI • CONTROLADORIA-GERAL DA UNIÃO (1ª EDIÇÃO • BRASÍLIA, SETEMBRO DE 2026)</p>

# QUANTO CUSTA CONTRATAR?

**Guia para mensurar o custo do processo de contratação na sua organização**

Este guia apresenta, em linguagem objetiva e passo a passo, a metodologia TDABC (*Time-Driven Activity-Based Costing*) aplicada pela Controladoria-Geral da União (CGU) para calcular quanto a sua organização gasta — em trabalho de servidores e em estrutura administrativa — para conduzir processos de pregão eletrônico, dispensa de licitação em razão do valor e o ciclo do Plano de Contratações Anual (PCA).

!!! tip "Planilhas do kit"
    **Dica:** Faça o download das planilhas de cálculo para acompanhar o passo a passo:

    * [Planilha de Custo — Pregão Eletrônico (.xlsx)](planilhas/2-planilha-de-custo-pregao-final.xlsx)
    * [Planilha de Custo — Dispensa de Licitação em Razão do Valor (.xlsx)](planilhas/3-planilha-de-custo-dispensa-final.xlsx)

---

# Introdução

Este guia foi escrito para o gestor que nunca trabalhou com custeio e quer descobrir quanto a sua organização gasta, em trabalho de servidores e em estrutura, para conduzir cada processo de contratação. Ele reproduz, em linguagem direta, a metodologia que a Controladoria-Geral da União aplicou a 10 unidades do Poder Executivo federal, tomando como base de referência o exercício de 2025 e com execução dos trabalhos em 2026.

A pergunta que o documento responde é objetiva. Quanto custa, em reais, tramitar um pregão eletrônico ou uma dispensa de licitação em razão do valor na sua unidade. Essa informação não está pronta em nenhum sistema estruturante. Ela precisa ser construída a partir de três insumos que toda organização já possui: a folha de pagamento dos servidores que atuam no processo, as despesas de estrutura que sustentam esse trabalho e o tempo que cada perfil dedica a cada etapa. O item 3.10 e o Anexo VI mostram como aplicar o mesmo método ao plano de contratações anual, que é medido em separado.

O método empregado é o custeio baseado em atividades e tempo, conhecido pela sigla TDABC (*Time-Driven Activity-Based Costing*, custeio baseado em atividades e direcionado pelo tempo). Ele atribui a cada perfil funcional um custo por hora de capacidade disponível e multiplica esse custo pelo tempo consumido em cada etapa do processo. Não exige sistema de apontamento de horas. Não exige software específico nem contratação de consultoria. Exige a extração da folha de pagamento, a apuração das despesas de estrutura e a aplicação de um questionário aos servidores que executam as etapas.

O texto percorre o caminho completo em passos numerados. Cada passo indica o dado a coletar, a fonte de onde extraí-lo, o cálculo a executar e o resultado esperado. Ao final da replicação, a unidade terá o custo do processo em três cenários de complexidade, saberá quais etapas concentram o maior consumo de recursos e poderá comparar o custo administrativo com o valor efetivamente contratado.

Duas planilhas acompanham este documento. Os kits de replicação [“2. Planilha de Custo - Pregão.xlsx”](planilhas/2-planilha-de-custo-pregao-final.xlsx) e [“3. Planilha de Custo - Dispensa.xlsx”](planilhas/3-planilha-de-custo-dispensa-final.xlsx) trazem todas as fórmulas montadas e dados de exemplo que devem ser substituídos pelos dados da própria unidade. Os dois instrumentos de coleta constam dos Anexos IV e V, prontos para impressão e envio.

<br>

# 1. Como usar este guia

O guia acompanha duas planilhas: [“2. Planilha de Custo - Pregão.xlsx”](planilhas/2-planilha-de-custo-pregao-final.xlsx), para o pregão eletrônico, e [“3. Planilha de Custo - Dispensa.xlsx”](planilhas/3-planilha-de-custo-dispensa-final.xlsx), para a dispensa de licitação em razão do valor. Cada planilha traz os parâmetros, o lançamento dos tempos e o cálculo completo do custo, aba por aba.

As planilhas não apuram medianas: a depuração das respostas e o cálculo do valor mediano são feitos em papel de trabalho próprio, como se faz em qualquer trabalho de auditoria, e o que entra na planilha é o tempo já depurado.

Completam o guia os dois questionários oficiais de coleta de tempos, nos Anexos IV e V, prontos para impressão ou envio. A depuração das respostas e a apuração das medianas descritas nos Passos 6 e 7 são feitas pela própria unidade, em planilha à parte, e o kit recebe apenas o tempo já consolidado.

A base normativa é nacional, de modo que qualquer órgão federal, estadual, distrital ou municipal pode replicar a medição. A comparabilidade com a régua federal depende de manter a mesma cesta analítica de etapas e os mesmos parâmetros de capacidade, ainda que a organização administrativa e o fluxo concreto variem entre os entes. Quando a realidade da unidade exigir outro parâmetro ou outra etapa, as perguntas 3, 4 e 11 mostram como proceder: apura-se a leitura própria, que serve à gestão, ao lado da leitura padronizada, que serve à comparação. O que muda de um órgão para outro é a sua folha de pagamento e a sua despesa administrativa.

## O que você obtém ao final

O preenchimento entrega cinco números sobre a sua organização. Os quatro primeiros vêm acompanhados da referência federal de 2025 e do percentual da sua unidade em relação a ela, calculado automaticamente:

| Resultado | O que mede | Referência federal 2025 |
| :--- | :--- | :--- |
| **Custo recorrente do pregão** | As 17 etapas presentes em todos os processos, ponderadas pelos pesos de complexidade | R$ 66.271,39 |
| **Adicionais do pregão** | Registro de preços (3 etapas) e contencioso (2 etapas), custos adicionais somados apenas quando ocorrem | R$ 7.675,46 e R$ 3.729,89 |
| **Mínimo estrito da dispensa** | As 8 etapas do núcleo de referência do rito do art. 72 da Lei nº 14.133/2021 | R$ 12.753,79 |
| **Etapas condicionais da dispensa** | ETP, mapa de riscos, análise jurídica e ajustes após o parecer, reportados no relatório de origem como etapas evitáveis | R$ 10.234,21 |
| **Esforço por processo** | Horas medianas consumidas, somadas entre perfis e ponderadas pelos pesos de complexidade. Série própria de eficiência, lida ao lado do custo | Sem referência federal publicada |

!!! warning "Atenção · os dados pré-carregados são fictícios"
    As planilhas vêm preenchidas com um exemplo numérico completo de um órgão hipotético, o Instituto Alfa, que vai das respostas individuais do questionário até o custo final e pode ser percorrido aba a aba. Nenhum desses números é dado real. As faixas coral nas abas de entrada e a célula de status na aba Resultado avisam isso e só mudam para a leitura oficial quando o nome da sua unidade substitui o do Instituto Alfa na aba Inputs.

<br>

# 2. O método TDABC em uma página

<div style="border: 1px solid #cbd5e1; border-radius: 10px; overflow: hidden; background-color: #ffffff; box-shadow: 0 4px 12px rgba(0,0,0,0.06); margin: 20px 0;">

  <!-- Cabeçalho do Infográfico -->
  <div style="background-color: #164e87; color: #ffffff; padding: 20px 24px; border-bottom: 4px solid #eab308;">
    <div style="font-size: 12px; font-weight: bold; letter-spacing: 0.08em; text-transform: uppercase; color: #fde047; margin-bottom: 4px;">
      METODOLOGIA CGU · LEI Nº 14.133/2021
    </div>
    <div style="font-size: 24px; font-weight: bold; line-height: 1.2; margin-bottom: 6px;">
      O método TDABC em uma página
    </div>
    <div style="font-size: 14px; color: #e2e8f0;">
      Do dado bruto à decisão: o caminho completo do kit de replicação
    </div>
  </div>

  <div style="padding: 20px 24px;">

    <!-- PASSO 1: INSUMOS -->
    <div style="display: flex; align-items: center; gap: 12px; margin-bottom: 14px;">
      <span style="display: inline-flex; align-items: center; justify-content: center; width: 30px; height: 30px; border-radius: 50%; background-color: #164e87; color: #ffffff; font-weight: bold; flex-shrink: 0;">1</span>
      <div>
        <div style="font-size: 11px; font-weight: bold; letter-spacing: 0.06em; color: #164e87; text-transform: uppercase;">INSUMOS</div>
        <div style="font-size: 16px; font-weight: bold; color: #0f172a;">Reúna três insumos · todos em sistemas que você já usa</div>
      </div>
    </div>

    <div style="display: grid; grid-template-columns: repeat(3, 1fr); gap: 14px; margin-bottom: 6px;">
      <div style="background-color: #f8fafc; border: 1px solid #cbd5e1; border-top: 4px solid #164e87; border-radius: 8px; padding: 14px;">
        <div style="font-weight: bold; color: #164e87; margin-bottom: 6px;">📄 Folha de pagamento anual</div>
        <p style="font-size: 13.5px; margin: 0 0 10px 0; color: #334155;">Remuneração bruta e benefícios por servidor, acumulado do exercício</p>
        <div style="font-size: 12px; font-weight: bold; color: #475569; border-top: 1px solid #e2e8f0; padding-top: 6px;">Fonte federal: SIAPE</div>
      </div>

      <div style="background-color: #f8fafc; border: 1px solid #cbd5e1; border-top: 4px solid #164e87; border-radius: 8px; padding: 14px;">
        <div style="font-weight: bold; color: #164e87; margin-bottom: 6px;">🏛️ Despesa corrente · GND 3</div>
        <p style="font-size: 13.5px; margin: 0 0 10px 0; color: #334155;">Prediais, TIC, apoio administrativo e demais custos estruturais, + nº total de servidores</p>
        <div style="font-size: 12px; font-weight: bold; color: #475569; border-top: 1px solid #e2e8f0; padding-top: 6px;">Fonte federal: Tesouro Gerencial</div>
      </div>

      <div style="background-color: #f8fafc; border: 1px solid #cbd5e1; border-top: 4px solid #164e87; border-radius: 8px; padding: 14px;">
        <div style="font-weight: bold; color: #164e87; margin-bottom: 6px;">📋 Questionário de tempos</div>
        <p style="font-size: 13.5px; margin: 0 0 10px 0; color: #334155;">Instrumento oficial incluído no kit: 22 etapas (pregão) · 12 (dispensa), respondido por quem executa</p>
        <div style="font-size: 12px; font-weight: bold; color: #475569; border-top: 1px solid #e2e8f0; padding-top: 6px;">Aplicação federal: LimeSurvey</div>
      </div>
    </div>

    <div style="display: grid; grid-template-columns: repeat(3, 1fr); gap: 14px; text-align: center; font-size: 18px; color: #164e87; font-weight: bold; margin: 4px 0 14px 0;">
      <div>↓</div>
      <div>↓</div>
      <div>↓</div>
    </div>

    <!-- PASSO 2: PROCESSAMENTO -->
    <div style="display: flex; align-items: center; gap: 12px; margin-bottom: 14px;">
      <span style="display: inline-flex; align-items: center; justify-content: center; width: 30px; height: 30px; border-radius: 50%; background-color: #a16207; color: #ffffff; font-weight: bold; flex-shrink: 0;">2</span>
      <div>
        <div style="font-size: 11px; font-weight: bold; letter-spacing: 0.06em; color: #a16207; text-transform: uppercase;">PROCESSAMENTO</div>
        <div style="font-size: 16px; font-weight: bold; color: #0f172a;">A planilha transforma em números-motor · fórmulas prontas</div>
      </div>
    </div>

    <div style="display: grid; grid-template-columns: repeat(3, 1fr); gap: 22px; margin-bottom: 6px;">
      <div style="background-color: #fefce8; border: 1px solid #fde047; border-top: 4px solid #eab308; border-radius: 8px; padding: 14px;">
        <div style="font-weight: bold; color: #854d0e; margin-bottom: 6px;">CCR · custo-hora do perfil</div>
        <p style="font-size: 13.5px; margin: 0 0 8px 0; color: #334155;">(remuneração + encargos + benefícios) ÷ 87.696 min + overhead por minuto</p>
        <div style="font-size: 13px; font-weight: bold; color: #713f12;">= R$/h de cada um dos 9 perfis</div>
      </div>

      <div style="position: relative; background-color: #fefce8; border: 1px solid #fde047; border-top: 4px solid #eab308; border-radius: 8px; padding: 14px;">
        <div style="position: absolute; left: -11px; top: 50%; transform: translate(-50%, -50%); color: #854d0e; font-size: 18px; font-weight: bold; line-height: 1;">←</div>
        <div style="font-weight: bold; color: #854d0e; margin-bottom: 6px;">Overhead por minuto</div>
        <p style="font-size: 13.5px; margin: 0 0 8px 0; color: #334155;">GND 3 elegível ÷ (servidores × 87.696 min de capacidade prática por servidor)</p>
        <div style="font-size: 12.5px; font-weight: bold; color: #713f12;">Regra de ouro: nunca ÷ processos</div>
      </div>

      <div style="background-color: #fefce8; border: 1px solid #fde047; border-top: 4px solid #eab308; border-radius: 8px; padding: 14px;">
        <div style="font-weight: bold; color: #854d0e; margin-bottom: 6px;">Medianas de tempo</div>
        <p style="font-size: 13.5px; margin: 0; color: #334155;">6 regras de qualidade nas respostas, depois mediana de horas por etapa (BC · MC · AC no pregão; global na dispensa)</p>
      </div>
    </div>

    <div style="display: grid; grid-template-columns: repeat(3, 1fr); gap: 22px; text-align: center; font-size: 18px; color: #854d0e; font-weight: bold; margin: 4px 0 8px 0;">
      <div>↓</div>
      <div>↓</div>
      <div>↓</div>
    </div>

    <div style="background-color: #fef9c3; border: 1px solid #eab308; border-radius: 8px; padding: 14px; text-align: center; margin-bottom: 10px;">
      <div style="font-size: 15.5px; font-weight: bold; color: #713f12; margin-bottom: 4px;">
        Custo da etapa = &Sigma; (tempo mediano do perfil &times; CCR do perfil)
      </div>
      <div style="font-size: 13px; color: #475569;">
        Pregão: soma os perfis que atuam na etapa &nbsp;·&nbsp; Dispensa: mediana global e CCR do perfil preponderante
      </div>
    </div>

    <div style="text-align: center; font-size: 18px; color: #15803d; font-weight: bold; margin: 4px 0 14px 0;">↓</div>

    <!-- PASSO 3: RESULTADO -->
    <div style="display: flex; align-items: center; gap: 12px; margin-bottom: 14px;">
      <span style="display: inline-flex; align-items: center; justify-content: center; width: 30px; height: 30px; border-radius: 50%; background-color: #15803d; color: #ffffff; font-weight: bold; flex-shrink: 0;">3</span>
      <div>
        <div style="font-size: 11px; font-weight: bold; letter-spacing: 0.06em; color: #15803d; text-transform: uppercase;">RESULTADO</div>
        <div style="font-size: 16px; font-weight: bold; color: #0f172a;">Leia o custo em camadas</div>
      </div>
    </div>

    <div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(260px, 1fr)); gap: 14px; margin-bottom: 18px;">
      <div style="background-color: #f8fafc; border: 1px solid #cbd5e1; border-top: 4px solid #15803d; border-radius: 8px; padding: 14px;">
        <div style="font-weight: bold; color: #164e87; margin-bottom: 10px;">PREGÃO ELETRÔNICO</div>
        <div style="background-color: #dcfce7; border: 1px solid #86efac; border-radius: 999px; padding: 5px 12px; font-size: 13px; font-weight: bold; color: #166534; text-align: center; margin-bottom: 6px;">REC · recorrente (17 etapas)</div>
        <div style="background-color: #fef9c3; border: 1px solid #fde047; border-radius: 999px; padding: 5px 12px; font-size: 13px; font-weight: bold; color: #854d0e; text-align: center; margin-bottom: 6px;">+ SRP · registro de preços</div>
        <div style="background-color: #fee2e2; border: 1px solid #fca5a5; border-radius: 999px; padding: 5px 12px; font-size: 13px; font-weight: bold; color: #991b1b; text-align: center; margin-bottom: 10px;">+ CONT · impugnação/recurso</div>
        <div style="font-size: 13px; font-weight: bold; color: #0f172a;">Some os adicionais apenas aos processos que os utilizam</div>
        <div style="font-size: 12.5px; color: #475569;">leitura por cenário: baixa · média · alta complexidade</div>
      </div>

      <div style="background-color: #f8fafc; border: 1px solid #cbd5e1; border-top: 4px solid #15803d; border-radius: 8px; padding: 14px;">
        <div style="font-weight: bold; color: #164e87; margin-bottom: 10px;">DISPENSA EM RAZÃO DO VALOR</div>
        <div style="background-color: #dcfce7; border: 1px solid #86efac; border-radius: 999px; padding: 5px 12px; font-size: 13px; font-weight: bold; color: #166534; text-align: center; margin-bottom: 6px;">OBR · mínimo estrito (art. 72)</div>
        <div style="background-color: #fef9c3; border: 1px solid #fde047; border-radius: 999px; padding: 5px 12px; font-size: 13px; font-weight: bold; color: #854d0e; text-align: center; margin-bottom: 10px;">COND · evitáveis (4 etapas)</div>
        <div style="font-size: 13px; font-weight: bold; color: #0f172a;">Total das 12 etapas = processo completo</div>
        <div style="font-size: 12.5px; color: #475569;">evitáveis = economia potencial de racionalizar artefatos facultativos no baixo valor</div>
      </div>
    </div>

    <!-- PASSO 4: DECISÃO -->
    <div style="display: flex; align-items: center; gap: 12px; margin-bottom: 12px;">
      <span style="display: inline-flex; align-items: center; justify-content: center; width: 30px; height: 30px; border-radius: 50%; background-color: #c2410c; color: #ffffff; font-weight: bold; flex-shrink: 0;">4</span>
      <div>
        <div style="font-size: 11px; font-weight: bold; letter-spacing: 0.06em; color: #c2410c; text-transform: uppercase;">DECISÃO</div>
        <div style="font-size: 16px; font-weight: bold; color: #0f172a;">Compare, priorize e simplifique</div>
      </div>
    </div>

    <div style="background-color: #eff6ff; border: 1px solid #bfdbfe; border-left: 4px solid #164e87; border-radius: 8px; padding: 14px; margin-bottom: 12px;">
      <div style="font-weight: bold; color: #164e87; margin-bottom: 4px;">
        RÉGUA FEDERAL 2025 (aba Resultado, automática): pregão recorrente R$ 66.271 · dispensa mínima R$ 12.754
      </div>
      <p style="font-size: 13.5px; margin: 0 0 4px 0; color: #334155;">
        Mesma cesta de etapas, mesma capacidade (ITP 0,70) e mesmas regras de agregação. Custo menor não é, por si, eficiência: pode ser folha menor.
      </p>
      <p style="font-size: 13.5px; margin: 0; color: #334155;">
        O mais valioso é ver ONDE o custo se concentra, priorizar a simplificação dessas etapas e medir de novo no próximo exercício.
      </p>
    </div>

    <div style="background-color: #fee2e2; border: 1px solid #fca5a5; border-radius: 8px; padding: 12px 14px; text-align: center; font-weight: bold; font-size: 13.5px; color: #991b1b;">
      O kit vem carregado com dados FICTÍCIOS (Instituto Alfa): substitua as células amarelas e o aviso da aba Resultado se apaga sozinho.
    </div>

  </div>

  <!-- Rodapé do Infográfico -->
  <div style="background-color: #f1f5f9; border-top: 1px solid #e2e8f0; padding: 10px 24px; text-align: center; font-size: 11px; color: #64748b; letter-spacing: 0.04em;">
    CGU · SECRETARIA FEDERAL DE CONTROLE INTERNO · KIT DE REPLICAÇÃO TDABC · RELATÓRIO DE CONSULTORIA Nº 20280073
  </div>

</div>

<br>

# 3. Os conceitos em linguagem simples

## 3.1 A ideia do TDABC em uma frase

TDABC é a sigla em inglês para custeio baseado em atividades e tempo. A ideia cabe em uma frase. O custo de uma atividade é o custo de uma hora de quem a executa multiplicado pelo tempo que ela consome. Se a hora do perfil (integrante técnico, requsitante, etc.) custa R$ 175,60 e o servidor dedica 36 horas de trabalho efetivo ao termo de referência, essa parcela do termo de referência custa 175,60 × 36 = R$ 6.321,60. O processo inteiro é a soma das suas etapas.

Para isso funcionar, precisamos de dois ingredientes: o custo da hora de trabalho de cada equipe, que a metodologia chama de CCR (taxa de custo da capacidade do recurso) e o tempo de cada etapa, coletado por questionário aplicado aos próprios servidores que as executam.

## 3.2 O custo de uma hora de trabalho (CCR)

Pegue tudo o que um servidor custa por ano: remuneração bruta, encargos patronais que o órgão recolhe sobre ela e benefícios como auxílio-alimentação, transporte e saúde. Divida pelo tempo que ele efetivamente tem disponível para produzir no ano. Some uma pequena parcela dos custos da estrutura, chamada de overhead (custos indiretos de estrutura, rateados por hora de capacidade disponível). O resultado é o custo de um minuto, ou de uma hora, daquele perfil de servidor:

<div style="border: 1px solid #cbd5e1; border-radius: 10px; background-color: #ffffff; padding: 18px; margin: 20px 0; box-shadow: 0 2px 8px rgba(0,0,0,0.04);">
  <div style="display: flex; flex-wrap: wrap; align-items: center; justify-content: center; gap: 10px; margin-bottom: 14px;">
    <div style="background-color: #f8fafc; border: 1px solid #cbd5e1; border-top: 4px solid #164e87; border-radius: 8px; padding: 12px 14px; text-align: center; min-width: 145px;">
      <div style="font-weight: bold; color: #164e87; font-size: 14px;">Remuneração</div>
      <div style="font-size: 13.5px; color: #0f172a; margin-top: 4px;">R$ 180.000/ano</div>
    </div>
    <span style="display: inline-flex; align-items: center; justify-content: center; width: 26px; height: 26px; border-radius: 50%; border: 2px solid #164e87; color: #164e87; font-weight: bold;">+</span>
    <div style="background-color: #f8fafc; border: 1px solid #cbd5e1; border-top: 4px solid #164e87; border-radius: 8px; padding: 12px 14px; text-align: center; min-width: 145px;">
      <div style="font-weight: bold; color: #164e87; font-size: 14px;">Encargos 19,25%</div>
      <div style="font-size: 13.5px; color: #0f172a; margin-top: 4px;">R$ 34.650/ano</div>
    </div>
    <span style="display: inline-flex; align-items: center; justify-content: center; width: 26px; height: 26px; border-radius: 50%; border: 2px solid #164e87; color: #164e87; font-weight: bold;">+</span>
    <div style="background-color: #f8fafc; border: 1px solid #cbd5e1; border-top: 4px solid #164e87; border-radius: 8px; padding: 12px 14px; text-align: center; min-width: 145px;">
      <div style="font-weight: bold; color: #164e87; font-size: 14px;">Benefícios</div>
      <div style="font-size: 13.5px; color: #0f172a; margin-top: 4px;">R$ 14.000/ano</div>
    </div>
    <span style="display: inline-flex; align-items: center; justify-content: center; width: 26px; height: 26px; border-radius: 50%; background-color: #164e87; color: #ffffff; font-weight: bold;">=</span>
    <div style="background-color: #eff6ff; border: 1px solid #93c5fd; border-top: 4px solid #164e87; border-radius: 8px; padding: 12px 16px; text-align: center; min-width: 175px;">
      <div style="font-weight: bold; color: #164e87; font-size: 14px;">Custo anual do recurso</div>
      <div style="font-size: 13.5px; font-weight: bold; color: #0f172a; margin-top: 4px;">R$ 228.650/ano</div>
    </div>
  </div>

<div style="display: grid; grid-template-columns: 1fr auto 1fr; align-items: center; gap: 8px; margin: 10px 0;">
  <div></div>
  <div style="color: #0b4f8a; font-weight: bold; font-size: 18px; line-height: 1; text-align: center;">↓</div>
  <div style="color: #0b4f8a; font-size: 13px; font-weight: 600; text-align: left;">(÷ 87.696 min · capacidade prática (MGI 70%))</div>
</div>

  <div style="display: flex; flex-wrap: wrap; align-items: center; justify-content: center; gap: 12px; margin-bottom: 12px;">
    <div style="background-color: #eff6ff; border: 1px solid #93c5fd; border-top: 4px solid #164e87; border-radius: 8px; padding: 12px 18px; text-align: center; min-width: 175px;">
      <div style="font-weight: bold; color: #164e87; font-size: 14px;">Custo de pessoal</div>
      <div style="font-size: 13.5px; color: #0f172a; margin-top: 4px;">R$ 2,6073/min</div>
    </div>
    <span style="display: inline-flex; align-items: center; justify-content: center; width: 26px; height: 26px; border-radius: 50%; border: 2px solid #164e87; color: #164e87; font-weight: bold;">+</span>
    <div style="background-color: #fef9c3; border: 1px solid #fde047; border-top: 4px solid #eab308; border-radius: 8px; padding: 12px 18px; text-align: center; min-width: 175px;">
      <div style="font-weight: bold; color: #854d0e; font-size: 14px;">Overhead</div>
      <div style="font-size: 13.5px; color: #0f172a; margin-top: 4px;">R$ 0,3193/min</div>
    </div>
  </div>

  <div style="text-align: center; font-size: 16px; font-weight: bold; color: #15803d; margin: 4px 0 10px 0;">↓</div>

  <div style="max-width: 340px; margin: 0 auto 12px auto; background-color: #dcfce7; border: 1px solid #86efac; border-top: 4px solid #15803d; border-radius: 8px; padding: 12px 18px; text-align: center;">
    <div style="font-weight: bold; color: #166534; font-size: 15px;">CCR do perfil</div>
    <div style="font-size: 14px; font-weight: bold; color: #14532d; margin-top: 4px;">R$ 2,9266/min = R$ 175,60/h</div>
  </div>

  <div style="text-align: center; font-size: 12.5px; color: #475569; border-top: 1px solid #e2e8f0; padding-top: 8px;">
    Exemplo: perfil Área Requisitante do Instituto Alfa · o overhead vem da aba Custos_Indiretos e entra igual para todos os perfis
  </div>
</div>

A mesma decomposição, em tabela, com a origem de cada componente:

| Componente | Valor | De onde vem |
| :--- | :--- | :--- |
| **Remuneração bruta anual (mediana do pool)** | R$ 180.000,00 | Folha de pagamento anual |
| **Encargos patronais (19,25% efetivos)** | R$ 34.650,00 | 180.000 × taxa efetiva da folha |
| **Benefícios anuais (mediana de quem recebe)** | R$ 14.000,00 | Folha de pagamento anual |
| **Custo anual total do recurso** | **R$ 228.650,00** | Soma das três linhas |
| **Custo de pessoal por minuto** | R$ 2,6073 | 228.650 ÷ 87.696 minutos |
| **Custo de estrutura por minuto** | R$ 0,3193 | Aba Custos_Indiretos |
| **CCR do perfil** | **R$ 2,9266/min**<br>**R$ 175,60/h** | Soma das duas linhas × 60 |

## 3.3 Capacidade prática: quanto tempo um servidor realmente tem

Ninguém produz 100% do expediente. Há pausas, interrupções, reuniões e transições entre tarefas, além de férias, feriados e afastamentos. O Ministério da Gestão e da Inovação padronizou, na metodologia de Dimensionamento da Força de Trabalho desenvolvida com a Universidade de Brasília, o Índice de Tempo Produtivo de 0,70 como fração produtiva realista:

<div style="border: 1px solid #cbd5e1; border-radius: 10px; background-color: #ffffff; padding: 18px; margin: 20px 0; box-shadow: 0 2px 8px rgba(0,0,0,0.04);">
  <div style="text-align: center; font-weight: bold; color: #164e87; font-size: 14.5px; margin-bottom: 8px;">
    261 dias úteis &times; 8 horas = 2.088 horas teóricas no ano
  </div>
  <div style="border-top: 2px solid #164e87; border-left: 2px solid #164e87; border-right: 2px solid #164e87; height: 8px; margin-bottom: 8px;"></div>

  <div style="display: flex; flex-wrap: wrap; border: 1px solid #cbd5e1; border-radius: 8px; overflow: hidden; margin-bottom: 14px;">
    <div style="flex: 7 1 280px; background-color: #dcfce7; border-right: 2px dashed #15803d; padding: 14px; text-align: center;">
      <div style="font-weight: bold; color: #166534; font-size: 14.5px;">70% produtivo · fator de eficiência MGI</div>
      <div style="font-size: 13.5px; color: #14532d; margin-top: 4px;">1.461,6 horas = 87.696 minutos por servidor/ano</div>
    </div>
    <div style="flex: 3 1 180px; background-color: #f1f5f9; padding: 14px; text-align: center; display: flex; flex-direction: column; justify-content: center;">
      <div style="font-size: 13px; font-weight: bold; color: #475569;">30% · pausas, interrupções,</div>
      <div style="font-size: 13px; color: #475569;">transições entre tarefas</div>
    </div>
  </div>

  <div style="background-color: #eff6ff; border: 1px solid #bfdbfe; border-top: 4px solid #164e87; border-radius: 8px; padding: 12px 16px;">
    <div style="font-weight: bold; color: #164e87; font-size: 14px; margin-bottom: 4px;">
      Por que 87.696 é fixo: é o denominador de todos os CCRs e do overhead.
    </div>
    <div style="font-size: 13.5px; color: #334155;">
      Mudar o fator quebra a comparabilidade com a referência federal; o padrão MGI já absorve as ineficiências de qualquer organização.
    </div>
  </div>
</div>

Note que os 261 dias correspondem ao ano civil menos os fins de semana, sem desconto de feriados, férias ou afastamentos. Esses períodos já estão absorvidos pelo fator de 0,70. Descontá-los da base de dias e aplicar o fator novamente produziria dupla contagem e reduziria indevidamente a capacidade, o que inflaria todos os custos.

A definição do índice consta da metodologia de Dimensionamento da Força de Trabalho do MGI com a UnB, versão 1, de 2023. Caso ele seja lido como fração produtiva apenas dos dias efetivamente trabalhados, a base correta seria de cerca de 221 dias e todo o custo apurado subiria em torno de 18%, de modo que a convenção aqui adotada é conservadora.

Como o CCR é inversamente proporcional à capacidade prática, alterar o índice desloca todo o custo apurado: com 0,80, por exemplo, o custo cai 12,5% sem que nada tenha mudado no processo. Quando a unidade dispuser de índice próprio, apurado e documentado, a pergunta 3 explica como usá-lo sem perder a comparação.

## 3.4 Overhead: por que o prédio entra na conta

O processo de contratação não acontece no vácuo. Consome sala iluminada, computador, rede, recepção, protocolo. Esses custos indiretos precisam entrar, mas da forma correta. O contraste abaixo, com os números do Instituto Alfa, mostra o porquê:

<div style="border: 1px solid #cbd5e1; border-radius: 10px; background-color: #ffffff; padding: 18px; margin: 20px 0; box-shadow: 0 2px 8px rgba(0,0,0,0.04);">
  <div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(260px, 1fr)); gap: 16px; margin-bottom: 12px;">
    <div style="background-color: #fef2f2; border: 1px solid #fca5a5; border-top: 4px solid #b91c1c; border-radius: 8px; padding: 16px;">
      <div style="font-weight: bold; color: #991b1b; font-size: 14.5px; margin-bottom: 8px;">
        ✖ CAMINHO ERRADO: dividir por processos
      </div>
      <div style="font-weight: bold; color: #0f172a; font-size: 14px; margin-bottom: 8px;">
        R$ 42 milhões &divide; 800 processos = R$ 52.500 por processo
      </div>
      <ul style="margin: 0 0 10px 0; padding-left: 18px; font-size: 13.5px; color: #334155;">
        <li>mais caro que o próprio trabalho no processo;</li>
        <li>metade dos processos no ano seguinte? o valor dobra;</li>
        <li>o custo fica refém do volume, não da estrutura.</li>
      </ul>
      <div style="font-weight: bold; color: #991b1b; font-size: 13.5px;">
        Resultado: número instável e não comparável
      </div>
    </div>

    <div style="background-color: #f0fdf4; border: 1px solid #86efac; border-top: 4px solid #15803d; border-radius: 8px; padding: 16px;">
      <div style="font-weight: bold; color: #166534; font-size: 14.5px; margin-bottom: 8px;">
        ✔ CAMINHO TDABC: dividir pela capacidade
      </div>
      <div style="font-weight: bold; color: #0f172a; font-size: 14px; margin-bottom: 8px;">
        R$ 42 mi &divide; (1.500 serv. &times; 87.696 min) = R$ 0,3193/min
      </div>
      <ul style="margin: 0 0 10px 0; padding-left: 18px; font-size: 13.5px; color: #334155;">
        <li>o R$/min entra no custo-hora de todos os perfis;</li>
        <li>cada processo carrega só a estrutura do tempo que usou;</li>
        <li>estável mesmo se o volume de processos variar.</li>
      </ul>
      <div style="font-weight: bold; color: #166534; font-size: 13.5px;">
        É o que a aba Custos_Indiretos faz automaticamente
      </div>
    </div>
  </div>

  <div style="text-align: center; font-size: 12.5px; color: #475569; border-top: 1px solid #e2e8f0; padding-top: 8px;">
    Números do exemplo Instituto Alfa · a regra vale para qualquer porte de organização
  </div>
</div>

!!! warning "Atenção · a regra de ouro do TDABC"
    Nunca divida os custos indiretos pelo número de processos. O caminho certo é dividir pelo tempo total disponível da organização, ou seja, número de servidores multiplicado por 87.696 minutos, obtendo um valor por minuto que se incorpora ao custo-hora de todos os perfis. É assim que a aba Custos_Indiretos faz, automaticamente.

## 3.5 O que o número mede, e o que ele não é

Este ponto evita a frustração mais comum de quem apresenta o resultado à alta administração. O custo apurado expressa, em termos monetários, a capacidade de trabalho e de estrutura consumida para conduzir o processo. Ele não é desembolso adicional, porque a folha de pagamento e o contrato de limpeza seriam pagos de qualquer forma naquele exercício.

A consequência prática é direta. Suprimir um estudo técnico preliminar dispensável não devolve dinheiro ao Tesouro no mês seguinte. O que a supressão faz é liberar capacidade administrativa, que pode ser realocada a outras entregas ou absorver mais contratações com o mesmo efetivo. Essa capacidade liberada só se converte em economia orçamentária quando acompanhada de decisão sobre a estrutura de recursos, como o redimensionamento de equipes, a não recomposição de vagas ou a redução de contratos de apoio.

Ao reportar o resultado, portanto, prefira a formulação correta. Diga que a racionalização libera o equivalente a determinado número de servidores-ano (a capacidade de trabalho equivalente a um servidor durante um ano inteiro), e não que ela gera economia de caixa. A primeira afirmação se sustenta e a segunda não.

## 3.6 Por que mediana, e não média

Quando você pergunta a vários servidores quanto tempo leva uma etapa, quase sempre um ou dois respondem valores muito acima dos demais. Se usar a média, esses extremos puxam o resultado para cima e distorcem tudo. A mediana, que é o valor do meio da fila, resiste aos extremos e descreve melhor o servidor típico, o que importa porque distribuições de tempo são assimétricas à direita: há um piso natural de horas e não há teto.

!!! note "Exemplo trabalhado"
    Na etapa de estimativa de preços, sete servidores do Instituto Alfa responderam, para complexidade média: 20, 25, 28, 30, 32, 38 e 300 horas. A média seria 67,6 horas, mais do que o dobro do que qualquer servidor típico informou, por causa de uma única resposta. A mediana é 30 horas e representa fielmente o caso comum. A resposta de 300 horas fica sinalizada pelas regras de qualidade do Passo 6, mas a sua retirada deslocaria a mediana de 30 para 29 horas, apenas 3,3%, abaixo do limite de materialidade. Ela é mantida com registro, e o valor que vai para a planilha continua sendo 30 horas. Repare no que esse mesmo exemplo revela quando se olha para a dispersão em vez do centro: com sete respostas, a mediana de 30 horas convive com um intervalo que vai de 20 a 300 horas. O número é utilizável; a precisão que ele aparenta, não. O item 7.1 mostra como medir essa largura sem nenhuma fórmula e como levá-la ao resultado.

## 3.7 Quem responde, o que informa e como os tempos se somam

Três regras deste item decidem se o seu número será comparável com a referência federal. Elas são a causa mais frequente de resultado errado em replicações.

Primeira, o respondente informa apenas as horas que ele próprio dedicou à etapa, não o esforço da equipe inteira. O questionário orienta o cálculo de forma objetiva: estime as horas efetivamente trabalhadas por você, por dia, na atividade, e multiplique pelo número de dias úteis em que você efetivamente atuou nela. Nada de tempo de espera, tramitação, análise por outra unidade ou paralisação.

Segunda, dentro de cada perfil o tempo da etapa é a mediana dos respondentes daquele perfil. Nunca a soma deles, porque vários servidores do mesmo perfil descrevem o mesmo trabalho sob óticas diferentes. A mediana vale para o pregão e para a dispensa em razão do valor. No ciclo do plano de contratações anual, as horas são contadas de outra forma, descrita no item 3.10.

Terceira, entre perfis diferentes a agregação é aditiva. Se uma etapa é executada concomitantemente por mais de um perfil, o tempo da etapa é a soma das medianas de cada perfil, porque cada perfil é um recurso distinto, com CCR próprio. Agrupar todos os respondentes num único conjunto produziria um tempo sem perfil definido. Essa soma é feita no seu papel de trabalho, e o kit recebe apenas o total da etapa.

Nas etapas da Equipe de Planejamento da Contratação, o mesmo raciocínio se aplica aos três subperfis, integrante técnico, integrante requisitante e integrante administrativo: calcula-se a mediana de cada um e somam-se as três. O Anexo II traz a correspondência completa entre etapas e perfis.

!!! warning "Atenção · a exceção da dispensa"
    Na dispensa de licitação em razão do valor a regra é outra. A apuração usa a mediana global de todos os respondentes válidos da etapa na unidade, sem separação por perfil e sem soma, porque nas unidades menores os papéis se confundem na prática. Definido o tempo, o custo resulta da multiplicação pelo CCR do perfil que preponderantemente executa a etapa. Aplicar ao pregão a regra da dispensa, ou o contrário, inviabiliza a comparação com o resultado federal.

## 3.8 Baixa, média e alta complexidade

Um pregão para comprar café não custa o mesmo que um pregão para contratar uma fábrica de software. Por isso o questionário do pregão pede três estimativas de tempo por etapa: para um processo simples (BC), um típico (MC) e um complexo (AC).

No final, os três cenários são combinados pelos pesos que refletem a distribuição real dos seus processos. Se você não tiver essa distribuição, use os pesos federais de 2025, que já vêm pré-carregados: 26,9% de baixa, 64,6% de média e 8,5% de alta complexidade. As definições apresentadas ao respondente são exemplificativas:

| Complexidade | Descrição apenas exemplificativa |
| :--- | :--- |
| **Baixa (BC)** | Bens e serviços comuns e padronizados; baixo valor estimado (até R$ 500 mil) e baixo risco; menos de 10 itens; sem apoio técnico especializado; mercado fornecedor amplo e conhecido. |
| **Média (MC)** | Especificações que exigem adaptação, com alta heterogeneidade; entre 10 e 50 itens; valor estimado acima de R$ 500 mil e até R$ 5 milhões; risco moderado; exigência de área técnica para análises. |
| **Alta (AC)** | Objetos inovadores ou especificações construídas do zero; alta criticidade e alto risco; acima de 50 itens; valor estimado acima de R$ 5 milhões; equipe técnica especializada (obras, engenharia, TIC); mercado fornecedor complexo. |

Se quiser calcular os seus próprios pesos em vez de herdar os federais, classifique os processos homologados do seu exercício pelos critérios de valor e de quantidade de itens do quadro acima e apure a participação de cada faixa. A dispensa de licitação em razão do valor não usa cenários. Por ser um rito simplificado e mais homogêneo, o questionário pede um único tempo total por atividade.

## 3.9 Os nove perfis do processo

O custo é calculado por perfil de atuação, porque a hora de um procurador não custa o mesmo que a hora de um assistente administrativo. São nove perfis no pregão, aos quais as planilhas acrescentam três subperfis da Equipe de Planejamento.

No planejamento: a Área Requisitante, que identifica a necessidade e formaliza a demanda; a Equipe de Planejamento da Contratação, que elabora os estudos, o termo de referência e a estimativa de preços; o Setor de Orçamento e Finanças, que garante a dotação; e a Assessoria Jurídica, que emite o parecer.

Na seleção e formalização: o Agente de Contratação ou Pregoeiro, que conduz o certame; a Equipe de Apoio, que o auxilia; o Setor de Licitações, que gerencia editais e publicações; o Setor de Contratos, que cuida de minutas e formalização; e a Autoridade Competente, que adjudica e homologa. Na dispensa, seis desses perfis participam. Na sua organização, algumas dessas funções podem estar no mesmo setor ou nas mesmas pessoas, e o Passo 3 explica como mapear.

## 3.10 O ciclo do plano de contratações anual

O pregão e a dispensa medidos neste guia começam no documento de formalização da demanda, o DFD. O mesmo DFD alimenta o plano de contratações anual, o PCA. No plano, o setor de contratações reúne as demandas, agrupa as que têm o mesmo objeto, define o calendário e submete tudo à aprovação da autoridade competente. Esse trabalho ocorre antes da instrução de cada processo e também consome horas de servidores.

No Poder Executivo federal, o plano é obrigatório (art. 6º do Decreto nº 10.947/2022). Para os Comandos da Marinha, do Exército e da Aeronáutica, o cumprimento do decreto é dispensável (art. 1º, parágrafo único). Nos estados, no Distrito Federal e nos municípios, a Lei nº 14.133/2021 remete o plano ao regulamento de cada ente (art. 12, inciso VII). Só há ciclo a medir onde o plano é elaborado. O custo do pregão e da dispensa vale com ou sem plano.

O ciclo é medido pelo mesmo método. O custo de cada atividade continua sendo o tempo gasto multiplicado pelo custo-hora de quem a executa. As abas de parâmetros, de overhead e de CCR são as mesmas, e não há cenários de complexidade.

O kit não tem linha própria para o setor de contratações nem para a área técnica. Use o custo-hora da linha que corresponde à mesma equipe na sua estrutura, como o Setor de Licitações. Se nenhuma linha corresponder, calcule o custo-hora em papel de trabalho, pela fórmula da aba CCR_Perfis.

Três pontos mudam em relação ao pregão e à dispensa. O primeiro é o período medido. O plano é elaborado num ano e executado no seguinte, de modo que o ciclo de um mesmo plano atravessa dois anos. Meça o que a unidade fez no ano civil, com a mesma folha e a mesma despesa usadas no CCR. Nesse ano entram a elaboração e as revisões do plano seguinte e a execução e a prestação de contas do plano em vigor.

O segundo é o DFD. O tempo de elaborar o DFD já entra na primeira etapa do pregão e da dispensa. Ele fica fora do ciclo, para que o mesmo trabalho não seja contado duas vezes.

O terceiro é a forma de contar as horas. No pregão e na dispensa, usa-se a mediana, porque vários servidores descrevem o mesmo trabalho. No ciclo, cada servidor faz uma parte de um trabalho que acontece uma vez por ano. Por isso, nas atividades feitas uma vez no ciclo, as horas de quem participou se somam.

Nas atividades que se repetem, como analisar cada DFD ou preparar cada relatório de riscos, pergunte quanto tempo leva uma ocorrência. Tome a mediana das respostas e multiplique pelo número de ocorrências do ano, que o PGC ou os registros da unidade informam. O Anexo VI traz exemplos de atividades e a forma de contar cada uma.

### Exemplo trabalhado · o ciclo do PCA no Instituto Alfa

O exemplo simula uma unidade federal de porte médio, com 200 DFDs registrados no ano. Os volumes e as horas são hipóteses, porque o levantamento federal não mediu o ciclo. Os custos-hora são os da aba CCR_Perfis do kit, que ficam dentro da faixa observada nas 10 unidades do levantamento. No Instituto Alfa, a área técnica corresponde à Equipe de Planejamento, e o setor de contratações, ao Setor de Licitações.

| Atividade | Como contar | Horas | Custo-hora | Custo |
| :--- | :--- | :---: | :---: | :---: |
| **1 · Análise dos DFDs** | Área técnica: 200 DFDs × 2 h | 400 | R$ 175,60 | R$ 70.240,00 |
| **2 · Agregação, consolidação e calendário** | Setor: 160 + 140 + 120 + 100 h | 520 | R$ 134,80 | R$ 70.096,00 |
| **3 · Revisões do plano** | Setor: 2 revisões × 40 h | 80 | R$ 134,80 | R$ 10.784,00 |
| **4 · Verificação de aderência e alterações** | Setor: 150 demandas × 0,5 h + 20 alterações × 3 h | 135 | R$ 134,80 | R$ 18.198,00 |
| **5 · Relatórios de riscos e justificativas** | Setor: 3 relatórios × 16 h + 30 justificativas × 1 h | 78 | R$ 134,80 | R$ 10.514,40 |
| **6 · Aprovações e medidas de correção** | Autoridade: soma das horas | 26 | R$ 312,93 | R$ 8.136,18 |
| **Total do ciclo no ano** | | **1.239** | | **R$ 187.968,58** |

O ciclo custa R$ 187.968,58 por ano e consome 1.239 horas, ou 0,85 servidor-ano (1.239 ÷ 1.461,6). Só a elaboração do plano, até a aprovação, custa R$ 142.213,58: as linhas 1 e 2 e as 6 horas da autoridade na aprovação. O ciclo equivale a cerca de seis pregões do próprio Instituto Alfa, que custam R$ 30.876 cada.

!!! warning "Atenção · o ciclo do PCA não se soma ao custo do processo"
    O custo do ciclo é um valor por ano e não tem referência federal, porque o levantamento da CGU não o mediu. Não o some ao custo do pregão nem ao da dispensa. Isso misturaria um custo anual com um custo por processo e impediria a comparação com a régua federal.

    Se quiser o custo total de planejar e contratar no ano, faça a soma no total anual: custo do ciclo mais o número de pregões e de dispensas do ano multiplicado pelo custo de cada um. Registre na declaração de premissas as atividades medidas e a forma de contar cada uma.

<br>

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

# 5. Trilha do pregão: passo a passo na planilha

<div style="border: 1px solid #cbd5e1; border-radius: 10px; background-color: #ffffff; padding: 20px 18px; margin: 20px 0; box-sizing: border-box; max-width: 100%;">

  <!-- Trilha contínua dos 9 passos (quebra automaticamente em telas estreitas) -->
  <div style="display: flex; align-items: flex-start; justify-content: center; flex-wrap: wrap; column-gap: 6px; row-gap: 18px; margin-bottom: 16px;">

    <div style="text-align: center; width: 68px; flex-shrink: 0;">
      <div style="width: 40px; height: 40px; border-radius: 50%; background-color: #164e87; color: #fff; font-weight: bold; display: flex; align-items: center; justify-content: center; margin: 0 auto 6px auto;">1</div>
      <div style="font-size: 13px; color: #164e87;">Inputs</div>
    </div>
    <div style="color: #64748b; font-size: 18px; font-weight: bold; margin-top: 8px; flex-shrink: 0;">→</div>

    <div style="text-align: center; width: 68px; flex-shrink: 0;">
      <div style="width: 40px; height: 40px; border-radius: 50%; background-color: #164e87; color: #fff; font-weight: bold; display: flex; align-items: center; justify-content: center; margin: 0 auto 6px auto;">2</div>
      <div style="font-size: 13px; color: #164e87;">Custos</div>
    </div>
    <div style="color: #64748b; font-size: 18px; font-weight: bold; margin-top: 8px; flex-shrink: 0;">→</div>

    <div style="text-align: center; width: 68px; flex-shrink: 0;">
      <div style="width: 40px; height: 40px; border-radius: 50%; background-color: #164e87; color: #fff; font-weight: bold; display: flex; align-items: center; justify-content: center; margin: 0 auto 6px auto;">3</div>
      <div style="font-size: 13px; color: #164e87;">Pools</div>
    </div>
    <div style="color: #64748b; font-size: 18px; font-weight: bold; margin-top: 8px; flex-shrink: 0;">→</div>

    <div style="text-align: center; width: 68px; flex-shrink: 0;">
      <div style="width: 40px; height: 40px; border-radius: 50%; background-color: #164e87; color: #fff; font-weight: bold; display: flex; align-items: center; justify-content: center; margin: 0 auto 6px auto;">4</div>
      <div style="font-size: 13px; color: #164e87;">CCR</div>
    </div>
    <div style="color: #64748b; font-size: 18px; font-weight: bold; margin-top: 8px; flex-shrink: 0;">→</div>

    <div style="text-align: center; width: 82px; flex-shrink: 0;">
      <div style="width: 40px; height: 40px; border-radius: 50%; background-color: #164e87; color: #fff; font-weight: bold; display: flex; align-items: center; justify-content: center; margin: 0 auto 6px auto;">5</div>
      <div style="font-size: 13px; color: #164e87;">Questionário</div>
    </div>
    <div style="color: #64748b; font-size: 18px; font-weight: bold; margin-top: 8px; flex-shrink: 0;">→</div>

    <div style="text-align: center; width: 68px; flex-shrink: 0;">
      <div style="width: 40px; height: 40px; border-radius: 50%; background-color: #164e87; color: #fff; font-weight: bold; display: flex; align-items: center; justify-content: center; margin: 0 auto 6px auto;">6</div>
      <div style="font-size: 13px; color: #164e87;">Limpeza</div>
    </div>
    <div style="color: #64748b; font-size: 18px; font-weight: bold; margin-top: 8px; flex-shrink: 0;">→</div>

    <div style="text-align: center; width: 72px; flex-shrink: 0;">
      <div style="width: 40px; height: 40px; border-radius: 50%; background-color: #164e87; color: #fff; font-weight: bold; display: flex; align-items: center; justify-content: center; margin: 0 auto 6px auto;">7</div>
      <div style="font-size: 13px; color: #164e87;">Medianas</div>
    </div>
    <div style="color: #64748b; font-size: 18px; font-weight: bold; margin-top: 8px; flex-shrink: 0;">→</div>

    <div style="text-align: center; width: 68px; flex-shrink: 0;">
      <div style="width: 40px; height: 40px; border-radius: 50%; background-color: #164e87; color: #fff; font-weight: bold; display: flex; align-items: center; justify-content: center; margin: 0 auto 6px auto;">8</div>
      <div style="font-size: 13px; color: #164e87;">Tempos</div>
    </div>
    <div style="color: #64748b; font-size: 18px; font-weight: bold; margin-top: 8px; flex-shrink: 0;">→</div>

    <div style="text-align: center; width: 72px; flex-shrink: 0;">
      <div style="width: 40px; height: 40px; border-radius: 50%; background-color: #15803d; color: #fff; font-weight: bold; display: flex; align-items: center; justify-content: center; margin: 0 auto 6px auto;">9</div>
      <div style="font-size: 13px; color: #15803d; font-weight: bold;">Resultado</div>
    </div>

  </div>

  <!-- Rodapé -->
  <div style="border-top: 1px solid #e2e8f0; padding-top: 12px; text-align: center; font-size: 13.5px; color: #334155;">
    A trilha completa · os nove passos valem igualmente para a dispensa, com o seu próprio questionário
  </div>

</div>

!!! tip "Planilha de apoio"
    **Dica:** [Baixar a Planilha de Custo — Pregão Eletrônico (.xlsx)](planilhas/2-planilha-de-custo-pregao-final.xlsx)

Abra o arquivo [“2. Planilha de Custo - Pregão.xlsx”](planilhas/2-planilha-de-custo-pregao-final.xlsx). A aba Instruções resume a ordem de preenchimento e a legenda de cores: células amarelas recebem os seus dados; células brancas com borda contêm fórmulas e não devem ser editadas. Ao longo dos passos usaremos o Instituto Alfa, órgão fictício com 1.500 servidores, que já vem preenchido como exemplo.

## <span style="display: inline-flex; align-items: center; justify-content: center; width: 28px; height: 28px; border-radius: 50%; background-color: #164e87; color: #ffffff; font-size: 15px; font-weight: bold; vertical-align: middle; margin-right: 6px;">1</span> Passo 1 · Aba Inputs

Preencha as células amarelas: o ano de referência, o nome da sua unidade, a taxa efetiva de contribuição patronal da sua folha e a taxa da carreira da assessoria jurídica, se for externa, como a AGU. Em seguida, informe os três pesos de complexidade do seu portfólio de processos. Confira a soma antes de seguir: a [planilha](planilhas/2-planilha-de-custo-pregao-final.xlsx) não verifica esse campo e, se os três pesos não fecharem em 100%, todo o custo ponderado sai errado sem qualquer aviso na aba Resultado.

Os campos de jornada, dias úteis e fator de eficiência vêm preenchidos com os parâmetros federais e já calculam a capacidade prática de 87.696 minutos. Podem ser ajustados à realidade da sua unidade, nas condições das perguntas 3 e 11, lembrando que a comparação com a referência federal só vale na configuração padrão. Comece pelo campo 2: substituir Instituto Alfa (EXEMPLO) pelo nome da sua unidade é o que desliga os avisos de dado ilustrativo e ativa a leitura oficial na aba Resultado.

!!! note "Exemplo trabalhado · taxa patronal efetiva"
    O Instituto Alfa apurou na folha que recolheu R$ 38,5 milhões de contribuições patronais, somados RPPS e Funpresp, sobre R$ 200 milhões de remunerações no ano. A taxa efetiva é 38,5 ÷ 200 = 19,25%. É essa conta, com os números da sua folha, que deve entrar no campo 4. Não use um percentual genérico de livro. No levantamento federal, a taxa efetiva variou de 8,89% a 24,11% entre as unidades, conforme a composição de vínculos de cada uma.

## <span style="display: inline-flex; align-items: center; justify-content: center; width: 28px; height: 28px; border-radius: 50%; background-color: #164e87; color: #ffffff; font-size: 15px; font-weight: bold; vertical-align: middle; margin-right: 6px;">2</span> Passo 2 · Aba Custos_Indiretos

Peça ao setor de orçamento a execução liquidada do GND 3 do exercício e classifique apenas quatro grupos: custos prediais (energia, água, limpeza, vigilância, manutenção, locação de imóveis), tecnologia da informação e comunicação, apoio administrativo em sentido literal (recepção, protocolo, material de expediente, reprografia) e demais custos estruturais, incluindo capacitação.

Informe também o total de servidores da unidade, contando todos os CPFs com remuneração no ano, qualquer que seja o vínculo: ativos permanentes, ocupantes de cargo em comissão, requisitados, servidores em exercício descentralizado e inclusive os cedidos a outros órgãos, que permanecem na folha de origem.

Incluir os cedidos amplia o denominador, reduz o custo indireto por hora e é, portanto, conservador, além de dispensar o mapeamento individual de lotação física. A [planilha](planilhas/2-planilha-de-custo-pregao-final.xlsx) soma os quatro grupos, calcula a capacidade total e entrega o overhead por minuto.

!!! warning "Atenção · o que fica de fora"
    As exclusões taxativas são: diárias e passagens, bolsas e auxílio a pesquisadores, alimentação, festividades, gratificação por encargo de curso ou concurso, taxas, comissões e corretagens, material hospitalar e farmacológico, assinaturas, ajuda de custo, indenizações e restituições e contribuições previdenciárias de terceiros. São despesas episódicas, indenizatórias ou de atividade-fim, que não sustentam a estrutura administrativa permanente por hora de capacidade.

    Há uma exclusão de natureza distinta e igualmente importante. Auxílio-alimentação, auxílio-transporte e assistência à saúde pagos no GND 3 também saem do overhead, porque já entram no CCR pelo lado da folha. Mantê-los nos dois lugares contaria o mesmo custo duas vezes.

!!! note "Exemplo trabalhado · overhead"
    O Instituto Alfa classificou R$ 20 milhões de prediais, R$ 8 milhões de TIC, R$ 10 milhões de apoio administrativo e R$ 4 milhões de demais custos, totalizando R$ 42 milhões elegíveis. Com 1.500 servidores, a capacidade total é 1.500 × 87.696 = 131.544.000 minutos. O overhead é 42.000.000 ÷ 131.544.000 = R$ 0,3193 por minuto, ou R$ 19,16 por hora. Esse valor entra igual no custo-hora de todos os perfis.

## <span style="display: inline-flex; align-items: center; justify-content: center; width: 28px; height: 28px; border-radius: 50%; background-color: #164e87; color: #ffffff; font-size: 15px; font-weight: bold; vertical-align: middle; margin-right: 6px;">3</span> Passo 3 · Aba Pools_Perfis

Aqui você traduz os nove perfis do processo para a sua estrutura real. Para cada perfil, identifique o setor correspondente, que é o pool (conjunto de servidores que executa as atividades daquele perfil e serve de base ao respectivo custo-hora), registre a justificativa, informe quantos servidores ele tem e calcule na folha duas medianas: a remuneração anual bruta de todos os servidores do pool e o benefício anual apenas de quem recebe benefício.

Em órgãos típicos, a Área Requisitante e Equipe de Planejamento corresponde às diretorias finalísticas; agente, apoio e licitações, à coordenação de licitações; contratos, à coordenação de contratos; e orçamento, à coordenação de orçamento e finanças.

Quatro regras de apuração da folha decidem a qualidade dessas medianas e são detalhadas no Anexo III. Em resumo: anualize quem trabalhou menos de doze meses, dividindo o acumulado pelos meses ativos e multiplicando por doze; depois de anualizar, descarte os registros com remuneração anual abaixo do piso de inclusão, que filtra vínculos residuais; inclua os servidores sem cargo declarado quando lotados em unidade executora, porque eles participam das atividades; e use a mediana do benefício apenas entre quem efetivamente recebe, ignorando os zeros.

Para a Autoridade Competente, use o valor individual do ocupante do cargo na coluna de remuneração, porque o cargo é unipessoal; na coluna de servidores, porém, informe quantos ocupantes exercem a competência, inclusive por delegação, porque essa coluna mede capacidade e não remuneração. Para a Assessoria Jurídica externa, lance a remuneração daquela carreira.

A [planilha](planilhas/2-planilha-de-custo-pregao-final.xlsx) aplica automaticamente a taxa patronal específica informada no campo 5 dos Inputs. O overhead, porém, é único: o kit adota um só pool de custos indiretos para todos os perfis, inclusive o jurídico, simplificação validada empiricamente no levantamento federal, com divergência de 0,62% no órgão testado.

A coluna de servidores merece atenção. Ela não entra no cálculo do CCR, que trabalha com medianas, mas é a base de comparação do teste de coerência em servidores-ano do item 7.1. Preencha-a com o efetivo que de fato executa as atividades daquele perfil. Quando dois perfis são exercidos pelas mesmas pessoas, como ocorre entre a Equipe de Planejamento consolidada e os seus três subperfis, informe o efetivo em uma única das linhas, sob pena de contar o mesmo servidor duas vezes.

As três linhas de subperfil da Equipe de Planejamento servem para que a unidade que os distingue verifique se as suas remunerações medianas divergem. Quando divergem pouco, repita nas três os valores da linha consolidada. Postos terceirizados que executem etapas do processo não têm linha própria neste kit: o seu custo já entra pelo overhead, na rubrica de apoio administrativo, e o tempo que dedicam às etapas, quando respondem ao questionário, é valorado pelo CCR do perfil responsável. A pergunta 12 das perguntas frequentes detalha o efeito dessa convenção e o que registrar na declaração de premissas.

!!! warning "Atenção · erro mais comum neste passo"
    Não use a remuneração do contracheque de um mês multiplicada por 12. Um servidor com contracheque de R$ 12.000 custa R$ 144.000 nessa conta errada, mas o acumulado anual real, com gratificação natalina, adicional de férias e demais parcelas, pode passar de R$ 160.000. Use o acumulado anual bruto da folha, que já captura tudo.

## <span style="display: inline-flex; align-items: center; justify-content: center; width: 28px; height: 28px; border-radius: 50%; background-color: #164e87; color: #ffffff; font-size: 15px; font-weight: bold; vertical-align: middle; margin-right: 6px;">4</span> Passo 4 · Aba CCR_Perfis

Nada a preencher. A aba busca as medianas do Passo 3, aplica os encargos, soma os benefícios, divide pela capacidade prática e incorpora o overhead, entregando o custo por minuto e por hora de cada perfil. Confira três coisas. A coluna final, em reais por hora, tem valores plausíveis para a sua realidade salarial?

A linha da Assessoria Jurídica está usando a taxa patronal do campo 5, e não a do campo 4? E a hierarquia faz sentido? Em geral, autoridade e jurídica custam mais por hora que os demais perfis. A última linha da aba avisa sozinha quando algum CCR sai da faixa usual de R$ 30 a R$ 800 por hora.

!!! note "Exemplo trabalhado · conferência do CCR"
    Área Requisitante do Instituto Alfa: remuneração mediana de R$ 180.000, encargos de 19,25% equivalentes a R$ 34.650 e benefícios de R$ 14.000 somam R$ 228.650 por ano. Dividindo pela capacidade de 87.696 minutos, chega-se a R$ 2,6073 por minuto. Somando o overhead de R$ 0,3193, o CCR é de R$ 2,9266 por minuto, ou R$ 175,60 por hora. Confira na célula J6 da aba.

## <span style="display: inline-flex; align-items: center; justify-content: center; width: 28px; height: 28px; border-radius: 50%; background-color: #164e87; color: #ffffff; font-size: 15px; font-weight: bold; vertical-align: middle; margin-right: 6px;">5</span> Passo 5 · Aplicar o questionário de tempos

O questionário completo da CGU é o Anexo IV deste guia, com as 22 atividades, o quadro que indica quais questões cabem a cada perfil, os campos de resposta para os três cenários, a fundamentação legal e o espaço de justificativa. Você pode imprimi-lo, distribuí-lo como arquivo ou transpor as questões para um formulário eletrônico. O importante é usar as questões como estão, para garantir comparabilidade.

Envie aos servidores que efetivamente executam as etapas: quem elabora termos de referência, quem conduz certames, quem emite pareceres, quem homologa. Cada servidor responde apenas às questões do seu perfil. Quem acumula perfis preenche o questionário separadamente para cada papel. Busque pelo menos três respondentes por perfil e conceda prazo de cerca de dez dias úteis, com um lembrete no meio do caminho.

Exija a justificativa de cada estimativa. Ela é o principal antídoto contra o viés de memória e de ancoragem, que é a fragilidade conhecida de qualquer coleta de tempo por autodeclaração. Peça que a estimativa seja ancorada em evidência verificável, como a análise de processos concluídos no sistema eletrônico de informações, os registros dos sistemas de compras ou indicadores de desempenho da unidade.

!!! note "Modelo · convite aos respondentes"
    Prezada equipe, nossa organização está medindo quanto custa, em horas de trabalho, conduzir cada etapa do processo de contratação, pela mesma metodologia aplicada pela CGU aos órgãos federais. Pedimos que responda ao questionário anexo apenas nas questões do seu perfil de atuação.

    Informe as horas que você pessoalmente dedica à atividade, e não o esforço da equipe inteira. Para calcular, estime as horas efetivamente trabalhadas por você, por dia, na atividade, e multiplique pelo número de dias úteis em que você atuou nela.

    Desconsidere tempos de espera e tramitação. Não há resposta certa: o que buscamos é a sua experiência real. As respostas serão tratadas apenas de forma agregada, sem identificação individual, e o resultado orientará a simplificação do nosso processo. Prazo: [data]. Dúvidas: [contato].

### Se a assessoria jurídica não responder

O tempo da análise jurídica no pregão pode ser tomado do levantamento federal, feito junto à própria AGU. Na administração direta, 10 horas na baixa, 11 na média e 13 na alta complexidade. Nas autarquias e fundações, 6, 11 e 19 horas, respectivamente. A diferença entre os dois regimes é estrutural, de fluxo, e foi confirmada pela AGU. Registre o uso na justificativa da etapa.

## <span style="display: inline-flex; align-items: center; justify-content: center; width: 28px; height: 28px; border-radius: 50%; background-color: #164e87; color: #ffffff; font-size: 15px; font-weight: bold; vertical-align: middle; margin-right: 6px;">6</span> Passo 6 · Limpar as respostas antes de usar, em papel de trabalho

Respostas de questionário vêm com ruído, e usar tudo sem crítica contamina o resultado. Antes de qualquer regra, uma convenção: o valor zero é tratado como dado ausente, e não como tempo nulo. Em formulário eletrônico o campo costuma iniciar em zero, e quem não participa da etapa tende a não alterá-lo, de modo que incluir os zeros rebaixaria artificialmente a mediana.

Monte para isso uma planilha de apuração própria, fora do kit, que devolva linha a linha a mediana, o número de respondentes, o intervalo da mediana, a mediana recalculada sem o maior valor, o deslocamento que ele provoca e a sinalização correspondente.

Aplique então, nesta ordem, cinco regras que, somadas à convenção do zero já enunciada, perfazem as seis regras de qualidade referidas nos kits. A ordem importa, porque cada uma opera sobre a base já depurada pela anterior.

| Ordem | Regra | O que fazer |
| :---: | :--- | :--- |
| **1** | **Duplicidade** | Se a mesma pessoa respondeu mais de uma vez, mantenha apenas a submissão mais recente, que é a versão refletida pelo próprio respondente. |
| **2** | **Cenário único (pregão)** | Exclua integralmente o respondente que preencheu apenas a baixa complexidade, com média e alta nulas ou em branco em ao menos 15 das 22 etapas. Ele não diferenciou cenários, e o valor único informado deixa de ser interpretável até mesmo como cenário simples. |
| **3** | **Escopo (dispensa)** | Exclua o respondente cujo tempo em uma etapa reúna, cumulativamente, valor superior a cinco vezes a mediana dos demais e incompatibilidade com o escopo legal da dispensa. |
| **4** | **Ordem lógica** | Verifique, célula a célula, se BC ≤ MC ≤ AC. Violada a relação, exclua o valor transgressor na prioridade alta, baixa e média, no nível da célula, sem excluir o respondente. Não reordene nem troque os valores de lugar. |
| **5** | **Valor atípico** | Sobre os valores válidos de cada perfil, etapa e cenário, sinalize o que se afasta demais do centro do grupo. O deslocamento da mediana acima de 20% quando o valor é retirado define quais sinalizações merecem apuração. Antes de excluir, confronte o valor com a justificativa do respondente e, sempre que possível, com ele próprio. |

!!! warning "Atenção · células com poucas observações"
    Com menos de três observações não há teste de atipicidade possível. Nesses casos, marque a célula e leve-a à conferência da área, sem excluir nada por conta própria. Com duas observações, sinalize manualmente quando a razão entre o maior e o menor valor exceder dez vezes. Registre todas as sinalizações, inclusive as mantidas, em papel de trabalho próprio, com etapa, cenário, perfil, valor, mediana, número de observações e decisão. Toda exclusão deve ser reversível mediante evidência.

## <span style="display: inline-flex; align-items: center; justify-content: center; width: 28px; height: 28px; border-radius: 50%; background-color: #164e87; color: #ffffff; font-size: 15px; font-weight: bold; vertical-align: middle; margin-right: 6px;">7</span> Passo 7 · Apurar as medianas em papel de trabalho

Depois da limpeza, organize as respostas válidas no seu papel de trabalho, uma linha por etapa, perfil e cenário, uma coluna por respondente, e calcule a mediana de cada linha. Registre ao lado duas coisas que viajam com a mediana até o fim do trabalho: o número de respondentes que a sustentam e o intervalo de ordem estatística do item 7.1.

Lembre a regra do item 3.7: mediana dentro do perfil e soma entre perfis, ambas executadas aqui, no seu papel de trabalho. O kit recebe o tempo já consolidado da etapa. Etapas com menos de três respostas valem, mas devem ser tratadas como de baixa robustez, sem conclusões fortes, e o papel de trabalho deve consignar isso. O papel de trabalho é a peça que sustenta o número diante de questionamento futuro: guarde-o com a mesma disciplina de qualquer evidência de auditoria.

## <span style="display: inline-flex; align-items: center; justify-content: center; width: 28px; height: 28px; border-radius: 50%; background-color: #164e87; color: #ffffff; font-size: 15px; font-weight: bold; vertical-align: middle; margin-right: 6px;">8</span> Passo 8 · Aba Tempos_Etapas

Esta é a aba onde você digita. Há uma linha por etapa, com uma célula amarela para cada cenário: lance nelas o tempo consolidado da etapa, já somado entre perfis no seu papel de trabalho.

Depois do marcador de bloco vem a coluna de perfil responsável. Ela decide qual CCR valora o tempo daquela etapa, e o seu texto precisa coincidir exatamente com uma linha da aba CCR_Perfis. Em seguida há uma coluna para o número de respondentes que sustentam a mediana: preenchê-la custa um dígito por linha e é o que permite ao kit dizer, na aba Resultado, que parcela da manchete (o número principal do trabalho, aquele destinado à comparação externa) repousa em estimativas fracas.

A coluna de origem do tempo é obrigatória e é o vínculo entre a célula e o papel de trabalho: escreva ali de onde veio aquele valor, se de mediana apurada, de proxy federal (valor de referência do levantamento da CGU, adotado quando a medição própria não é possível), de imputação (substituição de um valor ausente por outro derivado dos dados disponíveis) ou de conferência da área. A última coluna sinaliza sozinha cenário em branco ou etapa não aplicável, zero lançado, ordem entre cenários violada, perfil fora da lista, origem não informada, nº não informado e nº abaixo de três.

A valoração reproduz o desenho aplicado no levantamento federal. O tempo consolidado da etapa é multiplicado pelo CCR do perfil responsável, aquele que preponderantemente a executa. Nas etapas em que mais de um perfil atua, a soma das medianas já foi feita no papel de trabalho, e a diferença entre os CCRs dos perfis envolvidos passa a ser a única aproximação do modelo. Ela é pequena quando os perfis pertencem a carreiras próximas e material quando não pertencem, hipótese em que convém registrar a composição de horas por perfil na declaração de premissas.

A Equipe de Apoio não tem etapa própria na cesta de referência, porque no levantamento federal o seu tempo foi captado nas linhas do Agente de Contratação. Se a sua unidade a mede em separado, troque o perfil responsável da etapa correspondente e registre a decisão na coluna de origem, ciente de que isso desloca a comparabilidade com a régua federal.

Cada etapa traz o fundamento legal correspondente, útil para responder a questionamentos internos sobre por que aquela etapa existe, e um marcador de bloco: REC para as 17 etapas recorrentes, presentes em todo processo; SRP para as três etapas que só existem quando há registro de preços; e CONT para as duas que só existem quando há impugnação, pedido de esclarecimento ou recurso. Os subtotais por bloco são calculados automaticamente.

!!! note "Exemplo trabalhado · da mediana ao custo"
    Com as medianas lançadas, a aba Custo_Pregão calcula cada custo sem nenhuma intervenção. O documento de formalização da demanda do Instituto Alfa, com 6 horas medianas na complexidade média e perfil da Área Requisitante a R$ 175,60 por hora, custa R$ 1.053,57 no cenário médio. A mesma lógica se repete nas 22 etapas e nos três cenários.

## <span style="display: inline-flex; align-items: center; justify-content: center; width: 28px; height: 28px; border-radius: 50%; background-color: #164e87; color: #ffffff; font-size: 15px; font-weight: bold; vertical-align: middle; margin-right: 6px;">9</span> Passo 9 · Ler a aba Resultado

A aba final mostra tudo em uma tela. A manchete, destacada em verde, é o custo recorrente do pregão. Abaixo dela vêm os adicionais de registro de preços e de contencioso, custos cheios para somar apenas quando o processo os utiliza, o esforço por processo em horas, o custo recorrente em cada cenário de complexidade e a ancoragem histórica no estudo FIA/USP.

A robustez do número responde a uma pergunta que costuma ser feita e raramente é respondida. Quantos respondentes sustentam este número? A aba Resultado não a calcula. Ela vem da última coluna da aba Tempos_Etapas, que marca linha a linha as etapas sustentadas por menos de três respondentes. Conte essas linhas e apure em papel de trabalho, na forma do item 7.1, que percentual da manchete vem delas.

A última linha da aba traz a ancoragem histórica no estudo FIA/USP. Ela não é validação independente. O estudo é de 2007, sob a Lei nº 8.666/1993, com outra cesta de artefatos, e a atualização por IPCA não captura o ganho real das carreiras no período.

Leia a proximidade como coerência de magnitude, nunca como confirmação. Acima da tabela, uma célula de status identifica a unidade avaliada. Enquanto o nome fictício permanecer na aba Inputs, ela exibe em coral o aviso de resultado ilustrativo. Com o nome real, muda para verde e confirma a leitura.

Ao lado de cada componente está a referência federal de 2025 e o percentual da sua unidade em relação a ela. No exemplo, o pregão recorrente ponderado do Instituto Alfa sai por R$ 30.876, cerca de 47% da referência federal de R$ 66.271, coerente com um órgão de remunerações menores que a mediana federal.

!!! warning "Atenção · como interpretar a comparação"
    A comparação com a referência federal só vale se você manteve a mesma cesta de etapas, a mesma capacidade prática e as mesmas regras de agregação. Um custo menor que o federal não significa, por si, eficiência: pode refletir apenas remunerações menores. Um custo maior tampouco significa desperdício: pode refletir carreiras mais caras. No levantamento federal, o custo-hora variou 3,6 vezes entre as unidades, e foi ele, e não o tempo de execução, o principal fator a explicar a diferença de custo entre elas.

    O que a régua revela de mais valioso é a estrutura interna do seu processo: quais etapas concentram custo, tipicamente estudo técnico preliminar, termo de referência, estimativa de preços e ajustes após o parecer jurídico, que no federal responderam por 71,6% do custo recorrente, e onde simplificar.

<br>

# 6. Trilha da dispensa: o que muda

!!! tip "Planilha de apoio"
    **Dica:** [Baixar a Planilha de Custo — Dispensa de Licitação em Razão do Valor (.xlsx)](planilhas/3-planilha-de-custo-dispensa-final.xlsx)
    
Abra o arquivo [“3. Planilha de Custo - Dispensa.xlsx”](planilhas/3-planilha-de-custo-dispensa-final.xlsx). Os quatro primeiros passos são idênticos aos do pregão, com três simplificações: não há pesos de complexidade a informar, o mapeamento envolve apenas os seis perfis que atuam na dispensa e a aba CCR_Perfis não traz a linha de verificação de faixa, de modo que a conferência dos custos-hora é visual. Se você já preencheu o kit do pregão, pode copiar os mesmos valores de folha e de overhead. A aba de digitação dos tempos chama-se Tempos_DBV, e a de cálculo, Custo_Dispensa.

A coleta muda em três pontos. Primeiro, o questionário do Anexo V, com as 12 atividades do rito do art. 72, pede um único tempo total por atividade, sem cenários, e a apuração usa a mediana global de cada etapa, sem separação por perfil nem soma. Segundo, se a análise jurídica for feita por assessoria externa e você não conseguir medir o tempo dela, use 6 horas, valor de referência obtido no levantamento federal junto às Equipes de Licitações e Contratos da Procuradoria-Geral Federal, e valore pelo CCR da própria AGU. Terceiro, na autorização final considere apenas o tempo da autoridade competente, por se tratar de ato singular e indelegável, e não o de quem prepara o despacho.

A leitura final traz três números. O mínimo estrito, manchete da dispensa, soma as oito etapas que compõem o núcleo de referência do modelo, marcadas OBR na [planilha](planilhas/3-planilha-de-custo-dispensa-final.xlsx). As quatro etapas condicionais, marcadas COND, são aquelas cuja exigibilidade a norma subordina expressamente à cláusula se for o caso, ou cuja dispensa foi normatizada, e medem a economia potencial de racionalizar artefatos facultativos. E o total das 12 etapas mostra o processo completo quando tudo é produzido. O relatório de origem reporta esses dois recortes como mínimo estrito e etapas evitáveis, designação mantida aqui para permitir a comparação direta com as suas figuras.

!!! note "Por que as quatro etapas são condicionais"
    O art. 72, inciso I, da Lei nº 14.133/2021 exige o estudo técnico preliminar e a análise de riscos apenas se for o caso, faculdade reafirmada, quanto ao estudo, pelo art. 14, inciso I, da Instrução Normativa Seges nº 58/2022 nas hipóteses dos incisos I e II do art. 75. O inciso III do mesmo art. 72 condiciona o parecer jurídico à cláusula se for o caso, e o art. 53, § 5º, autoriza a autoridade jurídica máxima a definir, em ato próprio, as hipóteses de dispensa da análise jurídica, considerados o baixo valor, a baixa complexidade, a entrega imediata ou o uso de minutas padronizadas.

    No âmbito federal, a Orientação Normativa AGU nº 69/2021 já exerceu essa competência e afastou a obrigatoriedade da manifestação jurídica nas contratações diretas de pequeno valor fundadas no art. 75, incisos I ou II, salvo se houver contrato não padronizado pelo órgão jurídico ou dúvida suscitada pelo administrador quanto à legalidade da dispensa. Fora dessas hipóteses, a etapa não é evitável. Antes de suprimir qualquer artefato, verifique o ato normativo aplicável ao seu ente e registre o enquadramento nos autos.

<br>

# 7. Validar antes de publicar o número

Um número de custo circula rápido dentro da organização e é difícil de corrigir depois. Três procedimentos baratos separam uma estimativa defensável de uma planilha preenchida, e nenhum deles exige nova coleta. O primeiro mede a largura e a robustez do número. O segundo o submete à conferência da área que executa o processo. O terceiro registra as decisões de depuração e as premissas adotadas. A aba Resultado do kit do pregão já entrega dois insumos prontos para o primeiro deles, o custo em cada cenário de complexidade e a triangulação com o estudo FIA/USP; no kit da dispensa, que não trabalha com cenários, o insumo automático é apenas a triangulação. Os três procedimentos são documentados em papel de trabalho.

## 7.1 Medir a largura e a robustez do número

A mediana de uma etapa não carrega, sozinha, a dispersão das respostas que a produziram. Registrar essa dispersão custa duas colunas no papel de trabalho e é o que impede que o resultado aparente uma precisão que ele não tem. Quatro leituras bastam, e nenhuma delas exige fórmula estatística.

A primeira é o intervalo de ordem estatística de cada etapa. Ao lado de cada mediana, anote a menor e a maior resposta válida daquele perfil e cenário, já depois da depuração do Passo 6. São simplesmente o primeiro e o último valor da fila ordenada. No exemplo do item 3.6, a mediana de 30 horas convive com respostas que vão de 20 a 300 horas, e é isso que precisa ser dito quando o número for apresentado.

A segunda já vem pronta na aba Resultado do kit do pregão. O custo recorrente nos cenários de baixa e de alta complexidade delimita a faixa dentro da qual o processo tipo se move. Apresente a manchete sempre dentro dessa faixa, nunca isolada.

A terceira é a robustez da base. Conte quantas etapas a coluna de sinalização marcou com nº abaixo de três respondentes e some o custo ponderado dessas linhas. Se elas responderem por mais de 20% da manchete, o número serve para ordem de grandeza e para priorizar etapas, mas não sustenta conclusão sobre etapa isolada.

A quarta é o teste de coerência em servidores-ano. Multiplique o esforço por processo pelo volume anual de processos da unidade, divida por 1.461,6 horas e compare o resultado com o efetivo informado na aba Pools_Perfis. Se a conta exigir mais servidores do que os pools têm, o tempo declarado está superestimado em algum ponto, e a divergência precisa ser localizada antes da publicação.

## 7.2 Conferência pela área de contratações

Envie o consolidado por etapa e cenário à área que executa o processo e peça que ela atue como instância revisora, não como respondente adicional. Foi assim que o levantamento federal fechou. Compare o total revisado pela área com o total apurado, registre a divergência percentual no seu papel de trabalho e siga a regra a seguir.

| Divergência no custo total | Encaminhamento |
| :--- | :--- |
| **Abaixo de 5%** | A conferência fecha. Registre a manifestação da área e siga. |
| **Entre 5% e 10%** | Mantenha o número apurado e apresente a leitura da área como cenário de sensibilidade, em memória de conferência apartada. |
| **Acima de 10%** | Não publique. Identifique as etapas responsáveis pela divergência e refaça a coleta nelas, com respondentes adicionais. |

## 7.3 Registrar as decisões e declarar as premissas

O que sustenta o número diante de um questionamento futuro não é a planilha, é o registro. Anote no papel de trabalho todas as sinalizações de valor atípico, inclusive as que você decidiu manter, com etapa, perfil, cenário, valor, mediana, regra aplicada, decisão e razão; a coluna de origem do tempo da aba Tempos_Etapas deve remeter a esse registro, linha a linha.

Redija em seguida a declaração de premissas com o que a sua unidade adotou, incluindo o número de respondentes por etapa, o método de intervalo empregado e a faixa resultante: índice de tempo produtivo, jornada adotada, estimador do CCR, convenção do denominador do overhead, piso de inclusão da folha, regra de classificação de complexidade, uso de proxy na análise jurídica, etapas acrescentadas à cesta de referência e etapas deixadas sem resposta.

Essa declaração é a sua nota metodológica e responde de antemão às perguntas que um revisor externo faria. Confira, por fim, que os dois kits foram preenchidos com os mesmos parâmetros. As abas Inputs e Custos_Indiretos e as linhas de perfil comuns devem estar idênticas no pregão e na dispensa, sob pena de os dois números não serem comparáveis entre si nem somáveis.

<br>

# 8. Como usar os números na gestão

O custo do processo não é um número para emoldurar. É um instrumento de decisão. Quatro usos imediatos.

Primeiro, escolher o rito mais barato quando a lei permite alternativas. Conhecendo o custo do pregão e o da dispensa, a escolha entre ritos ganha um critério econômico objetivo. No levantamento federal, o sobrecusto de conduzir por pregão um objeto elegível à dispensa foi de R$ 53.517,60 por processo.

Reproduza esse número sempre com a ressalva que ele exige: é a diferença entre dois estimadores que não são estritamente comensuráveis, porque as cestas de etapas são distintas, o pregão é ponderado por complexidade e a dispensa não, e a agregação dos tempos segue regras diferentes nos dois ritos. A cifra é sólida como ordem de grandeza e sustenta a decisão de rito; não a apresente como valor exato ao centavo.

Segundo, fixar limites internos de racionalidade. Se a sua dispensa mínima custa R$ 12 mil, uma compra de R$ 5 mil consome mais capacidade administrativa do que o valor do objeto que entrega. Isso não torna a compra ilegal nem recomenda deixar de comprar. Recomenda mudar o caminho: consolidar demandas, usar atas vigentes, aderir a intenções de registro de preços em andamento ou recorrer ao suprimento de fundos dentro dos limites regulamentares.

Terceiro, priorizar a simplificação. As etapas mais caras são os alvos de padronização, modelos e automação com maior retorno. No federal, quatro atividades concentraram 71,6% do custo recorrente, e a fase de planejamento respondeu por 88,6% do total, contra 11,4% da fase de seleção do fornecedor. Esforços de simplificação no planejamento rendem mais do que intervenções no certame.

Quarto, ajustar o calendário de contratação à força de trabalho. No âmbito federal, o art. 11, § 2º, do Decreto nº 10.947/2022 exige que o calendário considere o tempo necessário para conduzir cada processo diante da força de trabalho disponível. As horas apuradas neste guia atendem a essa exigência.

Some as horas que um pregão e uma dispensa consomem nas etapas a cargo das áreas de contratação, como licitações, contratos e agentes de contratação. Multiplique pelo número de processos previstos no plano e divida por 1.461,6 horas. O resultado, em servidores-ano, precisa caber no efetivo dessas áreas. Se não couber, o calendário deve ser redistribuído ao longo do ano ou a equipe, reforçada.

No Instituto Alfa, as etapas a cargo das áreas de contratação somam cerca de 35,1 horas por pregão, na média ponderada pelos cenários de complexidade (etapas 11, 12, 15, 17 a 19 e 22 da aba Tempos_Etapas), e 7 horas por dispensa (etapas 9 a 11 da aba Tempos_DBV). Se o plano prevê 800 pregões e 300 dispensas, a demanda é de 800 × 35,1 + 300 × 7 = 30.180 horas, ou 20,6 servidores-ano (30.180 ÷ 1.461,6). As áreas de contratação do Instituto Alfa têm 24 servidores na aba Pools_Perfis, somados agentes, equipe de apoio, licitações e contratos. O calendário cabe na força de trabalho, com folga de cerca de três servidores-ano.

!!! warning "Atenção · como reportar o ganho"
    Ao levar o número à alta administração, descreva o ganho como capacidade liberada, medida em servidores-ano ou em processos adicionais absorvíveis com o mesmo efetivo, e não como economia de caixa. Pelas razões do item 3.5, a redução do custo do processo não devolve dotação ao exercício por si só. Prometer economia orçamentária que não se materializa desacredita a medição e, com ela, a agenda de simplificação que ela deveria sustentar.

Repita a medição anualmente, com a folha e o GND 3 do exercício encerrado. A segunda medição já produz série histórica.

Acompanhe duas séries em paralelo, e não uma. O custo por processo, em reais, mede o consumo econômico. O esforço por processo, em horas, mede a eficiência do fluxo. As duas se movem por razões diferentes: remunerações e custos de estrutura sobem de um exercício para outro, de modo que o processo pode ficar sensivelmente mais eficiente enquanto o custo em reais aumenta.

Quem acompanha só o valor monetário conclui que a simplificação fracassou quando ela funcionou.

<br>

# 9. Os cinco erros mais comuns

1. Ratear a estrutura pelo número de processos, em vez de pela capacidade. Além de inflar o custo, o rateio por processo o torna instável sem que nada tenha mudado na organização.

    !!! note "Exemplo trabalhado · o tamanho do erro"
        O Instituto Alfa tem R$ 42 milhões de GND 3 elegível e realizou 800 pregões no ano. Pelo rateio errado, cada processo carregaria 42.000.000 ÷ 800 = R$ 52.500 de estrutura. Pelo rateio correto, um pregão que consome 175,1 horas de trabalho carrega 175,1 × 19,16 = R$ 3.355. A diferença passa de quinze vezes. Pior: se no ano seguinte o Instituto fizer 600 processos em vez de 800, o número errado salta para R$ 70.000 sem que um único metro quadrado ou contrato tenha mudado.

2. Usar média em vez de mediana nos tempos. Uma única resposta de 300 horas mais que dobra a média de uma etapa e contamina o custo estimado do processo inteiro.

3. Esquecer encargos patronais ou usar taxa genérica. Entre uma taxa de livro e a taxa efetiva da sua folha pode haver muitos pontos percentuais. No levantamento federal, a taxa efetiva variou de 8,89% a 24,11% entre as unidades, o que desloca todos os CCRs.

4. Preencher tempo de calendário em vez de tempo trabalhado. O processo levou três meses, mas a etapa consumiu trinta horas de trabalho ativo. O modelo mede horas de trabalho, não prazos.

5. Comparar com estudos de parâmetros diferentes. Um estudo que não inclui estudo técnico preliminar e mapa de riscos, obrigações da Lei nº 14.133/2021, sempre parecerá mais barato. Compare somente com a mesma cesta de etapas e a mesma lei de regência.

<br>

# 10. Perguntas e respostas

## 1. Minha organização é pequena e alguns perfis se confundem. E agora?

Use o mesmo pool para os perfis que na prática são as mesmas pessoas, como ocorreu com unidades do levantamento federal em que a equipe de planejamento saía de todo o efetivo. Documente a escolha na coluna de justificativa da aba Pools_Perfis e informe o efetivo em uma única das linhas. O que não se pode fazer é somar duas vezes o mesmo servidor como se fossem dois recursos distintos.

## 2. Não consegui três respondentes em uma etapa.

O resultado da etapa vale, mas registre-a como de baixa robustez: informe o número na coluna própria da aba Tempos_Etapas e a razão na coluna de origem do tempo. Apure em papel de trabalho, na forma do item 7.1, quanto da manchete depende dessas etapas: é esse percentual, e não a impressão geral, que define se você pode ou não concluir por etapa. Com menos de três observações não se aplica teste de valor atípico, e a conferência pela área passa a ser o único controle disponível.

## 3. Posso adotar um Índice de Tempo Produtivo diferente de 0,70?

Pode, e em algumas situações deve. O 0,70 é o padrão do MGI e existe para tornar comparáveis organizações diferentes; ele não é uma medição da sua unidade. Se a sua organização apurou índice próprio, por dimensionamento da força de trabalho ou por medição interna documentada, o número gerencialmente correto é o que usa o índice próprio, e é ele que deve orientar decisão sobre dimensionamento, priorização e simplificação.

A recomendação é apurar as duas leituras, e não escolher entre elas. Mantenha o cálculo com 0,70 como o número comparável, que é o que vai à régua federal e a qualquer comparação externa, e apresente o cálculo com o índice próprio como o número de gestão. Registre na declaração de premissas o índice adotado, a fonte e a diferença percentual entre as duas leituras. O efeito é exato e previsível, porque o CCR é inversamente proporcional à capacidade: elevar o índice reduz o custo na mesma proporção.

Uma restrição permanece, e é técnica, não de comparabilidade: não descontar duas vezes. Os 261 dias da base já não excluem feriados, férias e afastamentos, porque o índice é que os absorve. Quem adotar índice próprio precisa saber o que ele mede: se foi calculado sobre dias efetivamente trabalhados, a base de dias tem de ser ajustada na mesma conta, sob pena de reduzir a capacidade duas vezes e inflar todo o custo.

## 4. Posso acrescentar ou retirar etapas?

Pode. A lei é nacional, mas o fluxo concreto não é: há entes com etapas que a cesta de referência não prevê, como aprovações intermediárias, manifestação prévia do controle interno ou trâmite em conselho superior. Medir o próprio processo é o objetivo do trabalho; a cesta de referência serve à comparação, não à descrição da sua realidade.

Etapa da cesta que não existe no seu fluxo não se apaga: deixe as células de tempo em branco e registre a razão na coluna de origem. Em branco e zero produzem o mesmo efeito no custo, porque a etapa não entra na soma; a diferença é que o branco preserva a sinalização e a rastreabilidade, enquanto o zero se confunde com resposta ausente.

Etapa nova é acréscimo, e não substituição. Mantenha as linhas originais e insira a sua dentro do bloco, nunca depois da última linha, copiando as fórmulas da linha de cima nas abas Tempos_Etapas e Custo_Pregão e conferindo se os totais e os subtotais por bloco passaram a incluí-la. Apure as horas pela mesma metodologia, com questionário aos executantes, mediana dentro do perfil e soma entre perfis, e classifique a etapa em REC, SRP ou CONT.

Você passa a ter dois números. O da sua cesta ampliada é o custo real do seu processo e deve orientar a gestão. O da cesta de referência, apurado sem as etapas acrescentadas, é o comparável. Reporte o segundo ao lado do primeiro sempre que fizer comparação externa e registre a diferença na declaração de premissas.

## 5. Meu órgão nunca usa registro de preços.

Nenhum problema. O adicional de registro de preços simplesmente não se aplica. Leia o custo recorrente e some apenas os adicionais que o seu processo de fato utiliza. O mesmo vale para o contencioso.

## 6. Serve para estados e municípios?

Sim. O rito da Lei nº 14.133/2021 é nacional. Troque as fontes, usando a folha própria em vez do SIAPE e a execução orçamentária própria em vez do Tesouro Gerencial. Mantidos os parâmetros e a cesta de etapas, o seu número é diretamente comparável ao federal; ajustados à sua realidade, nas condições das perguntas 3, 4 e 11, o número continua válido para a gestão e a comparação passa a exigir a leitura padronizada ao lado. O ciclo do plano de contratações anual só pode ser medido onde o ente elabora o plano, o que depende de regulamento próprio (item 3.10).

## 7. A assessoria jurídica é externa e não respondeu ao questionário.

No pregão, busque a estimativa junto ao órgão jurídico que atende a sua unidade ou use os valores de referência do Passo 5. Na dispensa, use o valor de 6 horas. Em qualquer caso, o custo-hora aplicado deve ser o da carreira jurídica, não o do órgão contratante, porque o empregador do parecerista é o órgão jurídico. O overhead, no entanto, é único no kit e se aplica igualmente a todos os perfis. Registre essa simplificação na declaração de premissas quando a assessoria for externa.

## 8. Devo incluir servidores cedidos e requisitados?

Depende de onde. No denominador do overhead, inclua todos, inclusive os cedidos a outros órgãos que permanecem na sua folha. A regra amplia o denominador, reduz o custo por hora, é conservadora e dispensa o mapeamento individual de lotação física. Nos pools de perfil é diferente: inclua apenas quem efetivamente executa as atividades daquele perfil na sua unidade.

## 9. De quanto em quanto tempo refazer?

Anualmente, com a folha e o GND 3 do exercício encerrado. Mantenha os mesmos parâmetros entre as medições, sob pena de a variação observada refletir mudança de método, e não de desempenho.

## 10. O resultado inclui o valor homologado da contratação?

Não. O que se mede é o custo administrativo de conduzir o processo, não o que se compra ao final. Também ficam de fora a gestão e a fiscalização contratual após a adjudicação, o contencioso judicial e os custos suportados pelos fornecedores para participar do certame. O ciclo do plano de contratações anual também fica fora e é medido à parte, conforme o item 3.10.

## 11. A jornada da minha unidade não é de 8 horas.

Informe a jornada real no campo 6 da aba Inputs. A capacidade prática se recalcula sozinha e o custo-hora passa a refletir a sua realidade. Manter 8 h onde a jornada é de 6 deixa o denominador maior do que o real e produz custo-hora subestimado: o erro é conservador, mas continua sendo erro, e não há razão para carregá-lo na leitura que a unidade usa para decidir.

Duas observações operacionais. O kit trabalha com uma jornada única para todos os perfis: convivendo jornadas diferentes entre os pools, adote a predominante e registre a limitação, ou apure em separado os perfis de jornada distinta. E, como no caso do índice de tempo produtivo, a comparação com a referência federal exige refazer a leitura com 8 h: apure as duas, use a sua para gestão e a padronizada para comparar.

## 12. E o trabalho executado por terceirizados?

O tempo deles é captado quando respondem ao questionário, como qualquer outro executante da etapa, e essa é a situação desejável. O que muda é a valoração: o kit multiplica o tempo da etapa pelo CCR do perfil responsável, construído sobre a folha de servidores, de modo que a hora do posto terceirizado entra valorada como hora de servidor. Some-se a isso o fato de o contrato de apoio administrativo já compor o overhead.

Nas unidades em que a execução terceirizada é expressiva nas etapas medidas, portanto, o custo tende a ficar superestimado nessas linhas. A recomendação é manter o desenho, para preservar a comparabilidade, e declarar a premissa: informe quais etapas contaram com resposta de terceirizados e qual a participação estimada dessas horas. Se, ao contrário, os terceirizados não responderem ao questionário, o efeito se inverte e a etapa fica subestimada, hipótese que também deve ser registrada.

## 13. Parte da equipe está em teletrabalho. Isso muda o cálculo?

Não muda o modelo. O teletrabalho é modalidade de execução dentro do programa de gestão e desempenho, disciplinado pelo Decreto nº 11.072/2022 e pela Instrução Normativa Seges/MGI nº 24/2023, e não é regime remuneratório nem redução de jornada: o servidor permanece na folha com a mesma remuneração e a mesma capacidade prática, e o questionário pergunta horas de trabalho efetivo na atividade, não horas de presença física. Dois cuidados, porém, decorrem dele.

O primeiro é de coleta. No programa de gestão, o controle de assiduidade é substituído por controle de entregas, de modo que o respondente em teletrabalho normalmente não tem registro de frequência a consultar. Isso torna a justificativa da estimativa mais importante, e não menos: ancore a resposta em processos concluídos no sistema eletrônico ou em registros dos sistemas de compras, nunca em memória.

O segundo é de overhead. O teletrabalho tende a reduzir o consumo de estrutura, e essa redução já aparece sozinha no modelo, porque a despesa liquidada do GND 3 cai e o overhead por minuto cai com ela. Não faça ajuste manual e não retire do denominador os servidores em teletrabalho: eles continuam consumindo TIC, sistemas, suporte e demais custos estruturais.

<br>

# 11. Depois de medir: os próximos passos

A medição não termina no número. Ela começa nele. Concluído o preenchimento e cumprida a validação da seção 7, quatro movimentos transformam o custo apurado em gestão.

## Checklist de encerramento

**1 · Registre a leitura comparativa.** Onde a sua unidade está acima da referência federal, onde está abaixo e por quê, separando o efeito do custo-hora do efeito do tempo de execução.

**2 · Identifique as etapas mais caras do seu processo** e priorize padronização, modelos e automação exatamente nelas, e não nas etapas mais visíveis.

**3 · Leve o resultado à decisão.** Proponha o limite interno de racionalidade, o rito preferencial por faixa de valor e a revisão dos artefatos facultativos na dispensa, cada um com o dispositivo legal que o autoriza.

**4 · Meça novamente no próximo exercício**, com a folha e o GND 3 encerrados, e registre o custo por processo em reais.

Devolutivas, críticas e relatos de aplicação podem ser encaminhados para sfc.cglot@cgu.gov.br. O aprimoramento das próximas versões depende da experiência de quem replicar o método.

<br>

# Anexo I. Cartão de parâmetros e referências federais de 2025

Reúne tudo o que precisa ser mantido idêntico para que o seu número seja comparável aos valores federais de 2025. Alterar qualquer um destes parâmetros produz um número legítimo, e por vezes mais correto, para a gestão da unidade, mas rompe a comparação com a régua federal: nesse caso, apure as duas leituras e registre a divergência na declaração de premissas.

## Parâmetros de comparabilidade

| Parâmetro | Valor |
| :--- | :--- |
| **Dias úteis do ano** | 261 (ano civil menos fins de semana, sem desconto de feriados, férias ou afastamentos) |
| **Jornada diária** | 8 horas |
| **Índice de Tempo Produtivo** | 0,70 |
| **Capacidade prática anual** | 1.461,6 h/servidor/ano, equivalentes a 87.696 minutos |
| **Blocos do pregão** | 17 etapas recorrentes; 3 etapas de registro de preços; 2 etapas de contencioso; 22 no total |
| **Blocos da dispensa** | 8 etapas do núcleo de referência (mínimo estrito, art. 72); 4 etapas condicionais; 12 no total |
| **Pesos de complexidade** | 26,9% baixa; 64,6% média; 8,5% alta |
| **Participação do registro de preços** | 59,5% dos pregões homologados |
| **Estimador dos tempos** | Mediana dentro do perfil; soma entre perfis no pregão; mediana global na dispensa |
| **Denominador do overhead** | Total de servidores com remuneração no ano, todos os vínculos |
| **Alíquota patronal** | Efetiva da sua folha, apurada unidade a unidade |

## Referências federais de 2025 para comparação

| Referência | Baixa | Média | Alta | Ponderado |
| :--- | :---: | :---: | :---: | :---: |
| **Pregão recorrente (17 etapas)** | 42.702,31 | 70.177,95 | 111.170,70 | **66.271,39** |
| **Adicional de registro de preços** | 4.709,49 | 8.327,41 | 12.107,09 | **7.675,46** |
| **Adicional de contencioso** | 2.210,70 | 4.008,17 | 6.422,83 | **3.729,89** |
| **Pregão, teto com adicionais (22 etapas)** | | | | **77.676,74** |
| **Dispensa, mínimo estrito (núcleo de referência, 8 etapas)** | | | | **12.753,79** |
| **Dispensa, etapas condicionais (4 etapas)** | | | | **10.234,21** |
| **Dispensa, processo completo (12 etapas)** | | | | **22.988,00** |

<br>

# Anexo II. Correspondência entre etapas e perfis

Composição de referência dos perfis que atuam em cada etapa. Ela define quais medianas se somam, conforme a regra do item 3.7. A divergência em relação a este quadro deve ser registrada na justificativa.

A Equipe de Apoio não tem etapa própria na cesta de referência federal, porque no levantamento o seu tempo foi captado nas linhas do Agente de Contratação. Se a sua unidade a mede em separado, não some as horas dela às do Agente, porque isso valoraria a hora do apoio pelo custo do agente. Troque o perfil responsável daquela etapa na aba Tempos_Etapas, para que o kit aplique o CCR da Equipe de Apoio, e registre a decisão na coluna de origem do tempo, ciente de que isso desloca a comparabilidade com a régua federal.

## Pregão eletrônico (22 etapas)

| Etapa | Perfis de referência |
| :--- | :--- |
| **Q01 · Documento de Formalização da Demanda** | Área Requisitante |
| **Q02 · Designação da Equipe de Planejamento** | Área Requisitante e Setor de Licitações |
| **Q03 · Estudo Técnico Preliminar** | Equipe de Planejamento (soma dos três subperfis) |
| **Q04 · Elaboração da IRP (Intenção de Registro de Preços)** | Área Requisitante e Setor de Licitações |
| **Q05 · Validação do registro de interesse na IRP** | Área Requisitante e Setor de Licitações |
| **Q06 · Consolidação das demandas na IRP** | Área Requisitante e Setor de Licitações |
| **Q07 · Termo de Referência ou Projeto Básico** | Equipe de Planejamento (soma dos três subperfis) |
| **Q08 · Mapa de Riscos** | Equipe de Planejamento (soma dos três subperfis) |
| **Q09 · Estimativa de Preços** | Equipe de Planejamento (soma dos três subperfis) |
| **Q10 · Previsão de Recursos Orçamentários** | Setor de Orçamento e Finanças |
| **Q11 · Minuta de Edital** | Setor de Licitações |
| **Q12 · Minuta de ARP e/ou Contrato** | Setor de Contratos |
| **Q13 · Análise Jurídica** | Assessoria Jurídica (CCR da carreira jurídica) |
| **Q14 · Ajustes após o Parecer Jurídico** | Equipe de Planejamento (soma dos três subperfis) |
| **Q15 · Publicação do Edital e Anexos** | Setor de Licitações |
| **Q16 · Impugnações e Pedidos de Esclarecimentos** | Agente de Contratação ou Pregoeiro; concomitantemente, Equipe de Planejamento e Setor de Licitações |
| **Q17 · Condições de Participação** | Agente de Contratação ou Pregoeiro; concomitantemente, Equipe de Planejamento e Setor de Licitações |
| **Q18 · Propostas de Preços** | Agente de Contratação ou Pregoeiro; concomitantemente, Equipe de Planejamento e Setor de Licitações |
| **Q19 · Documentos de Habilitação** | Agente de Contratação ou Pregoeiro; concomitantemente, Equipe de Planejamento e Setor de Licitações |
| **Q20 · Recursos Administrativos** | Agente de Contratação ou Pregoeiro; concomitantemente, Equipe de Planejamento e Setor de Licitações |
| **Q21 · Adjudicação e Homologação** | Autoridade Competente |
| **Q22 · Publicação do Contrato** | Setor de Contratos |

## Dispensa de licitação em razão do valor (12 etapas)

Na dispensa há um perfil único por etapa, cujo CCR valora o tempo, sem soma entre perfis. A sigla EPC designa a Equipe de Planejamento da Contratação. Duas exceções universais: a análise jurídica usa o proxy de 6 horas, vinculado ao campo 10 da aba Inputs e valorado pelo CCR da carreira jurídica, e a autorização considera apenas as respostas da própria Autoridade Competente.

| Etapa | Bloco | Perfil de referência |
| :--- | :---: | :--- |
| **Q01 · Documento de Formalização da Demanda** | OBR | Área Requisitante |
| **Q02 · Estudo Técnico Preliminar** | COND | Equipe de Planejamento (EPC) |
| **Q03 · Termo de Referência ou Projeto Básico** | OBR | Equipe de Planejamento (EPC) |
| **Q04 · Mapa de Riscos** | COND | Equipe de Planejamento (EPC) |
| **Q05 · Estimativa de Preços** | OBR | Equipe de Planejamento (EPC) |
| **Q06 · Previsão de Recursos Orçamentários** | OBR | Setor de Orçamento e Finanças |
| **Q07 · Análise Jurídica** | COND | Assessoria Jurídica (proxy de 6 h) |
| **Q08 · Ajustes após o Parecer Jurídico** | COND | Equipe de Planejamento (EPC) |
| **Q09 · Condições de Participação** | OBR | Setor de Licitações |
| **Q10 · Propostas de Preços** | OBR | Setor de Licitações |
| **Q11 · Documentos de Habilitação** | OBR | Setor de Licitações |
| **Q12 · Autorização da Autoridade Competente** | OBR | Autoridade Competente |

<br>

# Anexo III. Regras de apuração da folha de pagamento

Estas regras produzem as medianas do Passo 3. Elas são a diferença entre um CCR defensável e um número que não resiste à primeira conferência.

## O que entra e o que sai

| Componente | Regra | Referência federal (SIAPE) |
| :--- | :--- | :--- |
| **Remuneração** | Rendimentos brutos, e não o valor líquido do contracheque | Grupo 3.3.1 |
| **Benefícios** | Alimentação, transporte, saúde, pré-escolar e respectivos retroativos, somados por servidor antes de calcular a mediana | Grupo 3.3.3.9.0, contas 08, 46, 49, 92.46, 92.93 e 93 |
| **Descontos** | Excluídos integralmente, porque o modelo mede o custo para o empregador, não a renda do servidor | Grupo 2 (contribuição do servidor, imposto de renda, consignações) |
| **Encargos patronais** | Contribuições efetivamente recolhidas no ano, divididas pela base remuneratória, apuradas por unidade | RPPS e Funpresp |

## Tratamento dos registros

| Situação | Procedimento |
| :--- | :--- |
| **Servidor com menos de doze meses ativos** | Anualize antes de qualquer filtro: valor acumulado dividido pelos meses ativos e multiplicado por doze. Aplica-se à remuneração e aos benefícios. |
| **Vínculo residual e erro de extração** | Depois de anualizar, exclua os registros com remuneração anual abaixo do piso de inclusão. No levantamento federal o piso foi de R$ 19.452,00, equivalentes a R$ 1.621,00 mensais, definido por inspeção da distribuição e não por norma. Registre o piso adotado na declaração de premissas, com a quantidade de registros que ele excluiu. |
| **Servidor sem cargo declarado** | Inclua quando lotado em unidade executora. Excluí-lo enviesaria o cálculo contra a massa operacional. |
| **Servidor que acumula perfis** | Replique em uma linha por perfil, porque cada perfil é um recurso autônomo, e preserve a contagem de servidores únicos na linha de totais. |
| **Benefício não recebido** | Não entra no cálculo. A mediana do benefício é condicionada a quem recebe valor positivo. Incluir os zeros rebaixaria o estimador, porque a ausência decorre de não elegibilidade ou de opção pessoal, e não de o benefício ser menor. |
| **Autoridade Competente e pools de um servidor** | Use o valor individual, não a mediana. Registre que as medidas de dispersão não são calculáveis e trate o valor como de incerteza máxima. |

<br>

# Anexo IV. Questionário do pregão eletrônico

Este instrumento quantifica, de forma padronizada e baseada em evidências, o consumo de horas de trabalho nas atividades essenciais do processo de pregão eletrônico. Ele alimenta os Passos 5 a 8 do guia e deve ser aplicado aos servidores que executam as etapas.

## Como responder

Informe somente as horas de trabalho que você pessoalmente dedicou à atividade, e não o esforço da equipe. Para chegar ao número, estime as horas efetivamente trabalhadas por você, por dia, na atividade e multiplique pelo número de dias úteis em que atuou nela.

Desconsidere períodos de espera, tramitação administrativa, análise por outras unidades, paralisações ou qualquer tempo em que não tenha havido trabalho ativo na atividade informada.

Se você não participa de alguma atividade, deixe os campos em branco: não preencha zero, porque o valor zero é tratado como ausência de resposta. As respostas serão utilizadas apenas de forma agregada, por etapa e perfil, sem identificação individual.

## Identificação do respondente

| Campo | Preenchimento |
| :--- | :--- |
| **Unidade organizacional** | Nome completo da unidade avaliada |
| **Nome do servidor** | Nome completo do respondente |
| **Cargo ou função** | Cargo ou função ocupada |
| **Perfil neste questionário** | Área Requisitante · Equipe de Planejamento da Contratação (indique o subperfil: integrante técnico, requisitante ou administrativo) · Agente de Contratação ou Pregoeiro · Equipe de Apoio · Setor de Licitações · Setor de Contratos · Setor de Orçamento e Finanças · Assessoria Jurídica · Autoridade Competente |
| **Data do preenchimento** | dd/mm/aaaa |

## Quem responde quais questões

| Perfil de atuação | Questões a responder |
| :--- | :--- |
| **Área Requisitante** | 01, 02, 04, 05 e 06 |
| **Equipe de Planejamento da Contratação** | 03, 07, 08, 09 e 14 · cada integrante responde separadamente e indica o seu subperfil no cabeçalho |
| **Setor de Licitações** | 02, 04, 05, 06, 11 e 15 · também 16 a 20, quando atuar na fase de seleção |
| **Setor de Contratos** | 12 e 22 |
| **Setor de Orçamento e Finanças** | 10 |
| **Assessoria Jurídica** | 13 |
| **Agente de Contratação, Pregoeiro ou Comissão de Contratação, com a Equipe de Apoio** | 16 a 20 |
| **Autoridade Competente** | 21 |

Quem acumula perfis preenche um questionário para cada papel, identificando o perfil no cabeçalho. O tempo informado é sempre o seu, individual: a consolidação entre respondentes é feita pela equipe de apuração.

## Níveis de complexidade do processo

As descrições abaixo são exemplificativas e servem para situar a sua resposta em cada cenário.

| Nível | Descrição apenas exemplificativa |
| :--- | :--- |
| **Baixa** | Bens e serviços comuns e padronizados; baixo valor estimado (ex.: até R$ 500 mil) e baixo risco; quantidade pequena de itens (ex.: menos de 10); sem apoio técnico especializado; mercado fornecedor amplo e conhecido. |
| **Média** | Especificações que exigem adaptação, com alta heterogeneidade; quantidade intermediária de itens (ex.: entre 10 e 50); valor estimado mediano (ex.: entre R$ 500 mil e R$ 5 milhões); risco moderado; exigência de área técnica para análises. |
| **Alta** | Objetos inovadores ou especificações construídas do zero; alta criticidade e alto risco; quantidade elevada de itens (ex.: acima de 50); valor estimado significativo (ex.: acima de R$ 5 milhões); equipe técnica especializada (obras, engenharia, TIC); mercado fornecedor complexo. |

---

## A · Planejamento da contratação

<p><strong>01 ·</strong> Quantas horas totais de trabalho são efetivamente gastas na <strong>elaboração do Documento de Formalização da Demanda (DFD)</strong>, considerando exclusivamente o tempo efetivamente trabalhado por você nessa atividade?</p>

<table style="width: 100%; border-collapse: collapse; margin: 10px 0 6px 0; table-layout: fixed;">
  <thead>
    <tr>
      <th style="width: 33.33%; border: 1px solid #cbd5e1; background-color: #f8fafc; padding: 10px; text-align: center; font-size: 13px; color: #164e87; text-transform: uppercase;">Baixa complexidade</th>
      <th style="width: 33.33%; border: 1px solid #cbd5e1; background-color: #f8fafc; padding: 10px; text-align: center; font-size: 13px; color: #164e87; text-transform: uppercase;">Média complexidade</th>
      <th style="width: 33.34%; border: 1px solid #cbd5e1; background-color: #f8fafc; padding: 10px; text-align: center; font-size: 13px; color: #164e87; text-transform: uppercase;">Alta complexidade</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td style="border: 1px solid #cbd5e1; padding: 10px; text-align: center;"><code>&lt;&lt;xx&gt;&gt;</code> horas</td>
      <td style="border: 1px solid #cbd5e1; padding: 10px; text-align: center;"><code>&lt;&lt;xx&gt;&gt;</code> horas</td>
      <td style="border: 1px solid #cbd5e1; padding: 10px; text-align: center;"><code>&lt;&lt;xx&gt;&gt;</code> horas</td>
    </tr>
    <tr>
      <td colspan="3" style="border: 1px solid #cbd5e1; background-color: #f1f5f9; padding: 8px 12px; font-size: 12.5px; font-weight: bold; color: #164e87; text-transform: uppercase;">
        Justificativa da estimativa · em que você baseou o número informado
      </td>
    </tr>
    <tr>
      <td colspan="3" style="border: 1px solid #cbd5e1; height: 70px; padding: 8px 12px;">&nbsp;</td>
    </tr>
  </tbody>
</table>

<p style="font-size: 13px; font-style: italic; margin-top: 4px;">Fundamentação: Art. 12, inciso VII, da Lei nº 14.133/2021; Art. 8º do Decreto nº 10.947/2022; Inciso I do art. 10 da IN SGD nº 94/2022 (Contratação de TIC); Art. 21, inciso I, da IN SEGES nº 05/2017</p>

---

<p><strong>02 · Quantas horas totais de trabalho são efetivamente gastas na elaboração da portaria de designação do integrante técnico e requisitante (ou equipe de planejamento da contratação), considerando exclusivamente o tempo efetivamente trabalhado por você nessa atividade?</strong></p>

<table style="width: 100%; border-collapse: collapse; margin: 10px 0 6px 0; table-layout: fixed;">
  <thead>
    <tr>
      <th style="width: 33.33%; border: 1px solid #cbd5e1; background-color: #f8fafc; padding: 10px; text-align: center; font-size: 13px; color: #164e87; text-transform: uppercase;">Baixa complexidade</th>
      <th style="width: 33.33%; border: 1px solid #cbd5e1; background-color: #f8fafc; padding: 10px; text-align: center; font-size: 13px; color: #164e87; text-transform: uppercase;">Média complexidade</th>
      <th style="width: 33.34%; border: 1px solid #cbd5e1; background-color: #f8fafc; padding: 10px; text-align: center; font-size: 13px; color: #164e87; text-transform: uppercase;">Alta complexidade</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td style="border: 1px solid #cbd5e1; padding: 10px; text-align: center;"><code>&lt;&lt;xx&gt;&gt;</code> horas</td>
      <td style="border: 1px solid #cbd5e1; padding: 10px; text-align: center;"><code>&lt;&lt;xx&gt;&gt;</code> horas</td>
      <td style="border: 1px solid #cbd5e1; padding: 10px; text-align: center;"><code>&lt;&lt;xx&gt;&gt;</code> horas</td>
    </tr>
    <tr>
      <td colspan="3" style="border: 1px solid #cbd5e1; background-color: #f1f5f9; padding: 8px 12px; font-size: 12.5px; font-weight: bold; color: #164e87; text-transform: uppercase;">
        Justificativa da estimativa · em que você baseou o número informado
      </td>
    </tr>
    <tr>
      <td colspan="3" style="border: 1px solid #cbd5e1; height: 70px; padding: 8px 12px;">&nbsp;</td>
    </tr>
  </tbody>
</table>

<p style="font-size: 13px; font-style: italic; margin-top: 4px;">Fundamentação: Art. 7º da Lei nº 14.133/2021; Art. 21, inciso III, da IN SEGES nº 05/2017; Art. 9º, inciso I, da IN SGD nº 94/2022 (Contratação de TIC)</p>

---

<p><strong>03 · Quantas horas totais de trabalho são efetivamente gastas na elaboração do Estudo Técnico Preliminar (ETP), considerando exclusivamente o tempo efetivamente trabalhado por você nessa atividade?</strong></p>

<table style="width: 100%; border-collapse: collapse; margin: 10px 0 6px 0; table-layout: fixed;">
  <thead>
    <tr>
      <th style="width: 33.33%; border: 1px solid #cbd5e1; background-color: #f8fafc; padding: 10px; text-align: center; font-size: 13px; color: #164e87; text-transform: uppercase;">Baixa complexidade</th>
      <th style="width: 33.33%; border: 1px solid #cbd5e1; background-color: #f8fafc; padding: 10px; text-align: center; font-size: 13px; color: #164e87; text-transform: uppercase;">Média complexidade</th>
      <th style="width: 33.34%; border: 1px solid #cbd5e1; background-color: #f8fafc; padding: 10px; text-align: center; font-size: 13px; color: #164e87; text-transform: uppercase;">Alta complexidade</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td style="border: 1px solid #cbd5e1; padding: 10px; text-align: center;"><code>&lt;&lt;xx&gt;&gt;</code> horas</td>
      <td style="border: 1px solid #cbd5e1; padding: 10px; text-align: center;"><code>&lt;&lt;xx&gt;&gt;</code> horas</td>
      <td style="border: 1px solid #cbd5e1; padding: 10px; text-align: center;"><code>&lt;&lt;xx&gt;&gt;</code> horas</td>
    </tr>
    <tr>
      <td colspan="3" style="border: 1px solid #cbd5e1; background-color: #f1f5f9; padding: 8px 12px; font-size: 12.5px; font-weight: bold; color: #164e87; text-transform: uppercase;">
        Justificativa da estimativa · em que você baseou o número informado
      </td>
    </tr>
    <tr>
      <td colspan="3" style="border: 1px solid #cbd5e1; height: 70px; padding: 8px 12px;">&nbsp;</td>
    </tr>
  </tbody>
</table>

<p style="font-size: 13px; font-style: italic; margin-top: 4px;">Fundamentação: §1º do art. 18 da Lei nº 14.133/2021; Art. 8º da IN Seges nº 58/2022 e art. 11 da IN SGD nº 94/2022; Art. 24, da IN SEGES nº 05/2017</p>

---

<p><strong>04 · Quantas horas totais de trabalho são efetivamente gastas na elaboração da Intenção de Registro de Preços (IRP), considerando exclusivamente o tempo efetivamente trabalhado por você nessa atividade? [somente para processos com IRP]</strong></p>

<table style="width: 100%; border-collapse: collapse; margin: 10px 0 6px 0; table-layout: fixed;">
  <thead>
    <tr>
      <th style="width: 33.33%; border: 1px solid #cbd5e1; background-color: #f8fafc; padding: 10px; text-align: center; font-size: 13px; color: #164e87; text-transform: uppercase;">Baixa complexidade</th>
      <th style="width: 33.33%; border: 1px solid #cbd5e1; background-color: #f8fafc; padding: 10px; text-align: center; font-size: 13px; color: #164e87; text-transform: uppercase;">Média complexidade</th>
      <th style="width: 33.34%; border: 1px solid #cbd5e1; background-color: #f8fafc; padding: 10px; text-align: center; font-size: 13px; color: #164e87; text-transform: uppercase;">Alta complexidade</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td style="border: 1px solid #cbd5e1; padding: 10px; text-align: center;"><code>&lt;&lt;xx&gt;&gt;</code> horas</td>
      <td style="border: 1px solid #cbd5e1; padding: 10px; text-align: center;"><code>&lt;&lt;xx&gt;&gt;</code> horas</td>
      <td style="border: 1px solid #cbd5e1; padding: 10px; text-align: center;"><code>&lt;&lt;xx&gt;&gt;</code> horas</td>
    </tr>
    <tr>
      <td colspan="3" style="border: 1px solid #cbd5e1; background-color: #f1f5f9; padding: 8px 12px; font-size: 12.5px; font-weight: bold; color: #164e87; text-transform: uppercase;">
        Justificativa da estimativa · em que você baseou o número informado
      </td>
    </tr>
    <tr>
      <td colspan="3" style="border: 1px solid #cbd5e1; height: 70px; padding: 8px 12px;">&nbsp;</td>
    </tr>
  </tbody>
</table>

<p style="font-size: 13px; font-style: italic; margin-top: 4px;">Fundamentação: Art. 86 da Lei nº 14.133/2021; Arts. 7º, inciso I, e 9º do Decreto nº 11.462/2023;</p>

---

<p><strong>05 · Quantas horas totais de trabalho são efetivamente gastas na validação do registro de interesse na Intenção de Registro de Preços (IRP), considerando exclusivamente o tempo efetivamente trabalhado por você nessa atividade? [somente para processos com IRP]</strong></p>

<table style="width: 100%; border-collapse: collapse; margin: 10px 0 6px 0; table-layout: fixed;">
  <thead>
    <tr>
      <th style="width: 33.33%; border: 1px solid #cbd5e1; background-color: #f8fafc; padding: 10px; text-align: center; font-size: 13px; color: #164e87; text-transform: uppercase;">Baixa complexidade</th>
      <th style="width: 33.33%; border: 1px solid #cbd5e1; background-color: #f8fafc; padding: 10px; text-align: center; font-size: 13px; color: #164e87; text-transform: uppercase;">Média complexidade</th>
      <th style="width: 33.34%; border: 1px solid #cbd5e1; background-color: #f8fafc; padding: 10px; text-align: center; font-size: 13px; color: #164e87; text-transform: uppercase;">Alta complexidade</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td style="border: 1px solid #cbd5e1; padding: 10px; text-align: center;"><code>&lt;&lt;xx&gt;&gt;</code> horas</td>
      <td style="border: 1px solid #cbd5e1; padding: 10px; text-align: center;"><code>&lt;&lt;xx&gt;&gt;</code> horas</td>
      <td style="border: 1px solid #cbd5e1; padding: 10px; text-align: center;"><code>&lt;&lt;xx&gt;&gt;</code> horas</td>
    </tr>
    <tr>
      <td colspan="3" style="border: 1px solid #cbd5e1; background-color: #f1f5f9; padding: 8px 12px; font-size: 12.5px; font-weight: bold; color: #164e87; text-transform: uppercase;">
        Justificativa da estimativa · em que você baseou o número informado
      </td>
    </tr>
    <tr>
      <td colspan="3" style="border: 1px solid #cbd5e1; height: 70px; padding: 8px 12px;">&nbsp;</td>
    </tr>
  </tbody>
</table>

<p style="font-size: 13px; font-style: italic; margin-top: 4px;">Fundamentação: Art. 86 da Lei nº 14.133/2021; Art. 7º, inciso II, do Decreto nº 11.462/2023.</p>

---

<p><strong>06 · Quantas horas totais de trabalho são efetivamente gastas na consolidação das demandas registradas ou aprovadas na Intenção de Registro de Preços (IRP), considerando exclusivamente o tempo efetivamente trabalhado por você nessa atividade? [somente para processos com IRP]</strong></p>

<table style="width: 100%; border-collapse: collapse; margin: 10px 0 6px 0; table-layout: fixed;">
  <thead>
    <tr>
      <th style="width: 33.33%; border: 1px solid #cbd5e1; background-color: #f8fafc; padding: 10px; text-align: center; font-size: 13px; color: #164e87; text-transform: uppercase;">Baixa complexidade</th>
      <th style="width: 33.33%; border: 1px solid #cbd5e1; background-color: #f8fafc; padding: 10px; text-align: center; font-size: 13px; color: #164e87; text-transform: uppercase;">Média complexidade</th>
      <th style="width: 33.34%; border: 1px solid #cbd5e1; background-color: #f8fafc; padding: 10px; text-align: center; font-size: 13px; color: #164e87; text-transform: uppercase;">Alta complexidade</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td style="border: 1px solid #cbd5e1; padding: 10px; text-align: center;"><code>&lt;&lt;xx&gt;&gt;</code> horas</td>
      <td style="border: 1px solid #cbd5e1; padding: 10px; text-align: center;"><code>&lt;&lt;xx&gt;&gt;</code> horas</td>
      <td style="border: 1px solid #cbd5e1; padding: 10px; text-align: center;"><code>&lt;&lt;xx&gt;&gt;</code> horas</td>
    </tr>
    <tr>
      <td colspan="3" style="border: 1px solid #cbd5e1; background-color: #f1f5f9; padding: 8px 12px; font-size: 12.5px; font-weight: bold; color: #164e87; text-transform: uppercase;">
        Justificativa da estimativa · em que você baseou o número informado
      </td>
    </tr>
    <tr>
      <td colspan="3" style="border: 1px solid #cbd5e1; height: 70px; padding: 8px 12px;">&nbsp;</td>
    </tr>
  </tbody>
</table>

<p style="font-size: 13px; font-style: italic; margin-top: 4px;">Fundamentação: Art. 7º, inciso III do Decreto nº 11.462/2023</p>

---

<p><strong>07 · Quantas horas totais de trabalho são efetivamente gastas na elaboração do Termo de Referência (TR) ou do Projeto Básico (PB), considerando exclusivamente o tempo efetivamente trabalhado por você nessa atividade?</strong></p>

<table style="width: 100%; border-collapse: collapse; margin: 10px 0 6px 0; table-layout: fixed;">
  <thead>
    <tr>
      <th style="width: 33.33%; border: 1px solid #cbd5e1; background-color: #f8fafc; padding: 10px; text-align: center; font-size: 13px; color: #164e87; text-transform: uppercase;">Baixa complexidade</th>
      <th style="width: 33.33%; border: 1px solid #cbd5e1; background-color: #f8fafc; padding: 10px; text-align: center; font-size: 13px; color: #164e87; text-transform: uppercase;">Média complexidade</th>
      <th style="width: 33.34%; border: 1px solid #cbd5e1; background-color: #f8fafc; padding: 10px; text-align: center; font-size: 13px; color: #164e87; text-transform: uppercase;">Alta complexidade</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td style="border: 1px solid #cbd5e1; padding: 10px; text-align: center;"><code>&lt;&lt;xx&gt;&gt;</code> horas</td>
      <td style="border: 1px solid #cbd5e1; padding: 10px; text-align: center;"><code>&lt;&lt;xx&gt;&gt;</code> horas</td>
      <td style="border: 1px solid #cbd5e1; padding: 10px; text-align: center;"><code>&lt;&lt;xx&gt;&gt;</code> horas</td>
    </tr>
    <tr>
      <td colspan="3" style="border: 1px solid #cbd5e1; background-color: #f1f5f9; padding: 8px 12px; font-size: 12.5px; font-weight: bold; color: #164e87; text-transform: uppercase;">
        Justificativa da estimativa · em que você baseou o número informado
      </td>
    </tr>
    <tr>
      <td colspan="3" style="border: 1px solid #cbd5e1; height: 70px; padding: 8px 12px;">&nbsp;</td>
    </tr>
  </tbody>
</table>

<p style="font-size: 13px; font-style: italic; margin-top: 4px;">Fundamentação: Art. 6º, inciso XXIII, e art. 18, II, da Lei nº 14.133/2021; art. 8º da IN Seges nº 81/2022 e art. 12 da IN SGD nº 94/2022; Arts. 28 a 30 da IN SEGES nº 05/2017</p>

---

<p><strong>08 · Quantas horas totais de trabalho são efetivamente gastas na elaboração do Mapa de Riscos do processo, considerando exclusivamente o tempo efetivamente trabalhado por você nessa atividade?</strong></p>

<table style="width: 100%; border-collapse: collapse; margin: 10px 0 6px 0; table-layout: fixed;">
  <thead>
    <tr>
      <th style="width: 33.33%; border: 1px solid #cbd5e1; background-color: #f8fafc; padding: 10px; text-align: center; font-size: 13px; color: #164e87; text-transform: uppercase;">Baixa complexidade</th>
      <th style="width: 33.33%; border: 1px solid #cbd5e1; background-color: #f8fafc; padding: 10px; text-align: center; font-size: 13px; color: #164e87; text-transform: uppercase;">Média complexidade</th>
      <th style="width: 33.34%; border: 1px solid #cbd5e1; background-color: #f8fafc; padding: 10px; text-align: center; font-size: 13px; color: #164e87; text-transform: uppercase;">Alta complexidade</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td style="border: 1px solid #cbd5e1; padding: 10px; text-align: center;"><code>&lt;&lt;xx&gt;&gt;</code> horas</td>
      <td style="border: 1px solid #cbd5e1; padding: 10px; text-align: center;"><code>&lt;&lt;xx&gt;&gt;</code> horas</td>
      <td style="border: 1px solid #cbd5e1; padding: 10px; text-align: center;"><code>&lt;&lt;xx&gt;&gt;</code> horas</td>
    </tr>
    <tr>
      <td colspan="3" style="border: 1px solid #cbd5e1; background-color: #f1f5f9; padding: 8px 12px; font-size: 12.5px; font-weight: bold; color: #164e87; text-transform: uppercase;">
        Justificativa da estimativa · em que você baseou o número informado
      </td>
    </tr>
    <tr>
      <td colspan="3" style="border: 1px solid #cbd5e1; height: 70px; padding: 8px 12px;">&nbsp;</td>
    </tr>
  </tbody>
</table>

<p style="font-size: 13px; font-style: italic; margin-top: 4px;">Fundamentação: Art. 18, X, da Lei nº 14.133/2021; inciso II do art. 16 da Portaria Seges nº 8.678/2021; §1º do art. 38 da IN SGD nº 94/2022; Arts. 25 e 26 da IN SEGES nº 05/2017 e Instrumento de Padronização dos Documentos da Contratação</p>

---

<p><strong>09 · Quantas horas totais de trabalho são efetivamente gastas na elaboração da estimativa de preços, considerando exclusivamente o tempo efetivamente trabalhado por você nessa atividade?</strong></p>

<table style="width: 100%; border-collapse: collapse; margin: 10px 0 6px 0; table-layout: fixed;">
  <thead>
    <tr>
      <th style="width: 33.33%; border: 1px solid #cbd5e1; background-color: #f8fafc; padding: 10px; text-align: center; font-size: 13px; color: #164e87; text-transform: uppercase;">Baixa complexidade</th>
      <th style="width: 33.33%; border: 1px solid #cbd5e1; background-color: #f8fafc; padding: 10px; text-align: center; font-size: 13px; color: #164e87; text-transform: uppercase;">Média complexidade</th>
      <th style="width: 33.34%; border: 1px solid #cbd5e1; background-color: #f8fafc; padding: 10px; text-align: center; font-size: 13px; color: #164e87; text-transform: uppercase;">Alta complexidade</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td style="border: 1px solid #cbd5e1; padding: 10px; text-align: center;"><code>&lt;&lt;xx&gt;&gt;</code> horas</td>
      <td style="border: 1px solid #cbd5e1; padding: 10px; text-align: center;"><code>&lt;&lt;xx&gt;&gt;</code> horas</td>
      <td style="border: 1px solid #cbd5e1; padding: 10px; text-align: center;"><code>&lt;&lt;xx&gt;&gt;</code> horas</td>
    </tr>
    <tr>
      <td colspan="3" style="border: 1px solid #cbd5e1; background-color: #f1f5f9; padding: 8px 12px; font-size: 12.5px; font-weight: bold; color: #164e87; text-transform: uppercase;">
        Justificativa da estimativa · em que você baseou o número informado
      </td>
    </tr>
    <tr>
      <td colspan="3" style="border: 1px solid #cbd5e1; height: 70px; padding: 8px 12px;">&nbsp;</td>
    </tr>
  </tbody>
</table>

<p style="font-size: 13px; font-style: italic; margin-top: 4px;">Fundamentação: Art. 18, IV e 23 da Lei nº 14.133/2021; art. 20, da IN SGD nº 94/2022 e IN Seges nº 65/2021; Item 2.9 do Anexo V da IN SEGES nº 05/2017</p>

---

<p><strong>10 · Quantas horas totais de trabalho são efetivamente gastas na elaboração da previsão de recursos orçamentários, considerando exclusivamente o tempo efetivamente trabalhado por você nessa atividade?</strong></p>

<table style="width: 100%; border-collapse: collapse; margin: 10px 0 6px 0; table-layout: fixed;">
  <thead>
    <tr>
      <th style="width: 33.33%; border: 1px solid #cbd5e1; background-color: #f8fafc; padding: 10px; text-align: center; font-size: 13px; color: #164e87; text-transform: uppercase;">Baixa complexidade</th>
      <th style="width: 33.33%; border: 1px solid #cbd5e1; background-color: #f8fafc; padding: 10px; text-align: center; font-size: 13px; color: #164e87; text-transform: uppercase;">Média complexidade</th>
      <th style="width: 33.34%; border: 1px solid #cbd5e1; background-color: #f8fafc; padding: 10px; text-align: center; font-size: 13px; color: #164e87; text-transform: uppercase;">Alta complexidade</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td style="border: 1px solid #cbd5e1; padding: 10px; text-align: center;"><code>&lt;&lt;xx&gt;&gt;</code> horas</td>
      <td style="border: 1px solid #cbd5e1; padding: 10px; text-align: center;"><code>&lt;&lt;xx&gt;&gt;</code> horas</td>
      <td style="border: 1px solid #cbd5e1; padding: 10px; text-align: center;"><code>&lt;&lt;xx&gt;&gt;</code> horas</td>
    </tr>
    <tr>
      <td colspan="3" style="border: 1px solid #cbd5e1; background-color: #f1f5f9; padding: 8px 12px; font-size: 12.5px; font-weight: bold; color: #164e87; text-transform: uppercase;">
        Justificativa da estimativa · em que você baseou o número informado
      </td>
    </tr>
    <tr>
      <td colspan="3" style="border: 1px solid #cbd5e1; height: 70px; padding: 8px 12px;">&nbsp;</td>
    </tr>
  </tbody>
</table>

<p style="font-size: 13px; font-style: italic; margin-top: 4px;">Fundamentação: Art. 18 e art. 150 da Lei nº 14.133/2021 e art. 21 da IN SGD nº 94/2022; Item 2.10 do Anexo V da IN SEGES nº 05/2017; Art. 11 da IN SEGES nº 73/2022</p>

---

<p><strong>11 · Quantas horas totais de trabalho são efetivamente gastas na elaboração da minuta de edital, considerando exclusivamente o tempo efetivamente trabalhado por você nessa atividade?</strong></p>

<table style="width: 100%; border-collapse: collapse; margin: 10px 0 6px 0; table-layout: fixed;">
  <thead>
    <tr>
      <th style="width: 33.33%; border: 1px solid #cbd5e1; background-color: #f8fafc; padding: 10px; text-align: center; font-size: 13px; color: #164e87; text-transform: uppercase;">Baixa complexidade</th>
      <th style="width: 33.33%; border: 1px solid #cbd5e1; background-color: #f8fafc; padding: 10px; text-align: center; font-size: 13px; color: #164e87; text-transform: uppercase;">Média complexidade</th>
      <th style="width: 33.34%; border: 1px solid #cbd5e1; background-color: #f8fafc; padding: 10px; text-align: center; font-size: 13px; color: #164e87; text-transform: uppercase;">Alta complexidade</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td style="border: 1px solid #cbd5e1; padding: 10px; text-align: center;"><code>&lt;&lt;xx&gt;&gt;</code> horas</td>
      <td style="border: 1px solid #cbd5e1; padding: 10px; text-align: center;"><code>&lt;&lt;xx&gt;&gt;</code> horas</td>
      <td style="border: 1px solid #cbd5e1; padding: 10px; text-align: center;"><code>&lt;&lt;xx&gt;&gt;</code> horas</td>
    </tr>
    <tr>
      <td colspan="3" style="border: 1px solid #cbd5e1; background-color: #f1f5f9; padding: 8px 12px; font-size: 12.5px; font-weight: bold; color: #164e87; text-transform: uppercase;">
        Justificativa da estimativa · em que você baseou o número informado
      </td>
    </tr>
    <tr>
      <td colspan="3" style="border: 1px solid #cbd5e1; height: 70px; padding: 8px 12px;">&nbsp;</td>
    </tr>
  </tbody>
</table>

<p style="font-size: 13px; font-style: italic; margin-top: 4px;">Fundamentação: Art. 18, V e VI (se houver), e art. 25 da Lei nº 14.133/2021; Art. 2º, inciso II, do Decreto nº 11.462/2023</p>

---

<p><strong>12 · Quantas horas totais de trabalho são efetivamente gastas na elaboração da minuta de Ata de Registro de Preços (ARP) e da minuta de Contrato (quando houver), considerando exclusivamente o tempo efetivamente trabalhado por você nessa atividade?</strong></p>

<table style="width: 100%; border-collapse: collapse; margin: 10px 0 6px 0; table-layout: fixed;">
  <thead>
    <tr>
      <th style="width: 33.33%; border: 1px solid #cbd5e1; background-color: #f8fafc; padding: 10px; text-align: center; font-size: 13px; color: #164e87; text-transform: uppercase;">Baixa complexidade</th>
      <th style="width: 33.33%; border: 1px solid #cbd5e1; background-color: #f8fafc; padding: 10px; text-align: center; font-size: 13px; color: #164e87; text-transform: uppercase;">Média complexidade</th>
      <th style="width: 33.34%; border: 1px solid #cbd5e1; background-color: #f8fafc; padding: 10px; text-align: center; font-size: 13px; color: #164e87; text-transform: uppercase;">Alta complexidade</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td style="border: 1px solid #cbd5e1; padding: 10px; text-align: center;"><code>&lt;&lt;xx&gt;&gt;</code> horas</td>
      <td style="border: 1px solid #cbd5e1; padding: 10px; text-align: center;"><code>&lt;&lt;xx&gt;&gt;</code> horas</td>
      <td style="border: 1px solid #cbd5e1; padding: 10px; text-align: center;"><code>&lt;&lt;xx&gt;&gt;</code> horas</td>
    </tr>
    <tr>
      <td colspan="3" style="border: 1px solid #cbd5e1; background-color: #f1f5f9; padding: 8px 12px; font-size: 12.5px; font-weight: bold; color: #164e87; text-transform: uppercase;">
        Justificativa da estimativa · em que você baseou o número informado
      </td>
    </tr>
    <tr>
      <td colspan="3" style="border: 1px solid #cbd5e1; height: 70px; padding: 8px 12px;">&nbsp;</td>
    </tr>
  </tbody>
</table>

<p style="font-size: 13px; font-style: italic; margin-top: 4px;">Fundamentação: Art. 18, VI da Lei nº 14.133/2021; Art. 2º, inciso II do Decreto nº 11.462/2023</p>

---

<p><strong>13 · Quantas horas totais de trabalho são efetivamente gastas na realização da análise jurídica, considerando exclusivamente o tempo efetivamente trabalhado por você nessa atividade?</strong></p>

<table style="width: 100%; border-collapse: collapse; margin: 10px 0 6px 0; table-layout: fixed;">
  <thead>
    <tr>
      <th style="width: 33.33%; border: 1px solid #cbd5e1; background-color: #f8fafc; padding: 10px; text-align: center; font-size: 13px; color: #164e87; text-transform: uppercase;">Baixa complexidade</th>
      <th style="width: 33.33%; border: 1px solid #cbd5e1; background-color: #f8fafc; padding: 10px; text-align: center; font-size: 13px; color: #164e87; text-transform: uppercase;">Média complexidade</th>
      <th style="width: 33.34%; border: 1px solid #cbd5e1; background-color: #f8fafc; padding: 10px; text-align: center; font-size: 13px; color: #164e87; text-transform: uppercase;">Alta complexidade</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td style="border: 1px solid #cbd5e1; padding: 10px; text-align: center;"><code>&lt;&lt;xx&gt;&gt;</code> horas</td>
      <td style="border: 1px solid #cbd5e1; padding: 10px; text-align: center;"><code>&lt;&lt;xx&gt;&gt;</code> horas</td>
      <td style="border: 1px solid #cbd5e1; padding: 10px; text-align: center;"><code>&lt;&lt;xx&gt;&gt;</code> horas</td>
    </tr>
    <tr>
      <td colspan="3" style="border: 1px solid #cbd5e1; background-color: #f1f5f9; padding: 8px 12px; font-size: 12.5px; font-weight: bold; color: #164e87; text-transform: uppercase;">
        Justificativa da estimativa · em que você baseou o número informado
      </td>
    </tr>
    <tr>
      <td colspan="3" style="border: 1px solid #cbd5e1; height: 70px; padding: 8px 12px;">&nbsp;</td>
    </tr>
  </tbody>
</table>

<p style="font-size: 13px; font-style: italic; margin-top: 4px;">Fundamentação: Arts. 7º, § 3º, 53 e 169, inciso II, da Lei nº 14.133/2021</p>

---

<p><strong>14 · Quantas horas totais de trabalho são efetivamente gastas na realização dos ajustes após o parecer jurídico, considerando exclusivamente o tempo efetivamente trabalhado por você nessa atividade?</strong></p>

<table style="width: 100%; border-collapse: collapse; margin: 10px 0 6px 0; table-layout: fixed;">
  <thead>
    <tr>
      <th style="width: 33.33%; border: 1px solid #cbd5e1; background-color: #f8fafc; padding: 10px; text-align: center; font-size: 13px; color: #164e87; text-transform: uppercase;">Baixa complexidade</th>
      <th style="width: 33.33%; border: 1px solid #cbd5e1; background-color: #f8fafc; padding: 10px; text-align: center; font-size: 13px; color: #164e87; text-transform: uppercase;">Média complexidade</th>
      <th style="width: 33.34%; border: 1px solid #cbd5e1; background-color: #f8fafc; padding: 10px; text-align: center; font-size: 13px; color: #164e87; text-transform: uppercase;">Alta complexidade</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td style="border: 1px solid #cbd5e1; padding: 10px; text-align: center;"><code>&lt;&lt;xx&gt;&gt;</code> horas</td>
      <td style="border: 1px solid #cbd5e1; padding: 10px; text-align: center;"><code>&lt;&lt;xx&gt;&gt;</code> horas</td>
      <td style="border: 1px solid #cbd5e1; padding: 10px; text-align: center;"><code>&lt;&lt;xx&gt;&gt;</code> horas</td>
    </tr>
    <tr>
      <td colspan="3" style="border: 1px solid #cbd5e1; background-color: #f1f5f9; padding: 8px 12px; font-size: 12.5px; font-weight: bold; color: #164e87; text-transform: uppercase;">
        Justificativa da estimativa · em que você baseou o número informado
      </td>
    </tr>
    <tr>
      <td colspan="3" style="border: 1px solid #cbd5e1; height: 70px; padding: 8px 12px;">&nbsp;</td>
    </tr>
  </tbody>
</table>

<p style="font-size: 13px; font-style: italic; margin-top: 4px;">Fundamentação: Art. 18, V e VI (se houver), da Lei nº 14.133/2021</p>

---

## B · Seleção do fornecedor

<p><strong>15 · Quantas horas totais de trabalho são efetivamente gastas na realização da publicação ou divulgação do edital e de seus anexos, considerando exclusivamente o tempo efetivamente trabalhado por você nessa atividade?</strong></p>

<table style="width: 100%; border-collapse: collapse; margin: 10px 0 6px 0; table-layout: fixed;">
  <thead>
    <tr>
      <th style="width: 33.33%; border: 1px solid #cbd5e1; background-color: #f8fafc; padding: 10px; text-align: center; font-size: 13px; color: #164e87; text-transform: uppercase;">Baixa complexidade</th>
      <th style="width: 33.33%; border: 1px solid #cbd5e1; background-color: #f8fafc; padding: 10px; text-align: center; font-size: 13px; color: #164e87; text-transform: uppercase;">Média complexidade</th>
      <th style="width: 33.34%; border: 1px solid #cbd5e1; background-color: #f8fafc; padding: 10px; text-align: center; font-size: 13px; color: #164e87; text-transform: uppercase;">Alta complexidade</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td style="border: 1px solid #cbd5e1; padding: 10px; text-align: center;"><code>&lt;&lt;xx&gt;&gt;</code> horas</td>
      <td style="border: 1px solid #cbd5e1; padding: 10px; text-align: center;"><code>&lt;&lt;xx&gt;&gt;</code> horas</td>
      <td style="border: 1px solid #cbd5e1; padding: 10px; text-align: center;"><code>&lt;&lt;xx&gt;&gt;</code> horas</td>
    </tr>
    <tr>
      <td colspan="3" style="border: 1px solid #cbd5e1; background-color: #f1f5f9; padding: 8px 12px; font-size: 12.5px; font-weight: bold; color: #164e87; text-transform: uppercase;">
        Justificativa da estimativa · em que você baseou o número informado
      </td>
    </tr>
    <tr>
      <td colspan="3" style="border: 1px solid #cbd5e1; height: 70px; padding: 8px 12px;">&nbsp;</td>
    </tr>
  </tbody>
</table>

<p style="font-size: 13px; font-style: italic; margin-top: 4px;">Fundamentação: Arts. 17, inciso II; 25, §3º; 53, § 3º; 54 e 94 da Lei nº 14.133/2021; Art. 8º, inciso II, da IN SEGES nº 73/2022</p>

---

<p><strong>16 · Quantas horas totais de trabalho são efetivamente gastas na análise de impugnações e pedidos de esclarecimento, considerando exclusivamente o tempo efetivamente trabalhado por você nessa atividade?</strong></p>

<table style="width: 100%; border-collapse: collapse; margin: 10px 0 6px 0; table-layout: fixed;">
  <thead>
    <tr>
      <th style="width: 33.33%; border: 1px solid #cbd5e1; background-color: #f8fafc; padding: 10px; text-align: center; font-size: 13px; color: #164e87; text-transform: uppercase;">Baixa complexidade</th>
      <th style="width: 33.33%; border: 1px solid #cbd5e1; background-color: #f8fafc; padding: 10px; text-align: center; font-size: 13px; color: #164e87; text-transform: uppercase;">Média complexidade</th>
      <th style="width: 33.34%; border: 1px solid #cbd5e1; background-color: #f8fafc; padding: 10px; text-align: center; font-size: 13px; color: #164e87; text-transform: uppercase;">Alta complexidade</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td style="border: 1px solid #cbd5e1; padding: 10px; text-align: center;"><code>&lt;&lt;xx&gt;&gt;</code> horas</td>
      <td style="border: 1px solid #cbd5e1; padding: 10px; text-align: center;"><code>&lt;&lt;xx&gt;&gt;</code> horas</td>
      <td style="border: 1px solid #cbd5e1; padding: 10px; text-align: center;"><code>&lt;&lt;xx&gt;&gt;</code> horas</td>
    </tr>
    <tr>
      <td colspan="3" style="border: 1px solid #cbd5e1; background-color: #f1f5f9; padding: 8px 12px; font-size: 12.5px; font-weight: bold; color: #164e87; text-transform: uppercase;">
        Justificativa da estimativa · em que você baseou o número informado
      </td>
    </tr>
    <tr>
      <td colspan="3" style="border: 1px solid #cbd5e1; height: 70px; padding: 8px 12px;">&nbsp;</td>
    </tr>
  </tbody>
</table>

<p style="font-size: 13px; font-style: italic; margin-top: 4px;">Fundamentação: Art. 164 e art. 8º, §5º da Lei nº 14.133/2021; Decreto 11.246/2022, art. 14, III, “a”; Art. 16, § 1º, da IN SEGES 73/2022</p>

---

<p><strong>17 · Quantas horas totais de trabalho são efetivamente gastas na análise das condições de participação dos licitantes, considerando exclusivamente o tempo efetivamente trabalhado por você nessa atividade?</strong></p>

<table style="width: 100%; border-collapse: collapse; margin: 10px 0 6px 0; table-layout: fixed;">
  <thead>
    <tr>
      <th style="width: 33.33%; border: 1px solid #cbd5e1; background-color: #f8fafc; padding: 10px; text-align: center; font-size: 13px; color: #164e87; text-transform: uppercase;">Baixa complexidade</th>
      <th style="width: 33.33%; border: 1px solid #cbd5e1; background-color: #f8fafc; padding: 10px; text-align: center; font-size: 13px; color: #164e87; text-transform: uppercase;">Média complexidade</th>
      <th style="width: 33.34%; border: 1px solid #cbd5e1; background-color: #f8fafc; padding: 10px; text-align: center; font-size: 13px; color: #164e87; text-transform: uppercase;">Alta complexidade</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td style="border: 1px solid #cbd5e1; padding: 10px; text-align: center;"><code>&lt;&lt;xx&gt;&gt;</code> horas</td>
      <td style="border: 1px solid #cbd5e1; padding: 10px; text-align: center;"><code>&lt;&lt;xx&gt;&gt;</code> horas</td>
      <td style="border: 1px solid #cbd5e1; padding: 10px; text-align: center;"><code>&lt;&lt;xx&gt;&gt;</code> horas</td>
    </tr>
    <tr>
      <td colspan="3" style="border: 1px solid #cbd5e1; background-color: #f1f5f9; padding: 8px 12px; font-size: 12.5px; font-weight: bold; color: #164e87; text-transform: uppercase;">
        Justificativa da estimativa · em que você baseou o número informado
      </td>
    </tr>
    <tr>
      <td colspan="3" style="border: 1px solid #cbd5e1; height: 70px; padding: 8px 12px;">&nbsp;</td>
    </tr>
  </tbody>
</table>

<p style="font-size: 13px; font-style: italic; margin-top: 4px;">Fundamentação: Art. 14 e art. 8º, §5º da Lei nº 14.133/2021; Item 10.1, Anexo VII-A, da IN SEGES nº 05/2017 (incorporado nos modelos da AGU/SEGES)</p>

---

<p><strong>18 · Quantas horas totais de trabalho são efetivamente gastas na análise das propostas de preços, considerando exclusivamente o tempo efetivamente trabalhado por você nessa atividade?</strong></p>

<table style="width: 100%; border-collapse: collapse; margin: 10px 0 6px 0; table-layout: fixed;">
  <thead>
    <tr>
      <th style="width: 33.33%; border: 1px solid #cbd5e1; background-color: #f8fafc; padding: 10px; text-align: center; font-size: 13px; color: #164e87; text-transform: uppercase;">Baixa complexidade</th>
      <th style="width: 33.33%; border: 1px solid #cbd5e1; background-color: #f8fafc; padding: 10px; text-align: center; font-size: 13px; color: #164e87; text-transform: uppercase;">Média complexidade</th>
      <th style="width: 33.34%; border: 1px solid #cbd5e1; background-color: #f8fafc; padding: 10px; text-align: center; font-size: 13px; color: #164e87; text-transform: uppercase;">Alta complexidade</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td style="border: 1px solid #cbd5e1; padding: 10px; text-align: center;"><code>&lt;&lt;xx&gt;&gt;</code> horas</td>
      <td style="border: 1px solid #cbd5e1; padding: 10px; text-align: center;"><code>&lt;&lt;xx&gt;&gt;</code> horas</td>
      <td style="border: 1px solid #cbd5e1; padding: 10px; text-align: center;"><code>&lt;&lt;xx&gt;&gt;</code> horas</td>
    </tr>
    <tr>
      <td colspan="3" style="border: 1px solid #cbd5e1; background-color: #f1f5f9; padding: 8px 12px; font-size: 12.5px; font-weight: bold; color: #164e87; text-transform: uppercase;">
        Justificativa da estimativa · em que você baseou o número informado
      </td>
    </tr>
    <tr>
      <td colspan="3" style="border: 1px solid #cbd5e1; height: 70px; padding: 8px 12px;">&nbsp;</td>
    </tr>
  </tbody>
</table>

<p style="font-size: 13px; font-style: italic; margin-top: 4px;">Fundamentação: Art. 59 e art. 8º, §5º da Lei nº 14.133/2021 e Decreto 11.246/2022, art. 14, III, “b”, e § 1º; Item 7.2, Anexo VII-A, da IN SEGES nº 05/2017 (incorporado nos modelos da AGU/SEGES)</p>

---

<p><strong>19 · Quantas horas totais de trabalho são efetivamente gastas na análise dos documentos de habilitação, considerando exclusivamente o tempo efetivamente trabalhado por você nessa atividade?</strong></p>

<table style="width: 100%; border-collapse: collapse; margin: 10px 0 6px 0; table-layout: fixed;">
  <thead>
    <tr>
      <th style="width: 33.33%; border: 1px solid #cbd5e1; background-color: #f8fafc; padding: 10px; text-align: center; font-size: 13px; color: #164e87; text-transform: uppercase;">Baixa complexidade</th>
      <th style="width: 33.33%; border: 1px solid #cbd5e1; background-color: #f8fafc; padding: 10px; text-align: center; font-size: 13px; color: #164e87; text-transform: uppercase;">Média complexidade</th>
      <th style="width: 33.34%; border: 1px solid #cbd5e1; background-color: #f8fafc; padding: 10px; text-align: center; font-size: 13px; color: #164e87; text-transform: uppercase;">Alta complexidade</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td style="border: 1px solid #cbd5e1; padding: 10px; text-align: center;"><code>&lt;&lt;xx&gt;&gt;</code> horas</td>
      <td style="border: 1px solid #cbd5e1; padding: 10px; text-align: center;"><code>&lt;&lt;xx&gt;&gt;</code> horas</td>
      <td style="border: 1px solid #cbd5e1; padding: 10px; text-align: center;"><code>&lt;&lt;xx&gt;&gt;</code> horas</td>
    </tr>
    <tr>
      <td colspan="3" style="border: 1px solid #cbd5e1; background-color: #f1f5f9; padding: 8px 12px; font-size: 12.5px; font-weight: bold; color: #164e87; text-transform: uppercase;">
        Justificativa da estimativa · em que você baseou o número informado
      </td>
    </tr>
    <tr>
      <td colspan="3" style="border: 1px solid #cbd5e1; height: 70px; padding: 8px 12px;">&nbsp;</td>
    </tr>
  </tbody>
</table>

<p style="font-size: 13px; font-style: italic; margin-top: 4px;">Fundamentação: Arts. 62 a 70 e art. 8º, §5º da Lei nº 14.133/2021 e Decreto 11.246/2022, art. 14, III, “c”</p>

---

<p><strong>20 · Quantas horas totais de trabalho são efetivamente gastas na análise dos recursos, considerando exclusivamente o tempo efetivamente trabalhado por você nessa atividade?</strong></p>

<table style="width: 100%; border-collapse: collapse; margin: 10px 0 6px 0; table-layout: fixed;">
  <thead>
    <tr>
      <th style="width: 33.33%; border: 1px solid #cbd5e1; background-color: #f8fafc; padding: 10px; text-align: center; font-size: 13px; color: #164e87; text-transform: uppercase;">Baixa complexidade</th>
      <th style="width: 33.33%; border: 1px solid #cbd5e1; background-color: #f8fafc; padding: 10px; text-align: center; font-size: 13px; color: #164e87; text-transform: uppercase;">Média complexidade</th>
      <th style="width: 33.34%; border: 1px solid #cbd5e1; background-color: #f8fafc; padding: 10px; text-align: center; font-size: 13px; color: #164e87; text-transform: uppercase;">Alta complexidade</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td style="border: 1px solid #cbd5e1; padding: 10px; text-align: center;"><code>&lt;&lt;xx&gt;&gt;</code> horas</td>
      <td style="border: 1px solid #cbd5e1; padding: 10px; text-align: center;"><code>&lt;&lt;xx&gt;&gt;</code> horas</td>
      <td style="border: 1px solid #cbd5e1; padding: 10px; text-align: center;"><code>&lt;&lt;xx&gt;&gt;</code> horas</td>
    </tr>
    <tr>
      <td colspan="3" style="border: 1px solid #cbd5e1; background-color: #f1f5f9; padding: 8px 12px; font-size: 12.5px; font-weight: bold; color: #164e87; text-transform: uppercase;">
        Justificativa da estimativa · em que você baseou o número informado
      </td>
    </tr>
    <tr>
      <td colspan="3" style="border: 1px solid #cbd5e1; height: 70px; padding: 8px 12px;">&nbsp;</td>
    </tr>
  </tbody>
</table>

<p style="font-size: 13px; font-style: italic; margin-top: 4px;">Fundamentação: Art. 165, I e art. 8º, §5º da Lei nº 14.133/2021</p>

---

<p><strong>21 · Quantas horas totais de trabalho são efetivamente gastas na adjudicação e homologação do certame, considerando exclusivamente o tempo efetivamente trabalhado por você nessa atividade?</strong></p>

<table style="width: 100%; border-collapse: collapse; margin: 10px 0 6px 0; table-layout: fixed;">
  <thead>
    <tr>
      <th style="width: 33.33%; border: 1px solid #cbd5e1; background-color: #f8fafc; padding: 10px; text-align: center; font-size: 13px; color: #164e87; text-transform: uppercase;">Baixa complexidade</th>
      <th style="width: 33.33%; border: 1px solid #cbd5e1; background-color: #f8fafc; padding: 10px; text-align: center; font-size: 13px; color: #164e87; text-transform: uppercase;">Média complexidade</th>
      <th style="width: 33.34%; border: 1px solid #cbd5e1; background-color: #f8fafc; padding: 10px; text-align: center; font-size: 13px; color: #164e87; text-transform: uppercase;">Alta complexidade</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td style="border: 1px solid #cbd5e1; padding: 10px; text-align: center;"><code>&lt;&lt;xx&gt;&gt;</code> horas</td>
      <td style="border: 1px solid #cbd5e1; padding: 10px; text-align: center;"><code>&lt;&lt;xx&gt;&gt;</code> horas</td>
      <td style="border: 1px solid #cbd5e1; padding: 10px; text-align: center;"><code>&lt;&lt;xx&gt;&gt;</code> horas</td>
    </tr>
    <tr>
      <td colspan="3" style="border: 1px solid #cbd5e1; background-color: #f1f5f9; padding: 8px 12px; font-size: 12.5px; font-weight: bold; color: #164e87; text-transform: uppercase;">
        Justificativa da estimativa · em que você baseou o número informado
      </td>
    </tr>
    <tr>
      <td colspan="3" style="border: 1px solid #cbd5e1; height: 70px; padding: 8px 12px;">&nbsp;</td>
    </tr>
  </tbody>
</table>

<p style="font-size: 13px; font-style: italic; margin-top: 4px;">Fundamentação: Inciso IV do art. 71 da Lei nº 14.133/2021 e Decreto 11.246/2022, art. 14, III, “i”</p>

---

<p><strong>22 · Quantas horas totais de trabalho são efetivamente gastas na publicação do contrato, considerando exclusivamente o tempo efetivamente trabalhado por você nessa atividade?</strong></p>

<table style="width: 100%; border-collapse: collapse; margin: 10px 0 6px 0; table-layout: fixed;">
  <thead>
    <tr>
      <th style="width: 33.33%; border: 1px solid #cbd5e1; background-color: #f8fafc; padding: 10px; text-align: center; font-size: 13px; color: #164e87; text-transform: uppercase;">Baixa complexidade</th>
      <th style="width: 33.33%; border: 1px solid #cbd5e1; background-color: #f8fafc; padding: 10px; text-align: center; font-size: 13px; color: #164e87; text-transform: uppercase;">Média complexidade</th>
      <th style="width: 33.34%; border: 1px solid #cbd5e1; background-color: #f8fafc; padding: 10px; text-align: center; font-size: 13px; color: #164e87; text-transform: uppercase;">Alta complexidade</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td style="border: 1px solid #cbd5e1; padding: 10px; text-align: center;"><code>&lt;&lt;xx&gt;&gt;</code> horas</td>
      <td style="border: 1px solid #cbd5e1; padding: 10px; text-align: center;"><code>&lt;&lt;xx&gt;&gt;</code> horas</td>
      <td style="border: 1px solid #cbd5e1; padding: 10px; text-align: center;"><code>&lt;&lt;xx&gt;&gt;</code> horas</td>
    </tr>
    <tr>
      <td colspan="3" style="border: 1px solid #cbd5e1; background-color: #f1f5f9; padding: 8px 12px; font-size: 12.5px; font-weight: bold; color: #164e87; text-transform: uppercase;">
        Justificativa da estimativa · em que você baseou o número informado
      </td>
    </tr>
    <tr>
      <td colspan="3" style="border: 1px solid #cbd5e1; height: 70px; padding: 8px 12px;">&nbsp;</td>
    </tr>
  </tbody>
</table>

<p style="font-size: 13px; font-style: italic; margin-top: 4px;">Fundamentação: Art. 94 e inciso V, §2º do art. 174 da Lei nº 14.133/2021</p>

---

## Comentários adicionais

Registre aqui informações, comentários e críticas sobre o processo de pregão eletrônico, da formalização da demanda até a publicação do contrato.

| Local e data | Respondente · nome e assinatura |
| :--- | :--- |
| <br> | <br> |

<br>

# Anexo V. Questionário da dispensa de licitação em razão do valor

Este instrumento quantifica, de forma padronizada e baseada em evidências, o consumo de horas de trabalho nas atividades essenciais do processo de dispensa de licitação em razão do valor. O rito é mais homogêneo que o do pregão e, por isso, pede um único tempo total por atividade, sem cenários de complexidade.

## Como responder

Informe somente as horas de trabalho que você pessoalmente dedicou à atividade, e não o esforço da equipe. Para chegar ao número, estime as horas efetivamente trabalhadas por você, por dia, na atividade e multiplique pelo número de dias úteis em que atuou nela.

Desconsidere períodos de espera, tramitação administrativa, análise por outras unidades, paralisações ou qualquer tempo em que não tenha havido trabalho ativo na atividade informada.

Se você não participa de alguma atividade, deixe os campos em branco: não preencha zero, porque o valor zero é tratado como ausência de resposta. As respostas serão utilizadas apenas de forma agregada, por etapa e perfil, sem identificação individual.

## Identificação do respondente

| Campo | Preenchimento |
| :--- | :--- |
| **Unidade organizacional** | Nome completo da unidade avaliada |
| **Nome do servidor** | Nome completo do respondente |
| **Cargo ou função** | Cargo ou função ocupada |
| **Perfil neste questionário** | Área Requisitante · Equipe de Planejamento da Contratação · Setor de Licitações · Setor de Orçamento e Finanças · Assessoria Jurídica · Autoridade Competente |
| **Data do preenchimento** | dd/mm/aaaa |

## Quem responde quais questões

| Perfil de atuação | Questões a responder |
| :--- | :--- |
| **Área Requisitante** | 01 |
| **Equipe de Planejamento da Contratação** | 02, 03, 04, 05 e 08 |
| **Setor de Orçamento e Finanças** | 06 |
| **Assessoria Jurídica** | 07 |
| **Setor de Licitações** | 09, 10 e 11 |
| **Autoridade Competente** | 12 |

Quem acumula perfis preenche um questionário para cada papel, identificando o perfil no cabeçalho. Na questão 12 responde apenas a própria Autoridade Competente, por se tratar de ato singular: não inclua o tempo de quem prepara o despacho.

---

## A · Planejamento da contratação

**01 · Quantas horas totais de trabalho são efetivamente gastas na elaboração do Documento de Formalização da Demanda (DFD), considerando exclusivamente o tempo efetivamente trabalhado por você nessa atividade?**

| Tempo total da atividade | Justificativa da estimativa · em que você baseou o número informado |
| :---: | :--- |
| `<<xx>>` horas | <br> |

*Fundamentação:* Art. 72, I, da Lei nº 14.133/2021; art. 5º, I, da IN Seges nº 67/2021.

---

**02 · Quantas horas totais de trabalho são efetivamente gastas na elaboração do Estudo Técnico Preliminar (ETP), considerando exclusivamente o tempo efetivamente trabalhado por você nessa atividade?**

| Tempo total da atividade | Justificativa da estimativa · em que você baseou o número informado |
| :---: | :--- |
| `<<xx>>` horas | <br> |

*Fundamentação:* Art. 72, I e art. 7º da Lei nº 14.133/2021; art. 5º, I da IN Seges nº 67/2021

---

**03 · Quantas horas totais de trabalho são efetivamente gastas na elaboração do Termo de Referência (TR) ou do Projeto Básico (PB), considerando exclusivamente o tempo efetivamente trabalhado por você nessa atividade?**

| Tempo total da atividade | Justificativa da estimativa · em que você baseou o número informado |
| :---: | :--- |
| `<<xx>>` horas | <br> |

*Fundamentação:* Art. 72, I e art. 7º da Lei nº 14.133/2021; art. 5º, I da IN Seges nº 67/2021

---

**04 · Quantas horas totais de trabalho são efetivamente gastas na elaboração do Mapa de Riscos do processo, considerando exclusivamente o tempo efetivamente trabalhado por você nessa atividade?**

| Tempo total da atividade | Justificativa da estimativa · em que você baseou o número informado |
| :---: | :--- |
| `<<xx>>` horas | <br> |

*Fundamentação:* Art. 72, I, da Lei nº 14.133/2021; art. 5º, I, da IN Seges nº 67/2021

---

**05 · Quantas horas totais de trabalho são efetivamente gastas na elaboração da estimativa de preços, considerando exclusivamente o tempo efetivamente trabalhado por você nessa atividade?**

| Tempo total da atividade | Justificativa da estimativa · em que você baseou o número informado |
| :---: | :--- |
| `<<xx>>` horas | <br> |

*Fundamentação:* Art. 72, II, art. 7º e art. 23 da Lei nº 14.133/2021; art. 5º, II da IN Seges nº 67/2021

---

**06 · Quantas horas totais de trabalho são efetivamente gastas na elaboração da previsão de recursos orçamentários, considerando exclusivamente o tempo efetivamente trabalhado por você nessa atividade?**

| Tempo total da atividade | Justificativa da estimativa · em que você baseou o número informado |
| :---: | :--- |
| `<<xx>>` horas | <br> |

*Fundamentação:* Art. 72, IV, da Lei nº 14.133/2021; art. 5º, IV, da IN Seges nº 67/2021

---

**07 · Quantas horas totais de trabalho são efetivamente gastas na realização da análise jurídica, considerando exclusivamente o tempo efetivamente trabalhado por você nessa atividade?**

| Tempo total da atividade | Justificativa da estimativa · em que você baseou o número informado |
| :---: | :--- |
| `<<xx>>` horas | <br> |

*Fundamentação:* Art. 72, III, da Lei nº 14.133/2021; art. 5º, III, da IN Seges nº 67/2021

---

**08 · Quantas horas totais de trabalho são efetivamente gastas na realização dos ajustes após o parecer jurídico, considerando exclusivamente o tempo efetivamente trabalhado por você nessa atividade?**

| Tempo total da atividade | Justificativa da estimativa · em que você baseou o número informado |
| :---: | :--- |
| `<<xx>>` horas | <br> |

*Fundamentação:* Art. 72 e art. 7º da Lei nº 14.133/2021; art. 5º da IN Seges nº 67/2021

---

## B · Seleção do fornecedor

**09 · Quantas horas totais de trabalho são efetivamente gastas na análise das condições de participação dos licitantes, considerando exclusivamente o tempo efetivamente trabalhado por você nessa atividade?**

| Tempo total da atividade | Justificativa da estimativa · em que você baseou o número informado |
| :---: | :--- |
| `<<xx>>` horas | <br> |

*Fundamentação:* Art. 14 e art. 7º da Lei nº 14.133/2021

---

**10 · Quantas horas totais de trabalho são efetivamente gastas na análise das propostas de preços, considerando exclusivamente o tempo efetivamente trabalhado por você nessa atividade?**

| Tempo total da atividade | Justificativa da estimativa · em que você baseou o número informado |
| :---: | :--- |
| `<<xx>>` horas | <br> |

*Fundamentação:* Art. 72 e art. 7º da Lei nº 14.133/2021

---

**11 · Quantas horas totais de trabalho são efetivamente gastas na análise dos documentos de habilitação, considerando exclusivamente o tempo efetivamente trabalhado por você nessa atividade?**

| Tempo total da atividade | Justificativa da estimativa · em que você baseou o número informado |
| :---: | :--- |
| `<<xx>>` horas | <br> |

*Fundamentação:* Art. 72, V e art. 7º da Lei nº 14.133/2021; IN Seges nº 67/2021, art. 5º, V

---

**12 · Quantas horas totais de trabalho são efetivamente gastas na autorização da autoridade competente, considerando exclusivamente o tempo efetivamente trabalhado por você nessa atividade?**

| Tempo total da atividade | Justificativa da estimativa · em que você baseou o número informado |
| :---: | :--- |
| `<<xx>>` horas | <br> |

*Fundamentação:* Inciso VIII do art. 72 da Lei nº 14.133/2021; art. 5º, VIII da IN Seges nº 67/2021

---

## Comentários adicionais

Registre aqui informações, comentários e críticas sobre o processo de dispensa de licitação em razão do valor, da formalização da demanda até a autorização da contratação.

| Local e data | Respondente · nome e assinatura |
| :--- | :--- |
| <br> | <br> |

<br>

# Anexo VI. Exemplos de atividades do ciclo do plano de contratações anual

O quadro reúne exemplos de atividades do ciclo do plano de contratações anual, com base no Decreto nº 10.947/2022. Os exemplos não esgotam o ciclo. Cabe à equipe da unidade levantar as atividades que de fato executa, conforme o seu fluxo e o seu regulamento, e acrescentar outras, como a análise de compras compartilhadas ou o acompanhamento periódico do calendário.

Duas atividades ficam fora da medição. A elaboração do DFD já entra na primeira etapa do pregão e da dispensa. A publicação do plano no Portal Nacional de Contratações Públicas é automática (art. 14 do Decreto) e não consome horas de trabalho.

| Atividade | Quem executa | Como contar as horas | Decreto nº 10.947/2022 |
| :--- | :--- | :--- | :--- |
| P01 · Análise e complementação do DFD | Área técnica | Tempo por DFD × nº de DFDs | Art. 9º |
| P02 · Agregação dos DFDs com o mesmo objeto | Setor de contratações | Soma das horas dos participantes | Art. 11, inciso I |
| P03 · Consolidação do plano | Setor de contratações | Soma das horas dos participantes | Art. 11, inciso II |
| P04 · Elaboração do calendário de contratação | Setor de contratações | Soma das horas dos participantes | Art. 11, inciso III, e §§ 1º e 2º |
| P05 · Aprovação do plano | Autoridade Competente | Soma das horas dos participantes | Art. 12 |
| P06 · Divulgação do endereço do plano no sítio institucional | Setor de contratações e assessoria de comunicação | Tempo por divulgação × nº de divulgações | Art. 14, parágrafo único |
| P07 · Revisão para adequação à proposta orçamentária | Setor de contratações e Autoridade Competente | Soma das horas dos participantes | Art. 15, inciso I |
| P08 · Revisão para adequação ao orçamento aprovado | Setor de contratações e Autoridade Competente | Soma das horas dos participantes | Art. 15, inciso II |
| P09 · Verificação de que a demanda consta do plano | Setor de contratações | Tempo por demanda × nº de demandas | Art. 17 |
| P10 · Alteração do plano no ano de execução | Setor de contratações e Autoridade Competente | Tempo por alteração × nº de alterações | Art. 16 |
| P11 · Relatórios de riscos de não efetivação | Setor de contratações | Tempo por relatório × nº de relatórios | Art. 19, caput e § 1º |
| P12 · Medidas de correção | Autoridade Competente | Soma das horas dos participantes | Art. 19, § 2º |
| P13 · Justificativa das contratações planejadas e não realizadas | Setor de contratações, com a Área Requisitante | Tempo por contratação × nº de contratações não realizadas | Art. 19, § 3º |

A forma de contar as horas segue o item 3.10. A soma vale para as atividades feitas uma vez no ciclo. A multiplicação vale para as que se repetem, com a mediana do tempo de uma ocorrência e o número de ocorrências do ano.

<br>

# Glossário

| Termo | Significado neste guia |
| :--- | :--- |
| AGU | Advocacia-Geral da União. Neste guia, designa genericamente o órgão de assessoramento jurídico que atende a unidade. |
| Capacidade prática | Horas de trabalho efetivo que um servidor oferece por ano, descontado o tempo não produtivo. Neste guia, 1.461,6 horas, ou 87.696 minutos. |
| CCR | Taxa de custo da capacidade do recurso. Custo de cada hora de trabalho disponível de um perfil, somados remuneração, encargos, benefícios e estrutura. |
| COND e OBR | Marcadores da planilha da dispensa. OBR identifica as oito etapas que compõem o núcleo de referência do modelo, reportadas no relatório de origem como mínimo estrito. COND identifica as quatro etapas condicionais, cuja exigibilidade a norma subordina à cláusula se for o caso ou cuja dispensa foi normatizada, reportadas no relatório como etapas evitáveis. |
| Custo de transação | Custo de conduzir o processo de contratação, distinto do valor do objeto contratado. |
| DFD | Documento de Formalização da Demanda, primeira etapa do processo e base do plano de contratações anual. |
| EPC | Equipe de Planejamento da Contratação, dividida em integrante técnico, integrante requisitante e integrante administrativo. |
| ETP | Estudo Técnico Preliminar. |
| Funpresp | Fundação de Previdência Complementar do Servidor Público Federal. |
| GECC | Gratificação por Encargo de Curso ou Concurso, excluída do overhead. |
| GND 3 | Grupo de Natureza de Despesa 3, outras despesas correntes, de onde se extraem os custos indiretos. |
| IRP e SRP | Intenção de Registro de Preços e Sistema de Registro de Preços. |
| ITP | Índice de Tempo Produtivo, a fração da jornada convertida em trabalho efetivo. Neste guia, 0,70. |
| Overhead | Custos da estrutura que sustenta o trabalho, rateados por hora de capacidade e incorporados ao CCR de todos os perfis. |
| PCA | Plano de contratações anual. Reúne as contratações que o órgão ou a entidade pretende fazer no ano seguinte e é montado a partir dos DFDs (art. 12, inciso VII, da Lei nº 14.133/2021). |
| PGC | Sistema de Planejamento e Gerenciamento de Contratações, em que o plano é elaborado no âmbito federal. |
| PNCP | Portal Nacional de Contratações Públicas, fonte dos microdados de contratações. |
| Pool de recursos | Conjunto de servidores que executa as atividades de um perfil e serve de base ao respectivo CCR. |
| REC, SRP e CONT | Marcadores da planilha do pregão, que separam as etapas recorrentes, as de registro de preços e as de contencioso. |
| RPPS | Regime Próprio de Previdência Social. |
| Servidores-ano | Medida de capacidade consumida. Horas totais divididas pela capacidade prática anual de um servidor. |
| TDABC | Custeio baseado em atividades e tempo. Método que custeia um processo pelo tempo que cada atividade consome, valorado pelo custo por hora de quem a executa. |
| TR | Termo de Referência. |

<br>

# Referências

CONTROLADORIA-GERAL DA UNIÃO. Relatório de Consultoria nº 2028007: Custo do Processo do Pregão e da Dispensa de Licitação em Razão do Valor. Brasília, 14 set. 2026. Apêndice A (arquitetura do modelo e parâmetros gerais), Apêndice B (custos indiretos), Apêndice C (custo da capacidade do recurso), Apêndice D (coleta e tratamento dos tempos) e Apêndices E e F (instrumentos de coleta).

BRASIL. Lei nº 14.133, de 1º de abril de 2021. Lei de Licitações e Contratos Administrativos.

BRASIL. Decreto nº 10.947, de 25 de janeiro de 2022. Regulamenta o inciso VII do caput do art. 12 da Lei nº 14.133/2021, para dispor sobre o plano de contratações anual e instituir o Sistema de Planejamento e Gerenciamento de Contratações.

BRASIL. Instrução Normativa Seges/MGI nº 58, de 8 de agosto de 2022. Dispõe sobre a elaboração do Estudo Técnico Preliminar.

ADVOCACIA-GERAL DA UNIÃO. Orientação Normativa nº 69, de 13 de setembro de 2021. Manifestação jurídica nas contratações diretas de pequeno valor.

KAPLAN, Robert S.; ANDERSON, Steven R. Time-Driven Activity-Based Costing. Harvard Business Review, v. 82, n. 11, p. 131-138, nov. 2004.

KAPLAN, Robert S.; ANDERSON, Steven R. Time-Driven Activity-Based Costing: a simpler and more powerful path to higher profits. Boston: Harvard Business School Press, 2007.

BRASIL. Ministério da Gestão e da Inovação em Serviços Públicos; Universidade de Brasília. Metodologia de Dimensionamento da Força de Trabalho, versão 1. Brasília, 2023. Índice de Tempo Produtivo de 0,70.

FUNDAÇÃO INSTITUTO DE ADMINISTRAÇÃO. Relatório Técnico nº 12: levantamento de custos do processo licitatório. São Paulo, 2007. Valores atualizados pelo IPCA até junho de 2026 e utilizados como triangulação no relatório de origem.

<br>
<div style="text-align: right; margin: 10px 0;">
 <button onclick="window.print()" style="background-color: #0056b3; color: white; padding: 10px 20px; border: none; border-radius: 5px; font-size: 16px; cursor: pointer; box-shadow: 0 2px 4px rgba(0,0,0,0.2);">
 🖨️ Imprimir ou baixar esta página
 </button>
</div>
