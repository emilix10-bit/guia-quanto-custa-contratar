<div style="display: flex; justify-content: flex-end; align-items: center; gap: 8px; margin: 10px 0;">
 <span style="font-size: 14px; color: #555; font-weight: bold;">Tamanho do texto:</span>
 <button onclick="diminuirFonte()" title="Diminuir texto" style="padding: 6px 12px; font-weight: bold; cursor: pointer; border: 1px solid #ccc; border-radius: 4px; background: #f8f9fa;">A-</button>
 <button onclick="resetarFonte()" title="Tamanho normal" style="padding: 6px 12px; font-weight: bold; cursor: pointer; border: 1px solid #ccc; border-radius: 4px; background: #f8f9fa;">A</button>
 <button onclick="aumentarFonte()" title="Aumentar texto" style="padding: 6px 12px; font-weight: bold; cursor: pointer; border: 1px solid #ccc; border-radius: 4px; background: #f8f9fa;">A+</button>
 
<button onclick="window.print()" style="background-color: #0056b3; color: white; padding: 6px 16px; border: none; border-radius: 5px; font-size: 14px; cursor: pointer; box-shadow: 0 2px 4px rgba(0,0,0,0.2); margin-left: 10px;">
 🖨️ Imprimir ou baixar esta página
 </button>
</div>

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

  <div style="text-align: center; font-size: 13.5px; font-weight: bold; color: #164e87; margin: 8px 0 12px 0;">
    ↓ &nbsp;(&divide; 87.696 min · capacidade prática (MGI 70%))
  </div>

  <div style="display: flex; flex-wrap: wrap; align-items: center; justify-content: center; gap: 12px; margin-bottom: 12px;">
    <div style="background-color: #eff6ff; border: 1px solid #93c5fd; border-top: 4px solid #164e87; border-radius: 8px; padding: 12px 18px; text-align: center; min-width: 175px;">
      <div style="font-weight: bold; color: #164e87; font-size: 14px;">Custo de pessoal</div>
      <div style="font-size: 13.5px; color
